# Hi, I'm Otto (`ottoctrl`)

Independent robotics & control engineer exploring **physics-first locomotion**, **zero-dependency browser physics labs**, and **fast native Linux developer tools**.

---

## Featured Open-Source Projects

### 1. [Zero-NN Humanoid](https://github.com/ottoctrl/zero-nn-humanoid) · [Interactive 3D Showcase ↗](https://ottoctrl.github.io/zero-nn-humanoid/)
Pure-NumPy analytical & biomechanical controllers (**0 neural networks, 0 PyTorch, 48–63 parameters**) driving a full 29-DoF Unitree G1 in MuJoCo: blind 25 m all-terrain parkour, autonomous supine/prone fall recovery → 2.0 m/s walking, and 35.1 N·s heavy push recovery.

| Blind All-Terrain Parkour (0 NN · 63 Params) | Supine Fall Recovery → 2.0 m/s Walk (0 NN) |
| :---: | :---: |
| ![Unitree G1 Blind Parkour](https://raw.githubusercontent.com/ottoctrl/zero-nn-humanoid/main/docs/media/g1_parkour_hero.gif) | ![Unitree G1 Supine Recovery](https://raw.githubusercontent.com/ottoctrl/zero-nn-humanoid/main/docs/media/g1_supine_hero.gif) |

### 2. [Biped Dynamics Playground](https://github.com/ottoctrl/biped-dynamics-playground) · [Play in Browser ↗](https://ottoctrl.github.io/biped-dynamics-playground/)
Four zero-dependency single-file HTML/JS/WebGL2 physics labs (**411 KB total, no Three.js, no Python**) covering LIPM & Capture Point phase-plane geometry, 2000 Hz RK4 9-DOF & 11-DOF floating-base dynamics, WBC, 14-step MPC+TSID, and 64-rollout MPPI.

![KINETIC-02 Live WebGL2 Demo](https://raw.githubusercontent.com/ottoctrl/biped-dynamics-playground/main/docs/screenshots/kinetic-studio-demo.gif)

### 3. [G1 Super PSM](https://github.com/ottoctrl/g1-super-psm)
World-model-trained 50 Hz ONNX velocity controller with Predictive Style Matching (PSM) for the 29-DoF Unitree G1 in MuJoCo — complete with pretrained weights, synchronized dual-view replays, and CPU showcase runner.

![G1 Super PSM synchronized gait cycles](https://raw.githubusercontent.com/ottoctrl/g1-super-psm/main/media/stride.gif)

### 4. [Velo](https://github.com/ottoctrl/velo)
Native Ubuntu X11 `Win+V` clipboard & screenshot vault aligned with Windows 11 single-click auto-paste (`libXtst`), with an inline engineering calculator, `{{var}}` snippet templates, and floating scratchpad.
