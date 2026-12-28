# Sources

Read on 2026-12-25. RFC, PEP and W3C text through the `primarysource` tools; a section listed as read was read in
whole. *(web)* marks a page fetched by a research agent that day and relayed in summary: nothing from such a page was
re-read by the author, and quotations from them are as relayed.

## First-party, read in the tree

| Source | Used for | Read |
|---|---|---|
| `mxweb/docs/architecture.md` | the gateway, the kit's parts, bundle serving, origins | whole |
| `mxweb/docs/threat-model.md` | the security requirements | whole |
| `mxweb/ROADMAP.md`, `mxweb/PLAN.md` | W4, W11, W13, W16, W17; milestone M2 | the decisions and the milestone table |
| `httpkit/README.md`, `httpkit/PLAN.md` | what `httpkit` is and excludes | whole |
| `httpkit/crates/httpkit/src/conn.rs` | the engine the driver runs | the module documentation, the public types and signatures, `start_response`; the state machine's body was not read |
| `httpkit/ROADMAP.md` | which `conn.*` rows are `[ok]` | the `conn.*` rows |
| `cryptokit/src/random.rs` | a `Random` trait exists | the trait's presence only |

## Specifications, through `primarysource`

| Source | Used for | Read |
|---|---|---|
| RFC 8246, HTTP Immutable Responses (PROPOSED STANDARD, current, no errata) | `static.immutable` | sections 2, 2.1, 2.2, 3 |
| RFC 9110, HTTP Semantics (INTERNET STANDARD, current) | `static.encoding`, `static.vary` | sections 12.5.3, 12.5.5, 8.8.3.3; and on 2026-12-27 8.4, 8.4.1 to 8.4.1.3 and 12.4.2. **Not read:** 13 (conditional requests), 14 (ranges) |
| RFC 8297, An HTTP Status Code for Indicating Hints (PROPOSED STANDARD, current, no errata) | early hints | sections 2, 3 |
| RFC 3875, CGI 1.1 (INFORMATIONAL, independent stream, current) | the `HTTP_` mapping | section 4.1.18; status by `rfc_info` |
| RFC 6265, HTTP State Management Mechanism (PROPOSED STANDARD, current, 5 verified errata) | cookies | on 2026-12-27: sections 4.1.1, 4.1.2 (non-normative) with 4.1.2.1 to 4.1.2.6, 4.2, and the two verified errata on 4.1.1 (3444, 5518). **Not read:** section 5 (the user agent's algorithm) and section 8. RFC 6265 has no `SameSite` attribute and no name prefixes |
| RFC 7239, Forwarded HTTP Extension (PROPOSED STANDARD, current) | named as the standard form of context in headers | status by `rfc_info`. **Text not read** |
| RFC 10017, OAuth 2.0 for Browser-Based Applications (BCP) | mentions the `__Host-` prefix | a search snippet of section 6.1.3.2 only. The document that defines the prefix was **not located** in `primarysource`: on 2026-12-27 an exact search of the RFCs found only this mention, and `draft-ietf-httpbis-rfc6265bis` is not among the stored drafts (it can be imported) |
| W3C Subresource Integrity (Recommendation, 2016-06-23; a newer level `sri-2` is a working draft) | `static.integrity`, K4 | section 3.1; and on 2026-12-27 section 3.3 (3.3.1 to 3.3.5). `sri-2` was not read |
| W3C Fetch Metadata Request Headers (Working Draft, 2026-09-21) | `guard.fetch-site` | section 2.3. A working draft: it may change |
| PEP 3333 | read for `wsgigate`; see `wsgigate/docs/sources.md` | sections 4.3, 5 to 5.8 |

## Gateway protocols *(web)*

| Source | Used for |
|---|---|
| <https://fastcgi-archives.github.io/FastCGI_Specification.html>, <https://github.com/FastCGI-Archives/FastCGI.com> | FastCGI: author, date, record header, record types, name-value pairs, roles, multiplexing, `FCGI_WEB_SERVER_ADDRS`. That it is unmaintained is the agent's inference; neither page says so |
| <https://python.ca/scgi/protocol.txt> | SCGI: author, date, request format, unspecified response, close per request |
| <https://uwsgi-docs.readthedocs.io/en/latest/Protocol.html>, `ThingsToKnow.html`, the project README | the uwsgi protocol: header, variable sizes, "never expose", maintenance mode |
| <https://nginx.org/en/docs/http/ngx_http_proxy_module.html> | `proxy_pass http://unix:` syntax; no specification cited |
| <https://gunicorn.org/reference/settings/> | trusted proxy headers; Unix socket peers "treated as allowed, unconditionally" |
| <https://httpoxy.org/> | the `HTTP_PROXY` collision and which stacks it reached |
| <https://tomcat.apache.org/connectors-doc/ajp/ajpv13a.html>, <https://tomcat.apache.org/security-9.html> | AJP13's typed attributes; CVE-2020-1938 |

Not verified by anyone: that HTTP over a Unix socket is "only" RFC 9112 on another transport (no page says so; it is
how nginx and gunicorn use it); the name "Ghostcat" for CVE-2020-1938.

## Bundlers and browsers *(web)*

| Source | Used for |
|---|---|
| <https://vite.dev/guide/backend-integration.html>, <https://vite.dev/config/build-options.html> | Vite's manifest and its fields |
| <https://webpack.js.org/plugins/manifest-plugin/>, <https://webpack.js.org/guides/caching/>, <https://webpack.js.org/api/stats/>, <https://webpack.js.org/configuration/output/> | webpack's built-in manifest plugin (5.103), `[contenthash]`, the stats JSON, `output.html.integrity` (5.109) |
| <https://github.com/shellscape/webpack-manifest-plugin>, <https://github.com/waysact/webpack-subresource-integrity>, <https://github.com/webpack-contrib/compression-webpack-plugin> | the third-party plugins |
| <https://esbuild.github.io/api/> | the metafile |
| <https://rollupjs.org/configuration-options/> | no manifest; file name patterns |
| <https://parceljs.org/features/production/> | content hashing; no manifest for a server |
| <https://nginx.org/en/docs/http/ngx_http_gzip_static_module.html>, <https://nginx.org/en/docs/http/ngx_http_gzip_module.html>, <https://github.com/google/ngx_brotli> | how an existing server picks a file compressed at build time; `gzip_vary` is off by default |
| <https://developer.chrome.com/docs/web-platform/early-hints>, <https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/103> | early hints are mostly accepted only over HTTP/2 or later |
| <https://developer.chrome.com/blog/removing-push> | HTTP/2 push disabled by default in Chrome 106 |

Not verified: the default length of the hash in Vite's and esbuild's file names (the pages show eight characters in
examples); esbuild's default name patterns; whether Chrome itself ignores `103` over HTTP/1.1 (the page says "most
browsers").

## Templates (K9), read 2026-12-26

Recorded with the argument in [templates.md](templates.md), which marks each statement. Through `primarysource`:
the WHATWG HTML Living Standard as fetched 2026-12-14 (section 13.3 in part, "Unquoted attribute value syntax",
sections 13.1.2.6 and 4.12.1.3); CSP Level 3 section 6.1.10 and Trusted Types section 4.2.1, both W3C Working Drafts.
*(web)*, by a research agent: Jinja2's templates, API, sandbox and FAQ pages, its PyPI record and GitHub advisories;
MarkupSafe's escaping page; Go's `html/template` package page; the crates.io records and documentation of
minijinja, askama, tera, maud and handlebars; PortSwigger and OWASP on template injection and cross-site scripting;
MDN on Content Security Policy and Trusted Types. First-party: `idpkit/PLAN.md` and `hostpanel/PLAN.md`, for which
pages they serve.

## Names

`python -m projecthub shells names --crates` and `--index`, 2026-12-25. Results are in `../ROADMAP.md`, K1. GitHub was
not checked.

## What the 2026-12-27 readings say

- **Integrity is over the decoded content.** SRI section 3.3.1 applies the digest to the representation data
  "without any content-codings applied", except when the user agent means to consume the content still encoded.
  So one `integrity` value covers `app.js` and its gzip and Brotli variants, and a browser refuses a script or
  style whose variant decodes to something else. This is the 2016 Recommendation; the newer level is a draft.
- **A coded representation is its own representation.** RFC 9110 section 8.4: the sender that applied a coding
  "MUST generate a Content-Encoding header field" listing the codings in order, and other metadata about the
  representation "is about the coded form unless otherwise noted". The manifest therefore keeps a length and a
  validator per variant, as K4 already has a digest per variant.
- **Quality values.** RFC 9110 section 12.4.2: a weight from 0 to 1 with at most three decimal digits, default 1,
  and 0 means "not acceptable".
- **Cookies.** RFC 6265 section 4.1.1 gives the `Set-Cookie` grammar (`cookie-name` is a token; `cookie-value` is
  `cookie-octet`s, optionally in double quotes) with `Expires`, `Max-Age`, `Domain`, `Path`, `Secure` and
  `HttpOnly` only; erratum 3444 makes `path-value` and `extension-av` repeatable. A server "SHOULD NOT" send two
  attributes of one name or two `Set-Cookie` fields with one cookie name. Section 4.2: the `Cookie` field carries
  pairs only, never attributes, and a server "SHOULD NOT rely upon the serialization order". Section 4.1.2.4 says
  `Path` "cannot be relied upon for security".

## The 2026-12-27 fan-out: what five readers found

Five research subagents read what was still owed and left notes in `docs/notes/`; a sixth surveyed the bindings in
the workspace. This session checked one or two claims of each specification note against the source (named at the
top of each file). Everything else below is a reader's finding, not this session's reading.

| Notes | Read | Not read |
|---|---|---|
| [notes/http.md](notes/http.md) | RFC 6265 sections 5 and 8 with errata; RFC 9110 sections 8.8, 13, 14, 15.3.7, 15.4.5, 15.5.17; RFC 7239 sections 4, 5, 6, 8 | RFC 6265 sections 6, 7; RFC 9111; RFC 7239 section 7 |
| [notes/browser.md](notes/browser.md) | HTML (WHATWG Living Standard, snapshot 2026-12-14) sections 9.2, 13.3 and parts of 13.2.5; Fetch Metadata (Working Draft 2026-09-21) sections 3 to 5; CSP Level 3 (Working Draft 2026-10-27) on nonces, inline handlers and `javascript:` | Fetch Metadata 2.1, 2.2, 2.4; CSP3 6.8.4, 6.1.11; the script-data escaped tokenizer states |
| [notes/systemd.md](notes/systemd.md) | systemd 262.2 `systemd.socket`, `systemd.exec`, `systemd.service`; `unix(7)` of man-pages 6.20. The systemd collection opened this time | `sd_listen_fds(3)`, in neither collection: how a service finds its passed socket is unverified |
| [notes/python.md](notes/python.md) *(web)* | Jinja2 3.1.6 API, sandbox and extensions pages; MarkupSafe 3.0.4; PyO3 0.30.1 guide; maturin 1.17.1 guide; Python 3.15.3 library pages | Jinja2 precompilation; one maturin page (404) |

What changes in the plan because of them:

- **`cookie.write`.** RFC 6265's grammar has no `Max-Age=0`: a cookie is deleted with an `Expires` in the past. A
  cookie written without `Path` gets the request's directory, not `/`. `SameSite`, `__Host-` and `__Secure-` do
  not occur anywhere in RFC 6265, so the row's attributes still rest on a document that is not in `primarysource`.
- **`cookie.parse`.** The `Cookie` field carries no attributes and two cookies of one name cannot be told apart;
  the order is not to be relied on. A session cookie that appears twice is therefore refused, not guessed.
- **`static.cond`.** The order of preconditions is fixed (RFC 9110 section 13.2.2: `If-Match`,
  `If-Unmodified-Since`, `If-None-Match`, `If-Modified-Since`, `If-Range`), 412 outranks 304, and a date field is
  ignored when the tag field is present. `Range` is ignored on anything but `GET`. Each coded variant needs its own
  strong entity tag, which fits K4's digest per variant.
- **`sse.stream`.** The response is 200 with `text/event-stream` in UTF-8; an event without `data` is not
  dispatched; the keep-alive is a comment line "every 15 seconds or so". The standard names no header that turns
  off a proxy's buffering, so that part of the row is a test against the real proxy, not a citation.
- **`guard.fetch-site`.** The draft prescribes no server policy. Refusing `cross-site`, and falling back to `Origin`
  when the field is absent, are this kit's rules and are to be written as such. Its section 5.1 asks for `Vary`.
- **`tmpl.policy`.** The nonce "SHOULD be at least 128 bits long" from a cryptographically secure generator (CSP3
  section 7.1, checked) and is new for every response. A nonce never covers an inline event handler or a
  `javascript:` URL, so templates may contain neither.
- **`tmpl.autoescape`.** *(web)* `select_autoescape()` leaves names without an html, htm or xml ending unescaped, so
  the environment is made with `autoescape=True`. No option disables `{% autoescape false %}` or `|safe` inside a
  template. Whether the render peer refuses a template that contains them is a new point under K9.
- **`tmpl.static`.** *(web)* The loader's refusal of `..` is in Jinja2's source, not its documentation. The render
  peer checks names itself.
- **`gw.peer`.** `SocketMode=` defaults to 0666 and the node to root's ownership (checked), so the row's "admits
  only the edge's user" needs `SocketUser=` and `SocketMode=` set, and the parent directory restricted, since
  `unix(7)` warns that some systems ignore a socket's mode. A service checks its peer with `SO_PEERCRED`. An
  abstract socket has no permissions and is not used. The edge runs as a fixed user, not a dynamic one.
- **`py.binding`.** *(web)* PyO3 0.30.1 needs Rust 1.85 and CPython 3.9; its `extension-module` feature is
  deprecated in favour of maturin 1.9.4 or newer; an `abi3` wheel does not load on a free-threaded interpreter; a
  Rust panic reaches Python as `PanicException`, which is a `BaseException`, so `wsgigate`'s `gw.hostile` cannot be
  met by catching `Exception`.
- **Windows.** *(web)* Python's documentation does not list `AF_UNIX` as available on Windows. If Windows is a
  target, the local transport belongs to the Rust side of the binding, or it is something other than a Unix socket.

## Bindings already in the workspace

Surveyed 2026-12-27 by a read-only subagent; nothing was built or run. `isotpkit` is the pattern to follow: the binding
is a workspace member `py/` with `crate-type = ["cdylib"]`, its own lint table that allows `unsafe`, and a root
crate that stays `no_std` with `unsafe_code = "forbid"`, because the root is itself a package and commands without
`--workspace` never build the binding. It uses PyO3 0.30.1 with `abi3-py39`, `maturin>=1.7,<2.0`, maps every error
to `ValueError`, and its CI builds one wheel, installs that wheel and runs `pytest` against it. `fakeprint-python`
is the other shape: a separate repository with a Python package around a `_native` module, typed stubs, and (in an
unmerged branch) a release workflow that builds wheels for five platforms with publishing off unless a variable
turns it on. No binding in the workspace uses the buffer protocol; all pass `bytes`.

Two differences matter here. The gateway's frames are read from a socket, which `isotpkit`'s pure computation never
does, so this binding must release the interpreter lock around blocking reads (`fakeprint-python` does). And
`fakeprint-python` uses PyO3 0.23's names for that, which the reader says changed in later releases; that is the
reader's own knowledge, not something read.

## Not read, and which row waits

| Source | Row |
|---|---|
| The definition of cookie prefixes and `SameSite` (not in RFC 6265; the draft that revises it is not stored) | `cookie.write` |
| `sd_listen_fds(3)` (in no collection) | `gw.peer` |
| `jsoncore`'s limits | `json.limits` |
