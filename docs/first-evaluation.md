# First evaluation: alert before the decision

**Question:** In a simulated sensitive call, does a live synthetic-voice warning help the person on the line make a safer decision?

1. Check access and evaluation rights for each model and dataset. Use labelled, permitted samples and fictional call scenarios only.
2. Replay audio at call speed locally. Define the decision point and scoring rules before testing; keep speakers and synthesis sources separate from any calibration data.
3. Compare the same verification policy with no detector, with an incumbent detector if legitimately accessible, and with the proposed advisory workflow.
4. Count warnings before the decision, missed or late alerts, false alerts per 1,000 genuine calls, abstentions, outages, and end-to-end latency. Keep denominators and short/narrowband and language slice results visible. A small smoke test is not an accuracy claim.
5. Stop before involving real callers or deploying anything. Advance only if the warning adds value over existing checks at an acceptable false-alert burden.

Never treat the absence of a warning as identity verification. No client audio, voice enrollment, new impersonation clips, public release, or live call capture in this milestone.
