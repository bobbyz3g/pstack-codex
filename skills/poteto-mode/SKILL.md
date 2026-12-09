---
name: poteto-mode
description: "Use $poteto-mode to route development tasks to an investigation, bug fix, feature, or refactoring playbook and select relevant installed pstack-codex skills."
---

# Poteto mode

Choose by the requested deliverable. For a matching task, open the linked playbook relative to this installed SKILL.md and follow it. Read only the playbook for the current task.

| Requested outcome | Playbook |
| --- | --- |
| Explain existing behavior, diagnose a symptom, or compare designs and stop at a recommendation | [Investigation](playbooks/investigation.md) |
| Restore behavior that should already work | [Bug fix](playbooks/bug-fix.md) |
| Add or intentionally change observable behavior | [Feature](playbooks/feature.md) |
| Change internal structure while preserving observable behavior | [Refactoring](playbooks/refactoring.md) |

The stopping point takes precedence. A request to investigate a regression or design a feature without editing belongs to Investigation. When the user asks for a fix or implementation, its playbook includes the initial investigation. Keep separable deliverables in the order requested. If the intended behavior change is unclear and the distinction would change the work, clarify it first.

## Choosing a specialist

Use a specialist when its question arises. A standalone request such as checking a state model or auditing agent instructions can go directly to its specialist. Handle other straightforward work directly. A bare invocation without a task or clear ongoing goal calls for asking what the user wants to accomplish.

| Question or task | Skill to use |
| --- | --- |
| A requirement admits several meanings, or the domain vocabulary needs clarification | `reframe` |
| How does the current implementation work? Trace callers, data flow, and ownership | `how` |
| Why was a design or threshold chosen? Find evidence in history and discussions | `why` |
| How should a proposed change divide responsibility? Compare two API or module designs | `architect` |
| Can a sequence of events violate a rule? Check a state model, or inspect a Lean proof | `statechart` |
| The user wants TDD or a regression test, or a bug has a clear, cheap local reproduction suitable for a failing test | `tdd` |
| Independent occurrences of the same mistake suggest a common cause | `correct` |
| Review or clean up source comments and suppressions | `no-comments` |
| Audit agent-facing repository instructions, including rules that code or checks could enforce | `no-prose` |

## Using a selected skill

Read the selected specialist's installed `SKILL.md` before applying it. For the marketplace entrypoint, resolve `pstack-codex:<name>` in the Codex catalog, or open `../<name>/SKILL.md` relative to this entrypoint in the same plugin. For a standalone installation, use the path reported by Codex for the selected name. If a user-installed specialist is outside the visible catalog, check `$CODEX_HOME/skills/<name>/SKILL.md` (default `~/.codex/skills/<name>/SKILL.md`). Respect host restrictions and any explicitly disabled skills for both installation methods. Resolve references and scripts from that specialist's directory.

If the selected skill or its required tools are unavailable, say which part is affected and continue what you can within scope. Report a model check, proof check, test, or independent review as completed only when it actually ran. Installing a missing skill is a separate task.

Carry the user's scope through every handoff. A read-only investigation ends with findings; a design-only request ends with a recommendation. Implement or edit only within the requested scope. Commits, pushes and releases follow the user's authorization.

For example, if a cancelled export later appears successful and the user wants two designs, use `how` to locate the competing writes, then `architect` to compare owners for the terminal state. Stop at the design. Consider `statechart` if reasoning about event order calls for a model check, or `tdd` during an authorized fix with a cheap failing case.
