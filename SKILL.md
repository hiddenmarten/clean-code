---
name: clean-code
description: Use when writing, changing, refactoring, replacing or removing code - adding a feature or endpoint, extracting or merging logic, dropping a feature, setting, endpoint, format, version or dependency, or reverting earlier work.
---

# Clean code

These rules hold for every code change. The sections after them are the procedure.

1. **Scope.** Change only what the task needs. Do not refactor, rename or reformat code
   outside it; name what you noticed in your report instead.
2. **YAGNI.** Add no option, parameter, setting, header, field, interface or file the task
   does not need. Offer useful extras as suggestions at the end of your report.
3. **KISS.** Take the plainest correct design: a function before a type, a type before an
   interface, the standard library before a new dependency.
4. **DRY.** Before writing a helper, search the repo for one, including code written
   earlier in the session, and call it. Copies that must change together, such as a
   message two endpoints send, live in one place. Text that only happens to match, such as
   two error strings, stays where it is. Code used once stays inline.
5. **Errors.** Validate data where it enters from outside the repo: HTTP requests, the
   identity provider, Postgres, config, and in `ui/` user input and API responses. Return
   or wrap every other error. Do not swallow it, log and continue, or turn it into a
   default value, unless the user asked for that fallback.
6. **Comments.** Write none by default. A comment is one short line on a non-obvious why.
   It never mentions the task, the plan, the change or what the code used to do.
7. **Removals.** Delete everything the change made dead: code, names, tests, config and
   docs. Nothing keeps the old path reachable. The steps are below.
8. **Tests.** Tests for the behaviour you add or change are part of the task.
9. **Done.** When everything you were asked to do is done and checked, stop and report.
   When you run a plan, that is after its last task.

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
