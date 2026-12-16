---
name: learning-mode
description: List the concepts used in this session's implementation, grouped by category, and explain what each one was used for.
argument-hint: optional technology or area to focus on 
disable-model-invocation: true
---

List the concepts used in this session's implementation and explain what each was used for, so the user learns from the work just done.

If "$ARGUMENTS" is non-empty, cover only that technology or area. Otherwise cover the main technologies the implementation used.

## Rules

- Include only concepts the implementation uses. If one was used only while working (e.g. to check data), say so in its line. Check the changed files when the conversation doesn't settle a detail; never guess.
- Cover two kinds of concepts:
  - Features of the language, framework, platform or tool.
  - High-level designs, patterns, strategies, best practices and approaches the implementation follows. Use the established name if there is one, otherwise a short descriptive one. Put these in their own categories, after the feature ones.
- Don't list the project's own classes, tables or functions as concepts; name them in the explanation of what the concept was used for.
- Group by purpose (what the concepts help do, e.g. "Storing data"), not by technology or file.
- Each line has two parts: what the concept is, in plain words for someone new to it, then what it was used for here, with the real names and values from the project.
- End each line with the path, relative to the project root, of a file that uses the concept, in parentheses. If several do, pick the clearest one. Leave it out when no file applies (e.g. a concept used only while working).
- Don't use abbreviations. If one is unavoidable, spell it out in the intro.
- Reply in the chat. Don't create or change files.

## Output format

Intro: one or two sentences naming the technology, the groups and the design approaches. Then, per group:

```
<Category>

- <Concept> (<keyword or syntax, if useful>): <what it is>. <What it was used for here>. (<path/to/file>)
```

Example:

```
The implementation uses Databricks concepts in two groups, running the work and storing data, and follows a few design approaches.

Running the work

- Job: a set of steps run together. email_scoring_build is the job, and one run of it is one build. (terraform/email_scoring_job.tf)
- Condition task: a task that only compares two values. check_push uses it to decide whether push runs. (terraform/email_scoring_job.tf)

Storing data

- Time travel (VERSION AS OF): reads a table as it was at a given version. It ensures that push sends the same patterns that classified the emails. (notebooks/push/load_patterns.sql)
- Liquid clustering (CLUSTER BY): stores rows with similar values together. The signal tables are clustered by domain, because we group by it. (notebooks/email_signals/create_table.sql)

Design approaches

- Idempotent writes: running the same step again gives the same result. Each build replaces the whole table, so a failed run can be repeated safely. (notebooks/score_signals/write_scores.sql)
- Test isolation by configuration: the same code runs on test data by changing only its inputs. email_scoring_build_test runs the real job with a different target_schema. (terraform/email_scoring_job_test.tf)
```
