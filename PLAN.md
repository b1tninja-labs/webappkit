# webappkit: a web application kit over httpkit

Plan written 2026-12-25. The name `webappkit` was chosen by the owner on 2026-12-26 (`ROADMAP.md` K1; free on
crates.io the day before, not reserved). No code exists and nothing in this directory runs. Untiered and unsequenced in `PORTFOLIO.md`.

## The idea

`httpkit` is HTTP/1.1 framing and nothing else: its plan excludes a router, handlers, sessions, cookies, compression,
content negotiation and HTTP/2, and says "the caller owns the socket, the clock and the policy that needs them".
Every server here that answers more than files would write that caller again. This project is that caller, once:

- a **driver** that owns sockets, threads and time over `httpkit::conn`;
- a **`Handler`** interface, a router whose routes declare the access they need, and guards that run before a
  handler does;
- a **gateway**: the same request-in, response-out contract carried over a local socket to another process, with a
  context the handler can trust;
- **serving a browser build** from a manifest: content-hashed names, immutable caching, variants compressed at build
  time, integrity hashes.

It exists because the owner asked on 2026-12-25 for `mxweb` to be designed with adversaries assumed from the start
and not to avoid a good architecture because it looks like overkill. `mxweb/docs/architecture.md` is several confined
processes joined by this gateway; `mxweb/ROADMAP.md` W13 settled, the same day, that the kit is its own project.
`mxweb` is the first user and its milestone M2 is this project's M1 to M4.

## Rust handlers first

The first-class way to write an application on this kit is a Rust `Handler`, in process or behind the gateway: typed,
in the same language as the guards, with no second implementation of anything. A Python application is possible
through `wsgigate` (`D:\code\wsgigate`), which is a separate project, a process away, and nothing here or in `mxweb`
depends on it. This kit does not grow a feature because Python wants it.

## Layering

| Layer | Owns | Does not own |
|---|---|---|
| `httpkit` | octets to request heads and content events; responses to octets; framing, limits, strictness, staged close, deadlines as data (`Connection::next_deadline`, `on_time`); preconditions and ranges as pure functions (`evaluate_preconditions`, `evaluate_range`); the path sandbox (`sanitize_path`); a client connection | a socket, a clock, a thread, any meaning for `Cookie`, `Accept-Encoding`, `Origin` or `Content-Encoding` |
| **this kit** | the socket loop and worker threads; connection and time limits acted on; `Request`, `Response`, `Context`, `Handler`; the router and access declarations; guards; cookies and a session interface; the gateway codec, client and server; JSON and event-stream helpers; the bundle manifest and its serving; redaction | TLS (a reverse proxy, or `tlskit` composed by the program); HTTP/2; the session store; sign-in; confinement of processes; any application route |
| the application (`mxweb` first) | its routes and handlers; what a session means and where it is stored; the policy values (its Content-Security-Policy, its origins); which process serves which route and how each is confined; the browser build | parsing HTTP; deciding per request whether a guard runs |

What `httpkit::conn` gives, as read in `httpkit/crates/httpkit/src/conn.rs` on 2026-12-25, and what follows for this
kit:

- One request at a time per connection; content arrives as `Event::Body` pieces and is never collected. The kit
  collects it only up to a per-route limit, and a route that takes no content gets none.
- A response is whole (`respond`) or streamed (`start_response`, `write_body`, `finish`, chunked when no length is
  given). Event streams use the second.
- "There is no reading and writing of content at once": a handler reads the request to its end, then answers. The
  gateway has the same rule.
- A final status is 200 to 599. No `1xx` but `100 Continue` can be written, so no `103 Early Hints` (below).
- `Upgrade` is ignored. No WebSocket. Push is an event stream.
- `Transport::Secure` is something the program says; behind a reverse proxy the kit says it from configuration, never
  from a request field.

`conn` is in `httpkit`'s unreleased 0.2.0 tree; 0.1.0 on crates.io does not have it. Until 0.2.0 is released this
kit depends on `httpkit` by path.

### One crate, with features

One crate, `webappkit`, as the owner's rule for this portfolio has it (2026-12-26, applied to `idpkit` and
`hostpanel` the same day): modules and Cargo features, and a separate crate only when another project needs a part
alone or when what it links is a security property. An earlier draft of this plan listed three crates; the obligation
rows below still say `-std` and `-cli` in their "Where" column, and those now read as the features of the same name.

| Part | Feature | Holds | I/O |
|---|---|---|---|
| core modules | always | `Request`, `Response`, `Context`, `Handler`, router, access, guards, cookies, session interface, JSON and event-stream helpers, bundle manifest and selection, gateway codec | none: bytes and values in, bytes and decisions out |
| driver and gateway ends | `std` | the driver; gateway client and server over `UnixStream` and, for development on Windows, loopback TCP | sockets, threads, clock |
| command line | `cli` | `bundle` (write and check a manifest), `serve` (serve a bundle, for milestones and demos) | files |
| templates (K9, settled 2026-12-26) | `template` | `render(name, data)`: sends a template name and a JSON value tree to the render peer (Python, real Jinja2) over the gateway and returns the octets; later, optionally, an in-process Jinja2-compatible engine behind the same call (K10) | through the gateway client |
| Python binding | a separate crate, `py/`, as `isotpkit` has | the gateway codec and server end for Python, built with PyO3 and maturin as an `abi3` wheel; the only place PyO3's `unsafe` lives | none of its own |

Dependencies of the crate: `httpkit`, `jsoncore`, `cryptokit` (SHA-256 and SHA-384 for the manifest; the `Random`
trait for tokens), all first-party. Nothing from crates.io. No `unsafe`. The binding crate is the exception the
portfolio already makes elsewhere: it depends on PyO3 and is built by maturin, and nothing in the kit depends on it.
Rendering through the render peer adds Python, Jinja2 and MarkupSafe at run time for the applications that use it.

## The handler contract

From `mxweb/docs/architecture.md`, unchanged:

```rust
pub trait Handler: Send + Sync {
    fn handle(&self, request: Request<'_>, context: &Context) -> Response;
}
```

`Context` is what the edge established and nothing else: a request id, the origin the request arrived on, whether
the transport was secure, the session's account and kind when there is one, the access the route declared, and a
deadline. A handler cannot construct a `Context` with an account in it; only the driver and the gateway server end
can. `Request` carries no `Cookie` field: the edge consumes it (K6).

The three uses the architecture names are one interface:

| Use | How |
|---|---|
| A handler in the same process | the router calls it |
| A handler in another process | the gateway client is itself a `Handler`; the gateway server calls the real one |
| The application hosted in another Rust server | an adapter from that server's request type to `Request` and `Context` |

Streaming responses (event streams, downloads) need more than a returned value; whether `Response` holds a body
source or the trait gains a second method is row `hnd.stream`, decided with the first event stream.

## The gateway

Our own protocol, recommended over FastCGI and over HTTP on the local socket for the reason in
[docs/gateway-protocols.md](docs/gateway-protocols.md): in each existing protocol but AJP, what the front end asserts
and what the browser sent share one namespace, and the isolation between accounts would rest on a filter. Here the
context is its own frame, built only by the edge. Owner decision K2.

- Unix domain sockets, with access by file permission and the service manager. Rust's standard library has neither
  named pipes nor Unix sockets on Windows (`mxweb/docs/architecture.md`), so development on Windows is loopback TCP
  with a per-start secret in the first frame. Production was Linux only until 2026-12-28, when the owner made Windows
  a target too (`ROADMAP.md`, K11). Loopback TCP with a secret does not meet requirement 10, because the operating
  system checks nothing about the peer. The transport is an interface, and the frames above it do not change.
- **Two transports (K11, settled 2026-12-28).** For the render peer and `wsgigate`, on every platform, the edge starts
  the service as a child process and speaks the frames over the child's standard input and output. Only the
  parent holds the other ends, so there is no peer to check and no address to refuse, and it needs nothing beyond
  the standard library. One child handles one exchange at a time, so the pool is a pool of children: the edge
  starts them, bounds their number, restarts one that exits, and ends one that outlives its deadline. A child runs
  as the edge's user, which is enough for a process that holds no secret and needs no network. For a service that
  must run as another user (`mxweb`'s mailbox processes) the transport stays the Unix socket, started by the
  service manager. Such a service on Windows is not planned; it would need a named pipe in the host crate.
- One exchange at a time per connection; a bounded pool for concurrency.
- Which socket a request goes to is the application's choice, made from the route and the `Context` (for `mxweb`,
  the mailbox process of the session's account). The kit supplies the trait and the pool, not the policy.
- The service end trusts the socket, and nothing else. It never listens on a routable address, and it refuses to
  start if asked to.

## Serving a browser build

The server needs the bundler's output and a manifest; it does not need the bundler (`mxweb/ROADMAP.md` W16 is open).
What the bundlers write was read on 2026-12-25 *(web)*:

| Bundler | Manifest | Content hash in names | Integrity | Compressed variants |
|---|---|---|---|---|
| Vite | `.vite/manifest.json` when `build.manifest` is on: source path to `{file, isEntry, imports, css, assets}`; the server walks `imports` | yes | none documented | none documented |
| webpack | built-in `ManifestPlugin` since 5.103 (`manifest.json`); the stats JSON; third-party plugins before that | opt-in (`[contenthash]`; default hash function md4) | `output.html.integrity` since 5.109, for tags in HTML it emits; a third-party plugin otherwise | a plugin |
| esbuild | the metafile: `outputs` with `entryPoint`, `cssBundle`, `imports` | chunks and assets | none | none |
| Rollup | none | chunks and assets | none | none |
| Parcel | none for a server to read | yes, except entries | none | plugins |

No two agree on a shape, none gives integrity values for a server to use, and none writes compressed variants
without a plugin. So the kit defines **its own manifest**, written by its own `bundle` command from the output
directory (K3). The bundler's manifest is an optional input that says which files are entries. This keeps integrity
and compression out of third-party build plugins, which is where the threat model's T5 would otherwise reach.

- **Names carry a hash of the content.** `bundle` checks that each hashed name matches its file, by a rule per
  bundler or by renaming (row `static.names`). Such a file is served `Cache-Control: public, max-age=31536000,
  immutable`: RFC 8246 section 2 says a client SHOULD NOT revalidate an immutable response while it is fresh, and
  section 3 that clients SHOULD ignore the extension outside an authenticated context such as HTTPS and for responses
  without a strong indication of their size. So these responses always carry `Content-Length`, never chunked.
- **`index.html` is the only name that does not change**, is served `no-cache`, and is the only file that names the
  others.
- **Loaded once, served from memory.** At start the server reads the manifest and every file it lists, checks each
  against its digest, and refuses to start on a mismatch. A path that is not in the manifest is 404 without touching
  the file system.
- **Variants compressed at build time.** `bundle` records `.br` and `.gz` files found beside each file. Selection
  follows RFC 9110 section 12.5.3: no `Accept-Encoding` means any coding is acceptable; a coding with a qvalue of 0
  is not; among acceptable codings the highest non-zero qvalue wins; `identity;q=0` or `*;q=0` can exclude the
  unencoded form. Every response for a file that has variants carries `Vary: Accept-Encoding`, the unencoded one
  included (section 12.5.5). Each variant has its own strong `ETag`, because a content coding is a property of the
  representation (section 8.8.3.3, note). A variant cannot be checked against the original without a decoder, and no
  first-party Brotli decoder exists: K4.
- **No compression at request time**, of anything. The portfolio has no first-party encoder, and compressing
  responses that mix secrets with attacker-chosen text is a known way to leak them through length
  (`mxweb/docs/architecture.md`). API responses are sent as they are.
- **Integrity from the same manifest.** Each entry has a SHA-384 digest in the form Subresource Integrity uses
  (`sha384-` and base64; W3C SRI section 3.1). The kit writes the `integrity` attributes into `index.html` at load
  and offers the same digests for the application's Content-Security-Policy.
- **Split by origin.** A bundle belongs to one origin; a server holding two serves each only on its own.
- **Conditional requests and ranges** come from `httpkit`'s pure functions over the in-memory file.

### HTTP/2, HTTP/3 and early hints

`httpkit` is HTTP/1.1 only, so these belong to the reverse proxy in front (`mxweb/ROADMAP.md` W4).

- **HTTP/2 and HTTP/3** would add multiplexing, which matters for a build split into many small files. The reverse
  proxy speaks them to the browser and HTTP/1.1 to the kit; the kit loses nothing but must not assume one request
  per browser connection.
- **Server push** is not worth designing for: Chrome disabled it by default in version 106 *(web)*.
- **`103 Early Hints`** (RFC 8297 section 2) would let the browser start fetching scripts while `index.html` is
  prepared. `index.html` here is a static file answered at once, so there is little to gain; RFC 8297 section 3
  warns that an HTTP/1.1 client may mishandle an informational response; browsers mostly accept it only over HTTP/2
  or later *(web)*; and `httpkit::conn` cannot write one. What the kit can do today is put `Link: rel=preload` and
  `rel=modulepreload` fields, computed from the manifest, on the response for `index.html`. Not built at first.

## Security requirements

Carried from `mxweb/docs/threat-model.md` (numbers in brackets are its requirements). Each is a row below.
"Structural" means it holds even if a handler is wrong.

1. **Structural: the context is not request data** [1, 17]. It is built by the driver or received in the gateway's
   own frame. No guard, handler or adapter reads an account, a role or an origin from a field, a query or a body.
2. **A handler never sees a cookie** [13]. The edge reads the session cookie, asks the session interface what it
   means, and forwards neither `Cookie` nor `Authorization` (K6).
3. **Routes declare access** [1, 21]. A route is registered with `Public`, a session kind, or a session kind with a
   fresh sign-in. There is no default; a router with an undeclared route does not build. The declared access travels
   in the context, so a service can check it was reached through the route it expects.
4. **State changes are same-origin POSTs** [14]. A handler registered as changing state is reachable by POST only,
   and only when `Sec-Fetch-Site` is `same-origin` (W3C Fetch Metadata section 2.3, a working draft), or, when that
   field is absent, `Origin` matches; and a session-bound token matches. `GET` and `HEAD` routes get no way to be
   registered as changing state.
5. **Every response has its policies** [15]. Framing, opener, resource, referrer and content-type-sniffing fields
   are set by default from the origin's configuration; a handler can tighten them and must say so to loosen one.
   Dynamic responses are `Cache-Control: no-store` unless the route says otherwise [7].
6. **Limits everywhere** [6, 12]. Connections, connections per peer, requests per connection, head and content size
   per route, JSON depth and size, time per request, concurrent requests and request rate per account, event streams
   per account, gateway frame sizes and pool sizes. Each has a default and a test that exceeds it. One account at its
   limit does not delay another.
7. **Cookies** [13]: written only with the `__Host-` prefix, `Secure`, `HttpOnly` and `SameSite=Strict`; one per
   origin; a new identifier at sign-in. The kit has no API that writes a session cookie without them.
8. **Nothing secret in a log line** [9]. `Debug` for `Request`, `Response`, `Context`, cookies and tokens prints
   lengths and names, never values, as `httpkit`'s own types do. Error responses do not echo input.
9. **Structural: only the manifest is served** [19]. No request reaches the file system.
10. **The gateway's peer is checked by the operating system** [18]: for a child process, by being the only holder of
    its pipes; for a Unix socket, by its permissions; never a routable address. A frame the service end does not understand closes the connection.
11. **No ambient account.** The session interface returns an account for a cookie; the kit passes it on. It has no
    "current user" outside the `Context` of one request.

Not this kit's: what a session is and where it is stored, sign-in, the Content-Security-Policy's contents, process
confinement, and the mailbox rule that a process can open only one account's files. The kit must not make any of
them harder.

## Milestones

Each ends in something that can be run and shown.

| Milestone | What | Done when |
|---|---|---|
| M0 | Decisions and sources | K1 to K8 in `ROADMAP.md` are answered (they are, as of 2026-12-27); the sections marked "not read" in `docs/sources.md` that a row needs are read |
| M1 | **Driver and `Handler`** | an example binary answers on loopback through a `Handler`; a client that sends a head one octet a second, and one that opens more connections than the limit, are each cut off while another client is served |
| M2 | **Router, access, guards, cookies** | an example with a public route and a session route: no cookie gets nothing from the second; a cross-site POST is refused; a route registered without access does not build; responses carry the default policies |
| M3 | **Gateway** | two processes under two users: a request crosses to the second, which holds a file the first cannot open; a request that sends a forged context in every field a browser can set still arrives with the edge's context; the vectors in `tests/vectors/gateway` pass |
| M4 | **Bundle** | `bundle` writes a manifest for a small fixture build; `serve` serves it with integrity attributes, immutable caching and a chosen variant; a file changed after `bundle` stops the server from starting; a path outside the manifest is 404 |
| M5 | **JSON, event streams, per-account limits** | a handler takes and returns JSON under limits; an event stream stays open through the reverse proxy; an account past its limits is refused while another is not slowed |
| M6 | **Hardening** | the gateway codec and the cookie parser are fuzzed with no panic; a redaction sweep finds no secret in any `Debug` output; the hosting adapter runs the M2 example inside another server |
| M7 | **Templates, by Jinja2** (K9) | the binding builds as a wheel and a Python process answers a gateway exchange using the Rust codec; an example Rust handler renders a sign-in form and a page of hostile sample values through the render peer from ordinary Jinja2 template files, macros and inheritance included; every value arrives escaped because autoescaping is on; an undefined name is an error; the render peer runs with no network |
| M8 | **A Jinja2-compatible engine in Rust** (K10, optional) | one Python test process renders a corpus through Jinja2 and through the Rust engine and reports every difference; the example of M7 runs with no Python installed |

M7 needs M3 (the gateway) and nothing after it. The typed HTML writer (`html.writer`) is separate from both and can
land with M2's error pages.

M1 to M4 are `mxweb`'s M2. M3 fixes the gateway's wire format, which is what `wsgigate` waits for.

## Waiting on other projects

Asks for the owning projects' own sessions; nothing there is edited from here.

| Need | Project | Without it |
|---|---|---|
| A release that contains `conn` | `httpkit` (0.2.0 is unreleased) | a path dependency |
| An interim response other than `100 Continue` | `httpkit` | no `103 Early Hints`; nothing in the first design needs it |
| Secure random octets for tokens and session identifiers | `rngkit` (a plan directory) behind `cryptokit`'s `Random` trait | the application supplies the source |
| SHA-256 and SHA-384 | `cryptokit` | none: required for M4 |
| A Brotli or gzip decoder, to check variants at load | none exists | K4 |
| Peer credentials on a Unix socket; local sockets on Windows | the host crate of `mxweb/ROADMAP.md` W11 | file permissions on Unix; loopback TCP with a secret on Windows, for development only. Since K11 the render peer and `wsgigate` need neither on any platform; this ask matters only for a service under another user on Windows, which is not planned |

## Obligations

| Id | Spec | Status | Where | Evidence | Rung |
|---|---|---|---|---|---|
| `src.read` | docs/sources.md | [ ] | docs | to be written: each section a row cites is marked read | 0 |
| `drv.loop` | `httpkit` `conn` module documentation | [ ] | `-std` driver | to be written: every `feed`, `poll_event`, `poll_transmit`, `on_time` and close stage is driven; a split of the input at every octet gives the same responses | 1 |
| `drv.limits` | threat-model.md 6; this document, requirement 6 | [ ] | `-std` driver | to be written: over the connection limit, the per-peer limit and the request time, each is refused or cut while another client is served | 1 |
| `drv.slow` | `httpkit` `Timeouts` | [ ] | `-std` driver | to be written: a slow head and a stalled reader are closed at the deadline `httpkit` reports | 1 |
| `drv.secure` | `httpkit` `Transport` | [ ] | `-std` driver | to be written: whether the transport was secure comes from configuration; no request field changes it | 1 |
| `hnd.contract` | mxweb architecture.md, "One mechanism: the gateway" | [ ] | core | to be written: the same handler gives the same response called in process and through the gateway | 1 |
| `hnd.content` | this document | [ ] | core | to be written: content over the route's limit is 413 and never reaches the handler; a route that takes none gets none | 1 |
| `hnd.stream` | this document | [ ] | core | to be written: a response of unknown length is written as it is produced and ends cleanly when the client goes away | 5 |
| `route.access` | threat-model.md 1, 21; requirement 3 | [ ] | core router | to be written: a route without a declaration fails to build; a session route without a session is refused before the handler runs | 2 |
| `route.method` | threat-model.md 14; requirement 4 | [ ] | core router | to be written: a state-changing handler cannot be registered on GET or HEAD | 2 |
| `route.target` | `httpkit` `sanitize_path` | [ ] | core router | to be written: matching is on the decoded, checked segments; an encoded slash or dot segment never matches a route | 2 |
| `guard.fetch-site` | W3C Fetch Metadata section 2.3 (working draft; the policy is this kit's, the draft prescribes none); threat-model.md 14 | [ ] | core guards | to be written: `cross-site` and `same-site` POSTs are refused; an invalid value is treated as absent; absent falls back to `Origin` | 2 |
| `guard.token` | threat-model.md 14 | [ ] | core guards | to be written: a POST without the session-bound token is refused; a token of another session is refused | 2 |
| `guard.policies` | threat-model.md 15, 7 | [ ] | core guards | to be written: every response of the example carries the default fields; dynamic ones are `no-store` | 2 |
| `cookie.parse` | RFC 6265 sections 4.2, 5.4 | [ ] | core cookies | to be written: the `Cookie` field is parsed with bounds; a malformed pair is dropped, never guessed | 2 |
| `cookie.write` | RFC 6265 sections 4.1.1, 5.2, 5.3; the `__Host-` prefix and `SameSite` (defining document not located) | [ ] | core cookies | to be written: no session cookie can be written without `__Host-`, `Secure`, `HttpOnly`, `SameSite=Strict`, `Path=/` and no `Domain` | 2 |
| `sess.iface` | threat-model.md 13 | [ ] | core session | to be written: the interface maps a cookie value to an account and kind or to nothing; an in-memory store passes idle and absolute expiry | 2 |
| `ctx.sealed` | requirement 1 | [ ] | core | to be written: no public constructor sets an account; a compile-fail test shows a handler cannot | 2 |
| `ctx.no-cookie` | requirement 2; K6 | [ ] | core, gateway client | to be written: `Cookie` and `Authorization` are absent from what a handler and a gateway peer receive | 3 |
| `gw.frame` | docs/gateway-protocols.md | [ ] | core gateway codec | to be written: the wire format is written down with vectors; every frame type round-trips; every length is checked against the limits before content is read | 3 |
| `gw.context` | requirement 1 | [ ] | core gateway codec | to be written: with every field a browser can set filled with a forged context, the service receives the edge's; an unknown context field is an error | 3 |
| `gw.hello` | docs/gateway-protocols.md | [ ] | core gateway codec | to be written: a version or secret that does not match closes before any request is read | 3 |
| `gw.stream` | this document | [ ] | `-std` gateway | to be written: content streams both ways in bounded memory; a response without `End` is a failure, never a short response | 3 |
| `gw.deadline` | requirement 6 | [ ] | `-std` gateway | to be written: a service that does not answer by the deadline costs the edge one 504 and one closed connection | 3 |
| `gw.peer` | threat-model.md 18; requirement 10 | [ ] | `-std` gateway | to be written: the server end refuses a routable listen address; on Unix the socket's mode admits only the edge's user; the loopback transport refuses to start outside a development setting | 3 |
| `gw.child` | K11; requirement 10 | [ ] | `-std` gateway | to be written: on Windows and on Linux the edge starts a child, exchanges a request over its standard input and output, restarts one that exits, ends one that passes its deadline, and never runs more than the bound; a child that writes anything but a frame to standard output is ended and the exchange fails | 3 |
| `gw.isolation` | threat-model.md 2, 17 | [ ] | example | to be written: the edge's user cannot open the file the service serves, tested at the operating system | 3 |
| `gw.hostile` | this document | [ ] | core gateway codec | to be written: truncated and mutated frames give an error and a closed connection, never a panic or an allocation sized from the peer | 6 |
| `static.manifest` | this document; K3 | [ ] | core bundle, `-cli` | to be written: the manifest format is written down; `bundle` output for the fixture is stable | 4 |
| `static.verify` | requirement 9 | [ ] | core bundle | to be written: a file that does not match its digest stops the start; nothing outside the manifest is served | 4 |
| `static.names` | RFC 8246 section 2 | [ ] | `-cli` | to be written: a file served as immutable has a name that contains a digest of its content | 4 |
| `static.immutable` | RFC 8246 sections 2, 3 | [ ] | core bundle | to be written: hashed files carry `immutable` and `Content-Length`; `index.html` is `no-cache` | 4 |
| `static.encoding` | RFC 9110 section 12.5.3 | [ ] | core bundle | to be written: the selection table (absent field, qvalue 0, `*`, `identity;q=0`, ties) each give the stated variant | 4 |
| `static.vary` | RFC 9110 sections 12.5.5, 8.8.3.3 | [ ] | core bundle | to be written: every response for a file with variants has `Vary: Accept-Encoding`; each variant has its own strong `ETag` | 4 |
| `static.integrity` | W3C SRI section 3.1; threat-model.md 19 | [ ] | core bundle | to be written: `index.html` as served has an `integrity` attribute on each script and style tag, which a browser accepts | 4 |
| `static.origin` | mxweb architecture.md, "Origins" | [ ] | core bundle | to be written: a bundle is served only on its origin | 4 |
| `static.cond` | RFC 9110 sections 13.2.2, 14; `httpkit` `evaluate_preconditions`, `evaluate_range` | [ ] | core bundle | to be written: `If-None-Match` gives 304; a single range gives 206 | 4 |
| `json.limits` | `jsoncore` | [ ] | core | to be written: a body over the size or depth limit is refused before it is parsed in full | 5 |
| `sse.stream` | WHATWG HTML section 9.2 (reader's notes) | [ ] | core | to be written: a browser receives events through the reverse proxy; a comment line keeps the stream open | 5 |
| `acct.limits` | threat-model.md 6 | [ ] | core guards | to be written: an account past its request, concurrency or stream limit is refused, and a second account's latency does not change | 5 |
| `redact.debug` | threat-model.md 9; requirement 8 | [ ] | core | to be written: a sweep over every public type's `Debug` output finds no cookie, token or content | 6 |
| `err.no-echo` | requirement 8 | [ ] | core | to be written: no error response contains octets from the request | 2 |
| `html.writer` | HTML Living Standard 13.3 ("escaping a string"), "Unquoted attribute value syntax" | [ ] | core | to be written: text and quoted attribute values come out escaped per the standard's steps; the writer has no way to emit an unquoted attribute or raw markup from a `str` | 2 |
| `py.binding` | `isotpkit`'s `py/` layout; K9 | [ ] | `py/` | to be written: the wheel builds as `abi3`; the kit's crate still forbids `unsafe`; the Python end passes the same gateway vectors as the Rust end because it is the same code | 7 |
| `tmpl.iface` | `docs/templates.md`, "What was decided" | [ ] | `template` | to be written: a handler calls `render(name, data)` and does not know which engine answers | 7 |
| `tmpl.jinja` | Jinja2's documentation *(web)* | [ ] | render peer | to be written: a template using macros, inheritance, include, filters and whitespace control renders exactly as Jinja2 renders it, because Jinja2 renders it; the versions of Jinja2 and MarkupSafe are pinned | 7 |
| `tmpl.autoescape` | Jinja2 API page *(web)* | [ ] | render peer | to be written: the environment is made with autoescaping on for every template; a hostile value in text and in a quoted attribute arrives escaped | 7 |
| `tmpl.strict` | Jinja2 API page, to be read | [ ] | render peer | to be written: an undefined name fails the render; it is not an empty string | 7 |
| `tmpl.static` | PortSwigger and OWASP on template injection *(web)* | [ ] | render peer | to be written: templates load only from the program's directory; no code path gives request data to `from_string`; data arrives as JSON and no program object reaches a template | 7 |
| `tmpl.confine` | threat-model.md, confinement | [ ] | render peer | to be written: the render peer has no network and no secret, reads templates read-only, and is sent only the data to show, never the context's session | 7 |
| `tmpl.limits` | requirement 6 | [ ] | `template` | to be written: a render that does not answer by the deadline, or answers over the size limit, costs one error page | 7 |
| `tmpl.policy` | requirement 5; CSP Level 3 6.1.10, 7.1 | [ ] | `template` | to be written: a rendered response carries the kit's policies; the script nonce is made by the kit and passed in as data | 7 |
| `tmpl.native` | K10 | [ ] | `template` | to be written: every template of the corpus renders to the same octets through Jinja2 and through the Rust engine, or the difference is listed | 8 |
| `host.adapter` | mxweb architecture.md, "One mechanism: the gateway" | [ ] | example | to be written: the M2 example runs unchanged inside another Rust server through an adapter | 6 |

Spec cells carry a section only where it was read and recorded in `docs/sources.md`. No test exists for any row:
this directory holds no code.

## Non-goals

- TLS, HTTP/2, HTTP/3, WebSocket, `Upgrade`.
- An ORM, form handling, server-side rendering of the browser application.
- A template language of our own. Templates are Jinja2 templates (K9): rendered by Jinja2 itself, or later by an
  engine that is tested against it (K10). A subset or a look-alike was proposed and rejected by the owner.
- Compression at request time.
- Being a reverse proxy or a general API gateway. The gateway here joins one application's own processes.
- A session store, a sign-in flow, or an identity provider client: those are `mxweb`'s sign-in process.
- An async runtime. Threads and blocking sockets under limits (K5).
- Plugins loaded into a process. Extension is a compiled-in `Handler` or another process behind the gateway.
- Python. `wsgigate` is another project and speaks the gateway; this kit contains no Python and no interpreter.
- Running a bundler. The kit reads a build; it does not make one.
