# Nab Labs Skills for Claude

A growing library of Claude skills by [Nab Labs](https://nablabsagency.com), organised by category. Each skill makes Claude work through a task with a proven framework instead of jumping straight to answers. Install a whole category or pick single skills.

| Category | Skills |
|---|---|
| [Problem solving](#problem-solving) | 2 |

More categories are coming.

---

## Problem solving

Problem solving is one of the biggest challenges knowledge workers face today. AI makes answers cheap, so the skill that matters now is framing the right problem and working through it with discipline. This collection holds the problem-solving frameworks I find worth using, and I'll keep adding to it.

| Skill | Use it when | What it does |
|---|---|---|
| [`mckinsey-problem-solving`](problem-solving/mckinsey-problem-solving/SKILL.md) | You face a messy problem or decision and don't know what the right question is | SMART problem statement → issue tree (MECE) → prioritisation → hypotheses → analysis → synthesis → recommendation |
| [`musk-five-step-algorithm`](problem-solving/musk-five-step-algorithm/SKILL.md) | A process, plan or system feels bloated, slow or expensive, or you're about to automate it | Question every requirement → delete → simplify → accelerate → automate, **in that order** |

**Rule of thumb:** McKinsey to figure out *what problem to solve*. Musk to strip down *the thing you already have*.

---

## Install

### Claude.ai / Claude desktop app
1. Download the `.zip` for the skill you want from [Releases](../../releases) (or the `dist/` folder).
2. In Claude go to **Settings → Capabilities → Skills** and upload the zip.
3. Use it by name ("use the musk five-step algorithm on my onboarding process") or let Claude pick it up automatically.

### Claude Code: plugin marketplace (a whole category at once)
```
/plugin marketplace add mohamednabil20m/nablabs-skills
/plugin install problem-solving@nablabs-skills
```

### Claude Code: manual
```bash
git clone https://github.com/mohamednabil20m/nablabs-skills.git
cp -r nablabs-skills/problem-solving/* ~/.claude/skills/   # or copy a single skill folder
```

---

## Example prompts

- *"Our weekly reporting takes 6 hours across 3 people. I want to automate it."* → Musk skill: it won't automate until it has questioned every report and who actually reads it.
- *"Sales are down 20% this quarter and nobody agrees why."* → McKinsey skill: builds an issue tree before touching data.
- *"I want to launch an AI training business. Here's my plan."* → Musk skill on the plan: deletes the self-imposed prerequisites.

---

## Credits & disclaimer

- `mckinsey-problem-solving` is my own write-up of structured problem solving as taught in McKinsey.org's free *Solve It Like A Pro* programme. It is **not affiliated with or endorsed by McKinsey & Company**.
- `musk-five-step-algorithm` is based on "the algorithm" described in Walter Isaacson's *Elon Musk* (2023). It is **not affiliated with or endorsed by Elon Musk, Tesla or SpaceX**.

---

## About Nab Labs

This library is part of [Nab Labs](https://nablabsagency.com)' content. Nab Labs is an AI training and consulting agency based in Iraq. We help organisations upskill their teams with custom AI training, assess AI fluency, design internal AI initiatives and policies, run AI hackathons, and build custom automations and AI agents.

- 🌐 Website: [nablabsagency.com](https://nablabsagency.com)
- 💼 LinkedIn: [Nab Labs](https://www.linkedin.com/company/107936837)
- ✉️ Email: [nabil@nablabsagency.com](mailto:nabil@nablabsagency.com)

Built by Mohamed Nabil, founder of Nab Labs. Suggestions for the next skill, issues and PRs are welcome.

## License
MIT
