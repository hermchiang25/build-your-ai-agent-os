# Build Your Own AI Operating System

A practical guide to building a personal productivity system powered by AI agents. No coding required.

*Based on a real system built and used daily for professional work — strategy, prioritization, meeting prep, writing, and decisions.*

*Built on the [personal-os](https://github.com/amanaiproduct/personal-os) skeleton by [Aman Khan](https://x.com/_amankhan) and [Tal Raviv](https://x.com/talraviv). See [Acknowledgments](#acknowledgments) for what comes from where, and [What's Different Here](#whats-different-here) for what this adds.*

---

## Is This Right for You?

Before you invest the time, here's an honest filter.

**This is for you if:**
- You live in markdown, docs, and notes — and feel like they don't talk to each other
- You want AI to know your context, not just answer one-off questions
- You're comfortable with files and folders, even if you don't write code
- You want to understand how AI products actually work — not just use them

**This is probably not for you if:**
- You want a polished, out-of-the-box tool (use Notion AI or Copilot instead)
- You're not willing to spend 30-60 minutes on setup and iteration
- You prefer a single app over a file-based system

**What this replaces (partially):**

| You might use today | What this does instead |
|---------------------|----------------------|
| Notion / Todoist | Task files the AI reads and manages |
| ChatGPT one-off prompts | A persistent assistant that knows your goals and history |
| Calendar + brain for daily planning | A morning routine that surfaces what matters |
| Writing from scratch | Drafts in your voice based on your own examples |

It doesn't replace everything — you'll still have a calendar, still use Slack. But for thinking, planning, and writing, this becomes your primary interface.

---

## How It Works

### Two layers, one folder

Your personal OS is an Obsidian vault. A folder of markdown files connected by wikilinks. Obsidian is where you write notes, browse connections, and read your files as polished documents. It's the knowledge layer.

The agent layer sits on top of the same folder. Cursor with Claude (or Claude Code in the terminal) reads those same markdown files, reasons about them, and takes actions: creating tasks, drafting documents, processing your backlog. What you write in Obsidian, the agent can read. What the agent creates, you browse in Obsidian.

The folder is the shared surface between them.

### Why files beat chat

Chat conversations disappear when you close the window. Files don't.

When your goals, tasks, and notes live in markdown files, the agent can reference them tomorrow, next week, next month. The files are the memory. And because Obsidian connects them with wikilinks, the agent doesn't just read isolated documents. It traverses a knowledge graph. Your meeting notes link to a person. That person links to a project. That project links to a goal. The agent can follow those chains to build context you didn't explicitly provide.

The more you link, the more context the agent has. The more context the agent has, the more useful it becomes.

### The five building blocks

Every AI system needs the same five pieces. In your personal OS, they're just files and folders:

- **Instructions** (AGENTS.md) — What the agent is told to do. In AI products, this is called the system prompt. In your OS, it's a markdown file you write and refine over time.
- **Context** (Knowledge/) — Reference material the agent pulls in when it needs to understand something. In AI products, this is called retrieval or RAG. In your OS, it's two folders: `raw/` for source material that never changes, and `synthesized/` for compiled knowledge the agent maintains over time.
- **Memory** (Tasks/, BACKLOG.md, GOALS.md) — Persistent state that survives between sessions. Chat tools forget. Files don't.
- **Tools** — Actions the agent can take: read files, write files, run commands. The same pattern as APIs and integrations in production AI.
- **Workflows** (workflow files referenced in AGENTS.md) — Multi-step processes encoded as instructions. "When I say X, do Y then Z." This is orchestration.

You don't need to memorize these terms. But when you start building in the next section, you'll recognize each one. And when you encounter AI products in the wild, you'll see the same five pieces every time.

### The stack

| Tool | What it does | Cost |
|------|-------------|------|
| [Obsidian](https://obsidian.md) | Stores and navigates your notes as a connected graph | Free |
| [Cursor](https://cursor.com) | IDE with built-in AI agent that reads your files and acts on them | Free tier available |
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | CLI agent that operates inside your file system | ~$20/mo |
| Git (optional) | Version control so nothing is ever lost | Free |

**Why Obsidian + an agent, not just ChatGPT?**

ChatGPT doesn't know your context. Every conversation starts from zero. Coding agents like Cursor and Claude Code operate inside your file system — they read your goals, your tasks, your notes — and respond as a persistent partner, not a one-off tool. Obsidian makes your notes navigable and linked, so the AI can traverse relationships, not just read isolated files.

---

## Phase 1: Get Set Up

### Step 1: Understand What You're Building

Think of this as hiring an AI employee. You're going to:

1. **Write a job description.** A file called `AGENTS.md` that tells the agent who it is, what it does, and how to behave.
2. **Onboard it.** A folder of reference material (your goals, your notes, your writing samples) so it has context about you and your work.
3. **Develop it over time.** Workflows and instructions that get more specific as you learn what works.

Most people who are interested in AI but haven't adopted it aren't stuck because of technical ability. They're stuck on setup friction and a reasonable fear of not knowing where to start. This guide is the bridge.

### Step 2: Set Up Obsidian

Go to [obsidian.md](https://obsidian.md) and download the app. It's free.

Create a new folder somewhere on your computer. Call it `personal-os`. Open that folder as an Obsidian vault. This is the foundation. Every file in your personal OS lives here.

Obsidian is a note-taking app built for markdown files. It gives you a clean reading view, a graph that shows how your notes connect to each other, and backlinks that show what links to what. It turns a flat folder of files into a navigable knowledge base.

The one Obsidian concept you need right now is the wikilink. Type `[[note-name]]` in any file and it becomes a clickable link to another note. Obsidian tracks all of these automatically. This is how your folder of files becomes a connected knowledge graph instead of a flat list. When you link your meeting notes to a person, that person to a project, and that project to a goal, you can trace the chain from any starting point.

This is where you'll write, browse, and think. The agent layer comes next.

### Step 3: Set Up Your Agent

Go to [cursor.com](https://cursor.com) and download the app. It's free to start.

Open the same `personal-os` folder in Cursor. When you open it, you'll see something that looks like a code editor. Don't let that intimidate you. For our purposes, it's a text editor with a built-in AI assistant. You'll use three things:

- **The file tree** (left panel). Your folder structure. Same files you see in Obsidian.
- **The editor** (center). Where you read and write files. Markdown, same as Obsidian. `#` makes a heading, `-` makes a bullet, `**bold**` makes text bold.
- **The chat panel** (right side, or Cmd+L / Ctrl+L). This is where you talk to Claude.

In the model selector at the top of the chat panel, choose **Claude Opus**. That's the AI doing the thinking behind every action the agent takes.

You now have two views of the same vault. Obsidian is where you think. Cursor is where the agent acts. Both are always open.

If you're comfortable in the terminal, there's a second entry point: [Claude Code](https://docs.anthropic.com/en/docs/claude-code), a CLI agent from Anthropic. Navigate to your `personal-os` folder and run `claude`. It reads the same files, follows the same instructions. I use both. Cursor for longer sessions, Claude Code for quick tasks from the terminal.

**Want to skip the editor entirely?** [The Claude Code edition](guides/claude-code-edition.md) is this same guide written terminal-first, with no editor to install or learn. Same folder, same files, same `AGENTS.md`. Only the way you talk to the agent changes.

### Step 4: Your First Conversation

Open the chat panel in Cursor and type something simple:

> "Create a file called hello.md with a short introduction about what this folder is for."

Watch what happens. Claude doesn't just respond with text. It creates an actual file in your folder. You'll see it appear in the file tree (and in Obsidian, if you have it open). Open it. There's your content.

This is the moment that separates coding agents from chat tools like ChatGPT. ChatGPT talks to you. Claude acts for you. It reads files, writes files, creates folders, runs commands. Every action is visible. You can see exactly what the agent did and approve or reject it.

Try a few more things:

- "Read hello.md and add a section about my goals for the week."
- "Create a folder called Notes and put a file in it."
- "What files are in this folder?"

Notice that each time, Claude is taking a specific action. That's tool use. The agent decided which tool to use (read a file, write a file, list files) and executed it. This is the same pattern behind every AI product: intent, tool selection, execution, result.

### Step 5: Get Comfortable With the Interface

Before building anything real, spend five minutes orienting. These are the only features that matter right now:

**Agent mode vs. Ask mode.** Agent mode lets Claude take actions (create files, edit files, run commands). Ask mode is read-only, for when you just want answers without changes. You'll mostly use Agent mode.

**The model selector.** You set this to Claude Opus in Step 3. You can switch models for different tasks. We'll cover when and why in Step 6.

**Accepting changes.** When Claude edits a file, Cursor shows you a diff: the before and after, side by side. You approve or reject each change. Nothing happens without your consent.

That's the whole interface. File tree, editor, chat panel, approve changes. Everything else is optional.

---

## Phase 2: Use the Tools

### Step 6: Choose Your Models

When you talk to Claude in Cursor, your message goes to a specific model. Cursor lets you switch between them. The models differ in speed, intelligence, and cost.

I use the Claude family. Here's the practical version:

| What you need | Which model | Why |
|---|---|---|
| Quick edits, simple questions | Claude Haiku | Fast, cheap, good enough for routine work |
| Complex reasoning, strategy, writing | Claude Sonnet | The sweet spot. Smart, fast enough, handles nuance |
| Hard problems, long documents, deep thinking | Claude Opus | The strongest. Expensive but powerful for high-stakes tasks |

I run Opus as my default because most of my work involves reasoning, writing, and connecting ideas across many files. If you're cost-conscious, start with Sonnet and switch to Opus when the task demands it.

The intuition is simple: use a fast model for everyday tasks, switch to a stronger one when the work requires more thought. You'll develop a feel for when to switch.

### Step 7: Tool Use in Practice

You've already seen Claude read and write files. Let's go deeper.

AI agents work through tools. A tool is any action the agent can take. Reading a file, writing a file, running a command, searching the web. When you give Claude a task, it breaks it down into tool calls and executes them in sequence.

Try this:

> "Read the files in this folder, summarize what's here, and create a file called status.md with the summary."

Claude will:

1. Use the "list files" tool to see what's in your vault
2. Use the "read file" tool on each relevant file
3. Reason about the contents
4. Use the "write file" tool to create `status.md`

You can watch this happen in the chat panel. Each tool call is visible. This transparency is why coding agents are so good for building AI intuition. You see the reasoning. You see the tool calls. You see where Claude gets stuck or makes a mistake. That visibility doesn't exist in chat-only tools.

Now try something that requires multiple steps:

> "Create a meeting-prep.md file. Include an agenda for a 1:1 with my manager. Ask me three questions about what I want to cover, then write the file based on my answers."

Claude will ask you questions, wait for your responses, then act. That's the basic loop: you give context, the agent reasons, the agent acts. The more specific your context, the better the output.

---

## Phase 3: Build Your OS

### Step 8: Create the Skeleton

Now build the structure that makes this a system instead of a series of one-off conversations. Tell Claude:

> "Create the following folder structure for my personal OS: GOALS.md, BACKLOG.md, a Tasks folder, and a Knowledge folder. Put a short description at the top of each file explaining what it's for."

Here's what each piece does:

```
personal-os/
├── AGENTS.md              # Job description for the AI (Step 9)
├── GOALS.md               # Your objectives and priorities
├── BACKLOG.md             # Quick capture inbox: dump anything here
├── Tasks/                 # Individual task files with metadata
└── Knowledge/
    ├── raw/               # Source material — never modified after creation
    │   ├── people/        # Stakeholder profiles
    │   └── voice-samples/ # Your writing samples
    └── synthesized/       # Compiled knowledge — agent-maintained over time
```

**GOALS.md** is your priority anchor. List your top 3-5 goals. These don't need to be polished. "Ship the Q2 product roadmap" or "Get better at public speaking" is enough. The agent uses this file to prioritize when you ask "What should I work on today?"

**BACKLOG.md** is your inbox. Dump raw notes, half-formed ideas, to-dos, anything. Don't organize it. That's the agent's job.

**Tasks/** holds individual task files. Each one is a small markdown file with a title, priority, status, and next steps. The agent creates these when it processes your backlog.

**Knowledge/** is your reference library, split into two folders with a hard integrity boundary:

- **`raw/`** is where source material lives. Meeting notes, transcripts, observations, references, Slack dumps. You paste it in and the agent never modifies it. This is your source of truth — the record of what actually happened or what someone actually said. Think of it as evidence.

- **`synthesized/`** is where compiled knowledge lives. Briefs, strategies, guides, FAQs, position papers. The agent creates and updates these files over time, always citing raw sources. Think of it as your evolving understanding.

This separation matters because it prevents the agent from accidentally overwriting source material when updating a summary. Your raw notes stay pristine. Your synthesized knowledge stays current. And you can always trace any claim in a synthesized file back to the raw source it came from.

Once these files exist, open Obsidian and watch the graph view populate. Each file is a node. As you add wikilinks between them, the connections appear. This is your knowledge graph taking shape.

### Step 9: Write Your AGENTS.md

This is the most important file in the system. It's Claude's instruction manual. Everything the agent does flows from what's in this file. Both Cursor and Claude Code read it automatically when they open your vault.

Start simple. Create `AGENTS.md` with something like:

```markdown
You are a personal productivity assistant. You help me:
- Process messy notes into organized tasks
- Prioritize based on my goals
- Suggest what to work on each day

## Workspace Structure
- GOALS.md - My priorities
- BACKLOG.md - Quick capture inbox
- Tasks/ - Individual task files
- Knowledge/ - Reference documents

## When I say "process my backlog":
1. Read BACKLOG.md
2. Read GOALS.md for context
3. Create a task file in Tasks/ for each actionable item
4. Ask me if anything is unclear before creating files
```

That's it. Fifteen lines. Claude now knows its role, your file structure, and one workflow.

Over time, you'll add more. You'll add a task template so the agent formats tasks consistently. You'll add communication preferences. You'll add workflows for specific tasks like "prep me for my 1:1" or "close out my day." But it started like this.

Here's the part nobody expects: AGENTS.md eventually gets *shorter*. Mine grew to 350+ lines as I added every instruction inline. Then I started extracting patterns into workflow files and skills — reusable modules the agent loads on demand instead of carrying in its head at all times. Today it's about 150 lines. It still governs the entire system. It just points to the right module instead of spelling everything out.

The arc: write everything inline while you're learning what you need. Then simplify by extracting patterns into workflows. The instructions mature from "here's everything you need to know" to "here's who you are and where to look."

The key creative act is figuring out what instructions produce the behavior you want. That's prompt engineering, but it doesn't feel like engineering. It feels like writing a really specific job description.

### Step 10: The Daily Loop

The system only works if you use it. Here's the daily habit that makes it compound:

**Morning (2 minutes).** Open Cursor (or Claude Code in the terminal) and ask:

> "What should I work on today?"

Claude reads your tasks, checks priorities against your goals, and suggests 2-3 focus items. It might flag something that's overdue or a meeting you should prep for.

**During the day.** Whenever a thought, task, or note hits you, dump it in BACKLOG.md. You can do this in Obsidian, in Cursor, or on your phone if your vault syncs to the cloud. Don't organize. Don't format. Just capture.

```markdown
- follow up with james about the api timeline
- write blog post about launch learnings
- sarah mentioned a bug with file uploads, check slack
- idea: what if we added AI to the search feature?
```

**End of day (5 minutes).** Tell Claude:

> "Process my backlog."

It reads your messy notes, creates organized task files, connects them to your goals, and clears the backlog. Items that need clarification get flagged instead of silently created.

This loop is the core of the system. Dump, process, prioritize, repeat. The agent handles the organization. You handle the thinking and doing.

Over weeks, your Tasks folder becomes a rich picture of your work. Your Knowledge folder grows with every meeting note and research doc you paste in. The agent gets more useful because it has more context.

### Step 11: Make It Yours

Once the daily loop is working, you have a foundation. Now customize it.

**Teach it your voice.** Create a folder called `Knowledge/raw/voice-samples/` and drop in 5-10 examples of your actual writing. Emails you sent, posts you published, messages you were proud of. Then ask Claude to analyze the samples and create a voice guide. Now every draft it writes sounds like you, not like generic AI output. This is called few-shot prompting — giving the AI examples of what "good" looks like. It works dramatically better than describing your style in words.

**Build workflows.** Create markdown files that describe step-by-step processes. A morning standup routine. A meeting prep template. A weekly reflection. Reference them in AGENTS.md so Claude knows when to use each one. (See the [examples/workflows/](examples/workflows/) folder for starter templates.)

**Add skills.** Once you have workflows, you'll notice a different kind of capability emerging: not a sequence the agent follows, but a domain it knows how to operate in. A skill is a `SKILL.md` file that teaches the agent a capability it can compose with any workflow. Workflows are choreography ("do these steps in order"). Skills are competence ("you know how to do this"). The distinction matters because skills are portable — you can drop one into a different vault and it works.

**Grow your Knowledge base.** Paste documents into `Knowledge/raw/` — your team's strategy doc, your performance review criteria, your org chart, meeting notes from important conversations. The agent never modifies raw files, so your source material stays pristine. When a document is important enough to learn from deeply, tell Claude: "Ingest this file." The agent will read it, discuss the key takeaways with you, and create or update compiled pages in `Knowledge/synthesized/`. Over time, synthesized/ becomes your evolving understanding of your work — a wiki the agent maintains for you.

**Add people profiles.** If you manage people or work closely with specific stakeholders, create a note for each person in `Knowledge/raw/people/`. What they care about. How they communicate. What's on their plate right now. When you ask Claude to draft a message to someone, it reads their profile and adjusts the tone.

**Make your knowledge compound.** This is the difference between a filing system and a second brain. Most AI tools process your documents at query time — you ask a question, it searches, you get an answer, the session ends. Tomorrow: scratch. Your system works differently. When you ingest a source, the agent builds connections to everything it already knows. An index tracks what topics exist. A log tracks what's been processed. And a contradiction check flags when new information conflicts with existing understanding. The result: six months from now, you ask a question that spans five different meeting notes from three different months, and the answer is already compiled.

The compounding effect accelerates over time. Each deep ingest enriches synthesized pages with more wikilinks, more source citations, and more cross-references. That makes every subsequent ingest faster and more accurate because the "neighborhood" — the set of related pages the agent checks — is richer. This is the flywheel: raw source in, synthesized knowledge out, and each cycle makes the next one better. Early sessions feel like work. Later sessions feel like the agent already knows what you're talking about — because it does.

**Let the system absorb your domain.** This guide uses general productivity examples, but the same structure adapts to any professional domain. A lawyer's system might have case briefs in synthesized/, deposition notes in raw/, and workflows for motion drafting. A researcher's might have paper annotations in raw/ and literature reviews in synthesized/. A product manager's might have competitive analysis, user interview notes, and spec drafting workflows. The five building blocks are domain-agnostic. The value comes from filling them with your specific work.

The system grows with you. Every file you add is more context. Every workflow you write is more capability. Every deep ingest makes the agent smarter about your domain. There's no end state. There's just a system that gets a little better every week.

---

## What You've Actually Learned

You built a productivity system. But that's not the most valuable thing that happened.

By building this, you now understand how every AI product works. Not in theory. From experience. Here's the map:

| Concept | In your personal OS | In every AI product |
|---|---|---|
| System prompt | AGENTS.md | The hidden instructions that shape behavior |
| Retrieval (RAG) | Knowledge/ folder (raw + synthesized) | Pulling in relevant docs before generating a response |
| Agent memory | Task files with status | Persistent state across sessions |
| Tool use | Read file, write file, run commands | APIs, databases, external services |
| Workflows | Workflow files referenced in AGENTS.md | Multi-step orchestration |
| Few-shot prompting | Voice samples | Showing examples of desired output |
| Knowledge graph | Obsidian wikilinks and graph view | Connected context that surfaces relationships |
| Multiple agents | Cursor + Claude Code CLI on the same vault | Different interfaces to the same underlying system |
| Context engineering | Your entire folder structure | Deciding what information the AI gets and when |
| Data integrity | raw/ vs synthesized/ separation | Immutable source data vs. mutable derived data |
| Knowledge compounding | Ingest log, index, deep ingest ceremony | Building persistent understanding instead of per-query retrieval |
| Skills | `skills/` folder with SKILL.md files | Reusable capability modules (plugins, extensions) |
| Prompt simplification | AGENTS.md shrinking over time | Mature systems extract patterns into modules |

When you encounter a new AI product now, you'll think differently about it. What context does it have? What are its instructions? What tools can it access? How does it store state? Is it one agent or several working together?

Most people look at AI products from the outside and see magic or hype. You've been on the inside. You've seen the wiring. You know it's structured information, clear instructions, and the right tools.

That intuition is worth more than any demo.

---

## Advanced: System Additions

These are additions you can build once the basics are working, grouped by what problem they solve.

**Performance review integration.** Tag tasks with growth dimensions so the agent tracks proof points over time. Instead of scrambling to remember what you did at review time, the system makes a pattern of sustained performance visible and trackable.

**Behavioral profiles.** A note for each key stakeholder captures what they care about, how they communicate, and what language lands with them. The agent reads these before drafting messages or prepping for 1:1s. Solves: spending the first 10 minutes of a meeting figuring out the other person's state.

**Knowledge integrity protocol.** A formal set of rules: raw/ is immutable after creation. Synthesized/ must cite raw sources via wikilinks. Contradiction checks run automatically before any synthesized file is updated. The structural enforcement survives agent changes, LLM upgrades, and instruction refactors. Solves: the agent accidentally overwriting meeting notes when updating a brief.

**Knowledge compounding stack.** Three mechanisms that make knowledge accumulate instead of reset: (1) an ingest log that tracks what the system has absorbed, (2) an auto-maintained index that maps all synthesized topics for fast navigation, and (3) a deep ingest ceremony where the agent reads a source, discusses takeaways, runs a contradiction check, and builds compiled pages. The key insight is processing sources one at a time — each ingest enriches the existing knowledge graph. Solves: the AI forgetting everything between sessions.

**Thinking partner workflows.** Trigger-phrase workflows for reflection and synthesis: pattern detection, idea evolution, contradiction surfacing, connective prompts. These turn a flat archive of notes into an active thinking tool. The goal is to help you think more clearly, not just get more done.

**MCP integrations.** The Model Context Protocol lets agents call external tools — Slack sync, web fetch, calendar access. A lesson learned the hard way: I built a full MCP integration for meeting transcript sync, then ripped it out in favor of direct paste. The integration had dependencies, configuration overhead, and broke when the upstream tool changed. Paste into `Knowledge/raw/` is zero-dependency and good enough for a few transcripts a day. The judgment call: build MCP when the volume and frequency of data transfer justifies the maintenance. For everything else, paste. Start simple and only add infrastructure when the friction is real, not theoretical.

**System integrity guardrails.** The agent must scan before writing, present a summary of proposed changes, and wait for approval before touching any file. Completed tasks get archived, never deleted. Solves: the AI silently creating or deleting files without your knowledge.

---

## FAQ

**What is AGENTS.md?**

It's the agent's job description. Both Cursor and Claude Code read it automatically when they open your vault. It defines the agent's role, your file structure, and every workflow the agent can run. Mine started as 15 lines, grew to 350+ as I learned what I needed, then shrank back to about 150 as I extracted patterns into workflows and skills. The key creative act is figuring out what instructions produce the behavior you want.

**What's the difference between raw/ and synthesized/?**

Raw is evidence — what happened, what was said, what someone wrote. Meeting notes, transcripts, references. The agent never modifies it. Synthesized is understanding — what it means, compiled over time. Briefs, strategies, guides, position papers. The agent creates and updates synthesized files, always citing the raw sources they draw from. This separation prevents accidental overwrites and lets you trace any claim back to its source.

**What is knowledge compounding?**

Most AI tools process your documents at query time. You ask a question, it searches, you get an answer, the session ends. Tomorrow the AI starts from scratch. Knowledge compounding is different: the agent builds persistent compiled knowledge from your raw sources. An index tracks what topics exist. A log tracks what's been processed. And a deep ingest ceremony connects new sources to existing understanding. Six months in, you ask a question that spans five different meeting notes from three different months, and the answer is already compiled.

**What is a workflow?**

A markdown file with step-by-step instructions the agent follows when you say a trigger phrase. "Process my backlog" triggers the backlog-processing workflow. "Prep me for my 1:1" triggers the one-on-one-capture workflow. You write the workflow once; the agent follows it every time.

**What is the thinking partner mode?**

The agent doesn't just manage tasks. It traverses the knowledge graph to surface patterns, trace how your ideas evolve over time, and flag contradictions in your thinking. It's triggered by natural phrases: "What patterns am I not seeing?" runs a pattern detection scan. "What am I holding inconsistently?" checks your stated positions against where your time actually goes. The goal is to help you think more clearly, not just get more done.

**How long does it take to set up?**

The basic skeleton (Steps 1-9) takes about 30 minutes. The daily loop (Step 10) takes about 7 minutes per day — 2 minutes in the morning, 5 minutes at end of day. Customization (Step 11) is ongoing. You add workflows and context as you discover needs.

**Do I need to know how to code?**

No. The AI handles all the file creation, folder structure, and workflow logic. You write instructions in plain English. The system is markdown files in folders — if you can write a bullet list, you can build this.

**What if I want to switch from Claude to another AI?**

The system is model-agnostic. AGENTS.md works with any coding agent that reads markdown files. The value is in the structure and instructions, not the specific model. I use Claude because it's the strongest reasoning model I've found for this kind of work, but the files would work with any agent that can read and write to a folder.

**How do I know the agent isn't making mistakes?**

Every change is visible. Cursor shows diffs — the before and after, side by side — and you approve or reject each one. The raw/ folder is immutable, so source material can't be accidentally modified. The contradiction check flags conflicts before writing. And because everything is in git, you can always see what changed and roll back if needed.

**What does this cost?**

Obsidian is free. Cursor has a free tier and paid plans starting at $20/month. Claude Code is usage-based. My monthly cost is roughly $20-50 depending on how heavily I use the strongest models. The system itself — the files, the structure, the workflows — costs nothing. It's just a folder.

---

## Troubleshooting

**"The AI doesn't follow my instructions"**
- Make AGENTS.md more specific — add examples of what you want
- Check that it's being loaded by asking: "What does AGENTS.md say?"

**"Tasks aren't prioritized correctly"**
- Update GOALS.md with current priorities
- Be explicit about what P0 vs. P1 means to you right now

**"The AI forgets things between sessions"**
- This is normal — agents don't persist memory automatically
- Everything important goes in files
- Reference files explicitly: "Read GOALS.md before answering"

**"The output doesn't sound like me"**
- Add more voice samples (aim for 10+)
- Be specific in your voice guide about what to avoid, not just what you like
- Give feedback and iterate — "that's too formal, try again"

---

## What's Included in This Repo

**[`guides/claude-code-edition.md`](guides/claude-code-edition.md)** — the whole guide, terminal-first, for readers who would rather not install an editor.


The `examples/` folder contains a starter skeleton you can copy into your own vault:

```
examples/
├── AGENTS.md                        # Starter agent instructions
├── GOALS.md                         # Example goals file
├── BACKLOG.md                       # Example backlog
├── Tasks/
│   └── example-task.md              # Task template with YAML frontmatter
├── Knowledge/
│   ├── raw/
│   │   └── README.md                # Rules for raw/ (immutable source material)
│   └── synthesized/
│       └── README.md                # Rules for synthesized/ (compiled knowledge)
└── workflows/
    ├── morning-standup.md           # "What should I work on today?"
    ├── close-day.md                 # End-of-day capture
    └── backlog-processing.md        # "Process my backlog"
```

Copy the `examples/` folder contents into a new directory, open it in Obsidian and Cursor, and start using it.

---

## Go Deeper

If you want to understand the mechanics behind what you've built, these topics are worth exploring:

- **Tool calling** — How AI agents decide which tools to use and why it matters for debugging
- **Memory** — How files give agents persistence that chat tools lack
- **Subagents** — Running parallel agents for complex tasks
- **Voice training** — Teaching the agent to write in your voice, beyond just dropping in samples
- **MCP (Model Context Protocol)** — How agents connect to external tools and services
- **Session evals** — Reviewing what the agent did well and where it went wrong

---

## What's Different Here

The skeleton this builds on gives you a task manager: a backlog, task files with frontmatter, goals to prioritize against, and an `AGENTS.md` telling the agent how to run the loop. That part is theirs and it works. Use it on its own and you will get value on day one.

Everything below is what got added over a year of running the thing daily. Take the pieces that fit your work.

**The raw/synthesized split.** The upstream `Knowledge/` folder is one flat place for reference documents. Splitting it into `raw/` (evidence, never modified after it lands) and `synthesized/` (understanding, agent-maintained, always citing its sources) is the single change that made the knowledge base trustworthy. Without it, the agent eventually overwrites the meeting note while updating the summary, and you stop trusting either one.

**Commit your knowledge.** The upstream template gitignores your tasks and notes so they stay local. Putting them in a private git repo instead costs nothing and buys you the ability to ask *when did I change my mind about this*. Task checkboxes lie about what happened. Commit history doesn't.

**Workflows for thinking, not just doing.** Backlog processing and daily standup handle execution. Pattern detection, contradiction surfacing, and idea-evolution tracing do something else: they interrogate what you've accumulated and tell you things you didn't ask about. This is the part people underestimate before they have enough notes for it to work, and the part they rely on most afterward.

**Confidence thresholds on inference.** Profiles of the people you work with are useful, and an agent asserting confident patterns from two observations is worse than useless. The fix is an explicit rule: under 3 observations, show the data but claim no pattern; 3–6, call it a tendency; 7+, state it plainly. Any system that infers things about people needs some version of this.

**A reviewer that reads cold.** One agent drafts in your voice. A second, with no memory of the drafting, audits the result against your voice guide and real samples, and returns a punch list. The independence is the point. The agent that wrote the draft is the worst possible judge of it.

**Guardrails that assume the agent will be wrong.** Immutable `raw/`. A contradiction check before anything is written to `synthesized/`. Archive instead of delete, always. A hard boundary the agent may not read across. None of these were designed up front. Each one exists because something went wrong first.

---

## Acknowledgments

This system builds on the work of others.

**Aman Khan and Tal Raviv** created the original [WorkOS template](https://github.com/amanaiproduct/personal-os) and the [How to Build AI Product Sense](https://www.aiproductsense.com/) workshop that introduced the "build your own AI operating system" approach as a vehicle for learning AI engineering concepts. The folder structure, AGENTS.md convention, and backlog-to-task workflow in this guide trace directly to their work.

**Andrej Karpathy** described a raw-source + LLM-compiled-wiki architecture in his [LLM Knowledge Bases post](https://x.com/karpathy) (April 2026). This guide's `raw/` vs `synthesized/` boundary was written up on March 30, 2026, before that post, so the two arrived at the same structure independently rather than one deriving from the other. Reading it did sharpen what followed: the contradiction checks, the ingest log, and the topic index owe something to seeing the same idea described by someone else. Convergence on the same design from two directions is the strongest argument that it isn't arbitrary.

---

*Built by a PM, for anyone who thinks in notes. No coding required.*
