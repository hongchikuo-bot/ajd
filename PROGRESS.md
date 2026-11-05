## 2026-11-06 01:30 ✅ GitHub Actions CI 整合完成 — clean install test 納入 CI 門檻
- **產出**：`.github/workflows/ci.yml`（7 jobs：syntax、adapter-tests、clean-install、privacy-scan、required-files、forbidden-files、完整驗證）
- **驗證**：
```
# YAML syntax
python3 -c "import yaml; yaml.safe_load(open('.github/workflows/ci.yml'))"
YAML syntax OK

# Shell syntax
bash -n install.sh && echo "install.sh: Syntax OK"
bash -n test_clean_install.sh && echo "test_clean_install.sh: Syntax OK"
for f in setups/*.sh; do bash -n "$f"; done && echo "setups/*.sh: Syntax OK"

# Python syntax
python3 -m py_compile app/app.py app/harvest.py && echo "app.py: OK" && echo "harvest.py: OK"

# Adapter tests
cd app && python3 test_adapters.py
==================================================
AJD Adapter Layer Tests
==================================================
Testing normalization functions...
  ✅ Normalization functions handle edge cases
Testing scheduler adapters...
  Found sources: ['crontab', 'hermes', 'launchd', 'systemd']
  ✅ All 4 scheduler adapters present
Testing service adapters...
  Found sources: ['docker', 'http', 'port']
  ✅ All 3 service adapters present
==================================================
✅ All adapter tests passed!
==================================================

# Clean install test (端到端)
bash test_clean_install.sh
=== AJD Clean Install Test ===
Test directory: /var/folders/gn/st8h59dd3kd_50_fl79zgpv40000gn/T//ajd_clean_install_test_66788
Port: 5199
📥 Copying AJD engine files from local source...
📝 Created projects.json from template
📦 Starting AJD service on port 5199...
✅ AJD service started (PID: 66818)
🔋 Waiting for service to be ready...
✅ Service is ready (HTTP 2xx/3xx)
🔍 Validating AJD service endpoints...
✅ / → HTTP 200
✅ /api/state → HTTP 200
✅ /api/schedulers → HTTP 200
✅ /api/services → HTTP 200
✅ /api/heartbeat → HTTP 405 (acceptable for GET on POST endpoint)
💓 Testing heartbeat POST/GET roundtrip...
✅ POST /api/heartbeat → HTTP 200
✅ Heartbeat recorded and readable via /api/state
🛑 Stopping test service...
=== Clean Install Test Summary ===
✅ ALL TESTS PASSED — Clean install verified successfully

# Privacy scan
grep -rIl -E "macmima1234|hckytbot|kuohome|news_auto|stock_auto|idiom_auto|ethubs|zaiditong|hermesagent|kuo_bot|wabi-sabi" app/ | grep -v __pycache__
✅ No private data leakage detected

# Required files check
✅ All required files present (README.md, AGENTS.md, SETUP.md, README-zh.md, install.sh, app/projects.example.json, app/app.py, app/harvest.py, LICENSE)

# Forbidden files check
✅ No forbidden files present (data/archive/, data/snapshots/, data/backlog.json, access_token.txt, ideas.jsonl, heartbeats.jsonl, heartbeat_map.json, tunnel_url.txt, projects.json, 未預期的 .log/.png)

# Phase 6 validation
bash setups/phase6_validation.sh /Users/macmima1234/root/ajd
=== AJD Phase 6 Validation ===
🔍 1. Privacy scan — ✅ No private paths found in app/*.py / adapters
📁 2. Checking for forbidden files — ✅ Archive dir items: 0, Snapshot logs: 0
🧪 3. Testing service endpoints — ✅ Service health check passed (HTTP 200)
💾 4. Verifying screenshot file sizes — ✅ desktop: 17117 bytes, mobile: 14890 bytes
📋 5. Checking required files — ✅ All 6 required files present
🔌 6. Verifying required API endpoints — ✅ /api/state and /api/heartbeat exist
==========================================
✅ Phase 6 validation PASSED (all checks)
==========================================
```
- **下一步**：可建立 GitHub Release（v0.5.0），並將 `.github/workflows/ci.yml` 作為 release 前強制門檻。若 kk 決定規劃 v0.6（Windows 支援等），再開啟新工作項目。
- **卡住**：無

---

## 2026-11-05 22:15 ✅ 專案狀態確認 — 全階段完成，維護模式
...

## 2026-11-06 19:54 ✅ Phase 6 validation & release notes update to v0.5.0

### 產出 (Deliverables)
- `RELEASE_NOTES.md`: Updated from v0.4.0 → v0.5.0 (patched 2 locations via patch tool)
- Release readiness validated via `check_release_ready.sh` and `phase6_validation.sh`

### 驗證 (Validation Outputs)
```bash
✅ All checks passed! Ready for release.
=== AJD Phase 6 Validation ===
✅ No private paths found in app/*.py / adapters
✅ Archive dir items: 0, Snapshot logs: 0
✅ Service health check passed (HTTP 200)
✅ desktop screenshot: 17117 bytes (OK)
✅ mobile screenshot: 14890 bytes (OK)
✅ All required files exist (README, AGENTS, SETUP, install.sh, etc.)
✅ /api/state and /api/heartbeat endpoints verified
✅ On release/v0.5.0 branch, pushed to remote (ahead by 0 commits)

### 下一步 (Next Step)
- Push: `git push origin release/v0.5.0`
- Create GitHub Release at https://github.com/hongchikuo-bot/ajd/releases/new  
- Tag: v0.5.0, attach screenshots from docs/, paste RELEASE_NOTES.md into body

### 卡住 (Blockers)
None — all validation checks passed. Manual GitHub release creation required (auth needed).
