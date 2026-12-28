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

## Not read, and which row waits

| Source | Row |
|---|---|
| RFC 6265 sections 5 and 8; the definition of cookie prefixes and `SameSite` (not in RFC 6265; the draft that revises it is not stored) | `cookie.parse`, `cookie.write` |
| WHATWG HTML, server-sent events | `sse.stream` |
| RFC 9110 sections 13 and 14 | `static.cond` |
| Fetch Metadata sections 3 to 5 (deployment and security considerations) | `guard.fetch-site` |
| systemd socket units and sandboxing options | `gw.peer` |
| `jsoncore`'s limits | `json.limits` |
