# A handbook for the way you work

## Why keep a handbook

Some of the most useful things you learn on a project concern how to
do the work itself. You develop a feel for which source to trust, when
a shortcut is safe and what deserves a second look. A handbook gives
that judgment a form you can examine, use again and improve.

A research report might say, “Six of the eight people we interviewed
mentioned delays.” The researchers recruited people through a complaints
service. They could describe those interviews but had no basis for
estimating how common delays were among all customers. During review,
the writer and an agent compare a chart caption with the sample and
catch “Most customers experience delays.” Once they fix the caption,
the finished report gives little indication of how they caught the error.

The next study may have a different sample and a different subject.
What carries over is the habit of comparing the group a claim describes
with the group the evidence actually covers, even in a caption. That
observation belongs where you and your agent will look when reviewing
the next report.

Writing down the reasoning also gives someone else a way to question it.
A colleague can see where the distinction matters, identify a case you
overlooked and suggest a change. You can work on the method together
without having access to each other's sessions.

Trellis provides two skills for keeping a handbook. **Shape Handbook**
writes or reviews guidance at the user's request. **Learn From Work**
examines experience the user selects and proposes improvements. People
and agents can use the resulting files without either skill. The
handbook's README helps a contributor find the guidance for a task.
A link in the instructions an agent reads, often `AGENTS.md`, gives the
agent a way in too.

## The work and its method

An area is the project folder or part of it where a body of work lives.
Its files hold plans, drafts, assignments, requirements, decisions and
results. Its handbook keeps the method contributors can carry from one
assignment to the next.

A weekly plan records who promised what and when it falls due. The
handbook can explain how the team distinguishes an estimate from a
commitment, what evidence a reviewer needs and how the planning meeting
runs. Next week the plan changes. The method may still serve.

The distinction holds even within a single document. A meeting agenda
and today's action list may share a page. A reusable agenda can become
a starter in the handbook. A link to the action list lets the next
contributor check the current assignments without leaving the team a
second copy to maintain.

## Three kinds of guidance

The form of guidance depends on what a contributor needs to do. One
decision can warrant a Practice for the writer, a Check for the reviewer
and a step in a Playbook the team already uses. A single useful Practice
can also be a complete handbook alongside its README.

### Practices

A Practice explains a recurring decision. It connects something people
can recognize in the work to a choice and the reason for it. That choice
might concern a writing convention, the division of responsibility or
which source to trust.

Consider a concert notice. “Online sales closed” leaves open the
possibility of buying tickets at the door. “Sold out” can persuade a
reader to stay home. A writer who knows why the difference matters can
make the same judgment at another venue that also sells tickets by phone.

The person who sets policy for the area is its owner, often the person
asking for the edit. An owner can establish a convention directly. The
last ten notices might all use the same wording because the venue had
only one sales outlet. That pattern alone tells a writer little about
the rule for the eleventh.

A Practice earns its place when it changes what a contributor does.
Organizing Practices by the decisions readers face lets them go
straight to the one they need. Each rule then has one place to change.

### Checks

A Check states an expectation and how to judge whether the work meets
it. Its scope includes the stage of the work. An editor can discuss a
draft with the ticket count still open. A notice ready for publication
needs evidence for the claim it makes. Each adopted Check applies when
its conditions hold, however the work was produced.

For a sellout claim, a closed sales page gives the reviewer too little
evidence. Requiring every notice to list every outlet would go too far.
The reviewer needs to identify the outlets for this concert and compare
their remaining allocations with the wording of the notice.

| Finding | Result for the sellout claim |
| --- | --- |
| Every outlet has sold its allocation. | **Pass.** The evidence supports “Sold out.” |
| The box office still has tickets. | **Fail.** The claim would turn away people who could buy a ticket. |
| Online tickets sold out, but the box office cannot confirm its remaining allocation. | **Unable.** The reviewer needs the box office count to decide. |
| The notice says only “Online sales closed.” | **Not applicable.** The narrower statement needs its own evidence. |

What counts as missing evidence depends on the requirement. A missing
signature on a form that must be signed establishes a failure. If the
question is whether the owner approved the work, an inaccessible
approval register can leave the answer unknown.

Many Checks involve judgment. A tool can confirm that a source exists
while leaving a reviewer to decide whether it supports a conclusion.
Reading the Check, completing a form or passing a format check leaves
that judgment to be made.

### Playbooks

A Playbook keeps a repeatable task together with the files it uses.
It starts at a moment a contributor can recognize and describes the
outcome to reach. The judgment that makes a routine worth preserving
often lies in a choice halfway through it.

When online sales close, a writer preparing the evening notice looks
up the venue's sales arrangements. If the venue reserves tickets for
the door, the writer needs the box office count before announcing a
sellout. Until the count is available, the writer can still report
that online sales have closed. A step that says only “Update the
notice” loses the most useful part of the procedure.

You can explore alternatives with a frontier model and use a less
expensive model to carry out a familiar procedure. The Playbook needs
to capture which facts to look up, what would change the next step
and when an unfamiliar case needs someone else's judgment. The same
Checks apply whichever model helps with the work.

Branches that start together and lead to the same outcome belong in
one Playbook. Tasks that start and finish independently can stand on
their own. A contributor also needs to know what shows completion,
what can safely be retried after an interruption and when to stop.

A procedure takes effort to maintain. The user chooses which procedures
to preserve by asking directly or choosing a proposal that clearly
includes one. An owner can describe an intended procedure before anyone
has tried it.

A request for a template produces a Playbook. The file to copy and fill
in is its *starter*. Keeping the starter beside its instructions helps a
contributor decide what each entry should establish. A useful entry can
give a concrete account, explain how an authoritative source applies,
identify a consequential open question or explain why the topic falls
outside the task.

An optional script belongs with the Playbook step that uses it. Its
instructions can then change with its behavior. A script written or
changed by Shape Handbook inspects and reports by default. Writing
requires an explicit flag. Only the host, the environment running the
agent, can confine a run. A script's own path checks can be wrong.

## Local scope and shared practice

The workspace is the project folder as a whole. Its handbook can hold
shared guidance while individual teams keep specialized methods closer
to their work. An assignment that crosses areas may depend on several
handbooks. Linking to the source of a shared rule gives everyone the
same place to review it.

A governing agreement determines who can approve an exception. The
local handbook explains when an agreed exception applies and why. A
convincing reason alone leaves approval open. When the sources conflict,
the responsible owner settles the choice. A folder's position gives it
no greater authority.

People and agents use the handbook within the permissions of their own
tasks. A procedure for sending an invitation gives its reader no
permission to send one. Shape Handbook writes only inside the handbook
the request concerns. Learn From Work writes nothing.

## Shaping and learning

A correction can reveal a useful lesson while leaving its cause unknown.
An editor's note and a revised concert notice may describe the same
correction. Together they can establish what changed. They cannot by
themselves establish why it happened or how often it happens.

The same premature sellout claim can call for quite different changes.

| What the team learns | What could help next time |
| --- | --- |
| The writer looked under ticketing and missed the rule under publicity. | Add a link from the place the writer looked. |
| The writer understood “sales closed” to include every outlet. | Explain in the Practice which outlets each claim covers. |
| The distinction disappeared when the headline was shortened. | Review the wording after the last edit. |
| The reviewer followed the Check and accepted the closed sales page. | Compare the claim with the allocations at every relevant outlet. |
| The Check caught the error in time and the writer corrected it. | Keep the existing guidance if the evidence shows it served the task. |

A focused question about what the writer saw or the reviewer compared
can distinguish these possibilities. A change in the venue's sales
arrangements may also call for revisiting the sources. When the answer
is unknown, the lesson can go only as far as the evidence supports.

The two skills separate learning from the decision to change the
handbook. You can investigate a mistake, reconsider an explanation or
discuss a proposal while the existing instructions stay intact. Learn
From Work returns each supported proposal as an editable request.
Giving the request to Shape Handbook authorizes the edit.

The owner decides whether to adopt the rule. Until then, any rule
inferred from experience stays visibly proposed wherever someone might
act on it. It can inform advice. On its own it cannot make work fail,
require another approval, override an agreement or authorize an action.

When you already know the method, you can go straight to Shape
Handbook. “Save the way I prepare the evening notice” identifies a
procedure even if you've never heard the word Playbook. You know which
work to preserve. The agent can choose how to organize it.

When a rule is unsettled, the agent can continue with changes that
stand under either answer. A mistaken premise needs a different response.
If the request describes a rule that the files contradict, the agent
shows you the discrepancy and waits before writing.

## Maintenance and confidence

A colleague can question a method as soon as it is written down. The
smallest useful revision might remove a stale direction, change a link
or sharpen a comparison. The handbook keeps the current reason for a
rule and the limits of its evidence. The work retains the history.

Different claims call for different evidence. A reviewer can inspect
whether the instructions state the decision clearly. A link check can
establish that the destination exists. A contributor who received a
direct link can show how they used the page, while leaving open whether
they could have found it.

When the question concerns later use, the informative details include
what a contributor did with different facts, the reasons they gave,
what they had to ask and what they left open. A case where the method
left sound work alone can reveal as much as a mistake it caught. Each
observation concerns the work and instructions involved. A claim about
performance across varied projects needs evidence from those projects.
