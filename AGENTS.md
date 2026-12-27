# Instructions for coding agents

**Plan only. No code, no `Cargo.toml`, no runnable command in this directory.** The name `webappkit` and a gateway
protocol of our own were settled by the owner on 2026-12-26 (`ROADMAP.md`, K1 and K2). The project is Tier 3, Wave 5 in
`D:\code\PORTFOLIO.md` (K8, 2026-12-27). Do not scaffold a crate until the owner says to start it.

`PLAN.md` holds the design and the obligations table, `docs/gateway-protocols.md` the comparison behind the gateway
decision, `docs/sources.md` what was read, `docs/templates.md` K9 (templates are Jinja2 templates, settled) and K10, `ROADMAP.md` the owner decisions as prose. Do not add an `Id`/`Status`
table to `ROADMAP.md`: the planning tools would read it as the matrix.

- Never state an RFC, PEP or W3C section number or normative wording from memory: read it through `primarysource` and
  record it in `docs/sources.md`. A statement that came from a web page is marked *(web)* and names the page.
- `httpkit` is not edited from here. What this project needs of it is listed in `PLAN.md` ("Waiting on other
  projects") as an ask for that project's own session.
- First-party and dependency-free, outside the binding crate: `std`, `httpkit`, `jsoncore`, `cryptokit`, and nothing from crates.io. No `unsafe`;
  anything that needs it belongs to a separate host crate (`mxweb/ROADMAP.md` W11), not here.
- The trusted context is never read from, or written to, an HTTP field. A change that would carry it in a header is a
  change to owner decision K2, not an implementation detail.
- Templates are Jinja2 templates (K9). Do not design a subset or a look-alike: the owner rejected one. Jinja2 itself
  renders them in the render peer; a Rust engine (K10) counts as compatible only by differential test against Jinja2.
- PyO3 lives only in the binding crate (`py/`). The kit's own crate keeps `unsafe` forbidden and takes nothing from
  crates.io.
- A route without an access declaration must not compile or must not start. "Public" is written down, never assumed.
- Never run a formatter or linter from `D:\code`. Stage named paths. Commit with the git-config identity and no AI
  trailer. `D:\code\AGENTS.md` still applies.
