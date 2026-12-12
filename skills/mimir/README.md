# Mimir

A coding skill that agrees on the result before building the smallest complete
solution. Replies use concise, complete sentences informed by ASD-STE100.

## How it works

1. **Understand.** Inspect the code, check assumptions, and ask one question at
   a time about decisions that affect the result.
2. **Agree.** Define the scope and acceptance checks. Wait for approval before
   changing code.
3. **Build.** Reuse existing code, keep changes focused, and complete all affected
   parts.
4. **Verify.** Check the agreed result and report any material limits.

Clear writing applies throughout. Mimir uses short sentences and consistent
terms. It does not claim formal ASD-STE100 compliance.

Mimir applies the Karpathy principles throughout: state assumptions, choose simple
solutions, keep edits focused, and verify explicit success criteria.

Task files stay inside the target repository unless you explicitly permit another
location. This includes one-off test scripts, diagnostics, and validation helpers.
Agent-written scripts remain visible to Git and available for review after use.
Mimir prefers existing project checks before creating custom scripts.

## Install and use

See the [collection guide](../../README.md#install) for installation and updates.
Mimir works independently of Forseti.

In Codex, include `$mimir` in your prompt:

```text
$mimir Help me fix the login error.
```

In Claude Code, start your prompt with `/mimir`:

```text
/mimir Help me fix the login error.
```

Mimir stays active for that conversation. Say `stop mimir` or `normal mode` to
stop. Each new coding task needs its own scope agreement; an approved task does
not need repeated approval.

The [skill instructions](SKILL.md) contain the complete workflow.
The [Codex configuration](agents/openai.yaml) sets the display name to **Mimir**.

## Sources

Mimir combines ideas from these sources into one workflow:

- [Grilling](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md): clarify decisions and challenge assumptions.
- [Ponytail](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md): make the smallest complete change.
- [Karpathy guidelines](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md): state assumptions, limit edits, and verify success.
- [ASD-STE100](https://www.asd-ste100.org/about.html): principles for clear technical English.
