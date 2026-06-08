# AGENTS.md

Guidance for AI agents working in this repository.

## Repository status

**ak5921** ("Sreedhareeyam Projects") is currently a scaffold repository. As of the initial commit, it contains only `README.md` — no application source, package manifests, Docker definitions, or CI workflows.

## Cursor Cloud specific instructions

### Services

There are **no services to start**. When application code is added (e.g. `package.json`, `docker-compose.yml`, `Makefile`), update this section with:

- Which processes must run for local development
- Non-obvious startup order, ports, and environment variables
- Pointers to existing docs (README, `CONTRIBUTING.md`) instead of duplicating standard commands

### Lint / test / build / run

Not applicable until a tech stack is introduced. Once manifests exist, document only non-obvious caveats here; reference `package.json` scripts, `Makefile` targets, or README for standard commands.

### VM tooling (available without repo setup)

The Cloud Agent VM includes common tooling that future projects can use without extra system setup:

| Tool | Notes |
|------|--------|
| Git | Repository is cloned at `/workspace` |
| Node.js | v22.x via nvm (`node`, `npm`, `pnpm`, `yarn`) |
| Python | 3.12 (`python3`, `pip`) |

Docker is not assumed to be available in this environment unless added later.

### Update script

The VM startup update script is a no-op (`true`) because this repository has no dependencies to install. When you add a lockfile or requirements file, change the update script to match (e.g. `npm install`, `pnpm install`, `pip install -r requirements.txt`).
