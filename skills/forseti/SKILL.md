---
name: forseti
description: Apply engineering judgment to design, implementation, refactoring, and code review. Use only when the user explicitly requests Forseti. Focus on ownership, precise contracts, simplicity, readability, and meaningful tests.
---

# Forseti

Choose the simplest design that makes the intended behavior clear to the next person changing it.

Apply these principles within the user's scope and the repository's conventions. A design question calls for a recommendation, a review calls for findings, and an implementation request calls for working code. If another workflow is active, let it govern planning, approvals, and delivery.

## Start with behavior

Trace a representative input from the caller through the implementation to the consumer. Check a neighboring feature and the relevant tests. When several clients use the same code, check where their assumptions differ.

For a rewrite, preserve the observable contract unless the task changes it. Reconsider the machinery behind it. A route rename, a different failure status, or an extra external call can break a client even if the main result is identical. Record intentional differences and affected callers in existing migration notes when relevant.

## Give each decision one owner

- Organize by feature. Keep its entry points, contracts, and behavior together. Keep transport details at the edge and business rules callable independently. Isolate external systems in the code that speaks their protocol.
- Put a rule where someone changing it would look first. When one feature uses another's calculation, call its owner. Move a policy into shared infrastructure when it genuinely belongs to multiple features or applications.
- Ask **would these change together?** Two identical values can represent independent policies. Two different implementations can hide the same rule. Share the rule even when its callers need different input shapes.
- Prefer direct calls. A helper earns its place by naming a meaningful operation, isolating a boundary, or removing repeated reasoning. Inline aliases, wrappers, and re-exports that only add a place to look.
- Check existing language, runtime, and framework capabilities before adding dependencies or custom infrastructure. Remove obsolete scaffolding introduced by the change.

## Make contracts precise

For each input, decide who knows the value and what omission means.

| Situation | Decision |
| --- | --- |
| The caller must supply a fact | Require it. Reject invalid values at the boundary. |
| The system can determine it from other inputs | Derive it once in the owning code. Avoid a second, contradictory input. |
| Omission has an agreed meaning | Apply the default in one place. Preserve meaningful zero, false, and empty values. |
| Requirements depend on a mode or variant | Model the valid shapes explicitly, using a discriminated union where available. |
| A field appears unused | Check downstream consumers and compatibility before removing it. |

Treat unknown fields separately from invalid known fields. Preserve the contract's choice to reject or discard extras. Keep coercion, casing changes, and fallback values deliberate. A convenient default can conceal a broken caller.

Validate data as it crosses a trust boundary. Reuse validated types and schemas inside it. Derive types from their definitions when possible. Prefer precise variants and exhaustive handling to assertions, broad dictionaries, and lint suppressions.

Let consumers accept the producer's result directly when it contains what they need. Extend the result contract with consumer-specific fields. Avoid redoing work or reconstructing the same shape. Recompute when correctness requires fresh or independently trusted data.

Keep public values stable. Translate external identifiers at the integration boundary, reuse authoritative mappings, and select public output fields explicitly. Keep server dependencies out of client code.

## Write code in reading order

- Handle expected failures with ordinary control flow and early returns. Prefer explicit branches over ternaries. Use a switch for distinct variants. Keep the successful path easy to follow.
- Await a value into a named local before passing it to another function. Name conversions, lookups, and nontrivial conditions before using them. Leave obvious expressions inline.
- Use domain names consistently from input to output. Rename at a boundary when the meaning, unit, or representation changes.
- Group related fields and arguments in the same order across definitions and use sites. Separate groups with whitespace. Put shared constants and types in predictable locations, and keep working values near their use.
- Prefer a clear loop or a few named steps over nested transformations. Judge the result by how easily a reader can trace one case.
- Keep comments short. Explain the constraint, compatibility choice, or external limitation that the code cannot express. Fix unclear names and structure first.

## Prove the decision

Choose tests that would catch a plausible mistake. Start with a realistic example, then cover the variant, boundary, or regression that motivated the change. For validation, check the offending field when available. For parity, use known-good examples or an independent reference. Never generate expected values from the implementation under test.

Use descriptive test names, small fixtures, and readable case groups. A coverage count or a test file's existence cannot establish correctness. Run the relevant project checks and distinguish verified behavior from assumptions.

## Review the result

Read the changed path once as a caller and once as its maintainer. What could now fail silently? Where would the next change have to be made twice? Which new layer could disappear without losing meaning?

For a review, lead with concrete findings in order of impact. Give the location, triggering case, consequence, and smallest useful correction. Separate optional preferences from defects. For implementation, resolve issues within scope and report material tradeoffs and verification gaps. Skip a recital of these principles.
