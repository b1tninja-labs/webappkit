# webappkit roadmap: owner decisions, as prose

The obligation matrix is the table in [PLAN.md](PLAN.md). This file adds no rows.

## State

Plan only, written 2026-12-25. Tier 3, Wave 5 since 2026-12-27, with a public GitHub repository,
`b1tninja-labs/webappkit`, created that day (K8). No `Cargo.toml`, no `projecthub`
registry entry, no issue or board item: each needs the owner's word. `mxweb/ROADMAP.md` W13 settled that this is its
own project. K1, K2 and K9 (added that day) were settled on 2026-12-26, and K3 to K7 on 2026-12-27. K8 was settled later that day
and K10 is deferred. K11 (Windows and the local transport) was opened and settled on 2026-12-28, and K12 the same day withdrew most of it.

## Owner decisions

**The design changed on 2026-12-28 (K12).** Python is a host that imports this kit, not a process behind its edge. K12
withdraws the render peer of K9, the child-process transport of K11 and what `wsgigate` was. K9's choice of Jinja2
stands, and so does Windows as a target. K13 is open.

- **K12, how Python and this kit meet. Settled 2026-12-28: the kit is a library that Python imports.** The owner did not
  like a Rust edge with Python children behind it, asked for research into several Python instances and into
  forking ([docs/python-hosting.md](docs/python-hosting.md)), and chose the first design there: a project's
  application is its Rust core, its presentation is a Python WSGI application, and the presentation is run by
  `wsgigate`, a prefork server whose workers import this kit through the binding. The owner's words: it "provides
  good separation of 'application' and 'presentation' like a private / public interface". For this kit that means:
  the binding (`py/`) exposes chosen parts of the kit, not the gateway codec; there is no `render` call, no
  `template` feature and no render peer; rows `gw.child` and `tmpl.*` are withdrawn and `py.binding` is rewritten
  (`PLAN.md`). The Rust driver, `Handler`, router and gateway stay as they were, for programs written in Rust and
  for joining Rust processes that run under different users. What it gives up is said in `wsgigate/PLAN.md`,
  "Security requirements": no boundary enforced by the operating system between the parser and the page code.

- **K13, what the binding exposes first. Open.** The owner said "the specific rust things we wanted to expose" and
  has not listed them. Recommended, in this order: the HTTP engine (`httpkit::conn`, which is sans-I/O, so Python
  keeps the socket and nothing blocks inside Rust); cookie parsing and the session lookup; the guards; the bundle
  manifest and file selection; HTML escaping. Not recommended for the first version: the router and `Handler`,
  which a WSGI application replaces, and the gateway codec, which Python needs only if a presentation must reach
  a Rust core in another process. A consumer for that case was named on 2027-01-01: `mxweb/ROADMAP.md` W20 (open,
  in that project's own session) asks how K12 meets `mxweb`'s architecture of an edge that holds nothing in front
  of confined Rust processes, and the choice recommended there makes the edge a Python presentation that reaches
  those processes over the gateway. If the owner takes it, the gateway's client end joins the first version of the
  binding.

K1, K2 and K9 were settled one at a time. On 2026-12-27 the owner said "go with your recommendations for the rest",
which settles K3 to K7 as each was recommended below, and the points left open within K9. K8 had no recommendation
to accept; the owner answered it separately the same day. K10 stays deferred, as the owner said the day before.

- **K1, the name. Settled 2026-12-26: `webappkit`.** `webkit` and `appkit` are taken on crates.io and are the names of well-known unrelated products.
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

  The owner chose `webappkit`. Free is not reserved: nothing is registered on crates.io, nothing was checked on
  GitHub, and registering either needs the owner's word.

- **K2, the gateway protocol. Settled 2026-12-26: our own**, with the trusted context as its own frame
  ([docs/gateway-protocols.md](docs/gateway-protocols.md), option A). The alternatives set aside: FastCGI, which has a citable document and
  existing peers but one namespace for what the browser sent and what the edge asserts; or HTTP/1.1 over the local
  socket with `httpkit` at both ends, which is the least code and rests account isolation on a header being stripped
  every time.

- **K3, the bundle manifest. Settled 2026-12-27, as recommended:** the kit's own format, written by its `bundle` command from the build's
  output directory, with the bundler's manifest as an optional input. Set aside: read Vite's
  `.vite/manifest.json` directly, which ties the kit to `mxweb/ROADMAP.md` W16 and leaves integrity values to be
  computed somewhere else.

- **K4, compressed variants that cannot be checked. Settled 2026-12-27, as recommended.** A `.br` file beside `app.js` is served under the same URL, and
  the kit has no decoder to prove it is the same content. So: `bundle` records each variant's own digest so
  the server serves exactly what was built, gzip variants are checked at load once a first-party inflate exists, and
  Brotli variants are accepted on the build's word with that stated in the manifest. For scripts and styles the
  browser's integrity check catches a wrong variant: Subresource Integrity is computed on the content with no
  content coding applied (W3C SRI section 3.3.1, read 2026-12-27; `docs/sources.md`). Images and fonts carry no
  `integrity` attribute, so a Brotli variant of those rests on the build's word alone. Set aside: gzip only, or no variants, until a decoder exists.

- **K5, the concurrency model. Settled 2026-12-27, as recommended:** blocking sockets and a bounded pool of threads, behind the reverse
  proxy of `mxweb/ROADMAP.md` W4, with each connection's deadline taken from `httpkit`. It needs nothing but `std`.
  Event streams hold a thread each, so they are capped per account and in total. Set aside: a readiness loop
  (`epoll`, I/O completion ports), which needs `unsafe` or a third-party crate and so belongs to the host crate of
  `mxweb/ROADMAP.md` W11 if it is ever wanted.

- **K6, what the edge forwards. Settled 2026-12-27, as recommended:** never `Cookie` or `Authorization`; a handler and a gateway peer get
  the context instead. This is the architecture's "a handler never sees a cookie". The cost is that an application
  behind the gateway cannot keep a cookie of its own; `wsgigate/ROADMAP.md` P5 is the same question from the other
  side and was settled the same way with it. Set aside: forward cookies whose names the application lists, never one
  with the `__Host-` prefix.

- **K7, when the gateway's wire format is frozen. Settled 2026-12-27, as recommended: at the end of M3.** When this was written `wsgigate` was to implement it a second
  time; since `wsgigate/ROADMAP.md` P2 was settled on 2026-12-26 it uses this kit's codec through the binding, so
  the only peers are builds of this code, and the freeze now matters for running an old edge beside a new service.
  It is fixed,
  with vectors, at the end of M3 and versioned from then; before that it may change freely and `wsgigate` does not
  start.

- **K8, sequencing. Settled 2026-12-27.** The owner said "sequence both projects and create the github repos".
  `PORTFOLIO.md` sections 4, 6 and 7 now place this at Tier 3, Wave 5, before `wsgigate`; the tier and wave were my
  pick, by the precedent of `smbkit`, and are open to ratification. The repository is `b1tninja-labs/webappkit`,
  created private and made public the same day at the owner's word ("Make them public"). `mxweb`'s M2 is this project's M1 to M4, so `mxweb` waits
  on it. Not asked and not done: a `projecthub` registry entry (with `sync` filing issues) and board items.
  Sequencing is not a start: no crate is scaffolded until the owner says to begin, and the name is not registered
  on crates.io.

- **K9, templates. Settled 2026-12-26: Jinja2, not a look-alike. The render peer described here was withdrawn by K12 on 2026-12-28: a presentation is Python and calls Jinja2 itself.** The owner first accepted a small first-party
  engine with Jinja2's surface and then rejected it the same day, asking for Jinja2 compatibility or
  Jinja2 itself, and adding "remember we have the ability to make python bindings as well". So
  ([docs/templates.md](docs/templates.md), "What was decided"): a Rust handler calls `render(name, data)`, and a
  render peer, a confined Python process holding real Jinja2 with autoescaping on, answers over the gateway. The
  Python end uses the kit's Rust gateway codec through a PyO3 binding crate (`py/`, as `isotpkit` does), so the
  codec exists once. `PLAN.md` M7 and rows `py.binding`, `tmpl.*`. This makes Python, Jinja2 and MarkupSafe run-time
  dependencies of an application that renders pages this way.

- **K11, Windows and the local transport. Windows stands; the transport was withdrawn by K12 on 2026-12-28.** As written earlier that day: Windows is a target (the owner's "Windows too"), and the
  transport for the render peer and `wsgigate` is a child process over its own pipes on every platform (the
  owner's "Yes, child processes"); the Unix socket stays for services that run as another user. `PLAN.md`, "Two
  transports", and row `gw.child`. Three consequences: concurrency is a number of children, so `wsgigate`'s P7 (a
  pool of threads in one process) no longer describes the default and comes back to the owner; a child must keep
  its standard output for frames, so the Python end redirects anything an application prints; and the per-start
  secret is not needed on this transport. Not checked, and to be read before row `gw.child`: how Python reads
  and writes binary data on standard input and output on Windows, how the binding wraps those handles, and how a
  child is confined on Windows. What follows is the reasoning as it stood before the decision.
  What that left open was the local transport there. Known: Rust's standard library has neither named pipes
  nor Unix sockets on Windows (`mxweb/docs/architecture.md`), and Python does not document `AF_UNIX` on Windows
  *(web, `docs/notes/python.md`)*. Not read: Windows' own documentation of named-pipe security, of Unix sockets on
  Windows, and of how a process is confined there (the systemd options in `docs/notes/systemd.md` have no
  counterpart that was read). Recommended: a named pipe whose access list admits only the edge's account, opened in
  the host crate of `mxweb/ROADMAP.md` W11 because it needs the Windows API and therefore `unsafe`; the binding
  hands Python a connected transport, so no Python code opens a socket or a pipe on Windows; loopback TCP with the
  per-start secret stays for development and refuses to run otherwise. A second option, raised 2026-12-28 when the
  owner asked why a socket is needed at all: the edge starts the render peer and `wsgigate` as child processes and
  speaks the gateway's frames over each child's standard input and output. That needs only the standard library on
  both platforms and no peer check, since only the parent holds the other ends; it gives one exchange at a time
  per child, and it does not put the child under another user. FastCGI was read for comparison
  (`docs/gateway-protocols.md`, last section): it also has the server start the application and hand it its
  channel by inheritance, but the channel is a listening socket and what was read is Unix only. Recommended now:
  child processes over their pipes for the render peer and `wsgigate` on every platform, the Unix socket for
  services that run as another user, and the named pipe only if such a service is ever wanted on Windows. Not
  checked: how Python reads and writes binary data on standard input and output on Windows, and how the binding
  wraps those handles. Alternative: accept loopback TCP with the
  secret in production on Windows, which needs no host crate and gives up requirement 10 there, since any local
  process can connect and only the secret stands between it and the service. Either way the binding's wheels are
  built for Windows as well as Linux, and a Linux-only release is no longer a complete one.

- **K10, a Jinja2-compatible engine in Rust.** Deferred by the owner on 2026-12-26: "Decide after M7". Since K12 (2026-12-28) M7 is the binding, and the only use left for such an engine is a Rust program that wants Jinja2 pages without Python. Not to be
  started or designed before then. It would sit behind the same `render` call and let an
  application drop Python. Compatibility would be measured, not claimed: one Python test process renders a corpus
  through Jinja2 and through the Rust engine by way of the binding and compares octets. The question comes back after
  M7, when the templates the applications really ship exist and show how much of Jinja2 they use; the engine is a
  large piece of work (`docs/templates.md`, Stage 2) and M7 does not wait for it.

## Follow-ups that are not decisions

- Before M7: Jinja2's API page read directly (the environment's options, strict undefined, the loader), PyO3's and
  maturin's current documentation, and how `isotpkit` and `fakeprint-python` lay out and test their bindings.

- Read by five subagents on 2026-12-27 (`docs/sources.md`, "The 2026-12-27 fan-out"; their notes are in `docs/notes/`): RFC 6265
  sections 5 and 8, RFC 9110 sections 13 and 14, server-sent events, Fetch Metadata sections 3 to 5, CSP Level 3 on
  nonces, HTML escaping, systemd's socket and sandboxing options, and the Jinja2, PyO3 and maturin documentation.
  The list that follows was written before that and is kept for what it still owes.
- New points those readings raise, each for the owner or for a later reading: whether the render peer refuses a
  template containing `{% autoescape false %}` or `|safe` (K9); whether a compiled MarkupSafe is acceptable in the render peer, since no pure-Python
  wheel is published; and how a service finds the socket systemd passes it, which no collection documents.
- `wsgigate` asks that the gateway's head frame carry the client address, the server port, the protocol version
  and the decoded length of the content (`../wsgigate/ROADMAP.md`); that belongs to row `gw.frame`.
- Read before the rows that need them (`docs/sources.md`, "Not read"): RFC 6265 sections 5 and 8, and the document
  that defines the `__Host-` prefix and `SameSite` (the draft revising RFC 6265 is not stored in `primarysource`;
  importing it is a step for that project's session or the owner); the WHATWG server-sent events text; Fetch
  Metadata beyond section 2.3; RFC 9110 sections 13 and 14. Read on 2026-12-27: RFC 6265 section 4, SRI section 3.3,
  RFC 9110 sections 8.4 and 12.4.2.
- systemd's socket and sandboxing options, which decide how a service's socket is created and who may connect.
  `mxweb/docs/architecture.md` records that `primarysource`'s systemd collection failed to open on 2026-12-25; it
  was not retried here.
- The asks of `httpkit` in `PLAN.md` ("Waiting on other projects") are for that project's own session.
