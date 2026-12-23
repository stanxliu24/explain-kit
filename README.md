# explain-kit

One skill that makes an AI agent explain something complex so you get it on the spot, and see how it all fits together.

**Status:** early draft. See [how well it works](#how-well-it-works) before you rely on it.

## How it fits together

```mermaid
flowchart LR
  S[This skill<br/>a text file] --> A[Your AI agent<br/>follows it]
  Q[You ask<br/>'explain X'] --> A
  A --> Y[What you see<br/>a map, a crude working<br/>example, what to ask next]
  A -.->|code changes| D[explain-diff-html<br/>a separate skill,<br/>not included]
```

A **skill** is a text file of instructions that an agent reads before doing a certain kind of job. A **plugin** is a package that installs one or more skills together. This repository is a plugin with one skill in it.

## What's in here

| Path | What it is |
| --- | --- |
| `skills/explain-on-the-spot/SKILL.md` | The skill. The only file an agent needs. |
| `examples/kubernetes.html` | A real answer made with the skill. Download it, then open it in a browser. |
| `docs/related-tools.md` | Other people's tools for other jobs, and where to get them |
| `docs/evidence.md` | The research or judgment behind the main rules, and what is not proven |
| `.claude-plugin/` | Lets Claude Code install this as a plugin |

## Install

Pick one way. Using both gives you two copies.

**1. Claude Code, as a plugin.** Open Claude Code and type:

```
/plugin marketplace add stanxliu24/explain-kit
/plugin install explain-kit@explain-kit
```

**2. Claude Code, by hand.** In a terminal:

```
git clone https://github.com/stanxliu24/explain-kit
mkdir -p ~/.claude/skills
cp -r explain-kit/skills/explain-on-the-spot ~/.claude/skills/
```

**3. Any other agent.** Paste the text of `SKILL.md` into its instructions.

**Check it worked:** start a new session and ask "Explain event sourcing". You should get one sentence on what it is, a small map, and a crude working example.

**Remove it:** type `/plugin uninstall explain-kit@explain-kit`, or delete `~/.claude/skills/explain-on-the-spot`.

## Use it

| Say | You get |
| --- | --- |
| "Explain event sourcing" | What it is, a map, the crudest version that works, its limits, other options, a question to ask |
| "Go deeper" | The next improvement, on the same example |
| "Lost at the event log" | The step you're missing, not the same words again |
| "Where are we?" | The map, what you can already do, and what's missing |

## Which tool for what

| You want to understand | Use |
| --- | --- |
| A new or proposed concept or system | `explain-on-the-spot` (this kit) |
| A code change | `explain-diff-html`. No license is stated, so ask its author before using it at work. |
| A quick first picture | `eli5` |
| A whole subject, over weeks | `learn-anything-skill` |
| One codebase | `learn-codebase` |

Only the first is included. Links are in [related tools](docs/related-tools.md).

## How well it works

- An earlier version was compared blind with the same AI and no skill, on two topics. It came out about even, so the skill was rewritten.
- The rewritten version was then compared on one new topic. The author read two unlabeled answers and preferred the one made with the skill.
- That is one reader and one topic. It has not been compared with the other tools above.
- Answers still tend to run longer than one screen.

## Credits

The core order, a crude but complete version first and then one improvement at a time, follows the build path in Andrej Karpathy's [microgpt post](https://karpathy.github.io/2026/02/12/microgpt/). The drawing rules are close to an idea in the `teach` skill from [pstack](https://github.com/michael-denyer/pstack-claude). This kit is not affiliated with either.

## License

None chosen yet. You can read this, but please ask before reusing it.
