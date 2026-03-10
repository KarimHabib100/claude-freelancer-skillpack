# 🧠 AI Freelancer Skill Pack for Claude

A collection of 6 custom Claude skills built for an AI/ML engineer and freelancer. Every skill is **deeply personalized** — hardcoded with a specific person's projects, stack, voice, platforms, and positioning. Out of the box, they work perfectly for that person. For everyone else, they need about 15 minutes of personalization to become just as powerful.

This README tells you what each skill does, what's inside it, and exactly how to make it yours.

---

## 📦 What's in the Pack

| Skill | File | What it does |
|---|---|---|
| Project Scaffold | `project-documents.md` | Generates all 6 Claude Code project init files from a raw idea |
| Freelance Proposal Writer | `freelance-proposal-writer.md` | Writes winning proposals for any freelance platform in EN or AR |
| Gig Optimizer | `gig-optimizer.md` | Writes and optimizes gig listings across all freelance marketplaces |
| LinkedIn Post Writer | `linkedin-post-writer.md` | Writes scroll-stopping LinkedIn posts in your exact voice |
| CV / Portfolio Updater | `cv-portfolio-updater.md` | Keeps your CV current every time you ship something new |
| PRD / Tech Spec Generator | *(inside project-documents)* | Outputs full product specs from a 1-2 sentence idea |

---

## How to Install a Skill

1. Go to **Claude.ai → Settings → Skills**
2. Click **Upload Skill**
3. Upload the `.md` file
4. Done — Claude will now use the skill automatically when relevant

> **Tip:** You can upload all 6 at once. Claude will pick the right one based on what you ask.

---

## Skill Breakdowns

---

### 1. 🏗️ Project Scaffold (`project-documents.md`)

**What it does:**
Takes a raw software idea — even just one sentence — and generates 6 complete project initialization files for Claude Code:

- `claude.md` — The law file. Rules, stack, naming conventions, forbidden actions
- `prd.md` — Full product spec, MVP scope, data models, success criteria
- `tasks.md` — Phase-by-phase execution plan with exact CLI commands
- `decisions.md` — Architecture decision log, pre-filled with initial choices
- `risks.md` — Risk register with mitigations before a line of code is written
- `state.md` — Live project tracker, updated after every phase

**What makes it special:**
It interviews you first — asks only what it doesn't know, never repeats questions — then generates everything in one shot. Files are internally consistent: if the PRD mentions a feature, the task list has a phase for it. No contradictions, no gaps.

**How to personalize it:**
This skill has no hardcoded personal info — it's fully generic and works for anyone as-is. No changes needed.

**Trigger phrases:**
> "I want to build X", "help me plan this project", "scaffold this idea", "I have an app idea"

---

### 2. 📝 Freelance Proposal Writer (`freelance-proposal-writer.md`)

**What it does:**
Writes copy-paste-ready proposals for any freelance platform in English or Arabic. Give it a job post — it reads the client's real pain, matches it to your strongest proof point, and outputs a punchy proposal that sounds like a senior engineer who eats these projects for breakfast.

**Platforms supported:** Fiverr, Upwork, Freelancer, Mostaql, Khamsat, and any other marketplace

**What's hardcoded (needs your personalization):**

| Section | What's in there now | Replace with |
|---|---|---|
| **Stack** | Python, FastAPI, Next.js, Supabase, YOLO, PyTorch, React Native, LangChain... | Your actual tech stack |
| **Proof points** | 99.22% face classification, UFC analyzer, HireSight AI, Daragly | Your real projects with real metrics |
| **Positioning** | AI/ML engineer → Freelance AI builder | Your actual positioning |
| **Voice rules** | "bro but smart", direct, zero fluff, engineering verbs | Your tone (or keep these if they fit) |
| **Fiverr history** | Former 5-star Fiverr seller | Your platform history |

**How to personalize — open the file and find these sections:**

```
## WHO YOU ARE WRITING FOR
```
Replace everything under this heading: name, stack, proof points, positioning, Fiverr/platform history.

```
## TONE REFERENCE
```
The examples at the bottom show "generic vs yours." Rewrite the ✅ example to match how *you* actually sound.

**Trigger phrases:**
> "Write me a proposal for this job", "help me apply to this", paste a job listing, "اكتبلي proposal"

---

### 3. 🎯 Gig Optimizer (`gig-optimizer.md`)

**What it does:**
Writes and optimizes freelance service listings — gig titles, descriptions, package tiers, and SEO tags — for any platform in English or Arabic. Has two modes: CREATE a new gig from scratch, or OPTIMIZE an existing one (it identifies what's weak before rewriting).

**Platforms supported:** Fiverr, Upwork, Freelancer, Mostaql, Khamsat

**What's hardcoded (needs your personalization):**

| Section | What's in there now | Replace with |
|---|---|---|
| **Core services** | AI SaaS MVPs, Computer Vision, Analytics Dashboards, Mobile apps | The services you actually sell |
| **Stack** | FastAPI, YOLO, PyTorch, Next.js, Supabase, React Native... | Your stack |
| **Proof points** | 99.22% face classification, UFC analyzer, HireSight AI, Daragly | Your projects + metrics |
| **SEO tags** | `python developer`, `machine learning`, `computer vision`... | Tags relevant to your services |

**How to personalize — open the file and find:**

```
## WHO YOU ARE WRITING FOR
```
Replace: name, core services list, stack, proof points section.

```
**SEO Tags — pick terms buyers actually search:**
```
Replace with the keywords buyers in your niche actually search for.

**Trigger phrases:**
> "Write me a gig", "optimize my gig", "rewrite my service description", "اكتبلي gig", paste an existing gig

---

### 4. 💼 LinkedIn Post Writer (`linkedin-post-writer.md`)

**What it does:**
Writes LinkedIn posts that get real engagement — not corporate "I'm excited to share" content. Takes a raw update, a project milestone, a lesson learned, or even just "I shipped X" and turns it into a properly structured post with a scroll-stopping hook, tight body, and a CTA that doesn't sound desperate. Supports English and Arabic posts.

**6 post types built in:**
- Build-in-Public Update
- Technical Lesson (the hard-way kind)
- Project Showcase
- Insight / Contrarian Take
- Milestone / Win
- Arabic Post

**What's hardcoded (needs your personalization):**

| Section | What's in there now | Replace with |
|---|---|---|
| **Positioning** | Egyptian AI/ML engineer, CS student, freelancer | Your role, location, positioning |
| **Target audience** | Startup founders, CTOs, Arabic-speaking tech professionals | Your actual target audience |
| **Active projects** | HireSight AI, UFC analyzer, Daragly | Your current projects |
| **Content calendar topics** | AI/ML, freelancing, specific Karim projects | Your topic areas |
| **Voice** | Direct, technically credible, human, competitive | Your tone |

**How to personalize — open the file and find:**

```
## WHO YOU ARE WRITING FOR
```
Replace: name, positioning, target audience, active projects, voice description.

```
## CONTENT CALENDAR LOGIC
```
Replace the project list with your own active projects and topic areas.

```
## TONE REFERENCE
```
Rewrite the ✅ example in your own voice.

**Trigger phrases:**
> "Write me a LinkedIn post", "post about my project", "I just shipped X", "اكتبلي بوست", paste a raw update

---

### 5. 📄 CV / Portfolio Updater (`cv-portfolio-updater.md`)

**What it does:**
Keeps your CV permanently current. Every time you ship a project, earn a cert, or finish a role — you tell it what happened and it outputs ATS-optimized, impact-first bullets ready to paste. It also tracks what tools are missing from your skills section and watches for upcoming updates as projects ship.

**5 modes:**
- **New Project Bullet** — ship something → get 3-4 bullets
- **New Certification** — earned a cert → formatted entry + skills update
- **Experience Update** — finished a role → rewrite the bullets
- **Skills Section Update** — used a new tool → flag what to add
- **Summary Rewrite** — positioning shift → updated professional summary

**What's hardcoded (needs your personalization) — this is the most personalized skill in the pack:**

| Section | What's in there now | Replace with |
|---|---|---|
| **Full CV snapshot** | Karim's actual CV — education, experience, projects, skills, certs | Your entire current CV |
| **In-progress projects** | HireSight AI, Daragly, UFC analyzer upgrade | Your in-progress projects |
| **Missing skills tracker** | FastAPI, Next.js, LangChain mapped to specific projects | Your own stack gaps |
| **Projects to watch** | HireSight AI, Daragly ship events | Your upcoming project launches |

**How to personalize — this one requires the most work but it's worth it:**

Find the section:
```
## KARIM'S CURRENT CV SNAPSHOT
```
Replace the entire contents with your CV — education, experience, each project with its bullets, skills, and certifications. The more accurate this is, the better the skill performs.

Find:
```
## PROJECTS TO WATCH
```
Replace with your own in-flight projects and what each one will add to your CV when it ships.

Find:
```
| Tool | Add when |
```
Replace the gap-tracking table with your own missing tools and the projects that will unlock them.

**Trigger phrases:**
> "Update my CV", "I just shipped X", "add this to my CV", "I got certified in X", "اضف ده للـ CV"

---

## 🔧 General Personalization Checklist

Before using any skill, run through this:

- [ ] **Your stack** — replace every tool list with what you actually use
- [ ] **Your proof points** — replace every metric and project name with your real ones
- [ ] **Your voice** — read the tone reference at the bottom of each skill. If it doesn't sound like you, rewrite it
- [ ] **Your platforms** — if you don't use Mostaql or Khamsat, remove those sections (or add platforms you do use)
- [ ] **Your CV** — in the CV updater, replace the entire snapshot section with your actual CV content
- [ ] **Your projects** — any "in-progress" or "projects to watch" sections should reflect your real pipeline

---

## 💡 Tips for Getting the Best Results

**Be specific with your input.** "I built a chatbot" gives average output. "I built a RAG chatbot for a legal firm using LangChain, FastAPI, and Pinecone, deployed on Vercel — client has 200 daily users" gives great output.

**Include numbers whenever you have them.** Every skill is built to pull metrics and make them the headline. If you have a number — accuracy, users, records, hours, dollars saved — lead with it.

**For proposals:** paste the full job post, not a summary. The skill reads client language and mirrors it. The raw text matters.

**For LinkedIn posts:** paste your raw update even if it's messy. "shipped hiresight ai cv pipeline, yolov8 + fastapi, took 3 days to get tracking right on clinching fighters, runs at 30ms" → the skill extracts the story.

**For CV updates:** always chase the metric before running the skill. One number turns a mediocre bullet into a strong one.

---

## 🌍 Language Support

| Skill | English | Arabic |
|---|---|---|
| Proposal Writer | ✅ | ✅ (Mostaql, Khamsat) |
| Gig Optimizer | ✅ | ✅ (Mostaql, Khamsat) |
| LinkedIn Post Writer | ✅ | ✅ |
| CV / Portfolio Updater | ✅ | — |
| Project Scaffold | ✅ | — |

For Arabic outputs: the skills write in natural professional Arabic, not translated English. Technical terms (FastAPI, YOLO, RAG) stay in English where no natural Arabic equivalent exists.

---

## Built by

These skills were built for **Karim Habib** — Egyptian AI/ML engineer, CS student at Helwan National University, and freelance AI builder. If you're using this pack, you're getting the same system he uses. Make it yours.

---

*Skills are plain markdown files — open any of them in a text editor to modify. No special tooling required.*
