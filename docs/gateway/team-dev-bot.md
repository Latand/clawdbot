# Team Development Bot Setup

Guide for setting up a Clawdbot instance as a team development assistant — monitoring errors, helping with bugs, managing GitHub issues/PRs, and answering questions in a team Telegram group.

## Overview

This setup creates a bot that:
- Operates **only** in a specific team group (no DMs, no other groups)
- Responds when **@mentioned** (sees all messages for context)
- Has **elevated permissions** restricted to specific users
- Runs scheduled tasks (error analysis, reports)
- Integrates with project skills

## Prerequisites

- Linux server with Node.js 22+
- Telegram account to create the bot
- Project workspace with `.claude/` directory

## Step 1: Create Telegram Bot

1. Message [@BotFather](https://t.me/BotFather) with `/newbot`
2. Choose a name and username (e.g., `MyProject Dev Bot`, `@myproject_dev_bot`)
3. Save the bot token
4. Configure bot settings:
   ```
   /setjoingroups → Enable
   /setprivacy → Disable (bot sees all group messages)
   ```

## Step 2: Install Clawdbot from Git

Install from source to enable code customizations:

```bash
curl -fsSL https://clawd.bot/install.sh | bash -s -- --install-method git --no-onboard
```

This clones to `~/clawdbot`. Build with:
```bash
cd ~/clawdbot && pnpm install && pnpm build
```

## Step 3: Get IDs

### Your Telegram User ID
Message [@userinfobot](https://t.me/userinfobot) — it replies with your ID.

### Group ID
1. Add your bot to the team group
2. Send any message in the group
3. Run gateway temporarily to see the ID:
   ```bash
   cd ~/clawdbot && node dist/entry.js gateway
   ```
4. Look for `chatId: -100xxxxxxxxxx` in output
5. Stop with Ctrl+C

## Step 4: Create Configuration

Create `~/.clawdbot/clawdbot.json`:

```json
{
  "telegram": {
    "botToken": "YOUR_BOT_TOKEN",

    "dmPolicy": "disabled",

    "groups": {
      "*": { "enabled": false },
      "-100YOUR_GROUP_ID": {
        "enabled": true,
        "requireMention": true,
        "allowFrom": ["YOUR_USER_ID", "*"]
      }
    },

    "historyLimit": 50,
    "replyToMode": "first"
  },

  "agents": {
    "list": [{
      "id": "main",
      "workspace": "/path/to/your/project",
      "thinking": "high",
      "groupChat": {
        "historyLimit": 50,
        "mentionPatterns": [
          "@?yourbot",
          "@?yourbot_dev_bot"
        ]
      }
    }]
  },

  "commands": {
    "native": true,
    "text": true
  },

  "tools": {
    "elevated": {
      "enabled": true,
      "allowFrom": {
        "telegram": ["YOUR_USER_ID", "TEAMMATE_USER_ID"]
      }
    }
  },

  "gateway": {
    "port": 18789,
    "mode": "local"
  }
}
```

### Configuration Notes

| Setting | Purpose |
|---------|---------|
| `dmPolicy: "disabled"` | No private chats — group only |
| `"*": { "enabled": false }` | Block all groups except explicitly allowed |
| `requireMention: true` | Bot responds only when @mentioned |
| `allowFrom: ["id", "*"]` | Who can trigger the bot (`*` = everyone in group) |
| `historyLimit: 50` | Messages of context to include |
| `elevated.allowFrom` | Who can run shell commands, file writes, etc. |
| `thinking: "high"` | Extended thinking for complex tasks |

### Per-Topic Configuration (Optional)

For forum-style groups with topics:

```json
"topics": {
  "123": {
    "requireMention": false,
    "systemPrompt": "You are a DevOps assistant focused on deployment and infrastructure."
  },
  "456": {
    "systemPrompt": "Help with code reviews and pull requests."
  }
}
```

## Step 5: Link Project Skills

If your project has skills in `.claude/skills/`:

```bash
cd ~/clawdbot/skills
ln -s /path/to/your/project/.claude/skills/* .
```

Verify with:
```bash
clawdbot skills list
```

## Step 6: Setup Systemd Service

Create `~/.config/systemd/user/clawdbot-gateway.service`:

```ini
[Unit]
Description=Clawdbot Gateway
After=network.target

[Service]
ExecStart=/home/YOUR_USER/.nvm/versions/node/v22.19.0/bin/node /home/YOUR_USER/clawdbot/dist/entry.js gateway --port 18789
Environment=PATH=/home/YOUR_USER/.nvm/versions/node/v22.19.0/bin:/usr/local/bin:/usr/bin:/bin
Environment=HOME=/home/YOUR_USER
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
```

Enable and start:
```bash
systemctl --user daemon-reload
systemctl --user enable --now clawdbot-gateway
```

Check status:
```bash
systemctl --user status clawdbot-gateway
```

## Step 7: Add Scheduled Tasks (Optional)

### Daily Error Analysis

```bash
clawdbot cron add \
  --name "daily-error-analysis" \
  --cron "0 9 * * *" \
  --tz "Europe/Kyiv" \
  --session isolated \
  --thinking high \
  --deliver \
  --provider telegram \
  --to "-100YOUR_GROUP_ID:TOPIC_ID" \
  --message "Analyze error logs from the last 24 hours. Check application logs, identify patterns, and suggest fixes. Use the error-log-investigator skill if available."
```

### Weekly Summary

```bash
clawdbot cron add \
  --name "weekly-summary" \
  --cron "0 10 * * 1" \
  --tz "Europe/Kyiv" \
  --session isolated \
  --deliver \
  --provider telegram \
  --to "-100YOUR_GROUP_ID" \
  --message "Generate a weekly development summary: open PRs, recent merges, outstanding issues, and blockers."
```

Manage cron jobs:
```bash
clawdbot cron list
clawdbot cron run daily-error-analysis  # manual trigger
clawdbot cron remove daily-error-analysis
```

## Useful Commands

```bash
# View logs
clawdbot logs --follow

# Check health
clawdbot health

# Restart after config changes
systemctl --user restart clawdbot-gateway

# Rebuild after code changes
cd ~/clawdbot && pnpm build && systemctl --user restart clawdbot-gateway
```

## Telegram Bot Commands

In chat with your bot:
- `/new` — Start new session
- `/reset` — Reset current session
- `/model` — Show/change model
- `/think` — Set thinking level
- `/status` — Show status
- `/stop` — Stop current generation

## Troubleshooting

### Bot doesn't respond
1. Check privacy mode is disabled in BotFather
2. Verify group ID in config matches actual group
3. Check logs: `clawdbot logs --follow`

### Permission denied errors
Add user ID to `elevated.allowFrom.telegram` array.

### Gateway won't start
Check Node.js path in systemd service matches your installation:
```bash
which node  # verify path
```

### History not working
Bot only stores messages in memory — history resets on gateway restart.

## Security Notes

- Keep `clawdbot.json` permissions restricted: `chmod 600 ~/.clawdbot/clawdbot.json`
- Bot token in config is sensitive — don't commit to git
- `elevated.allowFrom` controls who can execute potentially dangerous commands
- Consider using topics to separate sensitive operations
