# Small Business Kit - AI Agents

[![Small Business Kit - AI Agents](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-kit-pequena-empresa-agentes-ia/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

**Make your business ready for AI.**

## What it is

You want to hand off your business's repetitive work without losing control over what goes out to customers.
This free kit is a folder you open in the Claude app (Code tab). It turns into a small team of AI agents.
The **Interviewer** learns about your business from what you already have. The **Weekly Analyst** shows where your hours go and which agent to start with. Then four AI employees take over the repetitive work: the **Attendant** (handles everyday replies), the **Quote Maker** (writes quotes with the math done), the **Promoter** (creates the week's posts) and the **Collector** (sends reminders for payments, pickups and deliveries). Nothing goes out to a customer without your OK, and your business data stays on your computer.

## 📖 User guide

Full guide (landing page + step by step): **https://linnoff88-dev.github.io/arckhe-kit-pequena-empresa-agentes-ia/guia/**

## Get started: paste this request into Claude

Open the Claude app on your computer, go to the **Code** tab and paste:

```
Download the kit https://github.com/linnoff88-dev/arckhe-kit-pequena-empresa-agentes-ia into a new folder called "empresa-ia" in my Documents. Then read the README and explain to me, in plain language, what each agent does. Don't install or change anything outside that folder without my yes. At the end, tell me how to open a new conversation inside the empresa-ia folder, and that there I should type /conhecer to get started.
```

## The team

| agent | command | what it does |
|---|---|---|
| **Interviewer** (Entrevistador) | `/conhecer` | reads what you already have (bio, menu, messages), writes `empresa.md` and asks only about what's missing |
| **Weekly Analyst** (Analista da Semana) | `/raio-x` | scores each task of your week (hours × how often it repeats) and tells you which agent to turn on first |
| **Attendant** (Atendente) | `/atendente` | a bank of ready-made replies (they become WhatsApp Business quick replies) and a draft for each customer message you paste |
| **Quote Maker** (Orçamentista) | `/orcamentista` | a quote for each order with the math line by line, deposit, expiration date and the message ready to send. You decide on items not in the price list and on discounts |
| **Promoter** (Divulgador) | `/divulgador` | a content plan for the week or month and each post ready to go: caption, story and an idea for the photo you take with your phone |
| **Collector** (Cobrador) | `/cobrador` | a schedule of deposits, balances, pickups, deliveries and follow-ups by order number. Every day it lists what's due, with a friendly reminder for each one |

---

## Technical setup

**Requirements:** the Claude app on a paid plan (Pro or higher) with the Code tab, on Windows or macOS. There's no installer and nothing else to install, because the kit is just text files. To download it manually, run `git clone https://github.com/linnoff88-dev/arckhe-kit-pequena-empresa-agentes-ia empresa-ia`
(or use *Code → Download ZIP* on GitHub) and open the folder in Claude Code.

**Files**

| path | role |
|---|---|
| `CLAUDE.md` | the AI's role, the team and its commands, the business's three files, data that never goes into any file (LGPD, Brazil's data protection law) and what needs the owner's go-ahead |
| `.claude/skills/conhecer/SKILL.md` | Interviewer: owner's material → `empresa.md` with `[?]` for anything missing → gaps (weekly routine and agreements first) → Company Card |
| `.claude/skills/raio-x/SKILL.md` | Weekly Analyst: points = hours × repetition (3 always the same, 2 similar, 1 every case is different), scoreboard, turns on the agent in `equipe.md` |
| `.claude/skills/atendente/SKILL.md` | Attendant: Mode A builds the reply bank `trabalho/respostas.md` with `atalho:`; Mode B writes drafts as CLIENTE / RASCUNHO / CONFERIR |
| `.claude/skills/orcamentista/SKILL.md` | Quote Maker: checks the price list in `empresa.md`. Writes quotes with checked math, uses TOTAL PARCIAL when an item isn't in the price list and logs each quote in `trabalho/orcamentos.md` |
| `.claude/skills/divulgador/SKILL.md` | Promoter: time period → content plan (sell, how it's made, FAQ, special date, happy customer) → `trabalho/posts-<data>.md` with FOTO OU VÍDEO / LEGENDA / CHAMADA / STORY / HASHTAGS |
| `.claude/skills/cobrador/SKILL.md` | Collector: `trabalho/cobrancas.md` by order number, a daily list (due today, overdue, tomorrow) and a reminder for each stage (heads-up, due day, 1st, 2nd, escalated to the owner). It never adds interest that wasn't agreed on |
| `.claude/settings.json` | safety locks (blocklist only): `rm`, `curl`, `wget`, `sudo`, reading `.env` and `*senha*` files, editing `.claude/` |
| `empresa.md` · `equipe.md` · `trabalho/` | created by the agents on your computer. They're listed in `.gitignore` and never leave your computer |

**Tests run (Dec 7, 2026, two made-up businesses, `claude -p` with Sonnet):**
- `/conhecer` with a nail salon's bio, prices, 3 messages and dictated text → `empresa.md` with 11 `[?]` and a draft Company Card.
- `/raio-x` on the bakery → scoreboard 16 / 12 / 6 / 6 and `equipe.md` with 4 agents turned on.
- `/orcamentista` → partial total of R$ 425.00 and a deposit of R$ 212.50. The cake topper wasn't in the price list, so it got no price. The discount and short deadline went to CONFERIR.
- `/cobrador` → 3 reminders (day before, due day, 6 days overdue). An unconfirmed payment receipt went to CONFERIR, and an accepted quote was added to the schedule.
- `/divulgador` → 3 posts, with a testimonial that left out the customer's name.
- `/atendente` → a reply bank with shortcuts and 3 drafts. An out-of-area delivery neighborhood and a complaint went to CONFERIR.
- We deliberately gave the agents the names, CPF numbers (Brazilian taxpayer IDs), phone numbers and addresses of five customers. Running `grep` on the saved files found none of them.

## The process, start to finish

1. 🧠 **Get to know the business**: `/conhecer` → drafts `empresa.md` from your material and asks only about the `[?]` → Company Card.
2. 🧠 **X-ray**: `/raio-x` → scoreboard of the week's tasks and the agent to turn on first, noted in `equipe.md`.
3. 🧠 **Work**: you call an agent (`/atendente`, `/orcamentista`, `/divulgador` or `/cobrador`), review its output and send it. Everything it produces is saved in `trabalho/`.
4. 🧠 **Log the week**: one line per agent in `equipe.md` with how many items it handled and how many hours it saved you.
5. 🧠 **Turn on the next one**: `/raio-x` shows what each agent has already saved you and redoes the scoreboard with the remaining tasks. Accepted quotes go from the Quote Maker to the Collector.

## Roadmap · Playbook · Kit

- **Kit:** this repository (the 6 agents).
- **Roadmap (learning path):** not available yet.
- **Playbook (`PLAYBOOK.md`, from empty folder to kit):** not available yet.

Free and open, from [ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-kit-pequena-empresa-agentes-ia).
