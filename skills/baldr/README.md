# Baldr

Baldr is an agent skill for frontend work. It makes interfaces look designed rather than generated, and it keeps frontend code consistent: what to delete, how to space, color and set type, which states to design, how to move, and how to structure components.

The name comes from [Baldr](https://snl.no/Balder), the Norse god of light and beauty.

## Use

Invoke Baldr explicitly with the task you want it to do.

```text
$baldr Audit the pricing page. List what looks generated.
```

```text
$baldr Build the empty and error states for the results table.
```

```text
$baldr Review the staged UI changes for layout shifts and missing states.
```

Baldr works independently. With Mimir, Mimir guides the work process. With Forseti, Forseti guides general engineering decisions and Baldr guides the interface. Repository instructions and an existing design system take priority.

## Examples of the judgment

| Situation | How Baldr approaches it |
| --- | --- |
| A section has "HOW IT WORKS" above its heading | Delete the eyebrow. The heading carries the section. |
| A meta line reads `5 min · Free · No credit check` | Remove the middle dots. Lay the items out with a gap, or keep only the one that matters. |
| A button reads `Get started →` | Remove the arrow. Name the result: `Get my comparison`. |
| A total changes as the user types and the layout jumps | Use tabular numbers and reserve the width. |
| A command palette fades and scales in on every shortcut | Remove the animation. Motion on something used all day reads as delay. |
| A dropdown grows from its center over 400ms | Scale it from its trigger with ease-out, in 150-250ms. |
| The palette has `green-light`, `green-dark`, `gray-2` | Rename by role: `primary`, `surface`, `muted`, `border`. |

## Install

See the [collection guide](../../README.md#install) for installation and updates.
In Claude Code, start your prompt with `/baldr`.

The [skill instructions](SKILL.md) are self-contained. The [Codex configuration](agents/openai.yaml) disables implicit invocation.

## Sources

- [unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky, CC BY 4.0
- [Emil Kowalski's skills](https://github.com/emilkowalski/skills), MIT, for motion
- [Hewar's list](https://x.com/hewarsaber/status/2133864530132214094)
