# Forge Stack

[简体中文](README.zh-CN.md)

Forge Stack is a Git-and-Markdown toolkit for AI-assisted software engineering: define the task, limit the change, review the diff, and verify the result. It gives developers and coding agents a shared way to work. It does not run agents, deploy code, or grant permissions.

A patch can compile and still fail the job. Keep the scope, counterexample, and evidence next to the work so someone else can check what actually changed.

## Start with a task

```sh
git clone https://gitee.com/Reol2022/forge-stack.git
git -C forge-stack rev-parse HEAD
```

Open the project you want to change in your coding agent. Give it the full path to [`skills/reol-mode/SKILL.md`](skills/reol-mode/SKILL.md) in your Forge Stack checkout and ask it to read that file before proceeding. The agent needs read access to the checkout; if it cannot read the path, attach the file. This path-based workflow needs no installation or slash command. Record the Forge Stack commit and check for local modifications with `git -C forge-stack status --short` before treating the commit as the exact rule version.

For example:

> Read reol-mode from the path I provided. A report shows an unobserved check as successful. Find the current source, the rule that should govern it, and an example that would distinguish pass, fail, and unknown. Start read-only; propose the smallest change and how to verify it before editing.

Use **Fast** for a small, reversible change, **Standard** when the human should approve the proposed change, and **Strict** for high-risk work such as migrations, permissions, or external writes. The mode defines the actual boundaries. For a particular task, use [controlled code changes](playbooks/controlled-ai-code-change.md), [AI code review](playbooks/review-ai-generated-code.md), or [release gates](playbooks/integration-release-gates.md). Start the task record with [TaskSpec](templates/task-spec-template.md) if the scope needs writing down.

## Where things live

| Area | Use it for |
| --- | --- |
| [RES and Reol Model](docs/reol-model.md) | The engineering practice system and its current working method. |
| [Skills](skills/README.md) | Targeted engineering capabilities, including reol-mode, the explicit coding-agent mode. |
| [Playbooks](playbooks/README.md), [Templates](templates/README.md) | Task procedures and reusable records. |
| [Principles](principles/README.md), [Patterns](patterns/README.md) | Engineering judgments and reusable design choices. |
| [Cases](cases/README.md), [ADRs](adr/README.md) | Sanitized examples and the reasons behind decisions. |
| [Source reading](source-reading/README.md), [Career](career/README.md) | Code-reading practice, hands-on review drills, and interview material. |

## Evidence and limits

Inspect before changing. Keep the safeguards that do real work and remove duplication that does not. Verify the decision-maker as well as the patch: a release check also needs valid and invalid examples.

Reol Model v0.2 is the current practice baseline, not a proven improvement over v0.1. Two [pilots](docs/reol-model.md#evidence) supplied evidence for specific checks. Fast and Standard tied in the local A/B study; Strict did not produce a complete valid primary comparison. There is no established productivity gain or RES v1.0 release. See the [roadmap](docs/roadmap.md) and [contribution rules](CONTRIBUTING.md).

## Credits and license

The cases draw on GaitLogic and Framework Lab. Lauren Tan’s [PStack](https://github.com/cursor/plugins/tree/dc596cc050ee187d0a3d67360e764e4c8238f543/pstack) informed the emphasis on direct verification and removing unnecessary rules. Forge Stack does not bundle PStack text, skills, or code. This repository is licensed under [Apache-2.0](LICENSE).
