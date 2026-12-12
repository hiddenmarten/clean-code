---
name: clean-code
description: Use when writing, changing, refactoring, replacing or removing code - adding a feature or endpoint, extracting or merging logic, dropping a feature, setting, endpoint, format, version or dependency, or reverting earlier work.
---

# Clean code

The Code rules in `AGENTS.md` (scope, YAGNI, KISS, DRY, errors, comments, removals,
tests, done) hold for every change. This skill is the procedure that applies them.

You own this code and will maintain every line the change leaves. Judge the result, not
the diff: a rule like "keep diffs minimal" limits what you add, and never protects what
your change made dead.

## Before you edit

1. Write the scope in one line: the behaviour the task changes and the files it touches.
2. Look for code that already does part of the job. `git grep -n` the task's nouns and
   verbs, and list the package's functions (`go doc -short ./internal/pricing`). Reuse
   what fits.

## When you remove or replace code

The result reads as if the removed thing had never existed:

- Nothing names it: code, tests, fixtures, config, env vars, SQL, UI strings and docs drop
  it. The commit message is the one place that mentions it.
- Names stand on their own. A name that only told the survivor apart from the removed
  sibling (`shipmentV2` once v1 is gone, `NewParser`, `useNewFlow`) gets the plain name.
- Docs describe what the code does now, and a test is named for the behaviour it checks
  (`TestCreate`, not `TestCreateWithoutVersionHeader`).
- Structure that only chose between variants is inlined: a branch on a now-constant value,
  a switch with one case, a parameter every caller passes the same value, a wrapper that
  only forwards.
- No fallback, shim, alias, re-export, flag or commented-out copy keeps the old path
  reachable, unless the user asked for a transition period. Then keep exactly that.
- Validation, error handling and security checks the surviving path relies on stay. Delete
  code only after a search or a dead-code tool shows nothing live reaches it.

## Before you finish

1. For each option, parameter, setting, header, field, type and file you added, name the
   requirement it serves. Delete the ones with none and list them as suggestions.
2. For each error your code catches, check it is returned, wrapped or handled the way the
   user asked, and that a test covers that path.
3. After a removal, `git grep -niE` every name and phrase of the removed thing. Each hit
   goes, or is the surviving concept under its own name.
4. Run `make lint` (its `unused` linter finds unexported dead code). For an exported name,
   `git grep` its callers. UI: `make ui-lint ui-test`.
5. List your added comments and history words, and fix every hit:

   ```bash
   git diff -U0 | grep -nE '^\+.*(//|/\*|#)|^\+.*\b(previously|used to|no longer|anymore|legacy|deprecated|fallback|removed|for now)\b'
   ```

   A comment stays only if it is one line on a non-obvious why.
6. Report what you deleted, what the change touched that you kept and why, the suggestions
   you did not build, and anything you noticed outside the scope. Then stop.

## Reasons that do not hold

| Thought | Reality |
|---------|---------|
| "Renaming `toV2` is churn; keep the diff small." | The name refers to a sibling that no longer exists. Rename it. |
| "The README should say the header is ignored now." | That is history. Describe the behaviour; the commit message holds the change. |
| "A `Retry-After` header makes it complete." | Nobody asked for it. Suggest it in the report. |
| "Make the limit configurable in case it changes." | A constant changes in one edit. Add the setting when someone asks. |
| "Copying the message is simpler than sharing it." | The copies drift apart. Keep one. |
| "Fall back to a default so the request still succeeds." | That hides the failure. Return the error unless the user asked for the fallback. |
| "Keep the old path as a fallback in case the new one fails." | The user asked to replace it. A fallback needs their request. |
| "The reviewer wants backward compatibility or a fallback." | A reviewer is not the user. Add a shim or fallback only when the user asked for one. |
