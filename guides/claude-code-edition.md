# Build Your Own AI Operating System — Claude Code Edition

**Updated**: Aug 18, 2026

*This is the Claude Code edition. The agent runs in your terminal, and there's no editor to install or learn. If you'd rather work in a visual editor with a chat panel, the [main guide](../README.md) covers that path instead. Everything else about the system is identical.*

---

**Table of Contents**

[Why I Built This - A Chief of Staff and Thinking Partner](#why)
[The Problem with Chat - Real Work Doesn't Reset](#problem)
[Files are the Fix - Context That Compounds](#files)
[What It Is - One System, Two Layers](#what)
[How to Get Started - Five Steps](#how)
[Level up - Make It Yours](#level)
[FAQ](#faq)

---

## Why I Built This - A Chief of Staff and Thinking Partner {#why}

Each morning, I open my laptop and ask my AI agent what I should work on today. It reads my priorities, checks what's due, and gives me a focused plan. When I dump messy notes throughout the day, it organizes them into tasks. When I need to write something, it drafts in my voice because it has my writing samples on file.

This isn't ChatGPT. It's not a chatbot. It's part chief of staff, part thinking partner. It has context on everything: every project, every conversation, every decision I've made and why. It's a second brain that actually remembers. When I'm working through a tough decision, it helps me think. When priorities conflict, it knows enough to push back. When I ask "what am I not seeing?", it traverses my knowledge graph to surface patterns and contradictions I'd miss on my own.

The system behind this is folders of markdown files. My goals, my tasks, my notes, my instructions for the agent. I call it a personal OS. After a year of daily use, mine holds goals, tasks, meeting notes, profiles of the people I work with, samples of my own writing, and a couple dozen workflows the agent runs on command. This guide walks you through building the same thing.

---

## The Problem with Chat - Real Work Doesn't Reset {#problem}

If you've used ChatGPT or any AI chat tool, you've experienced the fundamental limitation: the conversation disappears when you close the window. Tomorrow, the AI starts from scratch. It doesn't remember your goals, your context, or what you told it last week. Every session is a blank slate.

This is fine for one-off questions. It's terrible for real work, which happens over weeks and months, involves dozens of relationships and projects, and requires the kind of context that's impossible to re-type every morning.

---

## Files are the Fix - Context That Compounds {#files}

**What if your AI had a file system instead of a chat window?**

When your goals, tasks, and notes live in files, the agent can reference them tomorrow, next week, next month. The files are the memory. Connect them with links, and the agent can follow chains you didn't explicitly build: meeting notes link to a person, that person links to a project, that project links to a goal.

The more you add, the more context the agent has. Early sessions feel like setup. Later sessions feel like the agent already knows what you're talking about. Because it does.

This isn't theoretical. Andrej Karpathy, one of the most respected researchers in AI, recently described building the same kind of system: raw documents feeding into an LLM-maintained knowledge base, with markdown and links as the connective tissue. I'd been building the same architecture independently. That convergence suggests these aren't arbitrary design choices. They're the natural structure for AI-augmented knowledge work.

**No coding required.** Most people who are interested in AI but haven't adopted it aren't stuck because of technical ability. They're stuck on setup friction and a reasonable fear of not knowing where to start. This guide is the bridge. The AI does the coding. You write instructions in plain English. If you can write a bullet list, you can build this.

---

## What It Is - One System, Two Layers {#what}

Your personal OS has two layers sharing one folder.

**The human layer** is Obsidian, a free note-taking app that turns a folder of markdown files into a connected knowledge base. You write, browse, and think here. The key feature is the wikilink: type `[[note-name]]` in any file and it becomes a clickable link to another note. This is how a flat folder becomes a navigable knowledge graph.

**The agent layer** is Claude Code, Anthropic's coding agent. It runs in your terminal rather than inside an editor. You point it at the folder, and Claude can read every file: your goals, your context, your preferences. Then it acts. Creating tasks, drafting documents, processing your backlog. What you write in Obsidian, the agent reads. What the agent creates, you browse in Obsidian.

The folder is the shared surface between them.

There's no third app to learn here. Obsidian is where you read and write. The terminal is where you talk to the agent. That's the whole setup.

### The Five Building Blocks - Every AI Product Has These

Every AI system needs the same five pieces. In your personal OS, they're just files and folders:

1. **Instructions.** AGENTS.md is the agent's job description. In AI products, this is the system prompt.
2. **Context.** The Knowledge/ folder, split into `raw/` (source material, never modified) and `synthesized/` (compiled knowledge the agent maintains over time). In AI products, this is retrieval.
3. **Memory.** GOALS.md, BACKLOG.md, task files. Persistent state that survives between sessions. Chat forgets. Files don't.
4. **Tools.** Read files, write files, run commands, search the web. Same pattern as APIs and integrations in production AI.
5. **Workflows.** Multi-step processes encoded as instructions. "When I say 'process my backlog,' do these five steps." This is orchestration.

You don't need to memorize these terms. But you'll recognize each one as you build, and when you encounter AI products in the wild, you'll see the same five pieces every time.

### The Raw/Synthesized Boundary - Evidence vs. Understanding

This deserves its own explanation because it's the single most important design decision in the system.

Your Knowledge folder has two sides. **Raw** is evidence: the record of what actually happened or what someone actually said. Meeting notes, transcripts, references, observations. The agent never modifies it after creation. **Synthesized** is understanding: what it all means, compiled over time. Briefs, strategies, FAQs, position papers. The agent creates and updates synthesized files, always citing the raw sources they come from.

This separation prevents the agent from accidentally overwriting your meeting notes when updating a summary. Your raw notes stay pristine. Your synthesized knowledge stays current. You can always trace any claim back to its source.

It's the one structural decision that has survived every change I've made to the system over months of daily use. People immediately understand it when I explain it as "evidence vs. understanding."

### The Daily Loop

The system works through a simple daily rhythm:

**Morning (2 minutes).** Ask "What should I work on today?" The agent reads your priorities and suggests focus items.

**During the day.** Dump messy notes, ideas, and to-dos into a backlog file. Don't organize. Just capture.

**End of day (5 minutes).** Say "Process my backlog." The agent organizes your notes into tasks, connects them to your goals, and flags anything unclear.

Dump, process, prioritize, repeat. The agent handles the organization. You handle the thinking and doing.

---

## How to Get Started - Five Steps {#how}

Think of this as hiring an AI employee. You're going to write its job description (AGENTS.md), onboard it with your goals and knowledge, and develop it over time with workflows and context. The steps below follow that arc.

### Step 1: Set up Obsidian

Go to [obsidian.md](https://obsidian.md) and download the app (free). Create a new folder called `personal-os` on your computer. Open it as an Obsidian vault. This is where every file in your personal OS will live.

The one concept you need: the wikilink. Type `[[note-name]]` in any file and it becomes a clickable link to another note. Obsidian tracks all of these automatically, turning your folder into a connected knowledge graph.

### Step 2: Set up Claude Code

Claude Code is Anthropic's agent, and it runs in your terminal. There's no editor to install, no panels to arrange, no model dropdown to get right. You point it at a folder and talk to it.

Open your terminal. On a Mac, press Cmd+Space, type "terminal," and hit enter. Install Claude Code:

```bash
npm install -g @anthropic-ai/claude-code
```

Then point it at your folder and start it:

```bash
cd ~/personal-os
claude
```

It'll ask you to sign in the first time. Use your Claude account, or an API key if you have one.

Now type something simple: "Create a file called hello.md with a short introduction about what this folder is for."

Watch what happens. Claude doesn't just respond with text. It shows you the exact file it wants to create, waits for you to approve it, and then writes it to disk. Switch over to Obsidian and it's sitting there.

This is the moment that separates an agent from a chatbot. ChatGPT talks to you. Claude acts for you. Every action is visible, and nothing touches your files until you say yes.

If the terminal feels foreign, that's the normal reaction, and it stops mattering within about a day. You need three things and no more: `cd` to point at your folder, `claude` to start, and Ctrl+C to stop. Everything else is plain English.

### Step 3: Create the skeleton

Tell Claude: "Create the following structure for my personal OS: GOALS.md, BACKLOG.md, a Tasks folder, and a Knowledge folder with raw/ and synthesized/ subfolders. Put a short description at the top of each file explaining what it's for."

Here's what you get:

```text
personal-os/
├── AGENTS.md              # Job description for the AI
├── CLAUDE.md              # Points Claude Code at AGENTS.md
├── GOALS.md               # Your objectives and priorities
├── BACKLOG.md             # Quick capture inbox
├── Tasks/                 # Individual task files
└── Knowledge/
    ├── raw/               # Source material — never modified after creation
    └── synthesized/       # Compiled knowledge — agent-maintained
```

**GOALS.md** is your priority anchor. List your top 3–5 goals. They don't need to be polished. "Ship the Q2 roadmap" or "Get better at public speaking" is enough. The agent uses this to prioritize everything else.

**BACKLOG.md** is your inbox. Dump anything here. Don't organize — that's the agent's job.

**Tasks/** holds individual task files the agent creates when it processes your backlog. Each has a title, priority, status, and next steps.

**Knowledge/raw/** and **Knowledge/synthesized/** are the two sides of your reference library — evidence and understanding, separated by design.

### Step 4: Write your AGENTS.md

This is the most important file in the system. It's the agent's instruction manual.

Claude Code looks for a file called CLAUDE.md when it opens a folder. Keep your instructions in AGENTS.md anyway, and make CLAUDE.md a single line that points at it:

```markdown
@AGENTS.md
```

That one line keeps your instructions portable. AGENTS.md is the convention most coding agents read, so if you ever switch tools, the instructions come with you and only the pointer file changes.

Start simple:

```markdown
You are a personal productivity assistant. You help me:
- Process messy notes into organized tasks
- Prioritize based on my goals
- Suggest what to work on each day

## Workspace Structure
- GOALS.md: My priorities
- BACKLOG.md: Quick capture inbox
- Tasks/: Individual task files
- Knowledge/: Reference documents

## When I say "process my backlog":
1. Read BACKLOG.md
2. Read GOALS.md for context
3. Create a task file in Tasks/ for each actionable item
4. Ask me if anything is unclear before creating files
```

Fifteen lines. Claude now knows its role, your file structure, and one workflow.

Here's the part nobody expects: this file eventually gets *shorter*. Mine grew to 350+ lines as I added every instruction inline. Then I started extracting patterns into separate workflow files, reusable modules the agent loads on demand. Today it's about 200 lines. It still governs the entire system. It just points to the right module instead of spelling everything out.

The arc: write everything inline while you're learning what you need. Then simplify. The instructions mature from "here's everything you need to know" to "here's who you are and where to look."

### Step 5: Start the daily loop

This is the habit that makes the system compound.

**Morning (2 minutes).** Open your terminal, run `cd ~/personal-os` and `claude`, then ask: "What should I work on today?"

Claude reads your tasks, checks priorities against your goals, and suggests 2–3 focus items.

**During the day.** Whenever a thought, task, or note hits you, dump it in BACKLOG.md:

```text
- follow up with james about the timeline
- write blog post about launch learnings
- idea: what if we added AI to the search feature?
```

**End of day (5 minutes).** Tell Claude: "Process my backlog."

It reads your messy notes, creates organized task files, connects them to your goals, and clears the backlog. Items that need clarification get flagged.

Over weeks, your Tasks folder becomes a rich picture of your work. Your Knowledge folder grows with every meeting note and reference you paste in. The agent gets more useful because it has more context.

---

### Level up - Make It Yours {#level}

Once the daily loop is working, you have a foundation. Here's how to make it yours:

**Teach it your voice.** Drop 5-10 examples of your actual writing into `Knowledge/raw/voice-samples/`. Emails, posts, messages you were proud of. Ask Claude to analyze them and create a voice guide. Now every draft sounds like you, not generic AI.

**Build workflows.** Create markdown files that describe step-by-step processes: a meeting prep routine, a weekly reflection, a 1:1 prep template. Reference them in AGENTS.md so Claude knows when to use each one.

**Grow your knowledge base.** Paste documents into `Knowledge/raw/`. Strategy docs, performance review criteria, meeting notes from important conversations. The agent never modifies raw files. When a document is important enough to learn from deeply, tell Claude "Ingest this file." It reads the source, discusses key takeaways with you, checks for contradictions with what it already knows, and updates your synthesized pages. One command, five minutes, permanent knowledge gain.

**Add people profiles.** Create a note for each key person you work with in `Knowledge/raw/people/`. What they care about, how they communicate, what's on their plate. When I ask Claude to draft a message, it reads the recipient's profile and adjusts the tone. When I prep for a 1:1, it already knows what matters to that person.

**Add skills.** Skills are reusable capabilities: not a sequence to follow, but a domain the agent knows how to operate in. A SKILL.md file teaches the agent something it can compose with any workflow. Authoring specific document formats, creating visual diagrams, pushing content to Google Docs. Workflows are choreography ("do these steps"). Skills are competence ("you know how to do this").

**Put it under git.** One sentence to Claude: "Set this folder up as a git repository and commit everything." Now every change your agent makes is recorded, and you can see exactly what happened on any day and undo anything you don't like. This costs you nothing and turns the whole system into something you can roll back.

**Let the system absorb your domain.** This guide uses general productivity examples, but the same structure adapts to any professional domain. A lawyer's system might have case briefs in synthesized/ and deposition notes in raw/. A researcher's might have paper annotations in raw/ and literature reviews in synthesized/. A manager's might have team profiles, 1:1 templates, and stakeholder communication workflows. The five building blocks are domain-agnostic. The value comes from filling them with your specific work.

---

## FAQ {#faq}

### Do I need to know how to code?

No. The AI handles all the file creation, folder structure, and workflow logic. You write instructions in plain English. If you can write a bullet list, you can build this.

### Do I have to use the terminal?

For this edition, yes, and it's three commands total. If that's a dealbreaker, the [main guide](../README.md) uses a visual editor with a chat panel instead. The folder, the files, and the instructions are identical either way. Only the way you talk to the agent changes.

### How is this different from Claude Projects or ChatGPT Projects?

Projects let you upload files the AI can read. A personal OS lets the agent read and write. It creates tasks, updates knowledge pages, drafts documents. Projects are still chat sessions with extra context bolted on. Your personal OS is a persistent folder on your computer that you own, connected by wikilinks the agent can traverse across files, and it compounds over time because each session builds on what the agent created in the last one.

### What does this cost?

Obsidian is free. Claude Code comes with a Claude subscription, with plans starting around $20/month, or runs usage-based if you'd rather pay through the API. The system itself is just a folder on your computer, and it costs nothing to keep.

### How do I know the agent isn't making mistakes?

Nothing happens without your approval. Claude Code shows you each edit before it makes it, and you accept or reject it one at a time. The raw/ folder is immutable by instruction, so source material can't be accidentally modified. Put the folder under git and you get the stronger version of this: a complete history of every change, when it happened, and a way back if you don't like it. Ask Claude to set that up and it's done in a minute.

### What if I want to switch AI models?

The system is model-agnostic. AGENTS.md works with any coding agent that reads markdown files, which is why it's worth keeping your instructions there rather than in a tool-specific file. The value is in the structure and instructions, not the specific model. Claude is the strongest reasoning model I've found for this kind of work, but the files would work with any agent that can read and write to a folder.

### How long does it take to set up?

The basic skeleton takes about 30 minutes. The daily loop adds about 7 minutes per day — 2 minutes in the morning, 5 at end of day. Customization is ongoing: you add workflows and context as you discover needs.

### What is a workflow?

A markdown file with step-by-step instructions the agent follows when you say a trigger phrase. "Process my backlog" triggers the backlog-processing workflow. "Prep me for my 1:1" triggers the meeting prep workflow. You write it once; the agent follows it every time.

### What is knowledge compounding?

Most AI tools process your documents at query time — you ask a question, it searches, you get an answer, the session ends. Tomorrow: scratch. Knowledge compounding is different: the agent builds persistent compiled knowledge from your raw sources. An index tracks what topics exist. A log tracks what's been processed. Each time you ingest a source, it connects to everything the system already knows. Over months, you ask a question that spans many different notes from different time periods, and the answer is already compiled.

### What is thinking partner mode?

The agent doesn't just manage tasks. It can traverse the knowledge graph to surface patterns, trace how your ideas evolve over time, and flag contradictions in your thinking. "What patterns am I not seeing?" runs a pattern detection scan. "What does X connect to that I'm not thinking about?" finds non-obvious connections. The goal is to help you think more clearly, not just get more done.
