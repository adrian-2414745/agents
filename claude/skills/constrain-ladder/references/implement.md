# Add one category

## Steps

1. **Start small.** Check the tool's current setup docs, then add it with one valuable rule, not every rule it ships with.
2. **Write examples first.** For a custom rule, write code that must pass and code that must fail, including awkward cases such as aliases, defaults and nested types. Show them to the user: they define the rule.
3. **Make the message teach.** Say what is wrong and how to fix it, for example "Use `UserId`; parse it at the boundary". People and agents both act on this text.
4. **Handle existing violations.** Run the new rule once. Fix the violations if there are few. Otherwise record a baseline, or limit the rule to some modules, so that only new violations fail. Do not mix a mass rewrite into this change.
5. **Wire it in.** Add it to the command developers already run, and to CI if the project has it.
6. **Prove it.** Confirm the check passes on the project. Add a deliberate violation, confirm the command fails, then remove it. Run the existing build and tests.

For categories with no tool, such as wrapper types or closed states, convert one important concept from end to end as the pattern to copy. Then suggest a rule at a higher level that stops people going around it.

## Guardrails

- Never weaken, suppress or delete a rule just to make a check pass. If a rule is wrong, explain why and ask.
- Do not add a second tool for a job an existing one can do. Extend the existing one.
- Say what the tool cannot see. Syntax rules miss aliases, for example, and bytecode tools miss types that are erased.
- Suggest human review for changes to rule and baseline files, so that an agent cannot quietly loosen its own limits.

## Finish

Report what was added, the rule now enforced, the command that runs it, and the size of any baseline.