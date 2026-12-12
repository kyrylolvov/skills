# Forseti

Forseti is an agent skill for the engineering decisions a formatter or linter can't make. It gives an agent a consistent way to decide where a rule belongs, when to extract an abstraction, and how to simplify code without changing what callers depend on.

The name comes from [Forseti](https://snl.no/Forsete), the Norse mediator of disputes.

## Use

Invoke Forseti explicitly with the task you want it to do.

```text
$forseti Should these two features share a service? Trace what changes together.
```

```text
$forseti Refactor the import flow. Keep its public behavior and error messages intact.
```

```text
$forseti Review the staged changes. Which failures would our tests miss?
```

Forseti works independently. When you invoke it alongside Mimir, Mimir guides the work process and Forseti guides the engineering decisions. Repository instructions supply the local architecture, tools, and checks.

## Examples of the judgment

| Decision | How Forseti approaches it |
| --- | --- |
| Two features both default to 30 days. Should they share a constant? | Keep a trial period and an invoice deadline separate. Share the deadline between invoice generation and reminder scheduling if both follow the same billing policy. |
| A caller omits a quantity. Should it default to zero? | Check what zero means. If it removes an item, require an explicit quantity so a missing field cannot silently delete it. |
| A preview already calculated a total. Should the next step calculate it again? | Reuse the result for display. At checkout, verify the authoritative price before charging. |
| A helper has one caller. Should it be inlined? | Keep a conversion that isolates a vendor format. Inline a wrapper that only forwards the same arguments. |

## Install

See the [collection guide](../../README.md#install) for installation and updates.
In Claude Code, start your prompt with `/forseti`.

The [skill instructions](SKILL.md) are self-contained. The [Codex configuration](agents/openai.yaml) disables implicit invocation. See the [Codex skills guide](https://developers.openai.com/codex/skills/) for discovery and configuration details.
