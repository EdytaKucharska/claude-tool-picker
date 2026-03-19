# Tool Picker for Claude Desktop

**Stop burning tokens in Cowork when Chat would do the job.**

A skill for Claude Desktop that recommends whether to use **Chat**, **Cowork**, or **Code** tab — before you start a task. Especially critical for tasks involving MCP connectors, where the wrong choice can waste your entire 5-hour allowance.

## The Problem

I watched a colleague spend hours in Cowork using make.com + GDrive connectors to build automation scenarios. They burned through their entire Max allowance on a single task.

Meanwhile, I built **4x more complex scenarios** using Chat — guiding each connector call step-by-step, copying the output when done. No token explosion. No hitting limits.

**The difference?** Cowork's agentic loop is powerful but expensive. It plans, executes, evaluates, corrects — and keeps ALL intermediate results in memory. For building known workflows, that overhead is pure waste.

## How It Works

The skill triggers automatically (or via Global Instructions) and recommends the right tab based on your task:

| Task Type | Recommended | Why |
|-----------|-------------|-----|
| Writing, brainstorming, analysis | **Chat** | No agentic overhead needed |
| Building automation scenarios | **Chat** | You guide each step, copy output |
| File organization, batch processing | **Cowork** | Needs file system access |
| Discovery across multiple sources | **Cowork** | Parallel search + synthesis |
| Code development, debugging | **Code** | Optimized for dev workflows |

### The MCP Decision Framework

This is where most tokens get wasted. MCP connectors work in ALL tabs, but behave very differently:

**Use Chat with MCPs when:**
- You know the exact sequence of calls needed
- You're BUILDING something (scenarios, configs, workflows)
- Task is creative/generative with MCP as data source

**Use Cowork with MCPs when:**
- Task requires DISCOVERING what's in your data first
- Multiple parallel operations across different sources
- Complex conditionals that need AI reasoning

## Installation

### Option 1: Upload to Cowork (Recommended)

1. Download `tool-picker.zip` from [Releases](../../releases)
2. Open Claude Desktop → Cowork tab
3. Click **Customize** → **Skills** → **"+"**
4. Select **"Upload a skill"**
5. Choose the zip file

### Option 2: Manual Installation

1. Clone this repo or download `SKILL.md`
2. Create folder: `~/.claude/skills/tool-picker/`
3. Copy `SKILL.md` into that folder
4. Restart Claude Desktop

## Enforcing the Skill

The skill should auto-trigger on task descriptions. To guarantee it runs every time:

**Add to Global Instructions** (Cowork → Customize → Global Instructions):

```
Before any task, use the tool-picker skill to recommend Chat, Cowork, or Code. 
Show the recommendation with token impact before proceeding.
```

## Example Recommendations

**"Use make.com to build a scenario that pulls docs from GDrive and transforms them"**
```
🎯 Recommended: CHAT

You know what you want to build. Guide each connector call step-by-step. 
Copy the scenario config when done. Cowork would burn tokens on planning 
loops you don't need.

Token impact: LOW
```

**"Find all invoices across Gmail, GDrive, and Slack from Q1"**
```
🎯 Recommended: COWORK

Discovery task across multiple sources. Cowork can parallelize searches 
and synthesize findings.

Token impact: HIGH — but justified for this task type
```

**"Help me write a LinkedIn post about MCP observability"**
```
🎯 Recommended: CHAT

Text generation doesn't need file access or agentic loops. 
Copy the result when done.

Token impact: LOW
```

## Why Cowork Burns Tokens

Cowork isn't just "Chat with file access." It's a fundamentally different architecture:

| Factor | Chat | Cowork |
|--------|------|--------|
| Execution | Direct tool calls | Agentic loop (Plan → Act → Evaluate → Correct) |
| Sub-agents | None | Spawns independent Claude instances |
| Intermediate results | You control what stays | ALL persist as "memory" |
| Self-correction | You decide to retry | Automatic (each retry = more tokens) |
| Token cost | Low | 10-50x higher for same MCP calls |

The agentic loop is powerful when you need it. But for guided tasks where you know the steps, it's pure overhead.

## Token Economics

Claude Desktop uses rolling 5-hour windows:

| Plan | Messages per window | Cowork sessions* |
|------|--------------------:|----------------:|
| Pro | ~45 | ~3-5 |
| Max 5x | ~225 | ~15-25 |
| Max 20x | ~900 | ~60-100 |

*Estimated. Complex Cowork tasks consume significantly more than simple ones.

**The skill helps you save Cowork allowance for tasks that actually need it.**

## Contributing

Found an edge case? Have a better heuristic? PRs welcome.

## Background

This skill emerged from real pain — watching tokens evaporate on tasks that didn't need Cowork's power. Built by [Edyta Kucharska](https://github.com/EdytaKucharska), a PM who spends too much time thinking about MCP token flows.

Part of my work on [Agent Recorder](https://github.com/EdytaKucharska/agent_recorder), an open-source MCP observability tool.

## License

MIT
