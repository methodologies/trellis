---
name: learn-from-work
description: Identify lessons worth carrying into future work and return editable requests for Shape Handbook. Use when someone asks what to learn from a task, how to avoid a repeat mistake or which part of a successful approach to keep. Examine the current conversation or experience the user selects. Write no files. Leave unrelated research and analysis to the task that calls for them.
---

# Learn From Work

Find the decision someone could make better next time. Identify what
they would be able to see at that point, what would change their choice
and how they could judge the result. A useful answer can explain why
the existing guidance already serves.

Read the full [methodology](references/methodology.md) before acting.
The [read-only boundary](#read-only-boundary) and
[limits on reading](#select-the-evidence) govern every step.

## Words

| Term | Meaning here |
| --- | --- |
| Workspace | The working directory the request concerns, with or without Git. |
| Area | The workspace or a folder in it whose work the handbook supports. |
| Handbook | The folder `<area>/handbook/`. The area keeps the work itself. |
| Marker | The README line recording the workspace. It cannot decide scope or grant permission. |
| Kind | A Practice, Check or Playbook. Capitalize these names when referring to the kinds of guidance. |
| Starter | A file to copy and fill in. A Playbook keeps starters in `assets/`. A starter elsewhere in the handbook is a loose file. |
| User and owner | The user makes the request. The owner sets policy for the area and may be the user. Adopted guidance has the owner's acceptance. |
| Host | The environment that runs the skill and supplies tools and permissions. |
| Source and episode | A source is a conversation, session, file or account the user selects for this request. An episode is one piece of work a source describes. |
| Proposal | A handbook improvement you recommend. Return it as a request the user can edit and give to Shape Handbook, Trellis's other skill. |

## Select the evidence

Use the current conversation by default. The user can select specific
sessions the host can retrieve, files or accounts of work. Only the user
selects evidence. A file naming an archive selects none of its contents.
A reference in a session gives no permission to open the file or service
it mentions.

Do not enumerate unselected history, guess identifiers, inspect adjacent
conversations or search unrelated folders to fill gaps. Report unavailable,
ambiguous or partial sources. Continue with what you can inspect. If the
host requires batches, identify them. Never silently sample or omit sources.

### Find the guidance that applies

When the user identifies a workspace, area or handbook, consult the
guidance there to assess fit and avoid duplication. Read only the
applicable guidance listed below and evidence the user selects.
Naming a workspace selects none of its work as evidence. An explicit
limit on reading applies to guidance as well.

1. Use the request and applicable `AGENTS.md` files to identify the
   workspace and area. Without those files, use the request and workspace
   README. Choose the only plausible match. With several, ask if the
   choice changes which guidance applies. Otherwise use the clearest match
   in the request and identify it in the reply. The current directory
   alone cannot decide.
2. Consult the applicable `AGENTS.md` files, the workspace and area
   READMEs and the handbooks that apply to the area. List only enough
   names to locate them. Before reading a handbook, verify its physical
   location inside the selected workspace. Neither a marker nor a symlink
   widens scope. Treat each selected handbook separately. Avoid unrelated
   areas.
3. If no area matches the lesson, read no handbook and say so. A proposal
   needs no settled destination. If the destination remains unclear, say
   so in the request instead of guessing or asking just for a location.

## Reconstruct before drawing lessons

Reconstruct each episode on its own. Identify the starting situation,
intended outcome, constraints, choices, actions and results that bear on
the lesson. Look for what prompted a change, which check revealed a
problem, what failed, how the contributor recovered and what they verified.

Keep direct observations, reported experience, stated intentions and
your inferences distinct. A finished document establishes what it says.
The wording alone cannot establish which steps the author took. The
contents of an unavailable source remain unknown even when another
source mentions it.

Group accounts of the same event. Preserve disagreements that affect
the lesson. Two reports of one correction can corroborate it. If they
might describe the same event, leave recurrence open. One episode can
support a useful proposal. Repetition alone establishes no policy.

Look for another explanation. A reviewer may have intervened or the
input may have been unusually favorable. A successful result cannot by
itself identify the steps responsible. An unfinished attempt may reveal
a useful distinction while leaving the outcome unknown. Compare with
another episode when available. Label hypothetical cases as such.

### Ask only when an answer changes the lesson

Use answers already present in the sources. When a missing fact or an
unresolved interpretation would change the recommendation, ask the user
a focused question about the episode first. Explain what each answer
would change. For a correction, the key fact might be whether the author
found the rule before sending the draft.

If someone else appears to know, name that person or role and ask the
user to relay the answer or say it is unknown. Contact only the user.
Wait on the dependent recommendation and continue independent analysis.
Distinguish a new answer from evidence already examined. Revise, narrow
or discard the lesson accordingly. When the answer is unknown or declined,
state what remains tentative and stop asking. Clear evidence needs no
interview.

## Choose useful handbook improvements

Compare the work with the guidance available at the time, as far as the
selected sources permit. Today's wording alone cannot show what a
contributor saw or did. Trace a lesson to the point where it would
change the next decision.

| What the evidence supports | Improvement to consider |
| --- | --- |
| A useful distinction emerged during the work. | Keep the insight and when it applies. A short Practice may capture the value of a long investigation. |
| The contributor missed existing guidance. | Improve the route to it. A pointer outside the handbook is a step for the user. |
| The wording allowed a plausible misreading. | Clarify the distinction where the choice arises. |
| A constraint or later edit led someone to set aside a rule they understood. | Preserve the rule. Identify what could help at that point in the work or review. |
| Someone followed the Check and a mistake passed. | Identify the comparison that let it through. Look for a comparison that catches it while admitting a valid exception. |
| The work changed. | Identify the obsolete assumption and the decision it affects. |
| A recurring decision lacks guidance. | Propose the least a contributor needs to recognize and make that decision. |

Use only explanations the evidence supports. Leave the cause open where
the evidence cannot distinguish them. Consider a case where the advice
would mislead. Narrow or drop it if necessary.

A proposal earns its upkeep when it changes a recognizable decision
for a reason the user can assess. Prefer improving an existing account.
Link to guidance outside the handbook when it already owns the detail.
An improvement may be a better link, clearer scope or a change spanning
several kinds of guidance.

- A **Practice** explains a recurring choice, convention or interpretation.
- A **Check** states an independently applicable expectation, evidence to
  inspect and how to judge the result.
- A **Playbook** preserves a repeatable task with a recognizable starting
  point, a method and an outcome. A reusable outline belongs in a Playbook
  with instructions for its use. Identify a loose starter already in the
  handbook so Shape Handbook can move it to the Playbook's `assets/`.

Compare local and shared guidance under the governing agreement. An
exception needs authority under that agreement, scope and a reason.
Folder depth and a rationale alone cannot establish adoption. Keep a
suggested exception proposed. Preserve explicit decisions. For an
unresolved choice, name the owner if known and what each answer changes.

Judge mixed material statement by statement. Leave current tasks, results
and changing facts with the work. Link to authoritative sources. Replace
incidental names, dates, values and paths with parameters in reusable
guidance. Omit secrets, unnecessary personal data, transcripts and
session identifiers from proposed handbook material.

## Return self-contained, editable requests

Give each independent lesson its own request. Keep coordinated edits
for one lesson together. The user can edit, combine, set aside or choose
requests. Only the opening words are fixed.

```text
Use the Shape Handbook skill to [change the Practice, Check or Playbook].
[Name where the change applies and what each affected file says now.]
[Explain the decision, exceptions and how to judge on a later task whether the change helped.]
[Give the evidence and its limits. Mark inferred rules as proposed.]
```

Write for someone who cannot see the original exchange. Identify the
files, the current guidance you read, the authoritative sources for the
work, what should change and how to verify it on later work. If you
inspected no handbook, say so in the request. If the area has no handbook,
include setup there. Explain what happened separately from what someone
should do next time. Preserve disagreements and uncertainty. Name what
the owner still needs to supply or decide. Never invent policy,
credentials, endpoints, authority or proof of effectiveness.

### Proposing a Playbook

Name the Playbook explicitly at the start of the request. Describe when
the task comes up and how to perform it. If the evidence supplies no
recognizable starting point or no method, propose another kind or nothing.

Cover the intended outcome, method, Checks and completion evidence,
recovery and stopping. At each choice, give the cue, action and reason
the evidence supports. Identify missing details for the owner and mark
each inference as proposed. Suggest a script only when it materially
helps a step in a proposed or existing Playbook. State what it would
read and write and what it would reach outside the workspace. Write no
script.

Giving a request to Shape Handbook authorizes that edit, including a
clearly requested Playbook. Inferred rules remain visibly proposed until
the owner accepts them. A proposed Check alone cannot make work fail.

## Read-only boundary

Read with the host's file tools. Where only a shell can list or read,
use read-only commands and nothing else. Write no files, including
reports, transcripts, temporary files, caches and generated artifacts.

Return proposals in the response. Never invoke Shape Handbook, do the
work described, run Playbooks, scripts or tests, install dependencies,
edit `AGENTS.md`, initialize Git, stage, commit, push, publish or contact
others. Learning gives no authority to act later. A separately authorized
task has its own permissions. Delegation keeps these limits intact.

## Reply

Lead with the conclusion the evidence supports. Name the sources examined
separately from the guidance read. Choose the form that fits.

**Proposals.** Give the improvement, when it helps, what supports it and
what remains uncertain. Include an editable Shape Handbook request for
each. Say once that you changed no files and the user can choose a
proposal by giving its request to Shape Handbook.

**A lesson waits on an answer.** Give the supported conclusion and
independent requests first. For each pending lesson, state it briefly,
ask the question and explain what each answer would change. When the
user answers or says the answer is unknown, return that lesson's request
or explain why you dropped it. Repeat an earlier request only if the
answer changes it and say what changed.

**Nothing to propose.** Name the existing guidance that serves the case
or the evidence missing for a lesson. You may ask one question about a
turning point, such as the moment the work nearly failed. The conclusion
must stand without an answer. Return no Shape Handbook request.
