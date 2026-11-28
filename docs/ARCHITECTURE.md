# Codex Config Guard architecture

## Components

| File | Role |
|---|---|
| `guard.py` | Core: TOML validation (`tomllib`), backup, restore, watcher (`watch`) and CLI |
| `Guard.ps1` | Runs `guard.py` with the Python recorded in `runtime.json` |
| `Install.ps1` / `Install.cmd` | Writes `runtime.json` and registers the *Codex Config Guard* scheduled task |
| `Verify-Installation.ps1` | Stops and restarts the task, waits for a heartbeat from the new process, then checks the live config (fails if it is invalid) |
| `Notify.ps1` | Tray balloon on recovery or errors |
| `Status.cmd` / `Restore.cmd` / `Apply-Draft.cmd` | Double-click shortcuts |
| `test_guard.py` | Unit tests on mock files in `work/` |

## Flow

```
config.toml changes ──► wait until stable ≥ 3 s ──► validate (tomllib)
                                              ├─ valid ─► back up to state/backups (+ SHA-256)
                                              └─ invalid ─► move broken file to state/quarantine
                                                          ─► re-check hash ─► atomic replace with latest verified backup
```

- **Atomic write**: write a temp file in the same folder, `os.replace`, then read back and verify the hash.
- **Locks**: `state/operation.lock` serialises tool commands; `state/watch.lock` prevents duplicate watchers.
- **Privacy**: logs never contain config content or parser messages (they may include secrets).
- **Errors**: `ConfigError` (invalid TOML), `ConflictError` (file changed mid-operation), `NoBackupError` (no usable backup — never writes defaults).

## Fixed target

`TARGET` in `guard.py` is resolved from `CODEX_HOME` (if set) or `~/.codex`, plus `config.toml`. The CLI deliberately has no override,
to avoid accidentally overwriting another file (tests pass a mock target via `Guard(target=...)`).

## Install side effects

`Install.ps1` changes the following. It does not touch any other scheduled task.

1. Writes `runtime.json` with the paths to `python.exe` and `pythonw.exe`.
2. Restricts `state/` to the installing user, SYSTEM and Administrators, with inherited permissions removed.
3. Runs `guard.py check --seed` to validate the live config and take the first backup. If this fails, no task is registered.
4. If a task with the same name already exists and runs this `guard.py`, exports it to `state/previous-task.xml` and replaces it. If the existing task points elsewhere, install stops and changes nothing.
5. Registers the task with these settings:
   - trigger: at logon of the current user
   - privileges: limited (no administrator rights)
   - no execution time limit
   - restarts up to 3 times, 1 minute apart, when the task fails
   - runs on battery
   - `IgnoreNew`: a second instance is not started while one is running

Uninstalling removes only the scheduled task (see the README). The `state/` folder stays until you delete it.

## Event log

`state/events.jsonl` holds one JSON object per line: `time` (UTC, ISO 8601), `event`, and the fields listed below. No event contains config content.

| Event | When it is written | Extra fields |
|---|---|---|
| `watch_started` | The watcher took `state/watch.lock` and started its loop | — |
| `snapshot` | A new verified copy was saved to `state/backups/` | `sha256` |
| `applied` | `apply` replaced the live file with the draft | `sha256` (of the new file) |
| `invalid_config` | The live file failed validation | `detail`: `invalid_toml line=N column=N` or `missing_file`; `sha256` of the file seen |
| `quarantined` | A broken file was moved to `state/quarantine/` | `sha256` |
| `restored` | The live file was replaced with a verified backup | `sha256` (restored), `previous_sha256` (before) |
| `no_valid_backup` | Recovery was needed, but no backup passed verification | `sha256` of the live file |
| `retry` | The watcher hit an error and will try again. Logged when the error changes | `detail`: exception class name (`OSError` or `ConflictError`) |
| `notification_unavailable` | The tray notification could not be started | — |

The file is rotated to `state/events.previous.jsonl` once it passes 2 MB. Only the previous file is kept.
