# Write a Playbook

Keep one repeatable task with the files a contributor uses to carry it
out. Write the choices someone needs to make when the facts change.

## What a request yields

Check [what the request authorizes](../SKILL.md#what-the-request-authorizes).
The procedure the user intends is enough to write from. Distinguish
that intention from any evidence of successful use.

A request for a template calls for a Playbook. Put the outline or form
in `assets/` as a starter and explain when and how to use it in the entry.

- If a loose file **inside the selected handbook** already gives the
  requested structure, treat it as the starter whatever its name. Move
  it into the Playbook's `assets/`, keep its name, correct links and
  report both the identification and the move.
- Keep relative links out of a starter that contributors copy out of
  the handbook. For each relevant topic, ask for a concrete account,
  an exact reference and how it applies, an open question that matters
  or the reason the contributor left the topic out.
- If the user supplied no procedure, give just enough to use the starter.
  State when to use it, where to put the copy and a step for each part.
  Mark every step you supply as proposed. If the destination is absent,
  link to the area's README where it names the location and report the gap.
- Link the Playbook from the handbook README. Correct any statement made
  false by the change, such as an empty index or an obsolete starter link.
  Preserve unrelated text.

For a changed rule, update its source and any starter still asking for
the old answer. Follow the entry with those changes in place. Keep steps
that still work. Add no step or new procedure unless requested.

For instance, an owner extends a credit rule from the main photograph to
every image. “Credit the main photograph only” needs correction. “Apply
the credit Check” already leads to the updated rule. The detailed
comparison belongs in the Check.

## The folder

```text
playbooks/<name>/
  playbook-<name>.md   the Playbook entry
  scripts/             optional scripts and their tests
  references/          optional detail a step calls for
  assets/              optional files to copy, fill in or supply to a script
```

Name the task with a short verb phrase such as `prepare-workshop`.
Refuse a name that differs from an existing one only in letter case
or Unicode form.

Keep branches together when the same situation calls for a choice
between ways to reach the same outcome. Keep phases together when one
depends on the judgment or verification in another. Split tasks whose
starting point, outcome or upkeep can stand alone, even when one request
names both. A shared client or tool and the number of steps do not decide
that boundary.

### Writing the entry

Adapt the [Playbook starter](../assets/playbook.md). State when to use
the procedure, when to leave it aside and what will count as complete.

1. **Start with a recognizable event.** “The weekly report shows a change
   above the agreed threshold” gives a reader a reason to open the Playbook.
   Name what to inspect first.
2. **Put each decision in its step.** State what the reader will see,
   what to do and why. “If the venue has yet to confirm step-free access,
   hold the invitations because they name the venue.” Preserve the choices
   in the task and add none of your own. Keep inferred steps visibly
   proposed where they appear. Exclude them from required actions and
   completion criteria until accepted.
3. **Name the supporting files.** Identify each file a step uses from
   `assets/` or `references/`. Add a file only if a step needs it.
   Link to Practices and Checks where they apply. The Check determines
   its own scope.
4. **Explain how to judge the result.** Name the evidence of completion.
   A reader using a different agent needs to know how to recognize an
   unfamiliar case, what can still be established from the project and
   which judgment to bring back.
5. **Describe recovery.** Start where the task may have stopped. Explain
   how to tell what already happened and what can safely be repeated.
   If that state is unknown, say what to resolve before retrying.
   Leave recovery itself to the task that uses the Playbook.

## Scripts

Prefer plain instructions and existing commands. Include a script only
when the request or agreed procedure calls for it and a step uses it.
A Playbook can own tools that other commands or continuous integration
(CI) rely on. Leave existing scripts alone unless the request concerns
them. Report a difference from these conventions only when it causes a
concrete problem.

For each script you write or change, in any suitable language, cover
these requirements.

- **Scripts table.** In the entry, list the command relative to the
  workspace root, passing that root explicitly. Give reads, writes and
  modes. Name the interpreter and dependencies. Check workspace command
  and CI definitions for other callers. Identify them or say “none found”.
- **Read-only by default.** Check or report on a normal run. Require an
  explicit flag for writes. For a script without a write mode use
  “reports only” in the modes cell.
- **Inside the workspace.** Take explicit paths rooted in the workspace
  and refuse any that leave it, including through symlinks. Keep effects
  inside the workspace unless the entry declares external access, such
  as another folder, a service or a secret. The path rule still applies.
  The task running the script needs authority for every effect.
- **Refusal.** Exit nonzero and leave no partial output.
- **Tests.** Keep the test beside the script, named for its base name
  (`sync.mjs`, `sync.test.mjs`), with fixtures in `scripts/fixtures/`.

## Running a script

Only the host can confine a run. The script's location and path checks
provide no such guarantee.

During authoring, run only the script's tests, on fixtures, and only
when you know the host confines the run to the workspace. If confinement
is unknown or absent, supply the script for review unrun and state that
execution remains unverified.

Keep temporary files and test output in `<handbook>/.scratch/`. Create
it with a `.gitignore` containing `*`. Remove what you put there,
including that file, then remove the folder if empty.

Report the tests you ran and their limits. A fixture result applies to
that case. Executing the real procedure requires a separate task with
its own permissions.
