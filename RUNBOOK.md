---
title: RUNBOOK.md — CHIRP Personal Fork
tags: [runbook, operations]
vault_link: runbooks/home-kinscoe-projects-public-chirp.md
source_path: /home/kinscoe/Projects/public/chirp/RUNBOOK.md
---

> 📓 Indexed in the PKM knowledge vault at `runbooks/home-kinscoe-projects-public-chirp.md` (symlink → this file).
# RUNBOOK.md — CHIRP Personal Fork

## Metadata

| Field | Value |
|---|---|
| **Owner** | Kevin P. Inscoe |
| **Last Updated** | 2026-06-12 (test results and runner instructions added) |
| **Last Tested** | 2026-06-12 |
| **Expected Duration** | Varies by task |
| **Risk Level** | Low |
| **Repo** | https://github.com/kevinpinscoe/chirp |

---

## Purpose

This runbook covers the development workflow for Kevin's personal CHIRP fork.
It documents environment setup, building from source, installing to
`~/.local/bin`, running tests, adding drivers, and keeping the `personal`
branch in sync with upstream `master`.

---

## When to Use This Runbook

- **Use when:** Setting up the dev environment, building from source, installing to `~/.local/bin`, running tests, adding a new driver, or syncing with upstream.
- **Do NOT use when:** Filing bugs or PRs against the upstream CHIRP project — see the upstream [PR guidelines](.github/pull_request_template.md) instead.

---

## Prerequisites

- [ ] Python 3.10 or later installed (`python3 --version`)
- [ ] `mise` installed (`mise --version`) — see https://mise.jdx.dev/
- [ ] `git` configured with SSH signing (`git config --global gpg.format` returns `ssh`)
- [ ] `wxPython` installed: `sudo dnf install python3-wxpython4`
- [ ] `~/.local/bin` is on your `PATH` (`echo $PATH | grep -q .local/bin && echo ok`)
- [ ] Run `mise install && mise doctor` from the repo root before any commit

---

## Stack

| Component | Details |
|---|---|
| **Language / Runtime** | Python 3.10+ |
| **GUI framework** | wxPython 4.x |
| **Serial comms** | pyserial |
| **Test runner** | pytest 7.1.3 + tox 4.x (installed in `~/.local/share/chirp/venv`) |
| **Style / types** | flake8, mypy |
| **Tool versions** | Managed via `mise.toml` |
| **Credentials / Secrets** | None — no secrets stored in this repo |

---

## Step-by-Step Procedure

### Step 1 — Clone and set up the environment

**Why:** Gets the repo and installs pinned Python via mise.

```bash
git clone git@github.com:kevinpinscoe/chirp.git
cd chirp
git checkout personal
mise install
mise doctor
pip install -r test-requirements.txt
```

**Expected output:** `mise doctor` reports no issues; `pip install` completes without errors.

**If this fails:** Confirm `mise` is active in your shell (`eval "$(mise activate zsh)"`).

---

### Step 2 — Build from source and install to ~/.local/bin

**Why:** Installs the `chirp`, `chirpc`, and `experttune` entry points into
`~/.local/bin` so they are available system-wide without activating a venv.
A venv with `--system-site-packages` is used so the system-installed
`python3-wxpython4` package is visible without duplicating it.

```bash
# 1. Install wxPython from the system package manager (Fedora)
sudo dnf install python3-wxpython4

# 2. Create a venv that can see the system wxPython
python3 -m venv --system-site-packages ~/.local/share/chirp/venv

# 3. Verify wxPython is visible inside the venv
~/.local/share/chirp/venv/bin/python -c "import wx; print(wx.__version__)"

# 4. Install CHIRP as an editable package into the venv
#    (editable means changes in the repo take effect immediately)
~/.local/share/chirp/venv/bin/pip install -e /path/to/chirp

# 5. Symlink the entry points into ~/.local/bin
ln -sf ~/.local/share/chirp/venv/bin/chirp      ~/.local/bin/chirp
ln -sf ~/.local/share/chirp/venv/bin/chirpc     ~/.local/bin/chirpc
ln -sf ~/.local/share/chirp/venv/bin/experttune ~/.local/bin/experttune
```

**Expected output:** Step 3 prints `4.2.2` (or the installed wx version); step 4
ends with `Successfully installed chirp`; step 5 produces no output.

**Verify the install:**

```bash
ls -la ~/.local/bin/chirp*
chirpc --list-radios | head -5
```

**Notes:**
- The venv lives at `~/.local/share/chirp/venv` (outside the repo).
- The install is editable (`-e`), so editing files under `chirp/drivers/` takes
  effect immediately without reinstalling.
- `chirpc` redirects stdout to `~/.chirp/debug.log` when stdin is not a TTY.
  This is normal CHIRP behavior. Run `chirpc` from an interactive terminal for
  visible output, or set `CHIRP_TESTENV=1` to suppress the redirect in scripts.

**If this fails:**
- `No module named wx` inside the venv: confirm `python3-wxpython4` is installed
  and the venv was created with `--system-site-packages`.
- `pip install` errors on `lark` or `yattag`: check internet connectivity;
  both are pure-Python packages with no build dependencies.

---

### Step 3 — Run the test suite

**Why:** Verifies the environment is correct and no existing tests are broken before making changes.

`tox` is installed inside the chirp venv. Use the full path or add the venv's
`bin/` to your PATH before running tox commands.

```bash
TBOX=~/.local/share/chirp/venv/bin/tox

# Style checks: flake8 + mypy across all source files (~36 seconds)
$TBOX -e style

# Unit tests: fast, no hardware needed (~37 seconds)
$TBOX -e unit

# Driver tests — smart mode: only re-runs tests for changed driver modules
# Skips all driver tests if only non-driver files changed (docs, config, etc.)
$TBOX -e fast-driver

# Driver tests — full: runs every test against all 358 test images (~10 minutes)
$TBOX -e driver

# Run a single unit test file
$TBOX -e unit -- tests/unit/test_bitwise.py

# Run driver tests for one specific radio (by module name)
$TBOX -e driver -- -k baofeng_uv5r

# Run driver tests against a single image
CHIRP_TESTIMG="tests/images/Baofeng_UV-5R.img" $TBOX -e driver
```

**Test suites explained:**

| Suite | What it tests | When to run |
|---|---|---|
| `style` | PEP 8 compliance (flake8) and type hints (mypy) | Before every commit |
| `unit` | Core library logic independent of hardware | Before every commit |
| `fast-driver` | Driver correctness against test images — skips unaffected drivers | After changing a driver |
| `driver` | Full driver suite against all 358 test images | Before merging a significant change |

**Expected output:** Each tox environment ends with `OK` and `congratulations :)`.
HTML reports are written to `unit_report.html` and `driver_report.html` in the repo root.

**If this fails:** Open `unit_report.html` or `driver_report.html` in a browser for
the full failure detail. For style failures, `cpep8.py` prints the offending line and
rule; mypy prints the file and line number.

---

### Step 4 — Add a new driver

**Why:** Standard procedure for adding support for a new radio model.

```bash
# 1. Create the driver file
vim chirp/drivers/<yourdriver>.py

# 2. Obtain or create a test image from the radio
# Copy the .img file to:
cp <radio>.img tests/images/<VENDOR>_<MODEL>.img

# 3. Run driver tests against the new image
CHIRP_TESTIMG="tests/images/<VENDOR>_<MODEL>.img" tox -e fast-driver

# 4. Run style checks
tox -e style
```

**Expected output:** Driver tests pass; style checks pass.

**If this fails:** Review the test report. Common issues: missing `MEM_FORMAT` field, `get_features()` returning incorrect band limits, or the test image not matching the memory layout.

---

### Step 5 — Sync personal branch with upstream master

**Why:** Keeps the personal branch current with upstream bug fixes and new drivers.

```bash
git fetch origin
git checkout personal
git rebase origin/master
```

**Expected output:** Rebase completes cleanly. Resolve any conflicts manually if they occur.

**If this fails:** If there are conflicts, resolve them file by file, then `git rebase --continue`. If a conflict is unresolvable, `git rebase --abort` and investigate.

---

### Step 6 — Commit and push

**Why:** All commits must be SSH-signed per workstation policy.

```bash
mise doctor          # must pass before every commit
git add <files>
git commit -m "type: short description"
git push origin personal
```

**Expected output:** `git log --show-signature -1` shows a valid SSH signature.

**If this fails:** Verify signing config: `git config --global gpg.format` (must be `ssh`) and `git config --global commit.gpgsign` (must be `true`).

---

## Verification

```bash
# Confirm on personal branch
git branch --show-current

# Confirm signing works
git log --show-signature -1

# Confirm tests pass
tox -e unit
```

**Success criteria:** Branch is `personal`, last commit has a valid SSH signature, unit tests pass.

---

## Rollback Procedure

1. If a bad commit was pushed: `git revert <sha>` and push the revert commit.
2. If the personal branch diverged badly from master: `git checkout personal && git reset --hard origin/master` then re-apply only the desired changes.

---

## Escalation

| Condition | Contact | How |
|---|---|---|
| Upstream CHIRP bug | CHIRP project | https://chirpmyradio.com/projects/chirp/issues |

---

## Related Runbooks

None.

---

## Troubleshooting

| Symptom | Likely Cause | Resolution |
|---|---|---|
| `wxPython` import error on startup | wxPython not installed | `sudo dnf install python3-wxpython4` |
| `No module named wx` inside venv | Venv created without `--system-site-packages` | Recreate: `rm -rf ~/.local/share/chirp/venv && python3 -m venv --system-site-packages ~/.local/share/chirp/venv` |
| `chirpc` produces no output in a script | stdin is not a TTY; CHIRP redirects stdout to `~/.chirp/debug.log` | Set `CHIRP_TESTENV=1` in the script, or check `~/.chirp/debug.log` |
| `chirpc: command not found` | `~/.local/bin` not on PATH | Add `export PATH="$HOME/.local/bin:$PATH"` to `~/.zshrc` |
| `No module named chirp` | Entry point symlink broken or venv removed | Reinstall: repeat Step 2 |
| Driver test fails with `KeyError` | Test image filename doesn't match registered model name | Check `directory.radio_class_id()` output matches the image filename |
| `mise doctor` reports missing tools | `mise install` not run | `cd chirp && mise install` |
| Signing error on commit | SSH signing not configured | `git config --global gpg.format ssh && git config --global commit.gpgsign true` |

---

## Logs

```bash
# Run CHIRP with debug output
CHIRP_DEBUG=y python -m chirp.wxui

# Pytest output for a single driver
CHIRP_TESTIMG="tests/images/<VENDOR>_<MODEL>.img" CHIRP_DEBUG=y pytest -v tests/test_drivers.py
```

---

## Maintenance Notes

- **Last game-day test:** 2026-06-12
- **Next scheduled review:** When syncing a major upstream release
- **Known drift risks:** Upstream CHIRP may rename base classes or change the `bitwise` DSL between releases — rebase conflicts in driver files are the early warning sign

### Baseline test results — 2026-06-12 (personal branch, Python 3.13.13)

These are the passing results on a clean checkout of the `personal` branch.
Use them as a reference when evaluating failures after a rebase or driver change.

| Suite | Result | Detail |
|---|---|---|
| `style` | ✅ Pass | 245 source files, no issues (flake8 + mypy) |
| `unit` | ✅ Pass | 485 passed, 12 skipped — 20.6 s |
| `driver` | ✅ Pass | 13,028 passed, 2,998 skipped, 255 xfailed, 527 xpassed — 620 s |

**xfailed** — tests marked as expected failures that failed as expected (listed in `tests/driver_xfails.yaml`).

**xpassed** — tests marked as expected failures that unexpectedly passed. These are not blocking but indicate a driver may now be more capable than its xfail annotations suggest. Review `tests/driver_xfails.yaml` entries for the affected radio if you see a regression here after a rebase.
