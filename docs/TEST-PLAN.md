# LeafLens | Test plan

**Planned, not run.** Assign a reviewer who did not tune the MVP. Record fixture/dataset version and rights, build revision, device/browser if applicable, baseline results, observed result, and reproduction notes.

## Test cases and controls

Separate capture sessions and farms where possible. Compare clear, blurred, shadowed, unfamiliar, healthy and visibly stressed images with a simple baseline. Check airplane mode, mid-range phone latency and label disagreements.

## Acceptance criteria

Report false alarms, missed visible stress, abstention coverage, p95 phone latency, and measured battery impact if available. Require permission and held-out local photos before field accuracy claims; otherwise label the demo as limited.

## Release checks

- [ ] Negative case and unsupported inputs fail cleanly.
- [ ] Demo interaction works from a clean browser or local setup.
- [ ] Independent reviewer can reproduce at least one positive and one negative case.
- [ ] Baseline, limitations and failure examples are visible in the evidence.
