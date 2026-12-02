# Changelog

## 2026-12-02 — Mirage 0.1.0

- `MIRAGE_VERSION` 0.0.8 → 0.1.0. The same install extras exist in 0.1.0; quickjs-ng stays at
  v0.18.0 (`node -e` passes with it).
- Upstream's first 0.1 release is breaking for clients. **Use a 0.1.0 client** (`pip install
  'mirage-ai==0.1.0'`):
  - `python3`/`python` and `node`/`js` run only on a machine the workspace declares; without one
    they answer `command not found` (exit 127). Add
    `machines: {py: {provider: in_process, runtime: monty}, js: {provider: in_process, runtime: quickjs}}`
    and `mode: exec` to workspace configs. Monty now runs inside the daemon's process.
  - `mirage config` is gone: point the CLI at the service with `MIRAGE_DAEMON_URL` and
    `MIRAGE_TOKEN`, or `mirage login https://YOUR-DOMAIN --token -`.
  - `mirage vfs`, `session` and `tools` moved under `mirage workspace`; `mirage workspace logs`
    and `GET /v1/workspaces/ID/logs` replace history; `/v1/ready` and `/v1/shutdown` are under
    `/v1/daemon/`; lists answer `{"items": [...]}` and times are RFC 3339.
- A foreign `Host` is now refused with 403 (was 400). The entrypoint's allowlist is unchanged and
  still includes Railway's health-probe host.
- Workspace configs are now kept in `MIRAGE_HOME/state`: after a restart or redeploy workspaces
  are listed as `stopped`, and `mirage workspace start ID` brings one back with its session
  working directory and exported variables. RAM files still need a snapshot.
- The entrypoint's start-up hint prints the new client variables instead of `mirage config set url`.

### Upgrading an existing deployment

The volume carries over: 0.1.0 starts on a 0.0.8 volume, and recreating a workspace with the
same id and config restores its session working directory and exported variables (tested
locally). Workspaces created under 0.0.8 are not listed after the upgrade, because 0.0.8 did not
keep their configs; recreate them once. Update every client to 0.1.0 and add the `machines:`
block to configs that run `python3` or `node`. RAM files are lost on any redeploy, as before:
snapshot them first.
