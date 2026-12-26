# Kinematics and embodiment of every trial

One folder per film: `trials/0123/` belongs to `g/0123.gif`. `trials.csv` lists all of them.

| File | Content |
|---|---|
| `robots/*.json` | the robots: every link and joint with origin, axis, limits, mass, inertia, controller stiffness, torque and speed limits |
| `trials/N/trial.json` | the object (links, joints, friction, masses, springs and latches), the scenery, where the robot stands and how it starts, the task's thresholds, and the outcomes of 20 further runs under random changes (their motions are not included) |
| `trials/N/motion.npz` | the motion in the film, 30 samples per second |

Units: metres, radians, kilograms, newtons, seconds. Angles whose name ends in `_deg` are degrees. World z points up. Quaternions are x, y, z, w. Inertia is ixx, ixy, ixz, iyy, iyz, izz about the centre of mass, in link axes.

## Robots

- `vega_wuji`: Dexmate Vega 1U with two Wuji Hand 2.2, 54 joints, all commanded.
- `vega_prohand`: Dexmate Vega 1U with two Proception ProHand Gen2, 58 joints, 50 commanded. The last joint of each finger follows the one before it (`follows`).
- `floating_wuji`: one right Wuji Hand 2.2 without an arm, used in the first 20 trials that were made. Its root follows a commanded pose.

Controller stiffness, torque limits and speed limits were chosen for these simulations. They are not the makers' values. Gravity on the robot is switched off. `null` means that the robot's file gives no value.

## Motion

| Array | Shape | Meaning |
|---|---|---|
| `t_s` | T | time |
| `robot_joints`, `robot_q` | J, T x J | measured robot joint angles |
| `commanded_joints`, `robot_q_commanded` | C, T x C | commanded joint angles |
| `object_joints`, `object_q` | K, T x K | object joints: angle, or travel for sliding joints |
| `object_links`, `object_link_pose` | M, T x M x 7 | object link poses in the world: position, quaternion |
| `contact_links`, `contact_force_N` | L, T x L | size of the contact force between each robot link and the object; links that never touch it are left out |
| `penetration_m` | T | deepest overlap of robot and object |
| `root_pose`, `root_pose_commanded` | T x 7 | `floating_wuji` only: pose of its first link |

In `vega_prohand`, the angles of the finger joints that follow another one were worked out from recorded link poses.

## Forward kinematics

A link's pose is: parent's pose, then the joint's origin, then the joint's motion. Revolute joints turn about `axis`, prismatic joints slide along it. The first link's parent is the root:

- Object: position `base_xyz_m`, turned by `base_yaw_deg` about z.
- Two-armed robots: position (`x_m`, `y_m`, 0), turned by `yaw_deg` about z. Add `lift_m` to the z of the origin of joint `Lift`, and turn the origin of joint `torso_flip` by `lean_rad` about its own x axis.
- Floating hand: `root_pose` is the pose of the first link itself.

`kinematics_check` in each `trial.json` gives the largest difference between link poses computed this way and those the simulator recorded.

## Mechanisms

Passive forces on object joints. q is the joint's position, s its opening from shut.

| Type | Force or torque |
|---|---|
| `catch` | pulls shut with `force` x exp(-s / `width`): a magnet or a seal |
| `spring` | -`k` (q - `rest`) + `preload` |
| `balance` | `amplitude` x sin(q + `phase`) |
| `latch` | holds `joint` shut within `zone` until joint `by` has moved past `release_at` |
| `link` | joint `driver` pushes joint `driven` towards `ratio` x driver, in one direction only |
| `detent` | click positions at `at`, with `force` and `width` |

For `floating_wuji`, the mechanism is given as a short Python expression.

## Known fault: left Wuji hand

In every `vega_wuji` trial, 15 of the 20 joints of the left hand (all bending joints of the thumb and fingers) did not follow the program. Their axes point the other way from the right hand's, and the simulation read their limits without that sign. It therefore replaced every command by one constant value beyond the lower limit, and these fingers stayed pushed back against their stops.

- The recorded motion is what the simulated robot really did: the hand was a fixed shape that the arm moved, and its contacts are real contacts.
- `robot_q_commanded` shows the constant value, not what the program asked for.
- These trials say nothing about what a working left Wuji hand could do.
- The right hand, both arms, `vega_prohand` and `floating_wuji` are not affected.

## Limits

The robot programs read exact positions from the simulator, not cameras. The object's base is fixed. Shapes are not included, only link frames, joints and masses.
