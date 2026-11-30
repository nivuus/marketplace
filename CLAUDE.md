# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Instructions for Claude

**IMPORTANT**: Whenever you learn something important about this project (architecture decisions, critical bugs fixed, configuration patterns, etc.), immediately update this CLAUDE.md file. Keep it:
- **Compact**: Dense, relevant information only
- **No duplicates**: Remove redundant information
- **Up-to-date**: Reflect current project state

**BE PROACTIVE**: When working on the codebase, actively look for improvements or issues beyond the current scope. If you spot bugs, performance issues, code smells, security concerns, or optimization opportunities - signal them to the user and fix them. Don't wait to be asked.

## Project Overview

**Docker Marketplace** — Home Assistant custom integration (`docker_marketplace`) plus a
YAML application catalog, deploying self-hostable applications to the host's Docker daemon
via compose, driven from a Lovelace panel.

Extracted from `nivuus/installer` on 2026-08-26. The host infrastructure — Docker daemon
configuration, firewall zones, the HA container — stays documented there.

## Structure

```
custom_components/docker_marketplace/   # The HA integration
├── __init__.py                         # Setup, service registration
├── coordinator.py                      # DataUpdateCoordinator
├── stack_files.py                      # Read/write of stack files (atomic, typed errors)
├── docker_client.py                    # Talks to the socket proxy
├── catalog.py                          # Reads catalog/apps/*.yaml
├── services.py                         # install/remove/update/start/stop/restart
├── {sensor,switch,button,update}.py     # Entity platforms
└── frontend/main.js                    # Built panel bundle

frontend/                               # Lit + TypeScript panel sources (rollup)
catalog/
├── catalog.yaml                        # Categories
└── apps/*.yaml                         # One file per deployable app
hacs.json                               # HACS installability
nivuus-package.yaml, hooks/             # Suite package: install + activate hooks
```

## Critical Implementation Notes

### HA service registration trap — `lambda` silently swallows the coroutine (fixed 2026-08-05)

`hass.services.async_register(DOMAIN, name, lambda call: async_handler(hass, coordinator, call))`
**registers a service that does nothing.** HA classifies the handler in
`get_hassjob_callable_job_type()` (`homeassistant/core.py`): it unwraps `functools.partial`,
then tests `inspect.iscoroutinefunction` → `is_callback` → else **`HassJobType.Executor`**.
A plain lambda is neither, so HA runs it in an executor thread; the coroutine it returns is
discarded (`RuntimeWarning: coroutine ... was never awaited`) and the handler body never
executes. All six services (`install_app`, `remove_app`, `update_app`, `start_app`,
`stop_app`, `restart_app`) were affected.

**Fix: `partial(handler, hass, coordinator)`** — explicitly unwrapped by that same function,
so the job is typed `Coroutinefunction` and awaited on the event loop. Registration is
table-driven in `_async_register_services()`, with a `vol.Schema` per service (they had
none, so a call missing `app_id` raised `KeyError` inside the handler instead of being
rejected), plus `_async_unregister_services()` called from `async_unload_entry` once
`hass.config_entries.async_loaded_entries(DOMAIN)` is empty — services are domain-wide, not
per-entry. Verified against HA 2026.7.4.

### Deployed as a suite package, a satellite of `home-manager`

`nivuus-package.yaml` declares `requires.packages: [home-manager]`; `hooks/install.py`
replaces `custom_components/docker_marketplace/` (built panel included) and `catalog/` under
`/opt/nivuus/home-manager/config/` (HA's `/config`), never `stacks/` (the user's installed
apps) nor `configuration.yaml`. It is a pure file writer, proven idempotent by the engine's
harness in CI and at release; `hooks/activate.py` restarts a running `homeassistant`
container so the laid version loads. Same shape as `home-stock`. There is no bind mount any
more: an edit reaches HA through a release + `nivuus update`. `frontend/main.js` is committed
(rebuild with `npm run build` in `frontend/`): the install hook refuses without it.

The catalogue must never offer a service the foundation already runs (its broker, its Matter
server…): `tests/test_catalogue.py` mirrors the foundation's images and published host ports.

### A stack's `config.yaml` is the only copy of the user's choices

`docker-compose.yml` and `.env` are regenerated from it. Read stack files only through
`stack_files.read_yaml_mapping` (absent → `None`; unreadable, empty or invalid → raises the
translatable `StackFileError`, which must abort any rewrite) and write them only through
`stack_files.write_yaml` / `write_text` (HA's `write_utf8_file_atomic`: temp file, fsync,
rename, directory fsync, mode 0600). Never turn a read failure into `{}`: that once rebuilt an
app's config from the single edited field and reset its ports, data paths and secrets.

### Docker access goes through the socket proxy, never the raw socket

The code default (`DEFAULT_DOCKER_HOST` in `const.py`) is the raw socket
`unix:///var/run/docker.sock`; nothing in the code enforces the proxy. The config entry's
Docker host must be set to the `tecnativa/docker-socket-proxy` address
(`tcp://127.0.0.1:2375`) instead. The proxy is configured `EXEC=0 BUILD=0 SECRETS=0
CONFIGS=0 SWARM=0 SYSTEM=0 AUTH=0` and `ALLOW_START=0 ALLOW_STOP=0 ALLOW_RESTARTS=0`, with
`POST=1 CONTAINERS=1 IMAGES=1`. Keep it that way: widening the proxy is the wrong lever,
and container lifecycle actions must go through compose, not the Docker API.

## Code Style Guidelines

- **File Organization**: Maximum 500 lines per file (suite rule, enforced by CI) — split along a real seam if larger
- **Architecture**: Use classes and inheritance extensively
- **Modularity**: Each file should be self-contained and minimal
- **Comments**: English only
- **Dependencies**: no unnecessary ones — `aiohttp` and `voluptuous` are built into HA

## HA Integration Patterns

- `DataUpdateCoordinator` for periodic data fetching
- `CoordinatorEntity + SensorEntity` for sensors
- `hass.data[DOMAIN][entry.entry_id]` for per-entry state
- `async_get_clientsession(hass)` for HTTP
- `ConfigEntryNotReady` if the backend is unreachable at setup
- `async_unload_entry()` must pop from `hass.data` and unregister services
