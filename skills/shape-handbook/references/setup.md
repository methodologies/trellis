# Set up or adopt a handbook

## Before creating anything

Confirm that the workspace and area exist. If either is missing, identify
it and stop. Create neither. Where a handbook already exists, supply only
what the user asked for and the handbook lacks.

Adopt a folder without a marker only on request. Keep the owner's content.
Resolve conflicting conventions and duplicate or malformed markers
before changing them.

## Layout

```text
<area>/handbook/
  README.md
  practices/<name>.md
  checks/<name>.md
  playbooks/<name>/playbook-<name>.md
```

Create the handbook folder and README together. The README can stand
alone. Add other folders only for requested guidance, following the
relevant references. Leave out placeholder material and scripts the
work does not need.

Setup alone calls for no review of existing guidance. Leave other
handbooks' READMEs alone and report any missing links there.

## The README

For a new README or a requested rewrite, adapt the
[README starter](../assets/handbook-readme.md). Write for someone who
has neither this skill nor the setup conversation.

- Name the area and purpose. If the user gave no purpose, infer it from
  the area's files and say so in your report.
- Link to the workspace, the area and each applicable handbook above it
  through the workspace root. Identify where the work lives, including
  any location outside the area.
- Start from tasks readers will recognize. Link to the guidance that
  exists, including Checks that apply independently of a Playbook.
  Say when there is no guidance yet.
- Preserve every point of the starter's directions for use, including
  proposals, findings and saved reports. Use language that fits the
  area. Link to a separate account only when its length or an existing
  file makes that useful.

Leave out the methodology and restrictions specific to this maintenance
skill. People doing ordinary work follow the permissions of their tasks.

For adoption, a marker alone can complete an existing README. Preserve
the rest unless the request covers a change. Report missing directions
for use. A narrow edit corrects the links and instructions it affects
within scope. For a requested handoff, make sure someone starting from
the README can find and use the guidance without a briefing.

## The marker

Put one marker on its own line near the top of the README. This example
is for an area one folder below the workspace root.

```html
<!-- trellis:handbook {"format":1,"workspace":"../.."} -->
```

Keep `format` at `1`. Count one `..` from the handbook to the area and
one for each level from the area to the workspace. Use `..` at the root,
`../..` one level down and `../../..` two levels down.

Verify that the path reaches the workspace before writing the marker.
Correct a wrong path when the request includes handbook edits. Otherwise
report it. A marker identifies the handbook without conferring ownership
of other files.

## The pointer

End setup or adoption with the [report](../SKILL.md#report). If the
applicable instructions lack a pointer, give the user the text to add.
