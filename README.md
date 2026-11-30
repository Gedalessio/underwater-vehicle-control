# Underwater Vehicle Control

Nonlinear modelling and pose control of a six-degree-of-freedom underwater vehicle using **MATLAB and Simulink**.

![3D animation of the vehicle tracking a figure-eight trajectory with the adaptive controller](docs/figures/adaptive-tracking-3d.gif)

*Adaptive controller tracking a figure-eight path with varying yaw (animation sped up 2x).*

University course project, July 2025. Authors: **Mariateresa Ciuoffi and Gennaro D’Alessio**.

The project investigates how an underwater vehicle can maintain its pose and follow a planned trajectory despite hydrodynamic effects and current disturbances. It combines a nonlinear vehicle model, trajectory planning, a controller with a model-based formulation, and an adaptive controller using a quaternion orientation error.

## Project work

- Implemented a 6-DOF vehicle model including rigid-body inertia, added mass, Coriolis terms, hydrodynamic damping, weight and buoyancy.
- Used inertial and body reference frames to describe pose, velocity and generalized forces.
- Generated position and orientation references for regulation and tracking experiments, combining straight segments and circular arcs with trapezoidal velocity profiles.
- Implemented two control architectures and an online update law for a nine-component compensation parameter vector.
- Evaluated the simulated motion through trajectory, pose-error, force/moment and parameter-estimate plots, with a 3D vehicle animation.

## Vehicle model

The pose and body-frame velocity vectors are

$$\eta=[x,y,z,\phi,\theta,\psi]^T,\qquad\nu=[u,v,w,p,q,r]^T.$$

The project uses the nonlinear dynamics

$$M\dot\nu+C(\nu)\nu+D(\nu)\nu+g(\eta)=\tau-\tau_{\mathrm{current}},$$

where $M$ contains rigid-body and added-mass contributions, $C$ represents Coriolis terms, $D$ represents damping, $g$ represents weight and buoyancy effects, and $\tau$ contains the commanded forces and moments.

The simulated controller applies six generalized force/moment inputs directly. Individual thruster dynamics, allocation and actuator limits are outside the implemented model.

## Control approaches

| Model | State and feedback | Control formulation |
| --- | --- | --- |
| `ControlA.slx` | Position and Euler angles in the inertial frame | A model-based structure with PID feedback and restoring-force compensation. The full inertia/Coriolis/damping feedforward term is implemented but disabled in the saved configuration. |
| `ControlE.slx` | Body-frame velocities, body-frame position error and quaternion orientation error | Adaptive feedback with a nine-component estimate used to compensate generalized forces and moments. |



## Experiments and reported results

The project presentation reports three experiments:

- **Regulation:** maintaining a nearly constant position and orientation under disturbances.
- **Tracking:** following a planar trajectory with two lobes and a varying yaw reference.
- **Adaptation:** observing the evolution of the compensation estimates and comparing with a non-adaptive variant.

The figures below come from the project presentation. The two controllers were tested with different yaw references and disturbance models, so the plots show the qualitative behaviour of each controller rather than a head-to-head quantitative comparison.

### Adaptive trajectory tracking

![Desired and simulated trajectories from the adaptive-controller experiment](docs/figures/adaptive-tracking.png)

### Parameter estimates during regulation

![Evolution of the nine adaptive compensation estimates during regulation](docs/figures/adaptive-parameters.png)

Additional figures: [model-based tracking](docs/figures/model-based-tracking.png) and [adaptive tracking errors](docs/figures/adaptive-tracking-errors.png).

The complete explanation and results are available in the [project presentation](docs/presentation.pdf).

## Requirements

- MATLAB and Simulink. The models were saved in **R2024b**.
- Run the models with `matlab/` as the MATLAB current folder, so their initialization and animation callbacks can find the scripts.
- `skew.m` builds the 3D cross-product (skew-symmetric) matrix used by the models.

The project uses 1 ms reference sampling and Zero-Order Hold blocks. The continuous solver is configured as variable-step automatic.

## Running the project

1. Download or clone the repository and open MATLAB.
2. Set the current folder to the repository’s `matlab/` directory.
3. Open one model:

   ```matlab
   open_system('ControlA');
   % or
   open_system('ControlE');
   ```

4. Click **Run** in Simulink. Initialization callbacks generate the reference automatically, and stop callbacks run the corresponding animation. The simulation data are exported to the workspace as `out`.
5. After the simulation, generate the plots:

   ```matlab
   plotA;   % after ControlA
   % or
   plotE;   % after ControlE
   ```

### Saved initialization settings

| Model | Initialization script | Simulation stop time |
| --- | --- | --- |
| `ControlA` | `circeuler.m` | 120 s |
| `ControlE` | `trajectory_q_8.m` | 115 s |

Both tracking generators create seven 16 s segments, giving 112 s of reference data. The model settings determine how the reference behaves after its final sample.

For regulation experiments, select the corresponding nearly constant reference generator in the model’s **InitFcn** callback: `FermoEulero.mlx` for the Euler-angle reference or `Fermo.m` for the quaternion reference. Running one of these scripts before starting a model is insufficient if its saved InitFcn then overwrites the reference.

## Repository contents

| Path | Contents |
| --- | --- |
| `matlab/ControlA.slx`, `matlab/ControlE.slx` | Simulink vehicle and controller models |
| `matlab/circeuler.m`, `matlab/trajectory_q_8.m` | Tracking-reference generators |
| `matlab/FermoEulero.mlx`, `matlab/Fermo.m` | Nearly constant regulation references |
| `matlab/linearpath.m`, `matlab/circularpath.m` | Path primitives and time profiles |
| `matlab/plotA.m`, `matlab/plotE.m` | Plotting and figure export |
| `matlab/VidControlA.m`, `matlab/vidControlE.m`, `matlab/vid.m` | Vehicle animations |
| `matlab/skew.m` | Skew-symmetric (cross-product) matrix helper |
| `docs/` | Presentation, result figures and known limitations |

Simulink caches and generated plotting folders are excluded from version control.


## Known limitations and next steps

After the course I reviewed the code again and listed the issues I found, together with the planned fixes, in [known limitations](docs/KNOWN_LIMITATIONS.md).

