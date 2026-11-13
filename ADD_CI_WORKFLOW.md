# Add CI Workflow via GitHub Web UI

Due to GitHub OAuth token scope limitations, the CI workflow file (`.github/workflows/ci.yml`) cannot be pushed via CLI. It must be added manually through the GitHub web interface.

## Steps to Add CI Workflow

### 1. Navigate to the Repository
Open: https://github.com/hongchikuo-bot/ajd

### 2. Create the Workflow Directory Structure
1. Click **Add file** → **Create new file**
2. In the file path field, type: `.github/workflows/ci.yml`
   - This will create the `.github/workflows/` directory automatically

### 3. Paste the Workflow Content
Copy and paste the following content into the editor:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

jobs:
  syntax:
    name: Syntax Checks
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - name: Shell syntax (install.sh)
        run: bash -n install.sh
      - name: Python syntax (app/)
        run: |
          python -m compileall -q app
      - name: Shell syntax (setups/)
        run: |
          for f in setups/*.sh; do bash -n "$f"; done
      - name: Shell syntax (test_clean_install.sh)
        run: bash -n test_clean_install.sh

  adapter-tests:
    name: Adapter Tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - name: Install deps
        run: pip install -r app/requirements.txt
      - name: Run adapter tests
        run: |
          cd app && python3 test_adapters.py

  clean-install:
    name: Clean Install Test
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - name: Run clean install test
        env:
          AJD_SOURCE_DIR: ${{ github.workspace }}
        run: |
          chmod +x test_clean_install.sh
          bash test_clean_install.sh

  privacy-scan:
    name: Privacy Scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Scan for private data
        run: |
          # Check for any private paths/names that should not be in the repo
          PRIVATE_PATTERNS="macmima1234|hckytbot|kuohome|news_auto|stock_auto|idiom_auto|ethubs|zaiditong|hermesagent|kuo_bot|wabi-sabi"
          if grep -rIl -E "$PRIVATE_PATTERNS" app/ | grep -v __pycache__; then
            echo "❌ Private data found in app/"
            exit 1
          fi
          echo "✅ No private data leakage detected"

  required-files:
    name: Required Files Check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Verify required files exist
        run: |
          REQUIRED_FILES=(
            "README.md"
            "AGENTS.md"
            "SETUP.md"
            "README-zh.md"
            "install.sh"
            "app/projects.example.json"
            "app/app.py"
            "app/harvest.py"
            "LICENSE"
          )
          for f in "${REQUIRED_FILES[@]}"; do
            if [ ! -f "$f" ]; then
              echo "❌ Missing required file: $f"
              exit 1
            fi
          done
          echo "✅ All required files present"

  forbidden-files:
    name: Forbidden Files Check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Check forbidden files/dirs are absent
        run: |
          # These should NOT exist in the release
          FORBIDDEN=(
            "data/archive"
            "data/snapshots"
            "data/backlog.json"
            "access_token.txt"
            "ideas.jsonl"
            "heartbeats.jsonl"
            "heartbeat_map.json"
            "tunnel_url.txt"
            "projects.json"
          )
          for f in "${FORBIDDEN[@]}"; do
            if [ -e "$f" ]; then
              echo "❌ Forbidden file/dir exists: $f"
              exit 1
            fi
          done
          # Check for unexpected log files in root/data (not in app/static/, venv/, logs/, test_clean_install/)
          UNEXPECTED_LOGS=$(find . -name "*.log" | grep -v __pycache__ | grep -v ".github" | grep -v "venv/" | grep -v "logs/" | grep -v "test_clean_install/" | grep -v "data/logs/" || true)
          if [ -n "$UNEXPECTED_LOGS" ]; then
            echo "❌ Unexpected log files found:"
            echo "$UNEXPECTED_LOGS"
            exit 1
          fi
          # Check for unexpected PNG files (not in app/static/, docs/screenshots/, venv/, test_clean_install/)
          UNEXPECTED_PNGS=$(find . -name "*.png" | grep -v __pycache__ | grep -v ".github" | grep -v "venv/" | grep -v "app/static/" | grep -v "docs/" | grep -v "test_clean_install/" || true)
          if [ -n "$UNEXPECTED_PNGS" ]; then
            echo "❌ Unexpected PNG files found:"
            echo "$UNEXPECTED_PNGS"
            exit 1
          fi
          echo "✅ No forbidden files present"
```

### 4. Commit the File
1. Click **Commit changes...** (green button)
2. Commit message: `Add CI workflow (.github/workflows/ci.yml)`
3. Select **Commit directly to the main branch**
4. Click **Commit changes**

### 5. Verify the Workflow Runs
1. Go to the **Actions** tab in the repository
2. You should see the "CI" workflow
3. It will run automatically on the next push, or you can click **Run workflow** → **Run workflow** to trigger it manually

### 6. Verify All Jobs Pass
The workflow has 6 jobs that should all pass:
- ✅ Syntax Checks
- ✅ Adapter Tests
- ✅ Clean Install Test
- ✅ Privacy Scan
- ✅ Required Files Check
- ✅ Forbidden Files Check

## Troubleshooting

If any job fails:
1. Check the job logs for details
2. Common issues:
   - Missing dependencies in `app/requirements.txt`
   - Test files not present in the repo
   - Private data patterns detected (should not happen in clean repo)

## After Workflow is Added

Once the CI workflow is added and passing:
1. The release v0.5.1 will have CI verification
2. Future pushes to main will automatically run CI
3. Pull requests will be validated before merge

---

**File location in clean repo:** `/Users/macmima1234/ajd-clean-repo/.github/workflows/ci.yml`
**GitHub web UI:** https://github.com/hongchikuo-bot/ajd/new/main/.github/workflows