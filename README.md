# Tool Picker for Claude Desktop

A skill for Claude Desktop that recommends whether to use **Chat**, **Cowork**, or **Code** tab before you start a task. Helps you avoid burning tokens on the wrong tab — especially with MCP connectors.

## Why I built this

I was spending hours in Cowork building make.com + GDrive automation scenarios. Burned through my entire Max allowance on a single task.

Then I tried the same thing in Chat — guiding each connector call step-by-step, copying the output when done. Built more complex scenarios, used a fraction of the tokens.

Turns out Cowork's agentic loop (plan, execute, evaluate, correct) is powerful but expensive. For tasks where you already know the steps, that overhead adds up fast.

## How it works

The skill triggers automatically and recommends the right tab based on your task:

| Task Type | Recommended | Why |
|-----------|-------------|-----|
| Writing, brainstorming, analysis | **Chat** | No agentic overhead needed |
| Building automation scenarios | **Chat** | You guide each step, copy output |
| File organization, batch processing | **Cowork** | Needs file system access |
| Discovery across multiple sources | **Cowork** | Parallel search + synthesis |
| Code development, debugging | **Code** | Optimized for dev workflows |

### MCP decision framework

MCP connectors work in all tabs but behave differently:

**Use Chat with MCPs when:**
- You know the exact sequence of calls needed
- You're building something (scenarios, configs, workflows)
- Task is creative/generative with MCP as data source

**Use Cowork with MCPs when:**
- Task requires discovering what's in your data first
- Multiple parallel operations across different sources
- Complex conditionals that need AI reasoning

## Installation

### Option 1: Upload to Cowork (recommended)

1. Download `tool-picker.zip` from [Releases](../../releases)
2. Open Claude Desktop → Cowork tab
3. Click **Customize** → **Skills** → **"+"**
4. Select **"Upload a skill"**
5. Choose the zip file

### Option 2: Manual installation

1. Clone this repo or download `SKILL.md`
2. Create folder: `~/.claude/skills/tool-picker/`
3. Copy `SKILL.md` into that folder
4. Restart Claude Desktop

## Enforcing the skill

The skill should auto-trigger on task descriptions. To make sure it always runs:

**Add to Global Instructions** (Cowork → Customize → Global Instructions):

```
Before any task, use the tool-picker skill to recommend Chat, Cowork, or Code.
Show the recommendation with token impact before proceeding.
```

## Example recommendations

**"Use make.com to build a scenario that pulls docs from GDrive and transforms them"**
```
Recommended: CHAT

You know what you want to build. Guide each connector call step-by-step.
Copy the scenario config when done. Cowork would burn tokens on planning
loops you don't need.

Token impact: LOW
```

**"Find all invoices across Gmail, GDrive, and Slack from Q1"**
```
Recommended: COWORK

Discovery task across multiple sources. Cowork can parallelize searches
and synthesize findings.

Token impact: HIGH — but justified for this task type
```

**"Help me write a LinkedIn post about MCP observability"**
```
Recommended: CHAT

Text generation doesn't need file access or agentic loops.
Copy the result when done.

Token impact: LOW
```

## Chat vs Cowork — what's actually different

Cowork isn't just "Chat with file access." It runs a different loop entirely:

| | Chat | Cowork |
|--|------|--------|
| Execution | Direct tool calls | Agentic loop (Plan → Act → Evaluate → Correct) |
| Sub-agents | None | Spawns independent Claude instances |
| Intermediate results | You control what stays | All persist as "memory" |
| Self-correction | You decide to retry | Automatic (each retry = more tokens) |
| Token cost | Low | 10-50x higher for same MCP calls |

The agentic loop is great when you need it. For guided tasks where you know the steps, it's just overhead.

## Token economics

Claude Desktop uses rolling 5-hour windows:

| Plan | Messages per window | Cowork sessions (approx.) |
|------|--------------------:|--------------------------:|
| Pro | ~45 | ~3-5 |
| Max 5x | ~225 | ~15-25 |
| Max 20x | ~900 | ~60-100 |

The skill helps you save Cowork allowance for tasks that actually need it.

## Contributing

Found an edge case? Have a better heuristic? PRs welcome.

## Background

Built by [Edyta Kucharska](https://github.com/EdytaKucharska) — a PM who spends too much time thinking about MCP token flows.

Part of my work on [Agent Recorder](https://github.com/EdytaKucharska/agent_recorder), an open-source MCP observability tool.

## License

MIT
