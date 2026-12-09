# Refactoring

1. Identify the public contract, affected callers, and the internal structure to simplify. Use `how` where ownership or call paths are unclear. Before moving code, run an existing behavioral check or capture representative outputs to replay. Include observable errors and side effects where they form part of the contract.
2. Name the intended improvement, such as a single owner for state or fewer branches a caller must understand. Use `architect` when choosing between layouts or moving responsibility across a boundary.
3. Move in small steps, rerunning the behavioral check as you go. Follow callers, including configuration and string-based references. Preserve supported interfaces. If the work exposes a bug or suggests a new feature, surface it separately.
4. Replay the baseline through the same entry point and compare observable results. Report the structural change, what became simpler, and the evidence for equivalence. If you could only compile or lint the result, identify the unverified behavior.
