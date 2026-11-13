# AJD v0.5.0 Release Notes

**Released:** 2026-11-11  
**Version:** 0.5.0 (Stable)  
**License:** MIT  

---

## What's New in v0.5.0

AJD (AI agents job dashboard) is a **universal, one-command deployment tool** for monitoring and managing AI agent jobs across multiple projects and scheduling systems.

### Key Features

- 🚀 **One-command installation**: `curl -fsSL <raw_url>/install.sh | bash`
- 🔌 **Universal adapter layer**: Supports cron, launchd, systemd timers, and Hermes cron as scheduling sources
- 💓 **Heartbeat monitoring**: Simple HTTP POST for any language/framework to report job status
- 🛠️ **Service discovery**: Detects services via port checks, HTTP health endpoints, or Docker containers
- 🤖 **Agent-agnostic setup**: Works with Hermes, Claude, Cursor, or manual configuration

### Why AJD?

AJD is not just for Hermes users. It's designed to be **generic and portable** to other agent platforms. The system doesn't assume you're using a specific agent framework — it adapts to whatever you already have.

### System Compatibility

- **Scheduling Sources**:
  - cron (crontab)
  - launchd (macOS)
  - systemd timers (Linux)
  - Hermes cron

- **Service Monitoring**:
  - Port-based checks
  - HTTP health endpoints
  - Docker container status

- **Heartbeat Format**: Pure HTTP POST (language-agnostic):
  ```bash
  curl -X POST http://localhost:5080/api/heartbeat \
       -H 'Content-Type: application/json' \
       -d '{"job":"my daily report","status":"ok","note":"3.2MB"}'
  ```

### Installation

```bash
curl -fsSL https://raw.githubusercontent.com/<user>/<repo>/main/install.sh | bash
```

After installation, AJD will:
1. Start the dashboard service on port 5080 (configurable)
2. Create `AGENTS.md` in your installation directory
3. Print setup instructions for your agent to call

If no agent is detected, a manual setup guide (`SETUP.md`) is provided instead.

### Security & Privacy

- **Read-only access**: Agents only read project paths — no modifications to user data
- **Local execution**: Everything runs locally — no uploads to external servers
- **Clean separation**: Your personal data stays in your own files

---

## Technical Details

### API Endpoints

- `/` - Dashboard home
- `/api/state` - System status and job summary
- `/api/schedulers` - List available scheduling adapters
- `/api/services` - List detected services
- `/api/heartbeat` - Submit job heartbeat (POST)
- `/api/project/<name>` - Project-specific operations
- And more...

### Architecture

```
ajd/
├── app/                    # Core Flask application
│   ├── app.py             # Main entry point
│   ├── harvest.py         # Job harvesting logic
│   └── adapters/          # Adapter implementations
├── install.sh             # One-command installer
├── AGENTS.md              # Instructions for agents
├── SETUP.md               # Manual setup guide
├── README.md              # English documentation
├── README-zh.md           # Chinese documentation
└── projects.example.json  # Example project configuration
```

### Release Assets

- `ajd-v0.5.0.tar.gz` - Clean archive (no git history, no personal data)
- Screenshots: desktop and mobile dashboard views included

---

## Known Limitations

- OAuth token for GitHub requires `workflow` scope to push CI workflows
- Windows support planned for future releases (macOS/Linux first)
- No external API gateway — leverages user's existing agent instead

---

## Support & Documentation

- **Main README**: English documentation
- **中文文檔**: [README-zh.md](README-zh.md)
- **Developer Notes**: Technical implementation details in the codebase

---

## Changelog

### v0.5.0 (2026-11-11)
- ✅ Completed Phase 0-5 of scope
- ✅ Full validation suite passed
- ✅ Clean install test verified
- ✅ Adapter layer tested and working
- ✅ Privacy scan clean (no personal data leaks)
- ⚠️ CI workflow pending manual upload due to GitHub token scope

---

## License

MIT License — feel free to use, modify, and distribute.
