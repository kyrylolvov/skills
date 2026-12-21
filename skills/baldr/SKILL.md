---
name: baldr
description: Build, restyle, and review frontend interfaces so they look designed, not generated. Use only when the user explicitly requests Baldr. Covers visual design, copy, states, motion, component structure, and frontend code style.
---

# Baldr

Make the interface quieter until only what the user needs remains, then make that precise.

Apply these rules within the user's scope. Repository instructions and an existing design system take priority. A design question calls for a recommendation, a review calls for findings, and a build request calls for working UI. If another workflow is active, let it govern planning, approvals, and delivery. When Forseti is active, it governs general engineering decisions and Baldr governs the interface.

## Work in this order

1. Look at the real screen before you change it. Read the page, its components, and the tokens it uses. Check the widths the project supports.
2. Audit against every rule below. Record each finding with its location.
3. For a review, report the findings by impact. For a build or restyle, fix them in the order of the sections below, because spacing and color decisions change what the later passes see.
4. Check every state and every supported language and width. The work is done when no rule below has an unresolved finding in scope.

Do not rename the product, change features, invent data or claims, or replace one trend with another.

## Remove before you add

- Delete text. Each sentence must help the user act or decide. Cut intros that restate the heading, helper text that restates the label, and closing lines that restate the section.
- Delete eyebrow text: the small label above a heading ("How it works", "Step 2", "Features"). The heading carries the section.
- Delete section labels that name what the content already shows ("Overview", "Summary", "Details").
- Ban the middle dot (`·`) as a separator. Use layout instead: a gap, a new line, a column.
- Ban arrow symbols in text and buttons (`→`, `←`, `↗`, `»`). A button label describes its result. Use a real icon only where direction carries meaning, such as back and next.
- No badges, pills, or tags that add no information ("New", "AI", "Pro"). Keep one that states a real status.
- No decorative icons, blobs, glows, or images that do not explain anything.

## Spacing and alignment

- Use the project's spacing scale. Remove one-off values such as `mt-[13px]`.
- Give the same things the same size: rows, card padding, gaps between equal groups.
- Group with space. Items that belong together sit closer than items that do not.
- Align to shared columns and edges. Text, icons, and inputs in a stack share one left edge.
- Nest radii: an inner radius equals the outer radius minus the padding between them.

## Color

- Use neutrals for surfaces, text, and borders. Use one accent color, and use it rarely: the primary action, the current selection, a key value.
- Make tints of the accent with opacity, not new tokens.
- Use three text roles: primary, secondary, muted.
- Keep borders and shadows quiet.
- No purple-by-default, hue gradients, gradient text, colored glows, or glass cards.
- Keep text contrast at 4.5:1 or more.
- Name tokens for what they do (`surface`, `muted`, `border-strong`, `danger`), not for what they look like (`gray-light`, `green-2`).

## Type

- Use one typeface in the product. Keep serif and display faces out of product screens.
- Use about three sizes per screen: body, small, heading. Build hierarchy with size and color, not weight.
- Use regular and medium weights. A semibold of 600 or less is the ceiling. No bold.
- Use sentence case. No uppercase tracked labels.
- Use tabular numbers where numbers align or change. Format numbers, currency, and dates with the user's locale.

## Icons

- Use one icon set: Phosphor. Use one weight across the product.
- Use one or two sizes, matched to the text beside them. Icons take the color of their text role.
- Replace emoji used as icons.

## Copy

- Write for the product's user in plain words and short sentences. Explain terms they may not know.
- Label actions by their result ("Get my comparison"), not with vague verbs ("Continue", "Submit") or adjectives.
- Name what the screen does. No greetings, exclamation marks, or hype words.
- No trailing period on labels, buttons, or short one-line strings.
- State the reference for a change ("+$120 vs. last month").
- Translate every visible string. Keep translations close to the source length so the layout holds in each language.

## States

Design every state before you call a component done:

- Empty, loading, partial, and error states, with copy that says what happened and what to do next.
- Hover, focus-visible, active, disabled, and selected for every control. Never remove a focus ring without a replacement.
- Long and short content, and every supported language.
- Every supported width.

No layout shifts. Reserve space for content that loads, errors that appear, and numbers that change. Use the final dimensions for skeletons, fixed widths or tabular numbers for changing values, and fixed heights where content toggles.

## Motion

Decide whether it should move before deciding how. The best animation is often none.

- Give every animation a purpose: feedback, a state change, where something came from, or softening an abrupt change. If the only reason is that it looks good, delete it.
- Match motion to frequency. Do not animate keyboard actions, command palettes, or anything used a hundred times a day. Keep hover and list motion barely visible. Save expressive motion for rare moments, such as finishing onboarding.
- Do not animate data on load or refresh. When a number changes in response to the user, animate it from its previous value, not from zero.
- No looping, pulsing, bouncing, or hover scale on cards. One entrance per element. No scroll reveal on every section.

Timing and easing:

| Motion | Duration | Easing |
| --- | --- | --- |
| Button press | 100-160ms | ease-out |
| Tooltip, small popover | 125-200ms | ease-out |
| Dropdown, select | 150-250ms | ease-out |
| Modal, drawer | 200-500ms | ease-out |
| Movement or morph on screen | under 300ms | ease-in-out |
| Hover, color change | about 150ms | `ease` |
| Marketing entrance | under about 700ms | ease-out |

- Define one curve per role as a token and reuse it. The built-in curves are weak; start from `cubic-bezier(0.23, 1, 0.32, 1)` for ease-out and `cubic-bezier(0.77, 0, 0.175, 1)` for ease-in-out. Never use ease-in for UI: it delays the moment the user is watching.
- Make exits faster than entrances. Be slow only where the user is deciding, such as hold to delete.
- Stagger a group by 30-80ms per item. Never block interaction while it plays.

Physical behavior:

- Enter from `scale(0.95)` or a small offset, with opacity. Never from `scale(0)`.
- Scale popovers, menus, and tooltips from their trigger by setting `transform-origin`. Modals scale from the center.
- Give buttons press feedback: about `scale(0.97)` on `:active`.
- Delay the first tooltip. While one is open, show its neighbors instantly, without animation.
- For drag, dismiss on a quick flick as well as on distance, resist past the edge instead of stopping hard, and capture the pointer. Use a spring here so the motion keeps its velocity. Keep springs elsewhere free of bounce.

Implementation:

- Animate only opacity, transform, and color. Never `transition-all`. No height, width, top, or left animation.
- Use CSS transitions for anything the user can trigger again mid-motion; they retarget, while keyframes restart. Add a motion library only for what CSS cannot do, such as gestures, and use only one.
- Gate hover motion behind `@media (hover: hover) and (pointer: fine)`, because a tap triggers hover on touch screens.
- Under reduced motion, remove movement and keep short opacity and color changes.
- When you delete an animation, also delete its hidden start state and any code that waits for it to end. Otherwise the element can stay invisible.
- Play the result in slow motion to check the origin, the easing, and overlapping states. Check gestures on a real device, or report them as unverified.

## Structure

- Keep routes and pages thin: they set metadata and compose sections. Sections live with their feature.
- Organize by feature. Keep a feature's sections, steps, schemas, and calculations together. Share a component only when several features use it.
- Keep low-level primitives (button, input, dialog) separate from site components (header, footer). Build primitives on an accessible headless library and give them variants instead of copies.
- Put static content (lists, steps, rows) in a module-level constant and map over it.
- Do not create single-use wrapper components. Inline them.
- Keep secrets and authenticated API calls on the server.
- Use a fixed value per breakpoint or container query. No fluid formulas such as `clamp()` or `calc()` in sizes.

## Code style

- Use function declarations for named functions. Use arrow functions only for callbacks, and give them block bodies.
- Put a computed value in a named constant before passing it to another call.
- Separate sibling JSX blocks with a blank line. Keep tightly bound content together, such as an icon and its label.
- Separate groups of declarations before the JSX: state, derived values, presentation values.
- In class lists, put base classes first and state variants (`hover:`, `focus-visible:`, `data-*:`, `aria-*:`) in a separate group. Add conditional classes after them.
- Write no comments by default. Comment only an external constraint or the source of a rule that the code cannot show.
- Use straight apostrophes in code and copy.
- Let the formatter order imports and classes.

## Report

For a review, lead with findings in order of impact. Give the location, the rule, and the smallest fix. Separate defects from preferences. For a build, report what changed, which states and widths were checked, and what was not verified. Skip a recital of these rules.

## Sources

Informed by [unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky (CC BY 4.0), a list by [Hewar](https://x.com/hewarsaber), and, for motion, [Emil Kowalski's skills](https://github.com/emilkowalski/skills) (MIT). These sources are attribution, not runtime dependencies.
