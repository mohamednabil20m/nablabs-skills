# Problem-Solving Frameworks for Claude — by Nab Labs

Problem solving is one of the biggest challenges knowledge workers face today. AI makes answers cheap, so the skill that matters now is framing the right problem and working through it with discipline.

This repo is a growing library of problem-solving frameworks I find worth using, each turned into a Claude skill so Claude works through a problem in a fixed sequence instead of jumping straight to answers. I'll keep adding frameworks over time. For now it has two:

| Skill | Use it when | What it does |
|---|---|---|
| [`mckinsey-problem-solving`](skills/mckinsey-problem-solving/SKILL.md) | You face a messy problem or decision and don't know what the right question is | SMART problem statement → issue tree (MECE) → prioritisation → hypotheses → analysis → synthesis → recommendation |
| [`musk-five-step-algorithm`](skills/musk-five-step-algorithm/SKILL.md) | A process, plan or system feels bloated, slow or expensive, or you're about to automate it | Question every requirement → delete → simplify → accelerate → automate, **in that order** |

**Rule of thumb:** McKinsey to figure out *what problem to solve*. Musk to strip down *the thing you already have*.

---

## Install

### Claude.ai / Claude desktop app
1. Download the `.zip` for the skill you want from [Releases](../../releases) (or the `dist/` folder).
2. In Claude go to **Settings → Capabilities → Skills** and upload the zip.
3. Use it by name ("use the musk five-step algorithm on my onboarding process") or let Claude pick it up automatically.

### Claude Code: plugin marketplace (both skills at once)
```
/plugin marketplace add mohamednabil20m/nablabs-skills
/plugin install thinking-frameworks@nablabs-skills
```

### Claude Code: manual
```bash
git clone https://github.com/mohamednabil20m/nablabs-skills.git
cp -r nablabs-skills/skills/* ~/.claude/skills/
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

Built by Mohamed Nabil, founder of Nab Labs. Suggestions for the next framework, issues and PRs are welcome.

## License
MIT
