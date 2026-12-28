---
name: constraint-ladder
description: Detect which tools a codebase uses to enforce rules deterministically (compiler, lint, types, architecture, data flow) and suggest the top 3 missing categories. Read-only until the user picks one to add.
disable-model-invocation: true
---
 
# Constraint ladder
 
Find which kinds of rule enforcement a codebase already has, and suggest the missing ones with the most leverage.
 

## The five levels
 
Each level sees more of the program than the one before. It catches more, but usually costs more to run and to write rules for. **Prefer the lowest level that can express the rule.**
 
The examples only show the kind of tool meant. Look for, and suggest, whatever fits the project's language.
 
### Level 1: Compiler. "Can this be written at all?"
 
Makes bad states impossible to express. No separate tool to run.
 
| Category | What it does | Examples |
|---|---|---|
| Strict compiler settings | Turns on optional checks and makes warnings fail the build | TypeScript `strict`, Scala `-Werror`, mypy `--strict` (Python) |
| Domain wrapper types | Stops a `UserId` being passed as an `OrderId` or a plain string | Rust newtypes, Scala 3 opaque types, TypeScript branded types |
| Closed states | Lists every legal state so the compiler can check each is handled | Rust enums, Kotlin sealed classes, TypeScript discriminated unions |
| Parsing at the boundary | Turns raw input into trusted types once, at the edge | Zod (TypeScript), Pydantic (Python), serde (Rust) |
 
### Level 2: Syntax. "What does the code look like?"
 
Matches the shape of code without knowing what names refer to. Fast, and easy to write rules for.
 
| Category | What it does | Examples |
|---|---|---|
| Standard linter | Ready-made rules for common mistakes | ESLint (JS/TS), Ruff (Python), RuboCop (Ruby) |
| Custom pattern rules | The project's own rules, matched on the syntax tree | ast-grep, Semgrep (both multi-language) |
 
### Level 3: Types. "What is this thing really?"
 
Uses compiler information, so it sees through aliases and inferred types. Usually tied to one language.
 
| Category | What it does | Examples |
|---|---|---|
| Type-aware lint | Rules that depend on resolved types | typescript-eslint typed rules, Roslyn analyzers (C#), Scalafix semantic rules (Scala) |
 
### Level 4: Architecture. "Who may depend on whom?"
 
Looks at the dependencies between modules, not the code inside them.
 
| Category | What it does | Examples |
|---|---|---|
| Module boundaries | Forbids imports across layers, and cycles | ArchUnit (JVM), dependency-cruiser (JS/TS), import-linter (Python) |
 
### Level 5: Data flow. "Where does this value travel?"
 
Follows a value from a source to a dangerous place, through variables and calls. The most powerful and the heaviest level.
 
| Category | What it does | Examples |
|---|---|---|
| Taint analysis | Finds untrusted input that reaches a sensitive operation unchecked | CodeQL, Semgrep taint mode (both multi-language) |
 
## Step 1: Detect
 
A quick look, not an audit. Read files; do not measure anything.
 
1. Note the main languages from the build files.
2. Look for tools in build files, dependency manifests, tool configs (including hidden files), CI workflows and pre-commit hooks.
3. Open the configs you find. Note which relevant flags or rules are on or off, and any folders the config excludes.
4. Wrapper types, closed states and boundary parsing may leave no config. Do a few quick searches for them and stop at the first clear examples.
 
Do not count lines or violations, calculate coverage, or read git history.
 
Give each category one status:
 
- **Found:** in use, with nothing notable switched off
- **Partial:** in use, but the config shows useful flags or rules off, folders excluded, or no sign of it in CI
- **Missing:** no trace found
 
Name the file that shows it. Leave out categories that make no sense for the language.
 
## Step 2: Pick the top 3 missing
 
Rank **categories, not tools**. Tools that do the same job are alternatives inside one category: Scalafix and WartRemover are one entry, not two.
 
Only **Missing** categories qualify. Anything found in even one part of the project goes in the "Already here" table instead.
 
Use judgement, based on what you saw while detecting:
 
- How serious and common are the mistakes it prevents in this kind of project?
- Does it make them impossible, or only report them?
- How much effort is it to set up?
 
If two are close, choose the lower level. If fewer than three are worth adding, list fewer. If you can look things up, check that each recommended tool is maintained and supports the project's language version; otherwise say you have not checked.
 
## Step 3: Report
 
Keep it to about one screen:
 
```markdown
## Already here
 
| Level | Category | Tool | Status | Could spread to |
|---|---|---|---|---|
| 1 | Strict compiler settings | TypeScript `strict` | Partial | `noUncheckedIndexedAccess` is off; `legacy/` is excluded |
 
## Top 3 missing
 
### 1. <Category> (level N)
- **Why here:** <one sentence tied to this project>
- **Recommended:** <tool>, because <reason>
- **Alternatives:** <tool>: <trade-off>; <tool>: <trade-off>
- **First rule to enforce:** <one concrete rule>
 
### 2. ...
### 3. ...
```
 
End by asking whether the user wants to add one of these, or spread a tool they already have. Then stop and wait.
If user answers that he wants to implement, read [references/implement.md](references/implement.md)
 