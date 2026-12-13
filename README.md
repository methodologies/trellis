# Trellis

<!-- markdownlint-disable MD033 -->
<p align="center">
  <img
    src="assets/trellis-transparent.svg"
    alt="A young vine growing on a fan trellis"
    width="480"
  >
</p>
<!-- markdownlint-enable MD033 -->

Trellis helps you build on what you learn as you work with AI agents.

As a project takes shape, so does your way of working on it. You learn
which details matter, where a familiar approach breaks down and how to
spot a mistake in an otherwise convincing result.

Much of that judgment develops in conversation with an agent. You can
return to the finished work months later and find little trace of what
it took to get it right.

With Trellis, you and your agents keep a handbook alongside the work.
It describes how you approach a task, why you make the choices you do
and how you judge the result.

## A handbook for your work

It can take an afternoon to discover something worth a single sentence
in your handbook. A **Practice** captures a judgment you expect to make
again, including the circumstances that would lead you to choose
differently.

Once you know how a result can go wrong, you can often describe how to
catch the mistake. A **Check** sets out what you expect and the evidence
that would tell you whether the work measures up. It applies however
you or your agent went about the task.

Sometimes the most valuable thing you worked out is the procedure
itself. A **Playbook** keeps the steps together with the decisions you
make along the way, the files you use and the Checks that tell you
when the result is ready.

## How the handbook develops

You can begin with a method you already trust or develop one in the
course of a project. Trellis gives your agent two skills.

[**Shape Handbook**](skills/shape-handbook/SKILL.md) helps you put the
method into words. You can ask it to explain a recurring choice, review
existing guidance or bring related instructions into agreement when
you change your mind.

[**Learn From Work**](skills/learn-from-work/SKILL.md) looks back over
work you choose. A correction may reveal a distinction worth keeping.
It may also show that a Check did exactly what you wanted. You decide
which suggestions to carry forward.

## The next time you do the work

Your handbook lives in `handbook/`, a folder of Markdown files in your
project. The work itself stays in its own files. When a procedure depends
on a fact that changes, the handbook points to the source.

You can come back to the handbook with a different agent and pick up
where your thinking left off. A procedure you worked out with a frontier
model can guide a less expensive model through familiar cases, with the
same Checks and a clear point at which to ask for help.

A colleague can read your reasoning, point out an exception and propose
a change without ever seeing your sessions. Anyone with access to the
files can use the handbook without installing Trellis.

## Use a handbook

[Install Trellis](#install) to use the skills. Choose an existing project
folder as your workspace. A handbook can serve the whole project or a
particular area. If your project has a `research/` folder with no
handbook yet, try this request.

> Set up a handbook for research/. Use this project folder as the workspace.
> Include a check for claims that go beyond what our sources support.

Shape Handbook creates `research/handbook/README.md` and the guidance
the request calls for. If you also keep a project handbook,
link to shared rules there. A local exception needs agreement from
whoever can authorize it, along with its scope and reason.

### Give the next contributor a way in

Keep the handbook with the project. Its README leads you to the
guidance for the task. To give agents the same starting point, link
to it from the instructions they read. When no applicable `AGENTS.md`
points to the handbook, Shape Handbook gives you the text and tells you
where to add it. If your agent reads a different instruction file, you
can add “Read `AGENTS.md` and follow it” there.

Apply each adopted Check whenever its conditions hold, even outside a
Playbook. For a research claim, compare the wording with the evidence.
If a source contradicts the claim, point out the discrepancy. If the
source is restricted, say what someone with access needs to confirm
and what remains open. Filling in a review form alone settles neither
case.

### Improve the method

When you know what should change, ask Shape Handbook to make
the edit. Ask for a Playbook to preserve a procedure. A request for a
template also creates a Playbook, with the file to fill in, called a
*starter*, beside its instructions.

When you have a piece of work to learn from, use Learn From Work. It
starts with the current conversation unless you select particular
sessions, files or accounts of work. Naming a workspace helps the agent
find the guidance. Choose separately which work there it may examine.

The lesson might call for a clearer rule or a better way to find it.
If a mistake passed review, the agent can suggest a stronger Check.
It can also explain why the existing guidance already serves. To record
a proposal, give its editable request to Shape Handbook.

The person responsible for policy in the area decides whether to adopt
a rule. You can relay that decision. An inferred rule stays visibly
proposed until the owner removes the mark or asks Shape Handbook to
remove it. Recording a suggestion makes it available for discussion.
A proposed Check alone cannot block anyone’s work.

### Start with existing guidance

Ask Shape Handbook to adopt an existing `handbook/` folder to keep
its contents and identify its workspace. It creates a README if needed
and adds a marker, a line hidden in the rendered Markdown. Ask for a
README rewrite if you want new directions for contributors.

**A general request to improve a handbook authorizes edits.** Shape
Handbook can turn loose notes into Practices or Checks, remove the
material it moved and delete a fully converted file. It reports each
conversion. A narrower request leaves loose notes in place unless it
names them or would duplicate them. Name any files you want left
unchanged. For findings alone, ask for a review.

## Scope and control

Shape Handbook edits only the handbook you select. After an edit it
reports what remains for you, what changed, what it checked and left
unchecked, and where it worked. Learn From Work writes no files and
never calls Shape Handbook. Both skills use decisions already in the
sources and ask about unresolved choices that would change the result.

Neither skill performs the work a handbook describes. A contributor
using a Playbook still needs permission for the actions it describes.

### Before running a script

A Playbook can include scripts. Review the command, inputs, outputs
and modes in its scripts table. Check the entry for anything the script
reaches outside the workspace, such as another folder or a web service.

- A script Shape Handbook wrote or changed reports by default. Run it
  first without its write flag. Treat other scripts as capable of writing
  even with no flag and no table entry.
- Allow writes only where the host confines the agent to the workspace.
  If you cannot establish confinement, keep writes and scripts that
  reach outside the workspace disabled.
- Confirm that your task permits any access outside the workspace.
  Describing that access in a Playbook grants no permission.

## Install

Install both skills as a plugin for your agent or choose
[standalone skills](#standalone-skills). Trellis needs no service,
account or runtime of its own.

### ChatGPT and Codex

Open [Trellis in the OpenAI Plugin Directory](https://chatgpt.com/plugins/plugins_6a630817fcdc8191a6e0114bbd61bc33)
and choose **Install plugin**. After installation, start a new chat or agent
session and ask ChatGPT or Codex to use Trellis. See the official
[plugin installation guide](https://learn.chatgpt.com/docs/plugins#install-and-use-a-plugin).

To install from GitHub using the Codex CLI, add this repository's marketplace
and install Trellis from a terminal.

```sh
codex plugin marketplace add methodologies/trellis
codex plugin add trellis@trellis
```

See the official [marketplace instructions](https://developers.openai.com/plugins/build/plugins#add-a-marketplace-from-the-cli)
and [plugin command reference](https://learn.chatgpt.com/docs/developer-commands#codex-plugin).
Start a new agent session after installation.

### Claude Code

Run these commands inside Claude Code.

```text
/plugin marketplace add methodologies/trellis
/plugin install trellis@trellis
```

Choose the installation scope when prompted, then follow the activation message
or start a new session. Claude Code prefixes plugin skill names with `trellis:`.
For example, use `/trellis:shape-handbook`. See the official
[plugin installation guide](https://code.claude.com/docs/en/discover-plugins).

### Cursor

Clone the repository into Cursor’s local plugin directory.

```sh
git clone https://github.com/methodologies/trellis.git ~/.cursor/plugins/local/trellis
```

Restart Cursor or run **Developer: Reload Window**, then open **Customize** to
check that both skills are present. Local plugin imports must be allowed by your
host settings. A marketplace installation with the same name takes precedence.
See [Cursor's local plugin instructions](https://cursor.com/docs/plugins#test-plugins-locally).
You can also use the standalone installation below with Cursor as the target agent.

### Gemini CLI

Run the command in a terminal, then start a new Gemini CLI session.

```sh
gemini extensions install https://github.com/methodologies/trellis
```

Use `gemini extensions update trellis` to update an installed copy. See the
official [extension reference](https://geminicli.com/docs/extensions/reference/).

### Standalone skills

With a GitHub CLI that supports [`gh skill install`](https://cli.github.com/manual/gh_skill_install),
you can install Trellis from a local clone.

```sh
git clone https://github.com/methodologies/trellis.git
gh skill install ./trellis --from-local --all --agent codex --scope user
```

Replace `codex` with `claude-code`, `cursor`, or `gemini-cli` for another host.
To install it for one project only, run this from that project's folder, giving
the path to your clone.

```sh
gh skill install <path-to-your-clone> --from-local --all --agent codex --scope project
```

A local install uses the files in your clone. Installing directly
from GitHub without naming a version may give you the latest tagged release
instead of the newest changes.

Each complete `skills/<name>/` directory can also be copied into a skill location
supported by your host. Keep its references and assets with it. Use the host's
skill selector or invocation syntax. Prefixes vary by host.

## Documentation and license

Read the [methodology](METHODOLOGY.md) for the reasoning and the
[contract](CONTRACT.md) for the exact specification. [Privacy](PRIVACY.md) and
[terms](TERMS.md) describe data handling and distribution. Original Trellis
material is dedicated under [CC0 1.0 Universal](LICENSE).
