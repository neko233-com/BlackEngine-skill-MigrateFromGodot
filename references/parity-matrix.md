# Source Behavior Parity Matrix

Use one row per observable behavior or source service contract.

| Godot source behavior | Exact source reference | BlackEngine/Wang mapping | Gap or engine work | Verification method | Status |
|---|---|---|---|---|---|
| Startup scene and lifecycle | | | | | |
| Input action and edge semantics | | | | | |
| Physics, collision, and bounds | | | | | |
| Camera transform and follow | | | | | |
| HUD text, formatting, and locale | | | | | |
| App pause and resume | | | | | |
| State signals and reset | | | | | |
| Resource catalog/loading behavior | | | | | |
| Save format and failure behavior | | | | | |
| Assets, animation, audio | | | | | |
| Viewport, stretch, and orientation | | | | | |
| Export targets and permissions | | | | | |

## Differential input run

Use the same ordered input and pause sequence in both projects. Record frame/tick rate, input duration, initial state, expected values, observed values, and numeric tolerance.

| Step | Input | Ticks / duration | Godot state | BlackEngine state | Tolerance / observation |
|---:|---|---:|---|---|---|
| 1 | | | | | |

Include at least:

- Initial state before and after the first physics tick.
- Each movement axis and diagonal normalization.
- Acceleration, release/deceleration, and collision boundary behavior.
- Pause key down, held pause key, release, and resume.
- Vertical movement or falling if the source implements it.
- Reset and save/load paths for each source service that exists.

If the two engines use different physics solvers, first compare the deterministic Wang state transition to the source formula. Then record the measured scene-level deviation instead of hiding it behind a screenshot.
