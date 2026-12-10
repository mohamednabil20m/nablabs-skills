![Nab Labs: problem-solving frameworks for Claude](assets/social-preview.png)

# Nab Labs Skills for Claude

[العربية ↓](#بالعربية)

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

**How you judge the output:** each skill has a *definition of done*: when each step is finished, what counts as enough evidence, and when to stop. Every run ends with a done check showing what's finished and what's still open, so you're not left trusting an answer just because it looks structured.

**Rule of thumb:** McKinsey to figure out *what problem to solve*. Musk to strip down *the thing you already have*.

**See them in action:** worked examples on hypothetical cases, showing what each skill produces and what it changes compared with a plain answer.
- [McKinsey example: "Should we restore our loyalty discount?"](examples/mckinsey-problem-solving.md)
- [Musk example: "Automate our weekly sales report"](examples/musk-five-step-algorithm.md)

---

## Install

### Claude.ai / Claude desktop app
1. Download the `.zip` for the skill you want from the [latest release](../../releases/latest).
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
---

<div dir="rtl">

## بالعربية

حلّ المشكلات من أكبر التحديات التي تواجه العاملين في مجال المعرفة اليوم. الذكاء الاصطناعي جعل الحصول على إجابة أمراً سهلاً، لكن المهارة الحقيقية الآن هي تحديد المشكلة الصحيحة والعمل عليها بمنهجية.

هذه مكتبة متنامية من **مهارات Claude** (Claude Skills) من [Nab Labs](https://nablabsagency.com)، كل مهارة فيها تحوّل إطار عمل مُجرَّب إلى طريقة عمل ثابتة يتبعها Claude بدل القفز مباشرة إلى الإجابة. المجموعة الأولى: **أطر حلّ المشكلات**.

| المهارة | متى تستخدمها |
|---|---|
| `mckinsey-problem-solving` | عندما تواجه مشكلة أو قراراً معقداً ولا تعرف ما هو السؤال الصحيح: سؤال SMART، شجرة المشكلة (MECE)، الأولويات، الفرضيات، ثم التوصية |
| `musk-five-step-algorithm` | عندما تكون العملية أو الخطة بطيئة أو مكلفة، أو قبل أن تقرر أتمتتها: شكّك في كل متطلب، احذف، بسّط، سرّع، ثم أتمت، **بهذا الترتيب** |

### طريقة التثبيت (Claude.ai أو تطبيق Claude)
1. حمّل ملف ‎`.zip`‎ للمهارة من [آخر إصدار](../../releases/latest).
2. في Claude اذهب إلى **Settings ← Capabilities ← Skills** وارفع الملف.
3. اطلب استخدامها بالاسم، أو اترك Claude يستخدمها تلقائياً عندما تناسب طلبك. يمكنك كتابة طلبك بالعربية.

### عن Nab Labs
Nab Labs شركة تدريب واستشارات في الذكاء الاصطناعي مقرها بغداد. نساعد المؤسسات على تطوير مهارات فرقها في الذكاء الاصطناعي، وقياس جاهزيتها، وبناء سياسات ومبادرات داخلية، وتنفيذ أتمتة ووكلاء ذكاء اصطناعي مخصّصين.
🌐 [nablabsagency.com](https://nablabsagency.com) · ✉️ [nabil@nablabsagency.com](mailto:nabil@nablabsagency.com)

</div>

## License
MIT
