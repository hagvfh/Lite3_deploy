# Repository Guidelines

## Project Structure & Module Organization
- `main.cpp` bootstraps the `StateMachine` entry point and links code gathered from `state_machine/` and `run_policy/`.
- `state_machine/` hosts the Idle→StandUp→RL→JointDamping transitions plus keyboard/gamepad routing, while `interface/` holds hardware and simulator I/O bridges under `robot/` and user inputs under `user_command/`.
- `policy/` stores training artifacts (`ppo/`, `pt2onnx.py`) and conversion helpers; `run_policy/` defines `PolicyRunnerBase` derivatives such as `Lite3TestPolicyRunnerONNX`.
- Keep third-party binaries under `third_party/`, descriptive meshes in `Lite3_description/`, and automation scripts inside `scripts/`. Place any generated binaries inside `build/` to keep the root clean.

## Build, Test, and Development Commands
- `mkdir build && cd build && cmake .. -DBUILD_PLATFORM=x86 -DBUILD_SIM=ON -DSEND_REMOTE=OFF && make -j` — configure for desktop simulation (set `BUILD_PLATFORM=arm` and `BUILD_SIM=OFF` on hardware).
- `cd build && ./rl_deploy` — launch the controller; pair it with a simulator by running `python3 pybullet_simulation.py` or `python3 mujoco_simulation.py` inside `interface/robot/simulation` from a separate terminal.
- `python3 policy/pt2onnx.py` — convert `.pt` checkpoints to `.onnx` before linking ONNX Runtime.
- `pip install -r scripts/requirements.txt` (when present) before running helper utilities.

## Coding Style & Naming Conventions
- The toolchain targets C++17, compiled in Release, with 4-space indentation and braces on their own lines (see `run_policy/lite3_test_policy_runner_onnx.hpp`).
- Use PascalCase for classes (`StateMachine`), CamelCase for member functions (`Run`, `ResetObservationHistory`), and `snake_case_` with trailing underscores for private data members.
- Include headers via project-relative paths, keep new modules under the existing directory, and prefer `VecXf`, `Vec3f`, and other Eigen aliases rather than raw STL math types.

## Testing Guidelines
- No dedicated unit-test target exists; rely on integration checks: start a simulator, run `./rl_deploy`, and confirm mode transitions (Idle→StandUp→RL) via terminal logs.
- When modifying policy runners, also execute a dry run that loads the ONNX model twice (mirroring the constructor smoke test) and validate output ranges against `action_scale_robot`.
- Log assertions should stay enabled; favor `std::cout` summaries with module prefixes (e.g., `[ONNX INIT]`).

## Commit & Pull Request Guidelines
- Follow the repository’s history of short, present-tense summaries (`update`, `update policy`). Keep scope focused: `state_machine: add damping guard`.
- Reference related issues where possible, describe build/test results, and attach simulator screenshots or console logs when the change affects motion behavior.
- Ensure PRs explain required flags (e.g., `BUILD_PLATFORM=arm`) and mention whether new assets or third-party blobs are included.

## Security & Configuration Tips
- Never commit Wi-Fi credentials; instead, document expected edits to `jy_exe/conf/network.toml` or similar local-only files.
- Verify ONNX Runtime and Lite3 SDK binaries stay under `third_party/` with architecture-specific subfolders (`x86`, `arm`).
- When deploying remotely, confirm both controller and gamepad use the Lite*** Wi-Fi network and keep the default password out of commit history.
