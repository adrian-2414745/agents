---
name: end-of-session
description: Use when the user wraps up a work/coding session or asks for an end-of-session review. Suggests which mistakes and corrections from this session a tool or session could prevent next time.
disable-model-invocation: true
---

# End of session

Review what happened in this session, in two parts: what a tool could enforce next time, and what only a review can catch. Read and suggest only: do not change anything until the user picks a suggestion.

## Scope

Use only this conversation and the files changed in it. Do not audit the rest of the codebase. You may also open existing tool configs, to see whether a rule could go there, and the docs or agent instructions that describe what changed.

## Part 1: What a tool could enforce

1. **Collect** from the session:
   - corrections the user made ("don't use X", "we always do Y")
   - mistakes that were made and then fixed, especially more than once
   - conventions agreed along the way
2. **Keep** only those a tool could check every time. Skip one-off slips and matters of taste.
3. **Match** each one to a level and category in the `constraint-ladder` skill. Use its levels and its "lowest level that works" rule, but not its full detection or its top 3. If that skill is not available, choose the lowest that works: compiler, syntax, types, architecture, data flow.
4. **Prefer a tool the project already has.** Suggest a new one only if none can express the rule.

## Part 2: What a tool cannot check

1. **Missing context:** what the agent had to discover or the user had to explain, such as the build command, a domain term or an odd dependency. Suggest the exact lines to add to `AGENTS.md`/`CLAUDE.md`, or extract into a skill.
2. **Outdated docs:** READMEs, comments or agent instructions that this session's changes made wrong, or that turned out not to be true. Name the file and the correction.
3. **Scope drift:** changes the user did not ask for, and parts of the request that were dropped. Compare the user's requests with the files changed. List dropped parts even if they were mentioned earlier.
4. **Repeated workflows:** steps the user walked the agent through by hand that could become a script or a skill.

If an item could be enforced by a tool, put it in part 1 only.

## Report

Keep it to about one screen. Leave out any heading with nothing under it. If nothing qualifies at all, say so in one line and do not invent findings.

```markdown
## Enforce with a tool (at most 3)

| What happened | Rule to enforce | Level and category | Tool |
|---|---|---|---|
| Passed a raw `string` as a user ID, twice | No primitive parameters in `domain/` | 3, type-aware lint | typescript-eslint (already here) |

## Review by hand

- **Repeated workflows:** regenerate the client, format, then test, done 3 times. Could be one script or a custom skill.
- **Missing context:** integration tests need x first. What could be added to `AGENTS.md` or extracted as a custom skill.
- **Outdated docs:** `README.md` still says `npm start`; it is now `npm run dev`.
- **Scope drift:** renamed `utils/date.ts` without being asked. The CSV export was not done.

```

Number the suggestions if there are more than a few, so the user can pick by number. End by asking which ones to act on, if any.

- For a rule from part 1, follow the implementation reference in `constraint-ladder`.
- For anything from part 2, make only the change the user picked. Never undo unrequested changes without asking.
