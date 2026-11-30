# Known limitations and next steps

After the course I reviewed the code against the derivations in the presentation. The review found a few points that I plan to correct in a future revision. I list them here so that anyone reusing the code knows where to look.

## Trajectory generation

- **`circularpath.m`, constant-speed phase:** the returned path velocity uses the acceleration value (`sdot(i)=sdotdot_c`) instead of the cruise speed `sdot_c`. The position reference is correct; the velocity reference is too low during cruise.
- **`circularpath.m`, acceleration:** the radial and tangential terms must be scaled consistently. For an arc parameterized by $\beta=(s-s_i)/\rho$:

  $$\ddot p=\frac{\dot s^2}{\rho}[-\cos\beta,-\sin\beta,0]+\ddot s\,[-\sin\beta,\cos\beta,0].$$

- **`Fermo.m`, `trajectory_q_8.m`:** the translational acceleration reference uses `p_edot` instead of `p_eddot`. The adaptive model does not use this output, so the results are not affected.

## Model-based controller (`ControlA`)

- The full inertia/Coriolis/damping feedforward term is implemented but disabled in the saved configuration, which runs PID feedback with restoring-force compensation.
- The kinematic transformation should use one frame convention throughout. With $\nu=A\dot\eta$, the energy-consistent transformed inertia is $A^TMA$.
- A few entries of the time derivatives $\dot R$ and $\dot J_{k0}$, and one element of the angular-velocity map, need to be re-derived. The yaw-rate contribution to $C$ and $D$ is affected.

## Adaptive controller (`ControlE`)

- The velocity error should be computed with both velocities in the body frame. The reference is currently generated in the inertial frame.
- The sign and gain of the adaptive law in the code (`+16*Phi'*s_v`) should be aligned with the error definition used in the stability analysis on slide 11.
- The relative-velocity formulation with ocean current should be made explicit and used consistently in $C$, $D$ and the acceleration function.
- The orientation errors plotted by `plotE.m` are the vector part of a quaternion error. They are not Euler-angle errors in radians.
- The regressor is 6×9. Convergence of the estimates shows that the disturbance is compensated; it does not identify the nine physical parameters uniquely.

## Both models and visualization

- In the restoring-force moment, the arms of weight and buoyancy should be swapped (centre of gravity with weight, centre of buoyancy with buoyancy).
- The plant integrates Euler angles, so the attitude map is singular at ±90° pitch. The quaternion feedback does not remove this singularity.
- In `VidControlA.m` the roll and yaw components are swapped in the animation, so the displayed attitude differs from the simulated one.

## Next steps

1. Fix the trajectory derivatives and handle zero-length segments.
2. Use a single frame convention in the kinematics and correct the restoring-force moment arms.
3. Enable and validate the full feedforward in `ControlA`; align the sign convention of the adaptive law.
4. Run regulation and tracking with the same references, disturbances and initial conditions for both controllers.
5. Save the simulation outputs with their configuration and compare the controllers quantitatively (RMS tracking error, control effort).
