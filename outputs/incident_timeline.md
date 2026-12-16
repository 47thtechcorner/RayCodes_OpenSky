# Screen-Delta Incident Watcher — State Transition Timeline

| Frame | Screen Delta (%) | Action Taken | Node Status | Core Temperature |
| :--- | :--- | :--- | :--- | :--- |
| `T0` (0.0 s) | Baseline | Initial VLM Snapshot | `SYSTEM HEALTHY` | `42 °C` |
| `T1` (1.5 s) | `0.0%` | **Skipped VLM** (Static) | `SYSTEM HEALTHY` | `42 °C` |
| `T2` (3.0 s) | `0.0%` | **Skipped VLM** (Static) | `SYSTEM HEALTHY` | `42 °C` |
| `T3` (4.5 s) | `14.8%` | **Triggered VLM Alert** | `WARNING` | `96 °C` |

**Incident Summary:** Pixel-delta gating suppressed 2 redundant VLM calls while the node remained healthy, then immediately caught the `SYSTEM HEALTHY → WARNING` transition and `+54 °C` temperature spike (`42 °C → 96 °C`).

