# Levlr Terminal

Web-based multi-asset trading terminal (Forex, CFDs, crypto, stocks) that connects to the user's own broker accounts through broker APIs, with built-in risk control and an optional read-only AI copilot. First broker: IC Markets via the cTrader Open API. Turborepo, Bun workspaces, TypeScript.

The product and technical spec is [Levlr_Terminal_Spec.md](Levlr_Terminal_Spec.md). Read it when the task touches a product decision; do not copy it here.

## Layout

| Path | What it is |
| --- | --- |
| `apps/api` | Backend API (Prisma migrations: `db:generate`, `db:migrate`, `db:deploy`) |
| `apps/web` | Terminal UI |
| `packages/broker-core`, `broker-ctrader` | Broker adapter layer; each broker's differences stay behind it |
| `packages/risk` | Position sizing and hard risk limits |
| `packages/config` | Shared config |
| `.railway/railway.ts` | Railway infrastructure as code |

## Commands

- `bun run check` before any push: typecheck, tests and build of every workspace.
- `bunfig.toml` sets a seven-day release cooldown for new dependency versions. For a vetted urgent patch add `package@x.y.z` to `minimumReleaseAgeExcludes`; do not lower the cooldown.

## Invariants (from the spec; do not weaken)

- **Risk first:** position size comes from stop-loss distance and risk percentage, and hard limits are enforced in code in `packages/risk`. Any change there needs tests.
- **The AI copilot is optional and read-only:** it may read charts, drawings, indicators and positions; it never places, modifies or closes orders. No code path may give it that ability.
- **Bring your own accounts and keys:** users connect their own broker (OAuth) and their own Claude API key. Store keys and tokens encrypted, never log or print them, never commit them.
- **One terminal, many brokers:** broker-specific behaviour belongs in a broker package, not in `apps/api` or `apps/web`.

## Conventions

- Every shipped change gets a `CHANGELOG.md` entry and a version bump (`Release X.Y.Z:` commits; `/changelog` skill).

Global rules apply from `~/.claude/CLAUDE.md` and `~/.claude/rules/`. Observability is Watchdog.
