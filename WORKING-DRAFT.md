# OpenClaw in 15 Minutes - Complete Draft

## Chapter 1: What You're Actually Building
**In 15 minutes, you will have:**
- An AI agent running on your computer
- The ability to delegate research, writing, and monitoring
- A system that works while you sleep

**What it looks like:**
You send a message from your phone. An hour later, your agent sends a summary of what happened in your market, drafted content, and scheduled your week's networking.

**What you need:**
- A computer (Mac, PC, even a $5 cloud server)
- Basic comfort with terminal/command line
- 15 minutes of focus

**What you DON'T need:**
- Coding skills
- API keys
- Expensive subscriptions
- Cloud infrastructure

**The architecture:**
One central "gateway" runs on your machine. Agents connect through it. They can use skills (web search, browser automation, file management) to do work.

**The cost:**
Free. OpenClaw is open source. You pay only for your electricity (Mac Mini: ~$1/month).

---

## Chapter 2: Prerequisites Check
**Your machine:**
- macOS 11+, Linux, or Windows (WSL)
- 4GB RAM minimum
- Internet connection

**Your accounts:**
- GitHub account (free)
- Telegram account (free)
- Terminal access

**Your comfort level:**
- Can open Terminal/Command Prompt
- Can copy/paste commands
- Understand basic file paths

**If you're missing any of these:**
- GitHub: github.com/join (takes 2 minutes)
- Telegram: Download app, sign up with phone number

---

## Chapter 3: The 5-Minute Install
**Step 1: Open Terminal**
- Mac: Press Cmd+Space, type "Terminal", hit Enter
- Linux: Ctrl+Alt+T
- Windows: Open WSL

**Step 2: Run the install command**
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

This downloads and installs OpenClaw. Takes 1-2 minutes.

**Step 3: Start the gateway**
```bash
openclaw start
```

You should see: "Gateway started successfully"

**Step 4: Connect Telegram**
```bash
openclaw onboard
```

This generates a QR code. Scan it with Telegram (Settings → Devices → Scan QR).

**Step 5: Test**
Send "hi" in Telegram to your new bot.

Response time: Within 5 seconds.

---

## Chapter 4: Your First Agent
**What just happened:**
You now have an AI agent connected to Telegram. It can receive messages, run commands, and respond.

**The file structure:**
```
~/.openclaw/workspace/
├── SOUL.md          # Your agent's personality
├── AGENTS.md        # Behaviors and rules
├── MEMORY.md        # Long-term memory
├── HEARTBEAT.md     # Self-monitoring
└── memory/          # Daily conversation logs
```

**Customize your agent:**

Edit `SOUL.md`:
```markdown
# SOUL.md

You're my productivity assistant. Helpful, concise, no filler.

When I ask for research:
1. Search multiple sources
2. Summarize key findings
3. Cite sources

When I ask for content:
1. Draft in my voice
2. Keep it conversational
3. Suggest headlines
```

**Test the personality:**
Message: "Research the best CRMs for small business"

You should get structured output with sources, not generic advice.

---

## Chapter 5: Adding Your First Skill
**What are skills?**
Pre-built capabilities: web search, browser automation, file reading, image analysis.

**Install web search:**
```bash
clawhub install web-search
```

**Test it:**
Message: "Search for networking events in Orlando this week"

Result: Actual events with dates, links, descriptions.

**Install browser automation:**
```bash
clawhub install playwright
```

**Test it:**
Message: "Go to example.com and tell me the headline"

Result: Agent browses the site, extracts text.

**Other essential skills:**
- `clawhub install gog` — Google Workspace
- `clawhub install notion` — Notion integration
- `clawhub install x-api` — Twitter/X monitoring

---

## Chapter 6: The Daily Workflow
**Morning routine (2 minutes):**
1. Open Telegram
2. Message: "Morning briefing"
3. Agent checks calendar, emails, news
4. Returns summary + today's priorities

**Throughout the day:**
- "Research [topic]" → Gets structured intel
- "Draft a post about [subject]" → Gets content
- "Remind me to [task] at [time]" → Sets reminder

**Evening routine (2 minutes):**
1. Message: "End of day summary"
2. Agent reviews what you discussed
3. Updates memory files
4. Suggests tomorrow's focus

**The pattern:**
You delegate. Agent executes. You review. Agent learns.

---

## Chapter 7: Troubleshooting Common Issues
**"Gateway not running"**
Fix: `openclaw start`

**"Bot not responding"**
Check: Is Telegram connected? Run `openclaw onboard` again.

**"Skill install failed"**
Common fix: `pip3 install --upgrade openclaw`

**"Memory seems lost"**
Expected: Each session starts fresh. Important info should be in MEMORY.md.

**"Search returned no results"**
Check: Is web-search skill installed? Run `clawhub list` to verify.

**Getting help:**
- Discord: discord.com/invite/clawd
- Docs: docs.openclaw.ai

---

## Chapter 8: Scaling Up
**Add more agents:**
Create sub-agents for specific tasks:
```bash
mkdir -p ~/.openclaw/workspace/agents/researcher
```

Give each agent its own:
- `SOUL.md` (specialized personality)
- `memory/` directory
- Specific skills

**Set up cron jobs:**
Automate daily/weekly tasks:
```bash
# Daily at 7 AM
0 7 * * * openclaw run --task "morning-briefing"
```

**Use sub-agents for parallel work:**
Message main agent: "Research 3 competitors in [market]"
Main agent spawns sub-agents for parallel research.

**Add browser profiles:**
For sites requiring login:
- Install Chrome extension
- Connect from active tab
- Agent can now access authenticated sites

---

## Chapter 9: Real Use Cases
**Use Case 1: Business Acquisition Monitoring**
- Daily cron checks BizBuySell, LoopNet
- New listings matching criteria → Alert via Telegram
- Research on target companies → Background summary

**Use Case 2: Content Creation Pipeline**
- Morning: Agent researches trending topics
- Midday: Drafts social posts in your voice
- Evening: Reviews, edits, schedules via Publer

**Use Case 3: Networking Intelligence**
- Before events: Researches attendees
- After events: Logs contacts, next actions
- Follow-ups: Automated reminders

**Use Case 4: Market Research**
- Tracks competitors (X posts, blog updates)
- Summarizes industry news
- Alerts on opportunities/threats

---

## Chapter 10: Next Steps
**Join the community:**
- Discord: discord.com/invite/clawd
- GitHub: github.com/openclaw

**Advanced topics:**
- Building custom skills
- Multi-agent orchestration
- Browser automation at scale
- Memory management strategies

**Keep iterating:**
Your first agent won't be perfect. That's expected. Use it daily. Refine your prompts. Add skills as needed.

**The goal:**
An agent team that knows your preferences, anticipates your needs, and works constantly in the background.

---

## Quick Reference: Essential Commands

| Command | Purpose |
|---------|---------|
| `openclaw start` | Start the gateway |
| `openclaw stop` | Stop the gateway |
| `openclaw status` | Check if running |
| `openclaw onboard` | Connect Telegram |
| `clawhub install [skill]` | Add capability |
| `clawhub list` | See installed skills |

---

**You've built an AI agent team.**

Use it.

---

*Guide Version 1.0*
*March 2026*