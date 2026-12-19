# Path-Planning and Control of Multiple Fixed-Wing UAVs

**M.Tech Aerospace Engineering (UAV Specialization) — DIAT, Pune**

A 3D non-holonomic path-planning and 6-DOF nonlinear flight simulation framework for dual fixed-wing UAVs operating in obstacle-rich environments.

> **Note:** Full source code and thesis documentation are kept private per institutional guidelines. Happy to walk through the architecture, equations, and live simulations during technical interviews.

---

## Visual Demos

### 1. 3D Rigid-Formation Hybrid A* Path Planner
<!-- Drag and drop your planner screenshot or .mp4/.gif here -->
![3D Hybrid A* Formation Path](assets/hybrid_astar_3d.png)

### 2. Dual-UAV 6-DOF Trajectory & State Response
<!-- Drag and drop your 6-DOF animation .mp4/.gif and state plots here -->
![6-DOF Dual UAV Simulation](assets/uav_mission_3d.gif)
![UAV State Plots](assets/uav_states.png)

---

## System Overview

### 1. 3D Non-Holonomic Formation Path Planner
* **5D State-Space Search:** Plans flyable 3D trajectories across $(x, y, z, \psi, \gamma)$ using kinematic motion primitives rather than unconstrained grid steps.
* **Fixed-Wing Constraints:** Enforces minimum turn radius and maximum climb/descent angle limits, with turn-radius clamping to keep inner-wingman trajectories feasible.
* **Formation & Safety:** Uses a Virtual Center Point (VCP) formulation with 3D obstacle inflation (`binary_dilation`) and sub-step collision checking for both UAVs simultaneously.

### 2. Nonlinear 6-DOF Fixed-Wing Simulator
* **12-State Rigid-Body Model:** Full coupled nonlinear equations of motion incorporating aerodynamic stability and control derivatives, inertia coupling ($J_{xz}$), and RK4 numerical integration.
* **Environmental Disturbances:** Simulates steady NED wind fields combined with random Gaussian gusts.

### 3. Guidance & Control
* **Waypoint Guidance:** Uses an acceptance-radius and half-plane dot-product switching logic to transition cleanly between 3D NED waypoints.
* **Cascaded Autopilot:** Successive-loop-closure PID architecture (heading-to-roll-to-aileron, altitude-to-pitch-to-elevator, airspeed-to-throttle) with integrator anti-windup and derivative-on-measurement.
* **Dual-UAV Coordination:** Tested across rigid side-by-side formation paths and leader-follower separation control.

---

## Tools & Stack
* **Language:** Python (`NumPy`, `SciPy`, `Plotly`)
* **Core Methods:** Hybrid A*, 6-DOF Flight Dynamics, RK4 Integration, Cascaded PID Control
