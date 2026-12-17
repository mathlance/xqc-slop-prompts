# xQc Slop Prompts

Unofficial coding-agent skills for swarming a task, cooking up a better version, and getting the damn work done.

```bash
npx skills add mathlance/xqc-slop-prompts
```

Pick the skills you want, or add one directly with `--skill megacook`.

| Say this | What the agent does |
| --- | --- |
| [**Swarm it**](skills/swarm-it/SKILL.md) | Splits the job among parallel subagents and checks their combined work. |
| [**Zerg it**](skills/zerg-it/SKILL.md) | Aims for 10× the agents and 10× the effort of a normal swarm. |
| [**Megacook**](skills/megacook/SKILL.md) | Tries genuinely different versions when there's a choice, then finishes and tests the strongest one. |
| [**Hallucinate**](skills/hallucinate/SKILL.md) | Invents a surprising twist and makes the smallest playable or runnable version the task calls for. |
| [**Do the Git thing**](skills/do-the-git-thing/SKILL.md) | Figures out which Git operation the task needs and checks that it worked. |

In Codex, call an installed skill by name, such as `$megacook` or `$zerg-it`. Swarming uses the agent's delegation tools.
