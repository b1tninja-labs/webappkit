# Instructions for coding agents

**Plan only. No code, no `Cargo.toml`, no runnable command in this directory.** The name `webappkit` and a gateway
protocol of our own were settled by the owner on 2026-12-26 (`ROADMAP.md`, K1 and K2). Do not scaffold a crate until
the owner sequences the project in `D:\code\PORTFOLIO.md` (K8).

`PLAN.md` holds the design and the obligations table, `docs/gateway-protocols.md` the comparison behind the gateway
decision, `docs/sources.md` what was read, `docs/templates.md` the case for K9 (a first-party template module, settled), `ROADMAP.md` the owner decisions as prose. Do not add an `Id`/`Status`
table to `ROADMAP.md`: the planning tools would read it as the matrix.

- Never state an RFC, PEP or W3C section number or normative wording from memory: read it through `primarysource` and
  record it in `docs/sources.md`. A statement that came from a web page is marked *(web)* and names the page.
- `httpkit` is not edited from here. What this project needs of it is listed in `PLAN.md` ("Waiting on other
  projects") as an ask for that project's own session.
- First-party and dependency-free: `std`, `httpkit`, `jsoncore`, `cryptokit`, and nothing from crates.io. No `unsafe`;
  anything that needs it belongs to a separate host crate (`mxweb/ROADMAP.md` W11), not here.
- The trusted context is never read from, or written to, an HTTP field. A change that would carry it in a header is a
  change to owner decision K2, not an implementation detail.
- The template module chooses escaping in its parser and refuses what it cannot place. Do not add a `safe` filter,
  method calls, macros, rendering from a run-time string, or Jinja2 compatibility: each is a change to K9.
- A route without an access declaration must not compile or must not start. "Public" is written down, never assumed.
- Never run a formatter or linter from `D:\code`. Stage named paths. Commit with the git-config identity and no AI
  trailer. `D:\code\AGENTS.md` still applies.
