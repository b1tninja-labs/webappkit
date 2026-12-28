# Templates: is a Jinja2-like engine wanted, and is Python the way to get one?

Written 2026-12-26 for owner decision K9 (`../ROADMAP.md`). **The owner first accepted, then the same day rejected, a Jinja2 look-alike**, asking for Jinja2 compatibility or Jinja2 itself, and added: "remember we have the ability to make python bindings as well". The section "What was decided" below is the plan now; the sections before it are what was read and still stand as fact, but their argument for a subset was not accepted. The owner's words that day:
"maybe consider even a jinja2 like template engine - but thats where i start to think that the ability to use python
wsgi may be useful".

Statements marked *(web)* were read from the named page by a research agent through a summarising fetcher and relayed;
their wording is not quoted as exact. Everything else was read through `primarysource` or in this workspace.

## Who needs a server-rendered page

- `mxweb` does not, for its application: that is a browser build served from a manifest (`../PLAN.md`, "Serving a
  browser build"). It needs an error page and little else.
- `idpkit` does: its front process serves "the sign-in pages, the authorization endpoint, consent"
  (`idpkit/PLAN.md`, process table), and row `ui.frame` says those pages "carry no third-party script". A sign-in page
  that works without the browser build is server-rendered.
- `hostpanel` does: "A page is a template with fields, never the tenant's HTML" (`hostpanel/PLAN.md`, requirement 7,
  row `page.template`: "no tenant value changes the structure of a page").

So the need is real, it is small, and two of its three users put a password field or a tenant's text on the page.
The pages that need templates are the ones where an escaping mistake costs the most.

## What Jinja2 is, as read

- A general text template language, not an HTML one: statements, expressions with filters and tests, calls and
  method calls on objects, loops, macros, inheritance with blocks, include and import, whitespace control, about 50
  built-in filters and 30 tests *(web: jinja.palletsprojects.com, templates page)*.
- **Autoescaping is off by default** *(web: templates page, "The default configuration is no automatic escaping";
  the API page says it is not yet enabled by default)*. `select_autoescape` turns it on by file extension.
- **Escaping is one function, not context-aware** *(web)*: MarkupSafe's `escape()` replaces `& < > ' "`. Its own
  sandbox page says Jinja "only renders text and doesn't understand content like JavaScript". A value inside a
  script block, a URL attribute or an unquoted attribute is the author's to get right with `tojson`, `urlencode` or
  `xmlattr`. `|safe` and `Markup` switch escaping off for a value.
- No formal grammar was found; the implementation appears to be the definition *(web, and not confirmed across the
  whole repository)*. "Jinja2-compatible" therefore has no document to be tested against.
- Jinja2 3.1.6 requires MarkupSafe *(web: PyPI)*. Both are third-party.
- Its advisories are in the parts a careful subset would leave out *(web: the project's GitHub advisories)*:
  CVE-2024-22195, the `xmlattr` filter accepting keys with spaces (attribute injection); CVE-2025-27516, a sandbox
  breakout through the `attr` filter reaching `str.format`; two more sandbox breakouts listed for December 2024.

## What "escaping right" means, from the HTML standard

Read through `primarysource` (`w3c:html`, the WHATWG Living Standard as fetched 2026-12-14, which changes without a
new version):

- Section 13.3, "escaping a string": among its steps, `>` becomes `&gt;`, and in attribute mode `"` becomes
  `&quot;`. The earlier steps were seen only in a search extract and are to be read in full before a row is closed.
- "Unquoted attribute value syntax": such a value must not contain ASCII whitespace, `"`, `'`, `=`, `<`, `>` or a
  grave accent, and must not be empty. An escaper for quoted values does not make an unquoted one safe, so a
  placeholder in an unquoted attribute has to be refused, not escaped.
- Section 13.1.2.6: text in a raw text or escapable raw text element (`script`, `style`, `textarea`, `title`) must
  not contain `</` followed by the element's name and one of tab, LF, FF, CR, space, `>` or `/`. HTML escaping does
  not apply inside `script` and `style`, so it cannot be what protects them.
- Section 4.12.1.3: a `script` element's text must match an ABNF that forbids an unbalanced `<!--` and `<script`;
  the standard's own note recommends writing `<!--`, `<script` and `</script` as `\x3C...` inside script literals
  and calls the parsing of script blocks "a strange and exotic practice".

And two second lines, both W3C Working Drafts that may change:

- CSP Level 3 section 6.1.10: inline `script` blocks "will be blocked unless every policy allows inline script",
  by `unsafe-inline`, a nonce-source or a hash-source that matches the block. The kit already sets a policy on every
  response (`../PLAN.md`, requirement 5), so an injected script block does not run. *(web: MDN)* adds that inline
  event handlers and `javascript:` URLs are also refused under such a policy, and that a policy "is not an
  alternative to sanitizing input"; the sections of CSP 3 that say so were not read.
- Trusted Types section 4.2.1: `require-trusted-types-for 'script'` enforces types at "DOM XSS injection sinks". It
  is about script in the page writing to the document, so it does nothing for a server template.

## The model worth copying is Go's, not Jinja's

Go's `html/template` *(web: pkg.go.dev/html/template)* states its assumption, "template authors are trusted, while
Execute's data parameter is not", and has the parser choose the escaper from where a placeholder sits: HTML text,
attribute, URL, script, style. A URL with a scheme it does not allow is replaced by a marker. A placeholder whose
context depends on a branch, or branches that end in different contexts, is an **error when the template is
loaded**, not a guess. Its typed strings are the only opt-out.

None of the five Rust engines looked at (minijinja, askama, tera, maud, handlebars) describes context-aware
escaping; each applies one escape per template or format *(web: each crate's documentation)*. minijinja has no
required dependency *(web: crates.io)*, which matters only as proof that a Jinja-like engine in Rust needs none: the
portfolio would not depend on it.

## The three ways

| | A. Functions that write HTML | B. A first-party template module | C. Jinja2, in Python behind `wsgigate` |
|---|---|---|---|
| What an author writes | Rust: a typed writer with `text`, `attr`, `url` methods | a template file in a small Jinja-like syntax | a real Jinja2 template |
| Escaping | by the method called; wrong method is a wrong call | by the parser, from the HTML context; ambiguous is refused at start | one HTML escape, off unless switched on; contexts are the author's |
| Third-party code | none | none | Jinja2, MarkupSafe, and in practice a framework |
| Where the page is rendered | the process that holds the route | the same | another process, in another language |
| Template injection | impossible: there is no template | impossible by construction if templates are files of the program and data is a value tree with no methods | possible wherever a string reaches `from_string`; the sandbox "alone is not a solution" *(web)* |
| Existing Jinja2 templates | no | no: like Jinja2, not compatible with it | yes |
| Cost | least; pages are verbose and a designer cannot edit them | a lexer, a parser, an HTML context tracker, a renderer; perhaps the size of the gateway codec | the whole of `wsgigate`, plus Python on the host |

## What Python buys here, and what it does not

`wsgigate` hosts an existing Python application. That is its use, and it stands.

It is a poor answer to "we need templates":

- A template engine does not need WSGI. If rendering were all that was wanted from Python, the gateway, a second
  process and an interpreter are a long way round to a text substitution.
- The pages in question are `idpkit`'s sign-in and consent pages and `hostpanel`'s tenant pages. Rendering those in
  a Python process puts the password form behind third-party code and gives up the one property a first-party
  engine can have that Jinja2 does not: escaping decided by the parser.
- The edge forwards no cookie (K6), so a Python application behind the gateway is not where a session is made
  anyway.

It is the right answer to a different request: "run this existing Flask or Django application, with its templates,
behind our edge". That is `wsgigate`'s plan already, and K9 does not change it.

## What was decided

**Templates are Jinja2 templates.** Not a subset, not a look-alike. Two ways to have that, in this order:

**Stage 1: Jinja2 itself, in a Python process behind the gateway.** It is the only thing that is Jinja2-compatible
by definition, since the language has no specification to be compatible with.

- A Rust handler calls `render(name, data)`. The kit sends the template's name and a JSON value tree to a **render
  peer**, a small Python process that holds a Jinja2 environment over the program's template directory, and gets
  octets back. It is an ordinary gateway exchange with a JSON body, not a new frame type. Handlers, guards, sessions
  and the context stay in Rust; the render peer is given only the data to show.
- The same Python end hosts a whole WSGI application when that is what is wanted (`wsgigate`); that application
  uses Jinja2 directly.
- **The Python end's gateway codec is the kit's Rust codec, through a binding**, not a second implementation. The
  portfolio already builds these with PyO3 and maturin (`isotpkit` keeps its binding in `py/` so the crate itself
  stays without `unsafe`; `fakeprint-python` builds an `abi3` wheel). One codec, one set of vectors, and the frame
  rules cannot drift between two languages. The binding crate is separate from the kit's crate for the reason
  `isotpkit` gives: the PyO3 macros cannot live under `forbid(unsafe_code)`.
- What still holds from the sections above, as configuration of real Jinja2 and not as a different language:
  autoescaping is switched **on** for every template when the environment is made (it is off by default *(web)*);
  templates are files of the program and no request data is ever passed to `from_string`; data crosses as JSON, so
  a template sees dicts, lists, strings and numbers and never a program object; an undefined name is an error and
  not an empty string (Jinja2 has a strict undefined; its API page is to be read for the exact name); the kit's
  response policy and nonce are applied by the Rust side to whatever comes back.
- Jinja2's escaping is still one function for every context. Authors use `tojson`, `urlencode` and quoted
  attributes as Jinja2's documentation says, and the kit's Content-Security-Policy is the second line. A load-time
  check that flags a `{{ }}` inside a script block or an unquoted attribute can be added as a lint over the same
  templates without changing what they mean.
- The cost, said plainly: Python, Jinja2 and MarkupSafe become run-time dependencies of any application that
  renders a page this way, `idpkit`'s sign-in page included, and a wheel has to be built per platform. The render
  peer is confined like any other process of the application: no network, no secrets, read-only templates.

**Stage 2, optional and later: a first-party engine in Rust that is Jinja2-compatible, measured against Jinja2.**

- Same `render(name, data)` interface, so an application moves from the render peer to the in-process engine by
  configuration and Python drops out of its run-time.
- "Compatible" has a test, not a claim: the binding lets one Python test process render every template in a corpus
  through both Jinja2 and the Rust engine and compare octets. The corpus is Jinja2's own test suite and
  documentation examples plus every template the portfolio's applications ship. A difference is a bug in the Rust
  engine or a documented, listed deviation.
- Because data is JSON, the Python surface to imitate is bounded: the methods of `dict`, `list` and `str` that
  templates call, Python's truthiness, slicing and string formatting, not arbitrary objects. That is still large:
  about 50 filters and 30 tests, macros, `call`, inheritance with `super()`, import, whitespace control *(web)*.
- minijinja shows a Jinja2-like engine in Rust needs no dependency *(web)*; how complete its compatibility is was
  not confirmed, and the portfolio would write its own in any case.
- It is not started until Stage 1 is serving pages, and whether it is ever built is K10.

## Open within K9

The owner accepted the two recommendations here on 2026-12-27 ("go with your recommendations for the rest"). The
last two points had none and stay open.

- Where the render peer's Python lives. Settled: in `wsgigate`'s repository, which already has the Python end of
  the gateway, as a second entry point beside the WSGI runner.
- Whether an application may also keep templates out of Python's reach entirely by writing its two or three pages
  with the typed HTML writer (`html.writer`). Settled: yes; `render` is for pages someone will want to edit.
- Translation: Jinja2 does it through an extension *(web)*; whether it is enabled is not planned.
- Pinning: which Jinja2 and MarkupSafe versions, and whether MarkupSafe's optional compiled speedups are allowed or
  the pure Python path is required. Read on 2026-12-27 *(web)* (`notes/python.md`): Jinja2 3.1.6 and MarkupSafe 3.0.4 are
  current; Jinja2 asks only for `MarkupSafe>=2.0`; PyPI carries compiled MarkupSafe wheels and no pure-Python one,
  and the fallback to pure Python is in its source, not its documentation. The choice is still the owner's.
- New on 2026-12-27: no Jinja2 option disables `{% autoescape false %}` or `|safe` inside a template *(web)*. Whether the
  render peer refuses templates that use them, and whether that still counts as Jinja2 itself, is open.

## Not read

- CSP Level 3 on inline event handlers and `javascript:` navigation; the full "escaping a string" steps of HTML
  13.3; the HTML tokenizer's states (section 13.2.5), which decide how small the context tracker can be.
- Go's `html/template` source and its design document; only the package page was read, by an agent.
- MarkupSafe's exact replacement strings; how complete minijinja's or askama's Jinja2 compatibility is.
- OWASP's current testing guide page on template injection (version 4.2 was read) *(web)*.
