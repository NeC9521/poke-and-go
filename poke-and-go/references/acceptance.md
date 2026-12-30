# Acceptance suite

Use synthetic tasks only when authorized. Otherwise observe actual authorized work for relevant checks and mark untested cases clearly. Use the current owner's authorized environment. Keep task payloads unrelated and unique, for example A computes 6×7, B computes 7×8, C computes 5×15. Use actual authoritative terminal timestamps and actual manager verification-start timestamps, not simulated clock math.

| Case | Observable pass condition |
| --- | --- |
| Idle/sleep | A real terminal event while the manager is idle wakes the manager and it begins independent verification within 60 s. |
| Active | A real event reaches an active manager and independent verification starts within 60 s without interrupting unrelated work or discarding the event. |
| Concurrent | Three independent worker turns overlap and complete near one another. Verify each within 60 s, then concurrently dispatch independent next stages using only their own outputs. Compare actual new prompts and start times. |
| Long/short | A short worker can be verified while an unrelated longer worker remains pending; its wait must be rearmed without losing events. |
| Queue change | Dispatch a new independent turn during an existing wait. Confirm exact coverage, or promptly rearm and reconcile; the new turn must not silently rely on the timer. |
| Actionable attention | If supported, a real worker waiting-for-input/approval event reaches the manager, who checks the task and handles authorized reversible choices or requests genuine owner approval. It is not marked complete. |
| Duplicate and stale | Duplicate events, old turn IDs, and invalid/unknown task IDs cause no duplicate acceptance or next-stage dispatch. |
| Failure | Failed, interrupted, cancelled, or incomplete output does not produce successful acceptance; unrelated tasks continue. |
| Missed event | The bounded fallback detects a deliberately missed terminal event and verifies it exactly once. Report as fallback, not <=60 s event success. |
| No pending work | The relay/fallback stops or pauses. No needless ongoing polling. |

Record for each actual test: opaque test label, authoritative terminal or attention time, manager first-verification time, elapsed seconds, acceptance outcome and limitation. For every admitted turn, record whether its exact identity is covered by the live route or only a fallback. For concurrent dispatch record new-turn identifiers, prompt isolation and actual start times separately. If system clocks cannot be compared, do not claim a measured latency. Mark unsupported or untested cases distinctly; do not fabricate a pass. If native idle wake fails, do not enable the real-time mode. Repair the smallest failure and retest. Use an independent verifier when authorized and available.
