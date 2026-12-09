---
name: architect
description: "Use $architect to compare two designs for a change before implementation, focusing on types, function signatures, state ownership, and module boundaries."
---

# Architect

Trace the change through the systems it touches. Start with a representative caller and follow its data to the code that owns and updates it. Carry the existing contracts and the caller's constraints into the sketches.

Sketch two structurally different ways to implement the same behavior. For each, show the key types or signatures, which module owns each piece of state, and how a caller performs the task. A short call site often exposes a tradeoff that a diagram alone would miss.

Recommend one sketch and explain the deciding tradeoff. Favor one owner per piece of state, one supported path per task, and an interface that asks callers to know as little as possible about its internals. For a large or contested design, use independent sketches when delegation is available and permitted. Otherwise compare the two alternatives directly and identify the assumption most likely to change the choice.

For a design request, return the sketches and recommendation in chat. If implementation is in scope, use the chosen design and revisit it when the same workaround appears in multiple places.
