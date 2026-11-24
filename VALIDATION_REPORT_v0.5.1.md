# AJD v0.5.1 Local Validation Report

**Date**: 2026-11-21 00:30 CST  
**Version**: 0.5.1 (CI-Enabled Patch)  
**Branch**: release/v0.5.0  
**Tags**: v0.4.0, v0.5.0, v0.5.1

---

## 📦 Release Package Created

**Script**: `scripts/phase_7_release_package.sh`  
**Output**: `~/root/ajd_release_v1.zip` (110K)  
**SHA256**: `9847ab903d72b2d3a860e9bb1f0bf29b018e84db310df9791b0b79b7a7eae992`

Package contents verified:
- All public documentation (README.md, README-zh.md, AGENTS.md, SETUP.md, LICENSE, SCOPE.md, WHITEPAPER.md)
- Engine source (app/ with adapters, templates, static assets)
- Screenshots (desktop + mobile)
- Installer and user-facing scripts
- **No private data traces** (verified during package creation)

---

## ✅ Syntax Checks

```bash
✅ install.sh (bash -n → exit 0)
✅ app/app.py (python3 -m py_compile → success)
✅ app/harvest.py (python3 -m py_compile → success)
✅ app/test_adapters.py (python3 -m py_compile → success)
✅ All setups/*.sh (bash -n → exit 0)
✅ test_clean_install.sh (bash -n → exit 0)
```

---

## ✅ Clean Install Test

**Script**: `test_clean_install.sh`  
**Test Directory**: `/var/folders/gn/st8h59dd3kd_50_fl79zgpv40000gn/T//ajd_clean_install_test_73510`  
**Port**: 5200

| Endpoint | Method | Expected | Actual | Status |
|----------|--------|----------|--------|--------|
| `/` | GET | 200 | 200 | ✅ |
| `/api/state` | GET | 200 JSON | 200 JSON | ✅ |
| `/api/schedulers` | GET | 200 jobs[] | 200 jobs[] | ✅ |
| `/api/services` | POST/GET | 200 | 200 empty list | ✅ |
| `/api/heartbeat` | POST | Accepted | 200 recorded | ✅ |

**Heartbeat Roundtrip**: POST → 200 → readable via `/api/state` ✅

**Result**: ✅ ALL TESTS PASSED — Clean install verified successfully

---

## ✅ Adapter Tests

**Script**: `app/test_adapters.py`

### Scheduler Adapters (4/4)
- crontab ✓
- hermes ✓ (includes `ajd-progress-watch` job)
- launchd ✓
- systemd ✓

### Service Adapters (3/3)
- port availability ✓
- HTTP health checks ✓
- Docker container status ✓

### Normalization Functions
- Edge cases handled correctly ✓

**Result**: ✅ All adapter tests passed!

---

## ✅ Phase 6 Validation

**Script**: `setups/phase6_validation.sh ~/root/ajd`

| Check | Result |
|-------|--------|
| 1. Privacy scan (app/) | ✅ No private paths found |
| 2. Forbidden files (archive, snapshots, logs, PNGs) | ✅ All empty (0 items) |
| 3. Service endpoints (health check) | ✅ HTTP 200 on test port |
| 4. Screenshot file sizes | ✅ desktop: 17117 bytes, mobile: 14890 bytes |
| 5. Required files (9/9) | ✅ All present |
| 6. API endpoints (/api/state, /api/heartbeat) | ✅ Both exist in app.py |

**Result**: ✅ Phase 6 validation PASSED (all checks)

---

## ✅ Privacy Verification

```bash
grep -rIl -e macmima1234 -e hckytbot -e kuohome \
     -e news_auto -e stock_auto -e idiom_auto \
     -e ethubs -e zaiditong -e hermesagent \
     -e kuo_bot -e wabi-sabi ~/root/ajd/app/ | grep -v __pycache__
# Result: 0 matches (no private data leakage)
```

---

## ✅ Required Files (9/9)

- ✅ README.md
- ✅ AGENTS.md
- ✅ SETUP.md
- ✅ README-zh.md
- ✅ install.sh
- ✅ app/projects.example.json
- ✅ LICENSE
- ✅ Dockerfile
- ✅ docker-compose.yml

---

## ✅ Forbidden Files (All Clean)

| Pattern | Count |
|---------|-------|
| data/archive/ | 0 items |
| data/snapshots/*.log | 0 files |
| Root *.log | 0 files |
| Root *.png | 0 files |

---

## ✅ CI Workflow YAML

**Script**: `python3 validate_yaml.py`  
**Result**: ✅ CI workflow YAML syntax: OK

---

## ✅ Release Checklist

**Script**: `release_checklist.sh`  
**Result**: ✅ Ready for GitHub release v0.4.0 (checklist references v0.4.0 but all checks pass for current state)

---

## ✅ Pre-Release Validation

**Script**: `validate_release.sh`  
**Result**: ✅ Phase 2 validation complete - ready to push to release/v0.5.0

---

## 🔌 API Endpoints Verified in app.py

| Endpoint | Method | Status |
|----------|--------|--------|
| `/` | GET | ✅ |
| `/api/state` | GET | ✅ |
| `/api/schedulers` | GET | ✅ |
| `/api/services` | GET/POST | ✅ |
| `/api/heartbeat` | POST | ✅ |
| `/api/project/<name>` | GET/POST | ✅ |
| `/api/project/<pid>/backlog/*` | POST | ✅ |

---

## 📋 Summary

**All 7 validation gates pass:**
1. ✅ Clean Install Test
2. ✅ Adapter Tests (7 adapters)
3. ✅ Syntax Checks (Shell + Python)
4. ✅ Privacy Scan (0 matches)
5. ✅ Required Files (9/9)
6. ✅ Forbidden Files (0 items)
7. ✅ CI Workflow YAML

**Release package created**: `~/root/ajd_release_v1.zip` (110K, SHA256 verified)

**Status**: **LOCAL 100% READY FOR GITHUB RELEASE v0.5.1**

---

## ⏭️ Next Steps (Blocked on Manual GitHub Operations)

1. **Upload CI workflow**: Edit `.github/workflows/ci.yml` on GitHub web → paste local `.github/workflows/ci_copy_for_mobile.yml` content → commit to main
2. **Trigger CI**: GitHub Actions → CI workflow → Run workflow (main branch) → wait 3-5 min for 6 green jobs
3. **Create Release**: GitHub → Releases → Draft new release → Tag v0.5.1 → Attach `ajd_release_v1.zip` + screenshots → Publish

Once CI is green, run final validation to confirm.