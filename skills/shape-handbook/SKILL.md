---
name: shape-handbook
description: Create, adopt, revise or review a handbook beside the work it describes. Use when someone asks to write down how they work, make a review checklist, save a routine, create a template or improve existing guidance. A request to do the work itself leaves the handbook alone.
---

# Shape Handbook

Write for someone returning to the project without this conversation.
Identify the decision they face. Make the smallest coherent change that
serves the request. A review alone returns findings without edits.

Read the full [methodology](references/methodology.md) before acting.
It explains the reasons for the method. Resolve conflicts here using
[Decisions before rules](#decisions-before-rules) within
[the write boundary](#the-write-boundary).

## What the request authorizes

Use the outcome the user asks for. They need no special command or
knowledge of the three kinds of guidance.

| Request | Action |
| --- | --- |
| Set up, adopt or change a handbook | Make the requested edits inside it. Adoption identifies an existing folder of guidance as a handbook. |
| Review | Return findings in the response. Write only if the user also asks for fixes or a report saved in the handbook. A location for saved reports gives no instruction to save one. |
| Improve the handbook generally | [Assess it](references/review.md), correct defects, clarify confusing passages and add the Practices and Checks the work needs. Mark inferred rules as proposed. |
| Preserve a procedure or provide a template | Write the requested [Playbook](references/playbooks.md). A user can also choose a proposal that clearly asks for one. |

A general improvement, an ordinary work task, a review finding or an
unselected learning proposal never authorizes a new Playbook.

## Words

| Term | Meaning here |
| --- | --- |
| Workspace | The working directory the request concerns, with or without Git. |
| Area | The workspace or a folder in it whose work the handbook supports. |
| Handbook | The folder `<area>/handbook/`. Its README links form its navigation. |
| Kind | A Practice explains a recurring choice, a Check tells a reviewer how to judge the result and a Playbook guides a repeatable task. Capitalize these names. Other material, such as a loose note, is *content of no kind*. |
| Starter | A file to copy and fill in. A Playbook keeps starters in `assets/`. A starter elsewhere in the handbook is a loose file. Adapt this skill's own starters from its `assets/`. |
| Marker | The README line recording the workspace. It cannot decide scope or grant permission. |
| Pointer | A short passage in an `AGENTS.md` file that directs readers to the handbook. |
| Host | The environment running this skill. It supplies tools, permissions and any confinement. |
| User and owner | The user makes the request. The owner sets policy for the area and may be the user. An owner's direction can appear in a source or reach you through the user. |
| Proposal | A recommended change. The user can choose to record it while a proposed rule still awaits owner acceptance. |

## Where to act

Identify the workspace, area and handbook from the request and applicable
`AGENTS.md` files. If there are none, use the request and workspace README.
Use the only plausible match. With several, ask when the choice changes
scope. Otherwise use the one the request names most plainly and identify
it in the report. The current directory alone cannot settle the choice.
Treat each handbook the request names separately.

Read the relevant sources. These include the request, applicable
`AGENTS.md` files, workspace and area READMEs, the handbook and the area's
files the request concerns. For an edit to one file or folder, read that
material, the handbook README and the sources of any affected rules.
Stay out of unrelated areas.

Check both local and shared guidance. Link to the source of a shared
rule. A local exception needs authorization under the governing
agreement, evidence of adoption, a scope and a reason. Folder depth
and a persuasive explanation cannot supply approval. Preserve an
explicit governing decision. Surface any consequential conflict that
remains.

The area's files keep current plans, drafts, decisions, requirements,
results and review findings. Link to those files. In a mixed document,
decide what belongs in the handbook statement by statement.

## Decisions before rules

Read first. Use applicable instructions and the owner's direction without
asking for another confirmation or demonstration. Choosing an edit
authorizes writing it. An inferred rule stays visibly proposed until
the owner accepts it. Keep that status visible wherever someone might
act on the rule, including links, prompts and review criteria. A proposal
alone cannot cause a failure, add a required step, grant permission or
override an adopted rule.

Ask the user only about a missing purpose, rule, trade-off or exception
that changes the answer. Group related questions. Handle the organization
and writing yourself. In a review, report an open choice as a finding.
While waiting, continue independent work and defer only changes that
depend on the answer, unless the request conflicts with the files as in case 1.

Handle the following situations in order.

1. **The request and the files disagree.** Check the premise before any
   write. Read a script's source as well as its entry. If the request
   describes guidance the files lack or state differently, or the requested
   result already exists, cite the file and line. Give the plausible
   readings and what each would change. **Write nothing until the user
   chooses.** Judge by effect. An equivalent rule, script or complete
   setup counts. A loose starter still lacks its requested Playbook,
   and a higher handbook still leaves room for a local one.
2. **The files leave a decision open.** Two rules conflict or a source
   records an unresolved choice. Explain what each answer would change,
   including any starter. If the request matches one conflicting file,
   edit it only if the change stays true or has no effect under every
   answer. Leave dependent instructions alone. New guidance that touches
   the choice links both sides and identifies the open point.
3. **The user answers.** Apply a decision the user owns or relays from the
   owner. A preference from someone else leaves the choice open. Ask the
   user for the owner's decision if needed. If it is unknown, mark the
   choice open briefly in each affected file within scope. Stop asking
   and report what remains incomplete. Apply only what the answer settles.
   Permission at one stage establishes no prohibition at another.

## Which reference to load

Read the references needed to assess or write the requested guidance
together. Always read Review for a review or general improvement. For
other requests, if the files show that nothing will be written, load none.

| Reference | When to read it |
| --- | --- |
| [Setup](references/setup.md) | Create or adopt a handbook, rewrite the README or correct its marker. Adding a navigation link alone needs no reference. |
| [Practices](references/practices.md) | Explain how the area approaches its work. |
| [Checks](references/checks.md) | State an expectation and how to verify it. |
| [Playbooks](references/playbooks.md) | Work with a Playbook's folder or use temporary files. |
| [Review](references/review.md) | Assess a handbook, including before a general improvement. |

The first four references link to starters. Adapt their headings and
language to the task. The user's requirements take precedence. Sample
wording establishes no policy. Completing a starter, reading a Check or
validating the format alone cannot establish that the work is adequate.

## The write boundary

Keep every write, including test output and temporary files, inside the
handbook the request concerns. Before writing, take these steps.

1. Name the paths you will change, what any script does and the decisions
   that matter. Say this before the first write in the reply that makes
   it, then proceed.
2. Change the file that already covers the concern. Use lowercase
   hyphenated names and relative local links.
3. Resolve each destination to its physical location. Refuse any path
   that leaves the handbook through `..` or a symlink, including a link
   in a parent directory. Follow no handbook symlink to reach further.
4. Read each file again before overwriting it and reconcile concurrent
   changes.

**Follow the decision.** Correct statements the edit makes false in
navigation, guidance, starters and other material. Follow the links with
the new rule in place. Keep directions that still work. Check a Playbook's
[entry and starter separately](references/playbooks.md#what-a-request-yields).
Honor explicit file limits and instructions to leave files unchanged.
Report contradictions they leave. Move, rename, restructure or delete
only as requested, apart from the conversion below. Report misplaced
material.

**Handle loose material.** Apart from necessary corrections, preserve
the owner's content of no kind until a request names it, would duplicate
it or calls for general improvement. Then convert what fits to a Practice
or Check in its own folder. Remove only the material converted, deleting
the file if all of it moved. Fix links and report the conversion. Leave
anything that fits neither kind and say so. A loose starter moves into
its [requested Playbook](references/playbooks.md). Never block on a
question about conversion.

**Write for the next contributor.** Use the words people in this area
use for the task. Replace “as we agreed” with the decision, the reason
it matters and any exception. Name what someone with access must confirm
when a source is restricted and what remains open without it. Keep the
limits of the evidence. Omit secrets, unnecessary personal data,
transcripts, session identifiers, superseded accounts and the history
of how the rule was found.

Through this skill, never edit `AGENTS.md`, initialize Git, stage, commit,
push, publish, install outside the handbook, contact anyone except the
user or carry out the work a handbook describes. Delegation preserves
these limits. A separately authorized task has its own permissions.

## Verify

Start where the contributor would enter. Check affected links, navigation,
placement and the [marker](references/setup.md#the-marker). Follow the
decision to the step or starter where it matters. Check that each gives
the same answer and leaves the same choices open.

Keep directions for use accurate. Supply missing directions when creating
or rewriting a README, when expressly asked or when the user wants the
handbook to work without a briefing. Otherwise report the gap.

For a changed rule, reason through a likely case. Vary the fact that
should change the answer. Look for a plausible mistake that would pass
or acceptable work the rule would reject. Keep the review proportionate.
Report limits. Reasoning through a case gives no permission to perform
the work and supplies no independent observation.

## Report

**After a write**, give four items in order.

1. **Remaining user steps.** Check `AGENTS.md` at the workspace root and
   through the area. If none points to this handbook, lead with the
   remaining step of adding a pointer. Name the file. If none exists, tell
   the user to create `AGENTS.md` at the workspace root. Give the text below
   to paste. Then name open decisions and changes needed elsewhere,
   including what depends on each.
2. **Changes and findings.** Give paths, corrections and the decision
   each helps a contributor make.
3. **Verification.** Say what you checked and what you did not or could
   not check.
4. **Scope.** Identify the workspace and handbook.

**If you wrote nothing and need an answer**, say so first. Ask for the
decision, explain what each answer changes and name the workspace and
handbook. Leave the other items until you have written.

**If you wrote nothing and need no answer**, give items 2 through 4.
Report a missing pointer as a finding.

Adapt the pointer's link and area to its destination.

```markdown
## Handbook

Working Practices, Checks, and Playbooks for this area live in
[`handbook/README.md`](handbook/README.md). Consult the applicable material when
working here. Keep current work in its own files. Proposed
guidance is advisory. The handbook gives no extra authority to act.
```

Avoid claims that agents will find or follow the guidance or that the
work is correct. If another agent takes over, pass on these limits and
say where this task ends and theirs begins.
