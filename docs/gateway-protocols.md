# Gateway protocols: adopt one or define our own

Written 2026-12-25 for owner decision K2 (`../ROADMAP.md`). `mxweb/docs/architecture.md` left this open: "existing
ones (FastCGI, SCGI, the uWSGI protocol) were not read". They were read on 2026-12-25; what was read, and how, is in
[sources.md](sources.md). Statements marked *(web)* come from a page fetched that day by a research agent and relayed
in summary; they were not re-read by the author.

## What the gateway has to do

From `mxweb/docs/architecture.md` ("One mechanism: the gateway") and `mxweb/docs/threat-model.md`:

1. Carry one request in and one response out over a local socket, with the content of either streamed and bounded.
2. Carry a **context** that the edge and the sign-in process established (account, origin, request id, access
   granted, deadline), in a place that nothing sent by the browser can reach. A handler never sees a cookie.
3. Be small enough to implement twice (Rust for the kit, Python for `wsgigate`) with the same test vectors, and to
   fuzz.
4. Let the service end refuse anything it does not understand, and let either end give up at a deadline.

Requirement 2 is the one that decides. In every protocol below except AJP, what the front end asserts and what the
client sent travel in one namespace, and keeping them apart is a convention the front end must get right on every
request.

## What exists

| Protocol | Is there a specification to cite | Framing | Several requests on one connection | A place for trusted context apart from client fields | Content streaming |
|---|---|---|---|---|---|
| CGI 1.1 | RFC 3875, INFORMATIONAL, independent stream, 2004 (`rfc_info`) | environment variables and standard streams | no | no: section 4.1.18 turns each request field into an `HTTP_` meta-variable beside the server's own | standard streams |
| FastCGI | a vendor document: "FastCGI Specification", Mark R. Brown, Open Market, 1996-04-29; an archived copy on GitHub; no standards body *(web)* | 8-octet record header, content up to 65535 octets, padding *(web)* | yes, by request id *(web)* | no: `FCGI_PARAMS` carries CGI variables in one flat list *(web)* | both ways, a stream ends with an empty record *(web)* |
| SCGI | a personal document: Neil Schemenauer, 2008-06-23, public domain; no standards body *(web)* | one netstring of `name NUL value NUL` pairs, then the content by `CONTENT_LENGTH` *(web)* | no: the connection closes after each response *(web)* | no | request by length; "the format of the response is not specified by this protocol" *(web)* |
| uwsgi | **no specification**: the page documents "the native protocol used by the uWSGI server", and that project says it is "in maintenance mode" *(web)* | 4-octet header, variables bounded by a 16-bit size, content unframed after them *(web)* | none documented *(web)* | no | content unframed |
| AJP13 | **no specification**: a description written in 2000 from the Tomcat 3 source *(web)* | magic, 16-bit length, packets up to 8K *(web)* | no *(web)* | **yes**: typed fields and attributes (`remote_user`, `auth_type`, `secret`) apart from the headers *(web)* | chunks, pulled by the container *(web)* |
| HTTP/1.1 over a Unix socket | none for the binding: nginx documents the `proxy_pass http://unix:` syntax and cites nothing *(web)*. The messages themselves are RFC 9112 | HTTP/1.1 | no | no: context goes in header fields, which the client can also send | chunked |

So: CGI has an RFC, FastCGI and SCGI have a document by their author that can be cited as such, and the uwsgi protocol
and AJP have only an implementation and a description of it.

## What has gone wrong with them

- **One namespace.** httpoxy (2016): a request field `Proxy` becomes the variable `HTTP_PROXY`, which HTTP client
  libraries read as their proxy setting; the page's own summary is "there is no way to trust the value of an `HTTP_`
  env var in a CGI environment" *(web)*. RFC 3875 section 4.1.18 is the rule that does it: the field name "is
  converted to upper case, has all occurrences of `-` replaced with `_` and has `HTTP_` prepended" (read through
  `primarysource`). The same rule makes `X-Account` and `X_Account` one variable *(inference from that sentence)*.
- **Context in headers.** gunicorn's documentation of the fields it trusts from a proxy says the front end must
  ensure they "can not be passed directly from the client", and that connections over a Unix socket are "treated as
  allowed, unconditionally" *(web)*. A front end that forgets to remove one field once has handed the client the
  right to name its own account. That failure is silent and it fails open.
- **A trusted protocol reachable by the wrong peer.** AJP has the separate fields this design wants, and
  CVE-2020-1938 is what happened when its port was reachable: Tomcat "treats AJP connections as having higher trust
  than" HTTP *(web)*. uWSGI's own advice is "never expose a socket speaking the uwsgi protocol to the public
  network" *(web)*. A separate channel for context is necessary and not sufficient: who may connect matters as much.
- **Two parsers.** With HTTP as the inner hop there are two HTTP parsers in a row, and request smuggling lives where
  two disagree (`httpkit/PLAN.md`, "Hostile input"). If both ends are `httpkit` they agree; a Python end would not
  be `httpkit`.

## Options

**A. Our own protocol (recommended).** Length-prefixed frames, one exchange at a time on a connection, and the
context as its own frame type that only the edge constructs. The request head is carried as it was parsed: method,
raw path, raw query, and the field lines as an ordered list with names untouched. Nothing is renamed, so there is no
mapping to collide. Cost: a wire format of ours to specify, test and keep stable; two implementations; no existing
server speaks it. The last point is wanted: a stock reverse proxy pointed at a service socket by mistake gets
nothing.

**B. FastCGI.** It can be made to work: context would be parameters without the `HTTP_` prefix, as `REMOTE_USER` is
used today. It brings multiplexing, padding, three roles and management records that this design does not need and
would have to refuse one by one, a name mapping this design does not want, and a document nobody maintains. Its one
benefit, that nginx and Apache speak it, is a benefit only if something other than our edge talks to a service, which
the architecture rules out (its process table: only the edge faces the browser, and every other process faces the
edge).

**C. HTTP/1.1 over the local socket, `httpkit` at both ends.** No new parser: `httpkit::client` and `httpkit::conn`
exist. Context would be a reserved field that the edge strips from every inbound request and sets itself. It is the
cheapest to build and the easiest to debug, and it rests the isolation between accounts on one strip step never being
skipped. It also gives `wsgigate` an HTTP parser to write in Python, which is the larger and riskier half of that
project.

**D. SCGI, the uwsgi protocol, AJP.** SCGI does not specify its response and closes per request. The other two have
no specification. Not considered further.

## Recommendation

**Accepted by the owner on 2026-12-26** (`../ROADMAP.md`, K2): A, our own protocol.

A. The property the threat model needs (requirement 1: the account is never a request parameter) should hold by the
shape of the frames, not by a filter. The cost is a small codec, and both of its ends are ours.

What is taken from the others: FastCGI's end-of-stream by an explicit frame, not by closing; SCGI's rule that the
length comes first and nothing is read before it is checked against a limit; AJP's typed context; and from AJP's
history, that the service end authenticates its peer by something the operating system enforces (socket permissions,
and a per-start secret where the transport is loopback TCP).

## Sketch, to be fixed by row `gw.frame`

Not a specification. The numbers and the exact layout are decided when the row is built, with vectors that both
implementations must pass.

- **Hello**, once per connection, each way: a magic, a protocol version, the limits the sender will hold to, and on
  loopback TCP the per-start secret. A version or secret that does not match closes the connection.
- **Request**: `Context` frame, `Head` frame, zero or more `Body` frames, `End`.
- **Response**: `Head` frame (status, fields), zero or more `Body` frames, `End`; or `Abort` with a reason code.
- **Context** fields are enumerated, not a map: request id, origin, transport security, peer address as the edge saw
  it, the session's account and kind when there is one, the access the route declared, the deadline. An unknown
  field is an error, not something to skip.
- Every frame has a type octet and a length that is checked against the Hello's limits before any content is read.
- Either side closing the connection cancels the exchange. A response that ends without `End` is a failure, never a
  short response.
- No multiplexing: one exchange at a time, as `httpkit::conn` does for HTTP. A pool of connections gives
  concurrency.
