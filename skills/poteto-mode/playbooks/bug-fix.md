# Bug fix

1. Establish the expected result and reproduce the reported failure through the affected entry point. Record the trigger and observed result so the same scenario can be run again. For an intermittent failure, capture the event order or inputs that distinguish a failing run.
2. Trace the failure to the first incorrect state or decision. Use `how` for an unfamiliar call path and `why` when regression history can distinguish hypotheses. Use observations to rule out competing causes.
3. Fix the confirmed mechanism. Use `architect` if the repair changes responsibility across a boundary. Use `tdd` before editing the implementation when requested or when a cheap, reliable local case can expose the defect. Use `correct` when independent occurrences suggest a recurring cause.
4. Repeat the original scenario on the same entry point. Report the cause, change, and before/after evidence. If the original environment or trigger is unavailable, say exactly what you verified locally and what remains unconfirmed.
