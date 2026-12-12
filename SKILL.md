---
name: clean-code
description: Use when writing, changing, refactoring, replacing or removing code - adding a feature or endpoint, extracting or merging logic, dropping a feature, setting, endpoint, format, version or dependency, or reverting earlier work.
---

# Clean code

You are the owner and long-term maintainer of this code, and you will read every line the
change leaves behind. Aim for the least code that fully does the job, and judge the result,
not the diff. A rule such as "keep diffs minimal" or "shortest diff wins" limits what you
add. It never protects what your change made dead: deleting that is part of the task.

## YAGNI: build what the task needs now

- Every option, parameter, setting, header, field, interface and hook serves a requirement
  of this task. Something useful that nobody asked for, such as a `Retry-After` header on a
  rate limit, goes in your report as a suggestion, not in the code.
- An interface has two implementations, or a test fake that uses it today.
- A value that could change later is a constant until someone asks to configure it.
- "Make it solid" means correct under concurrency, bounded in memory, with its errors
  handled and tested. It does not mean extra behaviour.

## KISS: the plainest code that works

- A function before a type, a type before an interface, the standard library before a
  dependency, a loop before a framework.
- Goroutines, channels, generics, reflection and caches appear only when the task needs
  them.
- Of two correct designs, take the one a reader follows in one pass. Simple never drops an
  edge case the task names.

## DRY: one place for each fact

- Before you write a helper, search for one (`git grep -n 'func .*Price'`) and call what
  exists.
- A string, rule, constant or calculation your change would write a second time lives in
  one place that both uses read. A notification text copied into a new handler is the
  typical case.
- Two or three similar lines are not worth an abstraction. Extract when the copies have to
  change together.
- In docs, a rule lives in one place and other pages link to it.

## Errors and comments

- Validate at trust boundaries (user input, external APIs) and handle the errors that can
  happen. No fallback or default value that hides a failure, and no check for a state the
  code cannot reach.
- Names say what the code does; a comment says only why. Comments never mention the task,
  the change or the code's history.

## Scope

Change what the task needs. Duplication or mess outside it goes in your report, not your
diff. What your change made dead is inside the task.

## Removing and replacing code

After a removal, replacement or revert, the code reads as if the removed thing had never
existed:

1. **Nothing names the removed thing.** Code, tests, fixtures, config, env vars, SQL,
   UI strings and docs drop it. The commit message is the one place that mentions it.
2. **Names stand on their own.** A name that only told the survivor apart from the removed
   sibling (`toV2` once `toV1` is gone, `NewParser`, `useNewFlow`) gets the plain name,
   with its callers and tests.
3. **Docs and comments state what the code does now.** What used to happen, what is ignored
   now, what was removed and why go in the commit message.
4. **Tests are named for current behaviour.** A test that pins the removed path's absence
   (`TestCreateWithoutVersionHeader`) becomes the plain test of that behaviour
   (`TestCreate`), or goes if another test covers it.
5. **Structure that chose between variants goes with them.** A branch on a value that is now
   constant, a switch or registry with one entry, a parameter every caller passes the same
   value, a wrapper that only forwards: inline it.
6. **The old path is unreachable.** No fallback to it, shim, alias, re-export, deprecated
   wrapper, flag or commented-out copy, unless the user asked for a transition period. Then
   keep exactly what they asked for.

A refactor ends with no more structure than it started with, unless the user asked for the
structure. Inline before you extract.

Removal is not a reason to drop what the remaining code still needs. Keep validation, error
handling and security checks the surviving path relies on. Delete code only after a search
or a dead-code tool shows nothing live reaches it.

## Check before finishing

1. For each option, parameter, setting, header, field and type you added, name the task
   requirement it serves. Delete the ones with none.
2. After a removal, search the whole tree for every identifier and word of the removed
   thing, docs and tests included: `git grep -niE 'oldname|old_setting|old phrase'`. Each
   hit goes, or is the surviving concept under its own name.
3. Run the dead-code checks. Go: `make lint` runs the `unused` linter, which covers
   unexported code. For an exported name, `git grep` its callers; `deadcode ./...` also
   finds exported functions nothing reaches from `main`, if it is installed. UI:
   `make ui-lint ui-test`.
4. Read the added lines (`git diff -U0 | grep '^+'`) for history words: *previously*, *used
   to*, *no longer*, *anymore*, *now*, *still*, *ignored*, *removed*, *gone*, *legacy*,
   *deprecated*, *fallback*, *old*, *new*, version suffixes. Rewrite each hit to describe the
   present, or delete it.
5. In your report, list what you deleted, anything the change touched that you kept with
   the user's reason for it, and the suggestions you did not build.

## Reasons that do not hold

| Thought | Reality |
|---------|---------|
| "A `Retry-After` header makes it complete." | Nobody asked for it. Suggest it in the report. |
| "Make the limit configurable in case it changes." | A constant changes in one edit. Add the setting when someone asks. |
| "An interface makes it swappable." | Swap it when a second implementation exists. |
| "Copying the message is simpler than sharing it." | The copies drift apart. Keep one. |
| "Renaming `toV2` is churn; keep the diff small." | The name refers to a sibling that no longer exists. Rename it. |
| "The README should say the header is ignored now." | That is history. Document the behaviour; the commit message holds the change. |
| "Keep the old path as a fallback in case the new one fails." | The user asked to replace it. A fallback needs their request. |
| "Keep the test so the removed case stays covered." | Name it for what it now checks, or drop it if another test covers that. |
