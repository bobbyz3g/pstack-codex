---
name: no-prose
description: "Audit repository instructions for coding agents, identify rules that code or checks can enforce, and assess whether remaining guidance improves real tasks. Use $no-prose."
---

# No prose

Use the files or directories the caller names. Otherwise start at the repository root and inventory agent-facing instructions, including root and nested AGENTS.md files, skills, rules, and architecture or specification documents agents are directed to read. Identify the intended readers of shared documents. Agent usage alone cannot establish whether a domain reference is valuable to its human readers.

A bare invocation or audit request produces findings in chat. Apply changes when the caller asks for cleanup or implementation. Respect the project's own maintenance and testing constraints.

## Audit each claim

- **Already enforced or redundant.** Point to the type, script, configuration, or check that covers the claim. Check that it covers the same cases and that the text has no separate purpose before recommending removal.
- **Mechanically enforceable.** Identify a concrete violation and the smallest change that would catch it. Prefer an API or type that prevents the mistake, then an actionable lint, runtime check, or behavioral test as appropriate. During implementation, demonstrate that the check catches the violation and accepts the valid case before removing the instruction. Keep operational, security, and policy constraints until a verified replacement covers them.
- **Requires judgment or domain knowledge.** State which decision the reader could get wrong without the guidance. Keep broadly applicable constraints concise at the root. Put task-specific guidance in the relevant skill or path-scoped instructions. Preserve the rationale or example when it teaches something the code cannot express.

Report the file, claim, supporting evidence, and proposed or applied action. For a multi-file cleanup, record per-file and total byte counts before and after. For a short file with only clear judgment or policy rules left, give the findings and stop.

## Evaluate disputed guidance

When the value of surviving agent guidance is uncertain, identify the real task it should improve. For an audit, report that open question. When an evaluation is requested or in scope, follow the bundled [blinded comparison procedure](references/blinded-comparison.md). Base pruning on the agreed decision rule and the intended audience. Clearly distinguish measured effects from estimates.
