# ExtenDog: Terrain-Adaptive Quadrupedal Locomotion Through Active Leg-Length Control

![Exploded view of the adjustable calf module, ExtenDog on uneven terrain, and the module in its retracted and extended configurations.](assets/platform_overview.png)

## Abstract

Fixed link dimensions constrain a quadruped's body motion and configuration choices at prescribed footholds, limiting posture regulation and foot adjustment on uneven terrain. To expand these capabilities, we design and build ExtenDog, a quadruped with 12 rotary joints and four independently actuated, variable-length calf modules. Compact, modular mechanisms enable rapid leg-length adjustment while retaining knee flexion. Configuration, sagittal kinematic, and local contact analyses connect this freedom to broader posture accommodation and attainable foot-velocity and contact-force-increment ranges. To coordinate all 16 joints, we develop a Teacher–Student framework with a rotary–prismatic coordination-aware variational autoencoder (RPC-VAE), transferring privileged locomotion skills to proprioceptive control. Prismatic-specific objectives shape extension behavior, while weighted temporal distillation preserves the Teacher's motion allocation and command dynamics. Real-robot experiments and MuJoCo simulations demonstrate more level body posture than fixed leg lengths during ramp traversal, together with posture and clearance adaptation across slopes, stairs, and obstacles. Phase-adapted learning further enables high-platform climbing on the real robot. These results show how active leg-length control combines broader body-motion choices with local foot-regulation freedom for coordinated posture and terrain adaptation.

## Learning and deployment

![A privileged Teacher learns through PPO. A proprioceptive Student inherits its Actor and learns rotary–prismatic coordination. Locomotion and climbing policies run in MuJoCo and on the robot.](assets/learning_framework.png)

## Repository contents

| Path | Contents |
| --- | --- |
| [robot_description/urdf/extendog.urdf](robot_description/urdf/extendog.urdf) | Kinematic tree, link inertias and contact geometry with a fixed base reference frame. |
| [robot_description/mjcf/extendog.xml](robot_description/mjcf/extendog.xml) | Floating-base MuJoCo model with 16 position actuators, joint sensors and an IMU. |
| [robot_description/mjcf/scene_flat.xml](robot_description/mjcf/scene_flat.xml) | Flat-ground scene for the MuJoCo viewer. |
| [robot_description/meshes/](robot_description/meshes/) | Seven binary STL meshes and the OBJ foot mesh shared by both descriptions. |
| [configs/extendog_params.yaml](configs/extendog_params.yaml) | Module specifications, control rates, policy interface, distillation losses and reward weights. |
| [assets/](assets/) | Platform overview and learning framework figures. |

## View the robot in MuJoCo

From the repository root, install the Python bindings and open the flat-ground scene.

```bash
python -m pip install mujoco==3.2.6
python -m mujoco.viewer --mjcf=robot_description/mjcf/scene_flat.xml
```

In the **Simulation** panel, select keyframe **0** (`home`) and choose **Load key**. Press **Space** to pause or resume. The home pose places all four feet on the ground with each slide at 0.030 m.

Rotary targets are in radians and slide targets are in metres. A decreasing slide coordinate lengthens the calf. The simulated command interval is 0–0.060 m. The physical module has a 100 mm stroke.

## Release Roadmap

- [x] URDF and MJCF robot descriptions, shared meshes and flat-ground scene
- [x] Platform and learning configuration
- [ ] The complete reinforcement-learning training and deployment codebase will be released in this repository upon publication.

## License

[MIT License](LICENSE)
