# Executive Offering Discovery — Claude CLI Setup

A guided, challenging discovery framework for software executives identifying new product or service offerings. Drop this into a Claude Code project and get a strategic advisor who pushes back.

---

## What This Does

Replicates the experience of a rigorous strategy session — the kind where your assumptions get stress-tested, your framing gets challenged, and you leave with structured outputs instead of just a good conversation.

Claude will:
- Ask probing questions through a structured discovery arc
- Challenge weak assumptions before validating anything
- Reframe the offering when it sees a better commercial angle
- Produce crisp artifacts at natural checkpoints
- Force sequencing discipline (prove before you build)

---

## Setup

### 1. Install Claude CLI (Claude Code)
```bash
npm install -g @anthropic-ai/claude-code
```

### 2. Create a project directory
```bash
mkdir my-offering-discovery
cd my-offering-discovery
```

### 3. Copy this folder in
Place `CLAUDE.md` in the root. Place the `/commands` folder in the root.

```
my-offering-discovery/
├── CLAUDE.md
└── commands/
    ├── reframe.md
    ├── brief.md
    ├── steelman-and-kill.md
    ├── sequence.md
    ├── buyer.md
    └── commercial.md
```

### 4. Start a session
```bash
claude
```

Claude will load `CLAUDE.md` automatically and open in advisor mode.

---

## Slash Commands

Use these at any point in the conversation to trigger a structured output:

| Command | What it produces |
|---|---|
| `/reframe` | Strategic reframe of how the offering is currently framed |
| `/brief` | Full opportunity brief (1-pager with open questions flagged) |
| `/steelman-and-kill` | Steel man + 3 kill shots + verdict on readiness |
| `/sequence` | Build sequencing: Approach A bridge vs. Approach B product |
| `/buyer` | Buyer profile, GTM motion, competitive displacement |
| `/commercial` | Commercial model, pricing, unit economics, board-level argument |

To use a command, just type it in the conversation:
```
/brief
```
or
```
/sequence
```

---

## Recommended Session Flow

**First session (60-90 min):**
1. Open cold — let Claude ask the trigger question
2. Work through the problem naturally for 20-30 turns
3. Use `/reframe` when you feel the framing is getting clearer
4. Use `/sequence` to pressure-test what to build first
5. Close with `/brief` to capture what's been decided and what's open

**Second session:**
1. Paste the brief from session 1 as context
2. Use `/buyer` and `/commercial` to stress-test the go-to-market
3. Use `/steelman-and-kill` before any resource commitment

---

## How to Start

Paste your context and just start:

> "I'm thinking about building [X] for [Y customers]. The problem I've observed is [Z]."

Or start cold and let Claude lead:

> "I have a rough idea for a new offering but I haven't structured it yet."

Claude will take it from there.

---

## Tips

- **Don't over-explain upfront.** Let Claude pull the insight out through questions.
- **Push back when challenged.** The friction is the point — if you can defend it, it's stronger.
- **Use `/brief` early**, even with open questions flagged. Seeing the gaps is useful.
- **Save the brief output** from each session. It's your decision log.
- **Bring a real customer conversation** if you have one — Claude is sharper with specific evidence.

---

## Designed For

Software executives (CPO, CEO, GM, VP Product) working on:
- New product offerings in existing platforms
- AI/automation features being productized
- Cross-industry expansion plays
- Platform extensions and ecosystem offerings
- Services-to-software transitions
