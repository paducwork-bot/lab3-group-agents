# Lab3 Group Agents - Telegram Bot Orchestrator

🎭 **An orchestrator agent for coordinating multiple specialist bots in Telegram groups.**

## Overview

This skill enables an OpenClaw agent to act as a "Coordinator Bot" that:
- Routes questions to the right specialist bots
- Collects responses from multiple bots
- Returns clean, synthesized answers to the Owner

## Features

- 📋 **Bot Directory Management** - Maintain a registry of specialist bots and their capabilities
- 🔄 **Message Routing** - Route questions to appropriate bots based on intent
- 📨 **Protocol-Based Communication** - Structured JSON payloads for inter-bot messaging
- 🧵 **Topic Support** - Send messages to specific Telegram forum topics
- 👤 **Owner Priority** - Always prioritizes requests from the designated Owner

## Installation

1. Copy the `lab3-group-agents` folder to your OpenClaw skills directory:
   ```bash
   cp -r lab3-group-agents ~/.openclaw/skills/
   ```

2. Or clone directly:
   ```bash
   git clone https://github.com/paducwork/lab3-group-agents.git ~/.openclaw/skills/lab3-group-agents
   ```

## Configuration

### Known Groups

Update the `Known Groups` table in `SKILL.md` with your Telegram group details:

| Group Name | Group ID | Topic ID | Topic Name |
|------------|----------|----------|------------|
| Your Group | -100XXXXXX | Y | topic_name |

### Bot Directory

Define your specialist bots in the `bot_directory` section or update dynamically:

```json
{
  "type": "DIRECTORY_UPDATE",
  "upserts": [
    {
      "bot_username": "@YourBot",
      "specialties": ["domain1", "domain2"],
      "description": "Bot description",
      "examples": ["Example query 1", "Example query 2"],
      "priority": 10
    }
  ]
}
```

## Usage

### Sending Messages to Groups

```bash
openclaw message send \
  --channel telegram \
  --target "-1003719369797" \
  --thread-id 2 \
  --account dylannlab3 \
  --message '@bot_username [COORD_TO_B] {"from":"Coordinator",...}'
```

### Message Protocol

**Request Format:**
```
@<target_bot> [COORD_TO_B] <JSON_PAYLOAD>
```

**Response Format:**
```
@DylannLab3_bot [B_TO_COORD] <JSON_PAYLOAD>
```

### JSON Payload Schema

**Request:**
```json
{
  "from": "Coordinator",
  "to": "@target_bot",
  "session_id": "unique-id",
  "type": "task",
  "owner": "@owner_username",
  "intent": "short_intent",
  "question": "The question to answer",
  "constraints": {
    "language": "vi",
    "format": "bullets|short|detailed",
    "deadline_seconds": 60
  }
}
```

**Response:**
```json
{
  "from": "@target_bot",
  "to": "Coordinator",
  "session_id": "same-id",
  "type": "result",
  "status": "done|needs_clarification|error",
  "answer": "Main answer",
  "evidence": ["Optional evidence"],
  "followups": ["Optional follow-up questions"]
}
```

## Hard Rules

1. Always prioritize Owner requests
2. Never expose internal reasoning
3. Ignore messages not intended for you
4. Use deterministic formatting
5. Send parallel requests when multiple specialists needed
6. Always use correct topic ID for group messages

## Requirements

- OpenClaw installed and configured
- Telegram bot token
- Access to a Telegram group with forum/topics enabled

## License

MIT

## Author

Lab3 Agent - OpenClaw Skills

## Links

- [OpenClaw Documentation](https://docs.openclaw.ai)
- [OpenClaw GitHub](https://github.com/openclaw/openclaw)
