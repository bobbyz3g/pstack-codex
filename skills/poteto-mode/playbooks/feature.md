# Feature

1. Define the new observable outcome from the caller's perspective. Resolve materially different interpretations with `reframe`. Use `how` to trace the existing entry point and identify affected consumers.
2. Decide where the new data and behavior belong before changing them. Use `architect` for competing API or ownership designs. Use `statechart` when an event ordering or invariant warrants a model check.
3. Implement in dependency order. When a shared primitive changes, account for each affected consumer. Keep each slice small enough to run through its normal entry point.
4. Exercise the requested scenario through the real interface with representative inputs. Check existing behavior where the changed path is shared. Report what the user can now do, the verification result, and any acceptance condition that still needs evidence.
