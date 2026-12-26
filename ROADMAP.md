# webappkit roadmap: owner decisions, as prose

The obligation matrix is the table in [PLAN.md](PLAN.md). This file adds no rows.

## State

Plan only, written 2026-12-25. Untiered and unsequenced. No `Cargo.toml`, no GitHub repository, no `projecthub`
registry entry, no issue or board item: each needs the owner's word. `mxweb/ROADMAP.md` W13 settled that this is its
own project; everything below is open.

## Owner decisions

Each has a recommendation; none is taken.

- **K1, the name.** `webkit` and `appkit` are taken on crates.io and are the names of well-known unrelated products.
  Checked on 2026-12-25 with `python -m projecthub shells names` (crates.io, and PyPI in case of a binding later):

  | Name | crates.io | PyPI | Reads as |
  |---|---|---|---|
  | `webappkit` | free | free; one keystroke from `webapp-kit` | what every document already calls it; contains both taken names |
  | `handlerkit` | free | free | the interface at its centre; says nothing of the gateway or the bundle |
  | `gatewaykit` | free | free | the gateway; could be taken for an API gateway product |
  | `originkit` | free | free | an HTTP origin server's kit (RFC 9110's term); "origin" already means three other things in `mxweb` |
  | `servekit` | free | free; near `serverkit` | generic |
  | `sitekit` | free | free; near `site-kit` | generic |
  | `gatekit`, `edgekit` | free | **taken** | not offered |

  Recommended: `webappkit`, for being literal; `handlerkit` second. The directory is `D:\code\webappkit` only so that
  it has a name. Free is not reserved, and nothing was checked on GitHub.

- **K2, the gateway protocol.** Recommended: our own, with the trusted context as its own frame
  ([docs/gateway-protocols.md](docs/gateway-protocols.md)). Alternatives: FastCGI, which has a citable document and
  existing peers but one namespace for what the browser sent and what the edge asserts; or HTTP/1.1 over the local
  socket with `httpkit` at both ends, which is the least code and rests account isolation on a header being stripped
  every time.

- **K3, the bundle manifest.** Recommended: the kit's own format, written by its `bundle` command from the build's
  output directory, with the bundler's manifest as an optional input. Alternative: read Vite's
  `.vite/manifest.json` directly, which ties the kit to `mxweb/ROADMAP.md` W16 and leaves integrity values to be
  computed somewhere else.

- **K4, compressed variants that cannot be checked.** A `.br` file beside `app.js` is served under the same URL, and
  the kit has no decoder to prove it is the same content. Recommended: `bundle` records each variant's own digest so
  the server serves exactly what was built, gzip variants are checked at load once a first-party inflate exists, and
  Brotli variants are accepted on the build's word with that stated in the manifest. For scripts and styles the
  browser's integrity check is expected to catch a wrong variant, but whether Subresource Integrity is computed
  after content decoding was not confirmed in the text read (`docs/sources.md`). Alternative: gzip only, or no
  variants, until a decoder exists.

- **K5, the concurrency model.** Recommended: blocking sockets and a bounded pool of threads, behind the reverse
  proxy of `mxweb/ROADMAP.md` W4, with each connection's deadline taken from `httpkit`. It needs nothing but `std`.
  Event streams hold a thread each, so they are capped per account and in total. Alternative: a readiness loop
  (`epoll`, I/O completion ports), which needs `unsafe` or a third-party crate and so belongs to the host crate of
  `mxweb/ROADMAP.md` W11 if it is ever wanted.

- **K6, what the edge forwards.** Recommended: never `Cookie` or `Authorization`; a handler and a gateway peer get
  the context instead. This is the architecture's "a handler never sees a cookie". The cost is that an application
  behind the gateway cannot keep a cookie of its own; `wsgikit/ROADMAP.md` P5 is the same question from the other
  side. Alternative: forward cookies whose names the application lists, never one with the `__Host-` prefix.

- **K7, when the gateway's wire format is frozen.** `wsgikit` implements it a second time. Recommended: it is fixed,
  with vectors, at the end of M3 and versioned from then; before that it may change freely and `wsgikit` does not
  start.

- **K8, sequencing.** `PORTFOLIO.md` has this untiered and unsequenced. Does it get a tier and a wave, a
  `projecthub` registry entry (with `sync` filing issues), and a GitHub repository? `mxweb`'s M2 is this project's
  M1 to M4, so it cannot follow `mxweb`.

## Follow-ups that are not decisions

- Read before the rows that need them (`docs/sources.md`, "Not read"): RFC 6265 sections 4 and 5 and the document
  that defines the `__Host-` prefix; the WHATWG server-sent events text; W3C SRI on which octets are hashed; Fetch
  Metadata beyond section 2.3; RFC 9110 sections 8.4 and 12.4.2.
- systemd's socket and sandboxing options, which decide how a service's socket is created and who may connect.
  `mxweb/docs/architecture.md` records that `primarysource`'s systemd collection failed to open on 2026-12-25; it
  was not retried here.
- The asks of `httpkit` in `PLAN.md` ("Waiting on other projects") are for that project's own session.
