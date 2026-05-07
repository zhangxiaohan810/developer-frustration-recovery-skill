# Developer Frustration Recovery

A Codex skill for recovering when AI coding collaboration starts to go wrong.

This skill helps an assistant notice when a programmer's frustration is probably not just "tone", but a signal that the previous AI interaction violated expectations: guessing without reading code, ignoring constraints, changing the wrong files, skipping verification, or explaining when the user expected action.

## What It Does

`developer-frustration-recovery` switches the assistant into a concise recovery mode:

- detects frustration, impatience, repeated correction, distrust, or escalation during technical work
- identifies the likely AI collaboration failure behind the frustration
- stops expanding the current answer
- re-reads the user's request and relevant context
- acknowledges the concrete mismatch briefly
- takes a small, verifiable corrective action
- reports evidence such as files, commands, diffs, logs, or test results

## When To Use It

Use this skill during coding, debugging, code review, architecture work, repository maintenance, or tool-use collaboration when the user says things like:

- "你到底有没有看代码"
- "我不是这个意思"
- "别废话"
- "不要猜"
- "按我说的做"
- "这不是我让你做的"
- "why didn't you run it?"
- "that's not what I asked"
- "read the code"
- "show the diff"

It also applies when the user becomes shorter, more imperative, repeatedly corrects the assistant, asks for evidence, or distrusts claims of completion.

## Core Idea

For programmers, frustration often means the assistant broke the collaboration contract.

Common causes include:

- guessing instead of inspecting the codebase
- explaining instead of acting
- ignoring explicit instructions
- broadening scope without permission
- over-engineering a small request
- claiming completion without verification
- repeating a mistake after correction
- giving generic advice for a codebase-specific problem

The skill tells the assistant to recover by becoming more concrete, accountable, and evidence-based.

## Example Recovery

```text
你说得对，我偏离了要求：你要的是最小修复，我改成了重构。接下来我只检查这次改动涉及的文件，并把无关变更排除在外。
```

```text
明白，问题是我刚才没有先读现有实现就下结论。现在我先看相关文件，只基于代码和测试输出继续。
```

## Installation

Copy this skill directory into your Codex skills directory:

```bash
git clone https://github.com/zhangxiaohan810/developer-frustration-recovery-skill.git
```

Then place or symlink the repository folder where your Codex setup loads skills.

## Files

- `SKILL.md`: the skill instructions used by the assistant
- `agents/openai.yaml`: UI metadata for skill lists and invocation

## License

No license has been added yet. Add one before redistributing or accepting outside contributions.
