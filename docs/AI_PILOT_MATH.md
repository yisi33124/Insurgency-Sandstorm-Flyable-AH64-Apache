# AH-64 Apache Virtual AI Pilot — Control Architecture & Mathematical Model (`v1.6.0`)

This document describes the flight control architecture, 3D force/attitude decoupling equations, obstacle avoidance, and aiming laser synchronization used by the **Virtual AI Pilot** (`AC_AH64_AIPilot`) in *Flyable AH-64 Apache* (`v1.6.0`).

> **Units Convention (Unreal Engine 4.27)**:
> - Position / Distance: centimeters ($\text{cm}$), $1\text{ m} = 100\text{ cm}$
> - Velocity: $\text{cm/s}$ ($100\text{ cm/s} = 1\text{ m/s} = 3.6\text{ km/h}$)
> - Acceleration: $\text{cm/s}^2$, standard gravity $g = 980\text{ cm/s}^2$
> - Angles / Angular Velocity: degrees ($\text{deg}$), $\text{deg/s}$

---

## 1. System Architecture & State Machine

Because `BP_AH64_Player` inherits from `AVehicleBase` and drives its helicopter dynamics via direct PhysX rigid-body forces and torques (`VehicleMesh`), it cannot attach Insurgency's native `AAIHelicopterController` / `UHelicopterMovementComponent`. Instead, `AC_AH64_AIPilot` runs as a dedicated server-authoritative `ActorComponent` attached at `BeginPlay`.

### 1.1 Network Flow (Dual-Seat Safe)
In *Insurgency: Sandstorm*, a Gunner seated in `LeftGunnerSeat` does not own the helicopter `AVehicleBase` actor, so client-to-server RPCs on the helicopter would be silently dropped. All AI Pilot inputs (`F7` / `F8` / `F9`) therefore route through the player's owned `BP_AH64_SeatProxy`:

```text
Client (Driver or Gunner)
  ├─ Local F7 / F8 / F9 press + 2000m Camera LineTrace (exact anchor point)
  ├─ Server RPC via BP_AH64_SeatProxy (always client-owned)
  ▼
Server (BP_AH64_Player → AC_AH64_AIPilot)
  ├─ State machine & 0.15s environmental sensing
  ├─ Decoupled Outer-Loop Guidance + Inner-Loop 3D Force Compensation & Attitude PD
  ├─ Replicates compact HUD state (Rep_AIPilotState, Rep_AIFlightStyle, Rep_AIAnchor*)
  ▼
All Clients (WBP_AH64_HUD + Always-On Purple Aiming Laser)
```

### 1.2 Finite State Machine (`Rep_AIPilotState`)

| State | Value | Behavior |
|---|:---:|---|
| `Inactive` | `0` | Manual flight or standard `Auto Hover`. `BP_AH64_Player` `Macro_Actions` active. |
| `Active` | `1` | AI Pilot owns `VehicleMesh` (`autoHoverOn = False`, `rotorSpeedTarget = 1.0`, `WakeRigidBody()`). Manual `Macro_Actions` gated off. |
| `TransitionToHover` | `2` | Exclusive $0.8\text{–}1.0\text{ s}$ braking & leveling phase before handing off smoothly to `Auto Hover`. |

**Hard Safety Exit Guards (evaluated every server tick):**
- If `IsVehicleDestroyed`, or a human occupies `DriverSeat`, or no player is in `LeftGunnerSeat`, the controller immediately aborts to `State = 0` with `autoHoverOn = False` (instant human takeover / zero ghost hover).
- When the Pilot presses `F7` while seated in the Driver seat and the Gunner seat is empty, the server atomically swaps the player into the Gunner seat and activates the AI Pilot in a single step.

**Transition-to-Hover Completion Condition (`State = 2 → 0`):**
$$\left(\|\mathbf{v}_{xy}\| < 150\text{ cm/s} \;\land\; |\theta| < 4^\circ \;\land\; |\phi| < 4^\circ\right) \;\lor\; t_{\text{trans}} \ge 1.0\text{ s}$$
Upon completion, `WakeRigidBody()` is called and `Auto Hover` is explicitly engaged (`autoHoverOn = True`).

---

## 2. Outer-Loop Guidance (World-Space 2D Acceleration)

Every server tick clamps $\Delta t = \text{Clamp}(\text{DeltaSeconds},\; 0.001,\; 0.05)\text{ s}$ for numerical stability.

### 2.1 Mode 0 — `ORBIT CW` (Nose-In Strafing Orbit)

Let $\mathbf{p}$ be the helicopter position, $\mathbf{p}_a$ the replicated anchor location (`Rep_AIAnchorLocation`), and $\mathbf{r} = \mathbf{p} - \mathbf{p}_a$ the 2D radial vector with $R_{\text{cur}} = \|\mathbf{r}_{xy}\|$ and unit radial vector $\hat{\mathbf{r}} = \mathbf{r}_{xy} / R_{\text{cur}}$.

1. **Clockwise Tangent Direction** ($d_{\text{orb}} = \text{OrbitDir} = +1$):
   $$\hat{\mathbf{t}} = \begin{pmatrix} -r_y \cdot d_{\text{orb}} \\ +r_x \cdot d_{\text{orb}} \\ 0 \end{pmatrix}$$
2. **Effective Orbit Radius** (default $R_0 = 8500\text{ cm} = 85\text{ m}$, plus dynamic obstacle expansion $\Delta R_{\text{obs}} \in [0,\; 4500]\text{ cm}$):
   $$R_{\text{eff}} = R_0 + \Delta R_{\text{obs}}$$
3. **Desired 2D Velocity** ($v_{\text{cruise}} = 1100\text{ cm/s} = 11\text{ m/s}$):
   $$v_r = \text{Clamp}\!\big(0.55\,(R_{\text{eff}} - R_{\text{cur}}),\; -700,\; +700\big)$$
   $$\mathbf{v}_{\text{des}} = \text{ClampSize}\!\big(v_{\text{cruise}}\,\hat{\mathbf{t}} + v_r\,\hat{\mathbf{r}},\; 0,\; 1500\big)$$
4. **Centripetal Feedforward + Velocity Feedback + Obstacle Avoidance**:
   Let $v_{\tan} = \mathbf{v}_{xy} \cdot \hat{\mathbf{t}}$ be the current tangential speed. The centripetal feedforward term prevents steady-state radial drift:
   $$\mathbf{a}_c = -\frac{v_{\tan}^2}{\max(R_{\text{eff}},\; 4000)}\,\hat{\mathbf{r}}$$
   $$\mathbf{a}_{\text{des}} = \text{ClampSize}\!\Big(1.2\,(\mathbf{v}_{\text{des}} - \mathbf{v}_{xy}) + \mathbf{a}_c + \mathbb{1}_{\text{obs}}\,\mathbf{a}_{\text{avoid}},\; 0,\; 420\Big)$$
5. **Independent Nose-In Aiming Attitude**:
   Let $(\theta_{\text{look}}, \psi_{\text{look}})$ be `FindLookAtRotation` from $\mathbf{p}$ to $\mathbf{p}_a$:
   $$\psi_{\text{target}} = \psi_{\text{look}}, \qquad \theta_{\text{target}} = \text{Clamp}(\theta_{\text{look}},\; -40^\circ,\; -18^\circ), \qquad \phi_{\max} = 18^\circ$$
   The nose stays continuously locked onto the target anchor at an aggressive $-18^\circ \text{ to } -40^\circ$ pitch-down attitude, giving the Gunner's M230 turret an unobstructed forward/downward firing arc throughout the entire orbit.

### 2.2 Mode 1 — `EVASIVE` (Random Lateral Tangent / Figure-8)

To defeat RPG and heavy MG lead prediction while keeping the Gunner's target inside the turret gimbal envelope:

1. **Waypoint Resampling**: Triggered when $\|\mathbf{p}_{\text{wp},xy} - \mathbf{p}_{xy}\| < 1500\text{ cm}$ or $t_{\text{wp}} > 6.5\text{ s}$.
   - Current azimuth $\alpha_0 = \text{atan2}(r_y, r_x)$
   - Lateral tangent step $\Delta\alpha = s \cdot \mathcal{U}(80^\circ, 135^\circ)$, $s \in \{-1, +1\}$
   - Ring radius $R_{\text{wp}} = \mathcal{U}(5500, 9500) + \Delta R_{\text{obs}}\text{ cm}$
   $$\mathbf{p}_{\text{wp}} = \mathbf{p}_a + R_{\text{wp}} \begin{pmatrix} \cos(\alpha_0 + \Delta\alpha) \\ \sin(\alpha_0 + \Delta\alpha) \\ 0 \end{pmatrix}$$
2. **Guidance Law**:
   $$v_{\text{ev}} = \text{Clamp}\!\big(0.9\,\|\mathbf{p}_{\text{wp},xy} - \mathbf{p}_{xy}\|,\; 600,\; 1500\big)$$
   $$\mathbf{a}_{\text{des}} = \text{ClampSize}\!\Big(1.4\,(v_{\text{ev}}\,\hat{\mathbf{d}}_{\text{wp}} - \mathbf{v}_{xy}) + \mathbb{1}_{\text{obs}}\,\mathbf{a}_{\text{avoid}},\; 0,\; 550\Big)$$
3. **Constrained Yaw & Nose-Down Pitch**:
   $$\psi_{\text{target}} = \psi_{\text{anchor}} + \text{Clamp}\!\big(\text{Normalize}(\psi_{\text{wp}} - \psi_{\text{anchor}}),\; -25^\circ,\; +25^\circ\big)$$
   $$\theta_{\text{target}} = \text{Clamp}(\theta_{\text{anchor}},\; -38^\circ,\; -18^\circ), \qquad \phi_{\max} = 25^\circ$$
   Desired altitude is $z_{\text{des}} = z_{\text{base}} + 7000\text{ cm}$ ($70\text{ m}$ AGL, or $z_{\text{clear}}$ when avoiding obstacles).

---

## 3. Inner-Loop 3D Force Compensation & Attitude PD

### 3.1 The Nose-Down Decoupling Problem
In `BP_AH64_Player`, the baseline main rotor constantly applies an upward acceleration along the helicopter's local up vector $\hat{\mathbf{u}} = \text{GetUpVector}(\mathbf{R}_{\text{mesh}})$:
$$\mathbf{f}_{\text{base}} = 980\,\hat{\mathbf{u}} = \big(980\,u_x,\; 980\,u_y,\; 980\,u_z\big)\;\text{cm/s}^2$$

At a steep nose-down pitch of $\theta = -40^\circ$:
- Horizontal forward thrust surge reaches $980\sin(40^\circ) \approx 630\text{ cm/s}^2$, which would violently slingshot the helicopter straight into the orbit center;
- Vertical lift drops to $980\cos(40^\circ) \approx 751\text{ cm/s}^2$, causing a $-229\text{ cm/s}^2$ uncontrolled plunge.

### 3.2 Exact World-Space 3D Compensation Law
First, compute the predictive vertical altitude command (`AltCmd`) with a $2.0\text{ s}$ velocity lead and hard sink-rate guard:
$$z_{\text{pred}} = z + 2.0\,v_z$$
$$a_{z,\text{cmd}} = \text{Clamp}\!\big(0.45\,(z_{\text{des}} - z_{\text{pred}}),\; -550,\; +950\big)$$
$$\text{if } v_z < -600\text{ cm/s}: \quad a_{z,\text{cmd}} \leftarrow \max(a_{z,\text{cmd}},\; +300)$$

Then apply the **exact world-space 3D compensation acceleration** (`AddForce` with `bAccelChange = True`):
$$\mathbf{f}_{\text{comp}} = \begin{pmatrix} a_{\text{des},x} - 980\,u_x \\ a_{\text{des},y} - 980\,u_y \\ a_{z,\text{cmd}} + 980\,(1 - u_z) \end{pmatrix}$$

Summing the baseline rotor thrust $\mathbf{f}_{\text{base}}$, gravity $(0, 0, -980)$, and $\mathbf{f}_{\text{comp}}$ yields the exact net 3D acceleration:
$$\mathbf{a}_{\text{net}} = \mathbf{f}_{\text{base}} + (0, 0, -980) + \mathbf{f}_{\text{comp}} = \big(a_{\text{des},x},\; a_{\text{des},y},\; a_{z,\text{cmd}}\big)$$

**Result:** Flight trajectory $(x, y, z)$ and aiming pitch attitude ($\theta \in [-40^\circ, -18^\circ]$) are **mathematically decoupled** — zero inward orbit collapse and zero altitude drop even under extreme nose-down gunship attitude.

### 3.3 Banking Roll & Anti-Flip Envelope
Lateral acceleration projected onto the visual fuselage horizontal right axis $\hat{\mathbf{R}}_{2D}$ produces natural coordinated banking:
$$a_{\text{right}} = \mathbf{a}_{\text{des}} \cdot \hat{\mathbf{R}}_{2D}, \qquad \phi_{\text{target}} = \text{Clamp}\!\left(\text{atan2}_{\text{deg}}(a_{\text{right}},\; 980),\; -\phi_{\max},\; +\phi_{\max}\right)$$

**Anti-Flip Safety Envelope:**
$$\text{if } |\theta| > 58^\circ \;\lor\; |\phi| > 55^\circ \;\implies\; \theta_{\text{target}} = 0^\circ,\;\; \phi_{\text{target}} = 0^\circ$$

### 3.4 Attitude Torque PD Controller
Using `VehicleMesh` local angular velocity $\boldsymbol{\omega}_{\text{local}}$ (`deg/s`) and verified axis conventions (`+X = Pitch Up`, `-Y = Roll Right`, `+Z = Yaw Right`), local torque (`AddTorqueInDegrees` with `bAccelChange = True`) is:
$$\tau_x = \text{Clamp}\!\big(4.5\,(\theta_{\text{target}} - \theta) - 1.8\,\omega_x,\; -110,\; +110\big)$$
$$\tau_y = \text{Clamp}\!\big(-4.5\,(\phi_{\text{target}} - \phi) - 1.8\,\omega_y,\; -85,\; +85\big)$$
$$\tau_z = \text{Clamp}\!\big(\text{Clamp}(2.2\,\Delta\psi,\; -45,\; +45) - 1.6\,\omega_z,\; -55,\; +55\big)$$
where $\Delta\psi = \text{Normalize}(\psi_{\text{target}} - \psi) \in [-180^\circ, +180^\circ]$.

---

## 4. Low-Frequency Sensing & 3D Obstacle Avoidance (`0.15 s` / `~6.67 Hz`)

To minimize server trace overhead while flying low over urban terrain, environmental sensing executes on a $0.15\text{ s}$ accumulator:

1. **Ground AGL Probe**: Downward `LineTraceSingle` of $1000\text{ m}$ ($100{,}000\text{ cm}$) updates `CachedGroundZ`. Base ground height is $z_{\text{base}} = \text{CachedGroundZ}$ if valid, else $p_{a,z}$. Default orbit AGL is $65\text{ m}$ ($6500\text{ cm}$).
2. **Forward 3D Sphere Sweep**: `SphereTraceSingle` with radius $R_{\text{sweep}} = 600\text{ cm}$ ($6\text{ m}$) along travel direction $\hat{\mathbf{m}}$ (`Vel2D` if $\|\mathbf{v}_{xy}\| > 200\text{ cm/s}$, else `Forward2D`) with lookahead length:
   $$L_{\text{sweep}} = \max\!\big(2200,\; 2.5\,\|\mathbf{v}_{xy}\|\big)\;\text{cm}$$
3. **Avoidance Response**:
   - **Horizontal Braking + Sliding**:
     $$\mathbf{a}_{\text{avoid}} = -350\,\hat{\mathbf{m}} + 350\,\hat{\mathbf{n}}_{\text{obs},2D}$$
   - **Vertical Climb Clearance**:
     $$z_{\text{clear}} = z_{\text{hit}} + 2200\text{ cm}, \qquad z_{\text{des}} = \max(z_{\text{base}} + h_{\text{AGL}},\; z_{\text{clear}})$$
   - **Adaptive Radius Expansion**: If continuously blocked for $\ge 1.0\text{ s}$, $\Delta R_{\text{obs}} \leftarrow \min(\Delta R_{\text{obs}} + 1500,\; 4500)\text{ cm}$. Once clear for $\ge 0.5\text{ s}$, $\Delta R_{\text{obs}}$ decays smoothly back toward $0$ in steps of $600\text{ cm}$.

---

## 5. Always-On Aiming Laser Synchronization (Client-Side)

Both the Pilot and Gunner see an always-on highlight-purple aiming laser (`M_AH64_Laser`, unlit HDR emissive `(22.0, 1.5, 32.0)`) rendered strictly on non-dedicated clients (`!IsDedicatedServer()`):

- Uses the **exact same 2000 m camera `LineTraceSingle` and `ActorsToIgnore` list** (`AttachedActors + OwnerHeli + LocalPC.Pawn`) as `BP_AH64_SeatProxy`'s `F7` / `F9` anchor lock — guaranteeing **zero parallax discrepancy** between the purple dot and the locked AI orbit center.
- Beam starts at `OwnerHeli.M230MuzzleAnchor.GetComponentLocation()` ($\mathbf{p}_0$) and terminates at $\mathbf{p}_1$ (`ImpactPoint` on hit, or `CamEnd` at $2000\text{ m}$):
  $$\mathbf{p}_{\text{mid}} = \frac{\mathbf{p}_0 + \mathbf{p}_1}{2}, \qquad \mathbf{R}_{\text{beam}} = \text{MakeRotFromZ}(\mathbf{p}_1 - \mathbf{p}_0), \qquad \mathbf{S}_{\text{beam}} = \left(0.08,\; 0.08,\; \max\!\left(\frac{\|\mathbf{p}_1 - \mathbf{p}_0\|}{100},\; 0.01\right)\right)$$

---

## 6. Summary of Tuned Production Constants (`v1.6.0`)

| Parameter | Symbol / Variable | Default Value | Description |
|---|---|---:|---|
| Orbit Radius | `OrbitRadiusCm` | `8500 cm` (`85 m`) | Base clockwise orbit radius |
| Orbit Altitude AGL | `OrbitHeightAGL` | `6500 cm` (`65 m`) | Base orbit altitude above terrain |
| Evasive Altitude AGL | — | `7000 cm` (`70 m`) | Base evasive altitude above terrain |
| Orbit Cruise Speed | `OrbitCruiseSpeed` | `1100 cm/s` (`39.6 km/h`) | Target tangential orbit speed |
| Nose-Down Pitch (Orbit) | $\theta_{\text{target}}$ | `-18°` to `-40°` | Clamped look-at pitch toward anchor |
| Nose-Down Pitch (Evasive) | $\theta_{\text{target}}$ | `-18°` to `-38°` | Clamped look-at pitch toward anchor |
| Max Roll (Orbit / Evasive) | $\phi_{\max}$ | `18°` / `25°` | Coordinated banking roll cap |
| Anti-Flip Envelope | $|\theta| / |\phi|$ | `58°` / `55°` | Instant level-out protection |
| Sensing Period | `SenseAccum` | `0.15 s` (`~6.67 Hz`) | Ground AGL + 3D sphere sweep cadence |
| Obstacle Sphere Radius | $R_{\text{sweep}}$ | `600 cm` (`6 m`) | Rotor-disc clearance envelope |
| Aiming Laser / Anchor Range | — | `200,000 cm` (`2000 m`) | Camera trace range for `F7` / `F9` & purple laser |
