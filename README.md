# X Outreach Agent

Autonomous lead discovery, multi-channel outreach, and negotiation agent for Daydreams/Lucid.

## Quick Start

### 1. Set up environment

```bash
cp .env.example .env
# Fill in your API keys
```

### 2. Deploy webhook adapter

```bash
cd webhook-adapter
npm install
npm start
# → Listening on http://localhost:3000
```

Or with Docker:

```bash
cd webhook-adapter
docker build -t x-outreach-webhook .
docker run -p 3000:3000 --env-file ../.env x-outreach-webhook
```

### 3. Bootstrap the agent

Send this payload to your agent:

```json
{
  "action": "x_outreach_bootstrap",
  "input": {
    "agentmail": {
      "apiKey": "YOUR_AGENTMAIL_KEY",
      "webhook": {
        "url": "https://your-public-domain/webhooks/agentmail"
      }
    },
    "openclaw": {
      "baseUrl": "https://your-vps:18789",
      "token": "YOUR_HOOK_TOKEN"
    },
    "x": {
      "bearerToken": "YOUR_X_BEARER_TOKEN",
      "userAccessToken": "YOUR_X_USER_TOKEN"
    },
    "campaign": {
      "name": "Creator Outreach",
      "topics": ["(crypto OR blockchain)", "(creator OR collab)"],
      "antiTopics": ["airdrop", "giveaway"],
      "creatorSignals": ["DMs open", "collab"],
      "offerMenu": [{
        "key": "thread_basic",
        "deliverables": ["1 thread", "1 follow-up"],
        "baselineUsd": 500
      }],
      "guardrails": {
        "maxUsdPerDeal": 2000,
        "escalation": {
          "aboveMaxPct": 20
        }
      }
    }
  }
}
```

### 4. Run discovery

```json
{
  "action": "discover_leads",
  "input": { "maxResults": 50 }
}
```

### 5. Execute outreach

```json
{
  "action": "plan_outreach",
  "input": { "leads": [...] }
}
```

```json
{
  "action": "send_outreach", 
  "input": { "planned": [...] }
}
```

## Entrypoints

| Entrypoint | Purpose |
|------------|---------|
| `x_outreach_bootstrap` | One-shot setup (inbox, webhook, credentials) |
| `discover_leads` | Search X for leads, score and dedupe |
| `plan_outreach` | Route leads to channels (DM/email/reply) |
| `send_outreach` | Execute outreach with caps and jitter |
| `ingest_replies_x` | Poll X DM events for replies |
| `agentmail_ingest_event` | Handle email webhook payloads |
| `decide_next` | Deterministic negotiation ladder |
| `agentmail_send_reply` | Send negotiation reply via email |

## Architecture

See [skills/SKILL.md](skills/SKILL.md) for full documentation.

## Files

```
x-outreach-agent/
├── .claude-plugin/
│   └── plugin.json           # Skills-market metadata
├── skills/
│   ├── SKILL.md              # Full spec & documentation
│   ├── references/           # API docs, schemas, templates
│   └── scripts/              # TypeScript implementations
├── webhook-adapter/          # Standalone webhook receiver
├── .env.example              # Environment template
└── README.md                 # This file
```

## License

MIT
