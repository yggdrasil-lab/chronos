# Chronos

Headless local-first Time Engine for Yggdrasil (`21-Personal-Development`), providing the weekly grid, commitments, overlays, push nudges, ICS feeds, and MCP tools behind the Kairos PWA.

## Services

| Service | Port / Route | Purpose |
| :--- | :--- | :--- |
| `chronos-api` | `8000` (`kairos.${DOMAIN_NAME}/api`, `chronos.${DOMAIN_NAME}/ics/`, `/mcp`) | FastAPI + Alembic time engine API, Web Push scheduler, ICS exporter, and Bearer MCP server |
| `chronos-db` | `5432` (internal `aether-net`) | PostgreSQL 16 relational schedule store (`postgres:16-alpine`) |

## Prerequisites & Companion Repos

- **Network**: External Docker Swarm overlay `aether-net`.
- **Secrets**: `chronos_db_password`, `chronos_vapid_private_key`, `chronos_webhook_secret`, `chronos_muninn_api_key`, `chronos_ics_token`, `chronos_mcp_token`.
- **Companion Stacks**: `yggdrasil-lab/kairos` (`kairos-web` PWA), `cerberus` (`authentik@docker` forward-auth), `muninn`, `eir`, `kratos`, `plutus`, `odysseus`, `iris`.

## Quick Deploy & Test

- **Deploy**: Automated via `.github/workflows/deploy.yml` on push to `main` or manual `workflow_dispatch` (deploys `docker-compose.yml` as Swarm stack `chronos`).
- **Unit Tests**: Run containerized `pytest` suite (`api/tests/`) from the vault workspace:
  ```bash
  python3 .agents/plugins/court-of-odin/skills/forge-pr-workflow/scripts/run_chronos_unit_tests.py
  ```

## Documentation

Canonical architecture, Traefik routing, environment variables, migrations, and operational runbooks live in the Obsidian Vault:

- `Areas/90-Infrastructure/Chronos/Chronos Stack.md`
