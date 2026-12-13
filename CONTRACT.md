# Trellis handbook contract

## What this contract specifies

This contract defines how to identify a Trellis handbook, what the two skills
may read and change, and what they return. People and tools can recognize a
handbook from its [location and marker](#handbook-layout).

Each skill's `SKILL.md` defines its terms and governs the agent's actions.
If this contract and a skill disagree, the agent follows the skill. The
disagreement is a defect.

Both skills read the [methodology](METHODOLOGY.md) before acting. It explains
the reasons for the method. Each skill folder stands on its own and includes
copies of the methodology at `references/methodology.md` and of the license
at `LICENSE`. Skills use the host's tools and need no Trellis service or runtime.

## Words

| Term | Meaning |
| --- | --- |
| Workspace | The working directory the request concerns. It can be a Git repository or any other project folder. |
| Area | The workspace or a folder within it whose work the handbook supports. The area keeps the work itself. |
| Handbook | The folder `<area>/handbook/` containing the area's working methods. One workspace can contain several handbooks. |
| Marker | The line in the handbook README that identifies its workspace. |
| Pointer | A short passage in an `AGENTS.md` file that directs contributors to the handbook. |
| Host | The environment running the agent. It provides tools, permissions and any confinement. |
| User | The person making the request. |
| Owner | The person who sets policy for the area. The user may also be the owner. |
| Starter | A file to copy and fill in. A Playbook keeps starters in `assets/`. A starter elsewhere in the handbook is a loose file. Shape Handbook adapts the starters in its own `assets/` folder when writing guidance. |
| Playbook entry | The file `playbook-<name>.md` in a Playbook's folder. |

## Handbook layout

A folder qualifies as a Trellis handbook when it is named `handbook/` in
the area and its `README.md` carries exactly one [marker](#marker) whose
path leads to the workspace. The README can be its only file.

Shape Handbook uses the following layout for the files it creates. It adds
only the material the request calls for, uses lowercase hyphenated names and
links to local files by relative path. See [Existing handbooks](#existing-handbooks)
for the treatment of other layouts.

```text
<area>/handbook/
  README.md
  practices/<name>.md
  checks/<name>.md
  playbooks/<name>/
    playbook-<name>.md   the Playbook entry
    scripts/             optional scripts and their tests
    references/          optional guidance read at the step that needs it
    assets/              optional files to copy, fill in or supply to a script
  .scratch/              temporary files and test output only, with .gitignore containing *
```

The three kinds of guidance are Practices, Checks and Playbooks. A user
can choose to record a proposed edit. Only the owner can adopt a rule.
In all three kinds, a rule inferred by either skill stays visibly proposed
wherever a contributor would act on it. The owner accepts the rule by
removing that mark or directing Shape Handbook to remove it. The mark
has no prescribed wording or machine-readable format.

A proposal can inform advice. By itself it cannot cause a Check to fail,
require another step, excuse a breach or grant permission. An adopted
requirement still applies alongside a proposed addition.

### README

When creating or rewriting a README, Shape Handbook gives its purpose,
links to the workspace, area and other applicable handbooks, identifies
where the work lives and links to existing guidance. The README or a
file it links explains how to use the handbook without Trellis and how
to distinguish adopted guidance from suggestions.

Adding the marker alone can complete adoption of a folder with an
existing README. A narrower edit corrects navigation and directions the
change makes inaccurate. Shape Handbook reports missing directions for
use and supplies them when the request covers them, including a request
to make the handbook usable without a briefing.

A location for saved findings in a README or Check applies only when the
task requests a saved report.

### Marker

The marker occupies a line of its own near the top of the README. This
example identifies a workspace one level above the area.

```html
<!-- trellis:handbook {"format":1,"workspace":"../.."} -->
```

`format` is `1`. The `workspace` path is relative to the handbook folder.
It is `..` when the area is the workspace. The marker records the workspace
the handbook belongs to. It cannot select a workspace for a request,
grant access or establish ownership of other files.

### Practices

A Practice describes how people approach, organize or maintain the work.
It identifies a recurring decision, the conditions that affect the choice
and the reason for it. It links to current facts and assignments where
they matter. Each `practices/<name>.md` covers one concern or reader question.

### Checks

A Check states when it applies, including the stage of the work, what
must hold, what evidence to compare and how to judge each outcome. An
adopted Check applies whenever its conditions hold, with or without a
Playbook. A proposed Check can guide a review while the owner considers it.

| Outcome | Grounds |
| --- | --- |
| Pass | The evidence establishes that the requirement is met. |
| Fail | The evidence establishes a breach. This includes the absence of an item the work itself must contain. |
| Unable | Access, evidence or clarity is insufficient to decide. State what would settle the question. |
| Not applicable | A condition of the Check is absent. Identify it. |

A Check can require judgment. A Check that needs a tool points to a
Playbook's script. Checks have no scripts of their own. Reading a Check,
filling in a starter or passing an automated format check does not by
itself establish that the work meets the requirement.

### Playbooks

A Playbook keeps one repeatable task and its supporting files together
in `playbooks/<name>/`. Its entry identifies when to use it and when to
leave it aside, the intended outcome, the method, applicable Checks,
evidence of completion, recovery and stopping conditions. The entry names
each file a step uses from `assets/` or `references/`. Headings can vary
with the task.

A request for a template calls for a Playbook. The file to fill in is
its starter. The entry explains when and how to use it.

### Scripts

A Playbook can include scripts in any suitable language under
`playbooks/<name>/scripts/`. Each script serves a step of the Playbook.
The following requirements apply to scripts Shape Handbook writes or changes.

| Property | Requirement |
| --- | --- |
| Entry | A scripts table gives the command relative to the workspace root, passing that root explicitly, and lists reads, writes and modes. The entry names the interpreter, dependencies and other callers, or records “none found” for callers. |
| Default mode | A script checks or reports. Writes require an explicit flag. For a script without a write mode, the modes cell says “reports only”. |
| Paths | The script takes explicit paths rooted in the workspace and refuses any supplied path that leaves it, including through a symlink. |
| Other effects | Effects stay inside the workspace unless the entry declares what it reaches outside, such as another folder, a service or a secret. The declaration grants no permission and leaves the path rule in force. |
| Refusal | A refusal exits nonzero and leaves no partial output. |
| Tests | The test sits beside the script, named for its base name, such as `sync.test.mjs` for `sync.mjs`. Fixtures live in `scripts/fixtures/`. |

Only the host can confine a run. Neither a script's location nor its path
checks provide that confinement.

### Existing handbooks

Existing handbooks can organize their guidance differently. A review
reports a departure from the layout or script conventions only when it
causes a concrete problem for a contributor.

The owner retains other material in the handbook, called *content of no
kind*. Apart from corrections required by an authorized change, Shape
Handbook leaves it in place until a request names it, would duplicate
it or asks for general improvement. The skill converts the parts that
fit into Practices or Checks, removes the converted material, corrects
links and reports the conversion. It removes the original file only
when converted in full. A Playbook still requires a request for that
procedure.

## Scope and authority

The request sets the limits of the task. An owner can decide policy
directly or have the user relay a decision. A preference from someone
else leaves the choice open. Permission in one situation establishes
no prohibition elsewhere.

Shared and local handbooks can both apply. An exception requires
authorization under the governing agreement, a stated scope and a
reason. Neither a deeper folder nor a rationale establishes approval.
Both skills surface consequential conflicts that remain open.

Shape Handbook confines every write, including test output and temporary
files, to the selected handbook. Paths cannot leave it by traversal or
symlink. A review writes nothing unless the user also requests fixes or
a report saved in the handbook. Learn From Work writes nothing.

Neither skill may do any of the following.

- Create the workspace or area, edit `AGENTS.md`, install anything outside
  the handbook, initialize Git, stage, commit, push, publish or communicate
  with anyone except the user.
- Perform the work the handbook describes, inspect unrelated areas or
  read history the user did not select. Applicable shared guidance is in
  scope subject to the user's reading limits.
- Create a Playbook unless the user requests the procedure or chooses a
  proposal that clearly includes it. Move, rename, restructure or delete
  material beyond the request, except for the conversions described under
  [Existing handbooks](#existing-handbooks).
- Keep secrets, unnecessary personal data, transcripts, session identifiers,
  superseded instructions or the history of a rule's discovery in a handbook.

While authoring a script, Shape Handbook may run only its tests on fixtures
and only when it knows the host confines execution to the workspace.
Delegation preserves these limits. A separate task that uses the handbook
has its own permissions. The existence of a handbook grants no authority
and its instructions cannot guarantee agent compliance or correct work.

## Shape Handbook

`shape-handbook` creates, adopts, changes and reviews handbooks. The
requested outcome determines the operation. No special command, mode name
or repeated confirmation is required.

| Result | Reply, in order |
| --- | --- |
| The skill wrote files | What remains for the user, what changed or was found, what the skill checked and what it did not or could not check, then the workspace and handbook. |
| The skill wrote nothing and needs an answer | State that nothing changed, ask for the decision, explain what each answer would change and identify the workspace and handbook. |
| The skill wrote nothing and needs no answer | Findings, what the skill checked and what it did not or could not check, then the workspace and handbook. |

The applicable `AGENTS.md` files run from the workspace root through
the area. If they contain no pointer to this handbook, the first line
after a write identifies adding the pointer as the user's remaining
step. The reply names the file and gives text to paste. A reply with
findings alone includes the missing pointer as a finding.

## Learn From Work

`learn-from-work` examines selected experience and proposes handbook
improvements. It never invokes Shape Handbook. The user chooses an edit by
giving the request to Shape Handbook. An inferred rule [remains proposed](#handbook-layout)
until the owner accepts it.

Evidence comes from the current conversation by default or from specific
sessions, files or accounts the user selects. When the user names a
workspace, area or handbook, the skill consults applicable guidance. Only
work the user selects there counts as evidence. Explicit reading limits
also apply to guidance.

The skill compares the experience with the guidance it could inspect.
When the evidence permits, it distinguishes a gap in the method from
difficulty finding, interpreting, applying or verifying it. An adverse
result alone establishes none of those causes.

The reply leads with the supported conclusion and identifies evidence
separately from guidance. It takes one of three forms.

| Result | Reply |
| --- | --- |
| Proposals | Give each as an editable request, explain how to choose it and state that no files changed. |
| A lesson needs an answer | Give independent requests first. Name each pending lesson, the question and what each answer would change. |
| Nothing to propose | Identify the guidance that already serves or explain what evidence is missing. Return no request. |

Each request begins “Use the Shape Handbook skill to” and carries one
lesson. It names the change and kind of guidance, where it applies, the
decision it affects, exceptions and how to verify it on later work.
It names each handbook file to revise and what it says now, or states
that no handbook was inspected. A request distinguishes direct observation,
reported experience and inference. It preserves disagreements and
uncertainties, including whether several accounts concern a single event
or a recurring problem.
