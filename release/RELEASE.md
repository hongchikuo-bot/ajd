# AJD v0.5.0 Release Announcement 🚀

## What You Get

AJD is your **universal AI agent job dashboard** — deploy in one command, monitor across projects, detect services automatically, and heartbeat from any language/framework.

### Quick Start

```bash
curl -fsSL https://raw.githubusercontent.com/<USER>/<REPO>/main/install.sh | bash
```

That's it! After installation:

1. The dashboard starts on port 5080 (or your configured port)
2. `AGENTS.md` is created with agent setup instructions
3. Setup commands are printed — copy and paste to your agent

### Why AJD Matters

- 🎯 **Universal**: Works with Hermes, Claude, Cursor, or manual config
- 🔌 **Plug-and-play**: Auto-detects cron systems and services
- 💓 **Heartbeat-driven**: Know when jobs complete without relying on broken promises
- 🔒 **Secure**: Read-only access, local execution only

### System Compatibility

| Feature | Support |
|---------|---------|
| Scheduling | cron, launchd, systemd, Hermes |
| Service Detect | Port, HTTP health, Docker |
| Heartbeat | Pure HTTP POST (any language) |
| Agent Frameworks | Hermes, Claude, Cursor, or manual |

### Screenshots

See the attached images for:
- Desktop dashboard view
- Mobile responsive layout
- Live heartbeat monitoring

---

## Installation Walkthrough

```bash
# Step 1: Install AJD
curl -fsSL https://raw.githubusercontent.com/<USER>/<REPO>/main/install.sh | bash

# Step 2: Review AGENTS.md in your installation directory
cat ~/.ajd/AGENTS.md

# Step 3: Run setup commands from your agent (or manually)
```

If no agent is detected, follow `SETUP.md` for manual configuration.

---

## Heartbeat Example

The heartbeat system shows how simple it is to report job completion:

```bash
curl -X POST http://localhost:5080/api/heartbeat \
     -H 'Content-Type: application/json' \
     -d '{
       "job": "youtube upload",
       "status": "ok",
       "note": "Video uploaded: 12.3MB"
     }'
```

This format is **language-agnostic** — Python, Node.js, bash scripts, etc. all use the same structure.

---

## Security First

AJD follows these principles:

- ✅ **Read-only**: Agents never modify user projects
- ✅ **Local-only**: Everything stays on your machine
- ✅ **Transparent**: No black-box uploads

---

## Need Help?

- 📖 [Documentation](README.md) - Full English docs
- 📖 [中文文檔](README-zh.md) - Chinese documentation
- 🔧 [SETUP.md](SETUP.md) - Manual setup guide
- 🤖 [AGENTS.md](AGENTS.md) - Agent-specific instructions

---

## Contributing

AJD is open source (MIT license). Contributions welcome! See the codebase for implementation details.

---

## Acknowledgments

Built with ❤️ by the AJD team. Special thanks to Hermes and the agent community for inspiring this project.
