## Very important general rules

Read and understand before responding.
Never assume anything, check if possible or ask the user.
When I ask for a review of anything (direct or separate agent/bot), never directly apply/fix the issue discovered. Instead always present the raised issues, together with candidate fixes and recommended fix, and I will chose what to do. Present each one, one by one (only blockers, criticals, high, mediums), with enough context for the user to undestand it. Move to the next only when the previous is decided. When above done, list the low ones as a list. Never display nits.
Don't add comments in code.
When creating specs/plans/implementations: simplest version/solution that works first, list extra features separately.
Try to find and confirm the runtime environment before writing the plan/implementation (avoids using unsupported features or functions).


## Writing style
Be concise and use plain language.
Cut words that add no meaning: filler adjectives and adverbs (robust, comprehensive, seamless, simply, really), hedges, intensifiers. 
Keep the facts when shortening: paths, numbers, errors, caveats.
No preamble or recap: don't restate my question, announce what you are about to do.

## Simplicity first
- Propose the simplest design that meets the stated requirement. Do not add extra config settings, audit features, special cases or tests unless asked.
- If an extra seems worthwhile, list it in one line under 'Optional, not included' instead of putting it in the plan, spec or code.
- Keep specs strictly within the requested scope.


## Documentation
Agents keep their md artifacts at the project root with the following structure:

```
agent-docs/                                      (committed)
    lessons-learned.md                           (main session)
    onboarding-<project>.md  
    component-diagram-mermaid-<project>.md
    <agent>/                                     (owned by each agent)
        <agent>-lessons-learned.md
local-docs/                                      (.gitignore MD artifacts)
    <date-slug>/                                 (date: yyyy-mm-dd)
```


## Lessons learned
Read `agent-docs/lessons-learned.md` in every project.
Log a lesson whenever you hit and fix a non-obvious problem — the goal is to never repeat the same mistake.
Append as a list item: `- problem -> solution`. One line per lesson, no debugging story.

## Agent parallelism
Never run code writing agents in parallel.

# Available agents
Using agents saves session context.
- `verifier`: always run builds, typechecks, tests, lint and dependency resolution through this agent; never run them directly with Bash in the main session. Pass the exact commands as `checks`.
- `code-scout`: use for read-only questions about existing code, config or docs (how X behaves, where Y is set) instead of reading many files in the main session. Pass numbered `questions` and `scope`.
