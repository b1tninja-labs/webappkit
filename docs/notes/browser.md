# Browser specifications read for webappkit

> Reader's notes, 2026-12-27. Written by a research subagent for this plan and kept as it wrote them. The plan's
> session spot-checked the nonce length and source (CSP3 section 7.1) against the source and each held; the rest is unchecked. Where a
> note and the source disagree, the source wins. What the plan took from these notes is in `../sources.md`.

Read on 2026-12-27 through the `primarysource` MCP `w3c_*` tools only. Every quotation below is copied from the tool's output with link markup removed and nothing else changed. Section numbers are the ones the tool printed.

## Documents and their status as the tool reports them

| Ref prefix | Title | Status and date as reported |
| --- | --- | --- |
| `w3c:html` | HTML Standard | "WHATWG Living Standard fetched 2026-12-14" |
| `w3c:fetch-metadata` | Fetch Metadata Request Headers | "W3C Working Draft, 2026-09-21" |
| `w3c:CSP3` | Content Security Policy Level 3 | "W3C Working Draft, 2026-10-27" |

Warnings the tool attached, verbatim:

- HTML: "WHATWG Living Standard as fetched 2026-12-14: it changes without a new version, so the text may differ from what it says now; W3C's Recommendation of 2021-01-28 is a different text".
- Fetch Metadata and CSP3: "Working Draft: still being edited, it may change or be dropped".

Provenance oddity to know about: the tool's outline header for HTML reads "w3c:html@20210128, WHATWG Living Standard fetched 2026-12-14", and its continuation refs are spelled `w3c:html@20210128§...`. The version tag carries the date of the W3C Recommendation while the cite line and the text (which mentions `customelementregistry`) are the Living Standard as fetched 2026-12-14. I cite it as the Living Standard fetched 2026-12-14; anyone pinning a version should not take `@20210128` to mean the 2021 text.

HTML is in the `w3c` collection under shortname `html`; no other collection was needed.

---

## 1. Server-sent events (HTML Living Standard, fetched 2026-12-14)

Read in full: `w3c:html§9.2` (9.2.1 through 9.2.10) and `w3c:html§17.7` (the `text/event-stream` registration).

### Response status and media type

- The browser fails the connection for anything but 200 with the right type: "if res's status is not 200, or if res's `Content-Type` is not `text/event-stream`, then fail the connection" (`w3c:html§9.2.2`, constructor step 15.3).
- Failing is final: "Once the user agent has failed the connection, it does *not* attempt to reconnect." (`w3c:html§9.2.3`).
- Stopping a client on purpose (non-normative introduction): "a client can be told to stop reconnecting using the HTTP 204 No Content response code" (`w3c:html§9.2.1`).
- Overload: "Servers should use a 5xx status code to indicate capacity problems, as this will prevent conforming clients from reconnecting automatically." (`w3c:html§17.7`, security considerations).
- Charset parameter: "The parameter's value must be \"`utf-8`\". This parameter serves no purpose; it is only allowed for compatibility with legacy servers." (`w3c:html§17.7`).
- Redirects (non-normative): "Event stream requests can be redirected using HTTP 301 and 307 redirects as with normal HTTP requests." (`w3c:html§9.2.1`).
- The request the browser sends: "User agents may set (`Accept`, `text/event-stream`) in request's header list." and "Set request's cache mode to \"`no-store`\"." (`w3c:html§9.2.2`, steps 10 and 11). The `Accept` header is a "may", so a server cannot require it.
- Intended use: "Finite resources are not expected to be labeled with this type." (`w3c:html§17.7`).

### Encoding and line endings

- "Event streams in this format must always be encoded as UTF-8." (`w3c:html§9.2.5`).
- "Lines must be separated by either a U+000D CARRIAGE RETURN U+000A LINE FEED (CRLF) character pair, a single U+000A LINE FEED (LF) character, or a single U+000D CARRIAGE RETURN (CR) character." (`w3c:html§9.2.5`).
- A leading BOM is tolerated: "The UTF-8 decode algorithm strips one leading UTF-8 Byte Order Mark (BOM), if any." (`w3c:html§9.2.6`, note).

### Grammar

The ABNF productions that matter to a writer (`w3c:html§9.2.5`), each quoted exactly:

- "event         = *( comment / field ) end-of-line"
- "comment       = colon *any-char end-of-line"
- "field         = 1*name-char [ colon [ space ] *any-char ] end-of-line"
- "end-of-line   = ( cr lf / cr / lf )"

Consequence for a writer, stated by the parsing rules rather than by me: a value can never contain LF or CR, because `any-char` is "a scalar value other than U+000A LINE FEED (LF) or U+000D CARRIAGE RETURN (CR)" (`w3c:html§9.2.5`). A multi-line payload therefore has to be sent as several `data` lines.

### How a line is interpreted

All from `w3c:html§9.2.6`:

- Blank line: "If the line is empty (a blank line)" then "Dispatch the event".
- Comment: "If the line starts with a U+003A COLON character (:)" then "Ignore the line."
- Field with value: "If value starts with a U+0020 SPACE character, remove it from value." Only one space is removed; the standard's own example says the stream `data:test` and `data: test` "fires two identical events" because "the space after the colon is ignored if present".
- Field without colon: "using the whole line as the field name, and the empty string as the field value".
- "Field names must be compared literally, with no case folding performed."
- Unknown field names: "The field is ignored."
- Truncated tail: "Once the end of the file is reached, any pending data must be discarded. (If the file ends in the middle of an event, before the final empty line, the incomplete event is not dispatched.)"

### The four fields

All from `w3c:html§9.2.6`:

- `event`: "Set the event type buffer to the field value."
- `data`: "Append the field value to the data buffer, then append a single U+000A LINE FEED (LF) character to the data buffer." On dispatch: "If the data buffer's last character is a U+000A LINE FEED (LF) character, then remove the last character from the data buffer."
- `id`: "If the field value does not contain U+0000 NULL, then set the last event ID buffer to the field value. Otherwise, ignore the field."
- `retry`: "If the field value consists of only ASCII digits, then interpret the field value as an integer in base ten, and set the event stream's reconnection time to that integer. Otherwise, ignore the field." The unit is given where the value is defined: "A reconnection time, in milliseconds." (`w3c:html§9.2.2`).

Dispatch rules a server must know:

- An event with no data is not delivered: "If the data buffer is an empty string, set the data buffer and the event type buffer to the empty string and return." (`w3c:html§9.2.6`, dispatch step 2). The id is still recorded first, because step 1 is "Set the last event ID string of the event source to the value of the last event ID buffer."
- The id is sticky: "The buffer does not get reset, so the last event ID string of the event source remains set to this value until the next time it is set by the server." (`w3c:html§9.2.6`, dispatch step 1).
- Default type (non-normative): "The default event type is \"message\"." (`w3c:html§9.2.1`).
- An empty `id` clears it, from the standard's worked example: "an \"id\" field, this time with no value, which resets the last event ID to the empty string (meaning no `Last-Event-ID` header will now be sent in the event of a reconnection being attempted)" (`w3c:html§9.2.6`).
- The last event needs its blank line: "the last still has to end with a blank line, the end of the stream is not enough to trigger the dispatch of the last event" (`w3c:html§9.2.6`, same example).

### Reconnection and Last-Event-ID

- When the body ends cleanly the browser reconnects: "if res is not a network error, then reestablish the connection" (`w3c:html§9.2.2`, step 14).
- Delay: "Wait a delay equal to the reconnection time of the event source." then "Optionally, wait some more. In particular, if the previous attempt failed, then user agents might introduce an exponential backoff delay" (`w3c:html§9.2.3`, steps 2 and 3).
- The header is sent only when there is an id: "If the `EventSource` object's last event ID string is not the empty string" then "Set (`Last-Event-ID`, lastEventIDValue) in request's header list." (`w3c:html§9.2.3`, step 5.3).
- What the header carries: "The `Last-Event-ID`` HTTP request header reports an `EventSource` object's last event ID string to the server when the user agent is to reestablish the connection." (`w3c:html§9.2.4`).
- Its value space is not finished: "It is essentially any UTF-8 encoded string, that does not contain U+0000 NULL, U+000A LF, or U+000D CR." (`w3c:html§9.2.4`, which points at whatwg/html issue #7363 "to define the value space better").

The standard says nothing in the sections read about what a server must do with a `Last-Event-ID` it receives (replay, ignore, reject). That is the application's decision.

### Authoring notes: proxies, buffering, chunking, connection limits

All from `w3c:html§9.2.7` unless marked:

- Keep-alive: "To protect against such proxy servers, authors can include a comment line (one starting with a ':' character) every 15 seconds or so." The reason given: "Legacy proxy servers are known to, in certain cases, drop HTTP connections after a short timeout."
- Chunking: "Authors are also cautioned that HTTP chunking can have unexpected negative effects on the reliability of this protocol, in particular if the chunking is done by a different layer unaware of the timing requirements. If this is a problem, chunking can be disabled for serving event streams."
- Connection limit: "Clients that support HTTP's per-server connection limitation might run into trouble when opening multiple pages from a site if each page has an `EventSource` to the same domain." The remedies listed are "unique domain names per connection", letting the user enable or disable it per page, "or by sharing a single `EventSource` object using a shared worker".
- Correlating connections: "It is better to include a unique identifier in the document when it is served and then pass that identifier as part of the URL when the connection is established."
- Buffering is addressed to user agents, not servers: "UAs should ensure that appropriate buffering is used. In particular, while line buffering with lines are defined to end with a single U+000A LINE FEED (LF) character is safe, block buffering or line buffering with different expected line endings can cause delays in event dispatch." (`w3c:html§9.2.5`).

Not said in the sections read: no number is given for the per-server connection limit; no response header for disabling proxy buffering is named; no cache-control response header is required of the server. Anything `sse.stream` says about `X-Accel-Buffering`, `Cache-Control` or a limit of six connections needs another source.

### Cross-origin

- "An event stream from an origin distinct from the origin of the content consuming the event stream can result in information leakage. To avoid this, user agents are required to apply CORS semantics." (`w3c:html§17.7`).
- Credentials: "Setting `withCredentials` to true will set the credentials mode for connection requests to url to \"`include`\"." (`w3c:html§9.2.2`).

---

## 2. Fetch Metadata Request Headers (W3C Working Draft, 2026-09-21)

Read in full: `w3c:fetch-metadata§1` (with 1.1), `§3`, `§4` (4.1 to 4.4), `§5` (5.1, 5.2). Section 2.3 was read by an earlier session and not re-read. Sections 2.1, 2.2 and 2.4 (the definitions and value lists of `Sec-Fetch-Dest`, `Sec-Fetch-Mode`, `Sec-Fetch-User`) were NOT read by me.

### The main finding: the draft prescribes no server policy

Sections 3, 4 and 5 contain no normative requirement on a server and no recommended policy. They describe what the user agent sends. The only statements about server behaviour are permissive and in the introduction and considerations:

- Purpose: "we enable applications to quickly reject requests based on testing a set of preconditions. That work can even be lifted up above the application layer (to reverse proxies, CDNs, etc) if desired." (`w3c:fetch-metadata§1`).
- "Ideally, the server could reject these requests *a priori* rather than delivering them to the application backend." (`w3c:fetch-metadata§1`).

So the `guard.fetch-site` row's rule (refuse `cross-site` and `same-site` POSTs, fall back to `Origin` when absent) is webappkit's own policy. Nothing in sections 3 to 5 states it, and nothing there mentions falling back to `Origin` or `Referer`.

### When the headers are absent

- The one stated cause of absence: "If r's current URL is not an potentially trustworthy URL, return." (`w3c:fetch-metadata§3`, step 1 of "append the Fetch metadata headers for a request"). The headers are then not set at all.
- When they are set, all four steps run: "Set the `Sec-Fetch-Dest` header for r." / "Set the `Sec-Fetch-Mode` header for r." / "Set the `Sec-Fetch-Site` header for r." / "Set the `Sec-Fetch-User` header for r." (`w3c:fetch-metadata§3`, steps 2 to 5).
- The sections read say nothing about what a server should do when the headers are missing, nothing about older browsers, and nothing about non-browser clients. Absence being "allow", "deny" or "fall back" is undecided by this text.

### Sec-Fetch-Site

- Redirects: "will send `cross-site` if any URL in the list is cross-site to the request's current URL, `same-site` only if all URLs in the list are same-site with the request's current URL, and `same-origin` only if all URLs in the list are same-origin with the request's current URL" (`w3c:fetch-metadata§4.1`).
- A chain that returns home stays tainted: "the final request's `Sec-Fetch-Site` value would still be `cross-site`" (`w3c:fetch-metadata§4.1`, worked example).
- `none` is for direct user action: "The latter will be distinguished with a value of `none`, as no specific site is actually responsible for the request, and it makes sense to allow servers to treat them as trusted, as they somehow represent a user's direct intent." (`w3c:fetch-metadata§4.3`).
- `none` survives redirects, as a note only: "it seems reasonable to maintain that value through redirects in order to support the common case of copy/pasting shortlinks into the address bar" (`w3c:fetch-metadata§4.1`).
- The boundary is fuzzy by the draft's own admission: "This somewhat poorly defined phrase is pulled from HTML" and "Each user agent is likely to have a distinct set of interactions which might fall into one or the other category" (`w3c:fetch-metadata§4.3`).
- Site-controlled navigations are not `none`: a link's context menu is treated "as site-controlled", and for Ctrl-click "the same arguments and conclusions apply here" (`w3c:fetch-metadata§4.3`).
- History navigation is unspecified: the list item "Navigation through history (e.g. a user agent's \"back\" button):" has no text after the colon (`w3c:fetch-metadata§4.3`).

### Why the value can be trusted

- "Each of the headers defined in this document is prefixed with `Sec-`, which makes them all forbidden response-header names, and therefore unmodifiable from JavaScript." (`w3c:fetch-metadata§4.2`). The draft's wording is "forbidden response-header names"; I record it as written.
- The claim is about page script in a browser only: "This will prevent malicious websites from convincing user agents to send forged metadata along with requests" (`w3c:fetch-metadata§4.2`). Nothing here covers a non-browser client that sets the header itself.

### Extensions

- "If an extension does not have permission to access to a given URL, its requests to that URL could contain a `Sec-Fetch-Site` header whose value is `cross-site`, just as a normal web request would. If the extension does have access to a given URL, the `Sec-Fetch-Site` value could be `same-origin`." (`w3c:fetch-metadata§4.4`). Both are "could", addressed to user agents that are "encouraged" to do so.
- "The `Origin` header could be included with outgoing requests from extension contexts, with an implementation-defined value" (`w3c:fetch-metadata§4.4`).

### Sec-Fetch-Mode and Sec-Fetch-Dest

Sections 3, 4 and 5 say nothing about how a server should use either beyond setting them (section 3). The only material is the introduction's examples: a `picture` element produces "Sec-Fetch-Dest: image", "Sec-Fetch-Mode: no-cors", "Sec-Fetch-Site: cross-site"; a clicked same-origin link produces "Sec-Fetch-Dest: document", "Sec-Fetch-Mode: navigate", "Sec-Fetch-Site: same-origin", "Sec-Fetch-User: ?1" (`w3c:fetch-metadata§1.1`). The intuition offered is "it seems pretty unlikely that a \"Transfer all my money\" endpoint on a bank's server would expect to be referenced from an `img` tag" (`w3c:fetch-metadata§1`).

### Caching

- "If a given endpoint's response depends upon the values the client delivers in a Fetch metadata header, developers should be careful to include an appropriate `Vary` header" with the example "`Vary: Accept-Encoding, Sec-Fetch-Site`" (`w3c:fetch-metadata§5.1`). A guard that changes the response by `Sec-Fetch-Site` on a cacheable route must add it.
- Each header is one token: "a series of simple headers, each of which contains only a single token" (`w3c:fetch-metadata§5.2`).

---

## 3. Content Security Policy Level 3 (W3C Working Draft, 2026-10-27)

Read in full: `w3c:CSP3§2.3.1`, `§4.2.3`, `§4.2.4`, `§6.1.10.3`, `§6.1.12` (with 6.1.12.1), `§6.7.3` (6.7.3.1 to 6.7.3.3), `§6.8.2`, `§7.1`, `§7.2` (7.2.1, 7.2.2), `§7.3`, `§8.3`, `§8.5`. Section 6.1.10 itself was read by an earlier session and not re-read.

### Generating the nonce

- "If a server delivers a nonce-source expression as part of a policy, the server MUST generate a unique value each time it transmits a policy." (`w3c:CSP3§7.1`).
- "The generated value SHOULD be at least 128 bits long (before encoding), and SHOULD be generated via a cryptographically secure random number generator" (`w3c:CSP3§7.1`).
- Grammar: "nonce-source  = \"'nonce-\" base64-value \"'\"" and "base64-value  = 1*( ALPHA / DIGIT / \"+\" / \"/\" / \"-\" / \"_\" )*2( \"=\" )" (`w3c:CSP3§2.3.1`).
- The browser compares strings and decodes nothing: "Nonces, however, are strict string matches" and "the user agent doesn't actually care about any underlying value, nor does it do any decoding of the nonce-source value" (`w3c:CSP3§2.3.1`, note). The value in the header and the value in the `nonce` attribute must be the same characters.
- The trade-off the draft states: "Using a nonce to allow inline script or style is less secure than not using a nonce, as nonces override the restrictions in the directive in which they are present." (`w3c:CSP3§7.1`, note).

### What a nonce covers and what it does not

- Match rule: "If expression matches the `nonce-source` grammar, and element has a `nonce` attribute whose value is expression's `base64-value` part, return \"`Matches`\"." (`w3c:CSP3§6.7.3.3`, step 2.1.1), and that step runs only "If type is \"`script`\" or \"`style`\"".
- The limit, in one sentence: "Nonces only apply to inline `script` and inline `style`, not to attributes of either element or to `javascript:` navigations." (`w3c:CSP3§6.7.3.3`, note).

### `'unsafe-inline'` and how a nonce switches it off

- "A source list allows all inline behavior of a given type if it contains the `keyword-source` expression `'unsafe-inline'`, and does not override that expression" (`w3c:CSP3§6.7.3.2`).
- The override: "If expression matches the `nonce-source` or `hash-source` grammar, return \"`Does Not Allow`\"." (`w3c:CSP3§6.7.3.2`, step 2.1).
- `'strict-dynamic'` overrides it too for scripts: "If type is \"`script`\", \"`script attribute`\" or \"`navigation`\" and expression matches the keyword-source \"`'strict-dynamic'`\", return \"`Does Not Allow`\"." (`w3c:CSP3§6.7.3.2`, step 2.2).
- The draft's own example of a list where `'unsafe-inline'` is dead: "http://example.com 'unsafe-inline' 'nonce-abc'" (`w3c:CSP3§6.7.3.2`).

A policy whose `script-src` carries a nonce therefore blocks every inline event handler and every `javascript:` URL, whether or not `'unsafe-inline'` is also written.

### Inline event handlers

- Type names: "The valid values for type are \"`script`\", \"`script attribute`\", \"`style`\", and \"`style attribute`\"." (`w3c:CSP3§4.2.3`, note).
- Which directive answers: for "`script attribute`" the algorithm says "Return `script-src-attr`." (`w3c:CSP3§6.8.2`).
- "The script-src-attr directive applies to event handlers and, if present, it will override the `script-src` directive for relevant checks." (`w3c:CSP3§6.1.12`).
- `script-src` runs the same inline check when it is the governing directive: "If the result of executing § 6.7.3.3 Does element match source list for type and source? on element, this directive's value, type, and source, is \"`Does Not Match`\", return \"`Blocked`\"." (`w3c:CSP3§6.1.10.3`, step 4).
- The only route besides `'unsafe-inline'` is a hash plus a keyword: "If the \"`'unsafe-hashes'`\" source expression is present, they will also apply to event handlers, style attributes and `javascript:` navigations." (`w3c:CSP3§6.7.3.3`, note). The gating step is "If type is \"`script`\" or \"`style`\", or unsafe-hashes flag is `true`" (`w3c:CSP3§6.7.3.3`, step 5).
- The draft advises against it (non-normative): "The capabilities `'unsafe-hashes'` provides is useful for legacy sites, but should be avoided for modern sites." and the reason: "that script becomes available for an attacker to inject as `<script>transferAllMyMoney()</script>`" (`w3c:CSP3§8.3`).
- `'unsafe-inline'` "cannot be used in conjunction with nonces or hashes" (`w3c:CSP3§8.3`, non-normative).

### `javascript:` navigation

- Checked after the ordinary navigation directives: "If result is \"`Allowed`\", and if navigation request's current URL's scheme is `javascript`" (`w3c:CSP3§4.2.4`, step 4).
- With type "`navigation`" and no element: "If directive's inline check returns \"`Allowed`\" when executed upon null, \"`navigation`\", policy, and navigation request's current URL, skip to the next directive." (`w3c:CSP3§4.2.4`, step 4.1.1.2).
- Governing directive: for "`script`" and "`navigation`" the algorithm says "Return `script-src-elem`." (`w3c:CSP3§6.8.2`). Fallback from `script-src-elem` to `script-src` goes through "§ 6.8.4 Should fetch directive execute", which I did NOT read.
- A nonce cannot allow it (the note quoted above); only `'unsafe-inline'` with no nonce or hash present, or `'unsafe-hashes'` with a matching hash.

### Nonce hijacking: what the HTML writer must not allow

- The attack: injected text "`<script src='https://evil.com/evil.js' `" before a nonced script yields "a `script` element with a `src` attribute pointing to a malicious payload, an attribute named `</p>`, an attribute named \"`<script`\", a `nonce` attribute, and a second `src` attribute which is helpfully discarded as duplicate by the parser" (`w3c:CSP3§7.2.1`).
- The browser's mitigation: "If attribute's name contains an ASCII case-insensitive match for \"`<link`\", \"`<script`\", or \"`<style`\", return \"`Not Nonceable`\"." and the same test on "attribute's value" (`w3c:CSP3§6.7.3.1`, steps 2.1 and 2.2).
- Consequence for a legitimate page: a nonced `script` element whose own attribute name or value contains one of those three strings loses its nonce. A writer should never put such text into an attribute of a nonced script.
- The mitigation is incomplete and unstable: "we should probably consider this algorithm as \"at risk\" until we know its impact" (`w3c:CSP3§6.7.3.1`) and, for duplicate attributes, "Currently the HTML spec's parsing algorithm removes this information before the § 6.7.3.1 Is element nonceable? algorithm can be run which makes it impossible to actually detect duplicate attributes." (`w3c:CSP3§7.2.1`).
- Exfiltration through attributes: "The `nonce` section talks about mitigating these types of attacks by hiding the nonce from the element's content attribute and moving it into an internal slot." (`w3c:CSP3§7.2.2`). The HTML section it refers to was NOT read.

### `base-uri` alongside a nonce

- "if an attacker can inject a `base` element, then an otherwise safe page can be subverted when relative URLs are resolved" (`w3c:CSP3§7.3`).
- "it is advisable to set an explicit `base` element on every page, or to limit the ability of an attacker to inject their own `base` element by setting a `base-uri` directive in your page's policy. For example, `base-uri 'none'`." (`w3c:CSP3§7.3`).

### "Strict CSP" (non-normative)

- "*script-src*: Only use *nonce* source-expression and/or *hash* source-expression with the \"'strict-dynamic'\" keyword-source." with the caution "it should be avoided when possible" about `'strict-dynamic'` (`w3c:CSP3§8.5`).
- "*base-uri*: Specify a value of either \"'self'\" or \"'none'\"." (`w3c:CSP3§8.5`).
- With `'strict-dynamic'`, script added by script is allowed: "If type is \"`script`\", and element is not parser-inserted, return \"`Matches`\"." (`w3c:CSP3§6.7.3.3`, step 5.2.1.1).

### Violation reporting detail

- "If directive's value contains the expression \"`'report-sample'`\", then set violation's sample to the substring of source containing its first 40 characters." (`w3c:CSP3§4.2.3`, step 3.1.6).
- Report-only policies do not block: the result becomes "`Blocked`" only "If policy's disposition is \"`enforce`\"" (`w3c:CSP3§4.2.3`, step 3.1.8).

---

## 4. HTML escaping and the contexts a writer must distinguish (HTML Living Standard, fetched 2026-12-14)

Read: `w3c:html§13.3` in full (one page up to paragraph 132, then paragraphs 133 to 139, which hold the escaping steps and after which the tool offered no further page), `§13.1.2` (first page only), `§13.1.2.3`, `§unquoted`, `§13.1.2.6`, `§13.2.5` introduction and states 13.2.5.1 to 13.2.5.10, `§13.2.5.36`, `§13.2.5.38`, `§13.2.6.2`, `§scriptTag`, and the outline of 13.2.5 for the list of state names.

### "Escaping a string", in full

The heading is 13.3 "Serializing HTML fragments"; the steps are its paragraphs 133 to 139 (`w3c:html§13.3¶133`). Complete text:

- "Escaping a string (for the purposes of the algorithm above) consists of running the following steps:"
- "1. Replace any occurrence of \"`&`\" character by \"`&amp;`\"."
- "2. Replace any occurrences of the U+00A0 NO-BREAK SPACE character by \"`&nbsp;`\"."
- "3. Replace any occurrences of the \"`<`\" character by \"`&lt;`\"."
- "4. Replace any occurrences of the \"`>`\" character by \"`&gt;`\"."
- "5. If the algorithm was invoked in the *attribute mode*, then replace any occurrences of the \"`\"`\" character by \"`&quot;`\"."

What follows from the text:

- There are five steps and the ampersand is first.
- In the text as fetched, steps 3 and 4 are unconditional, so `<` and `>` are escaped in attribute mode as well as in text. This is worth checking against whatever the earlier note assumed.
- U+00A0 is escaped in both modes.
- The apostrophe is not escaped in either mode. The algorithm is safe only for a double-quoted attribute, which is how the serializer uses it: "append U+0020 SPACE, the attribute's serialized name as described below, \"`=\"`\", the attribute's value, escaped as described below in *attribute mode*, and U+0022 (\")." (`w3c:html§13.3`). A writer that follows these steps must emit double-quoted attributes only.
- These steps are defined for serializing a DOM, "for the purposes of the algorithm above". The standard does not present them as a general sanitizer.

### Where the serializer does not escape

- "If the parent of current node is a `style`, `script`, `xmp`, `iframe`, `noembed`, `noframes`, or `plaintext` element, or if the parent of current node is a `noscript` element and scripting is enabled for the node, then append the value of current node's data literally." (`w3c:html§13.3`).
- "Otherwise, append the value of current node's data, escaped as described below." (`w3c:html§13.3`).
- Comments are written raw: "Append \"`<!--`\", followed by the value of current node's data, and \"`-->`\"." (`w3c:html§13.3`).
- The standard's warning about exactly this: "It is possible that the output of this algorithm, if parsed with an HTML parser, will not return the original tree structure." and "This can enable cross-site scripting attacks." (`w3c:html§13.3`). Its examples: a `script` element containing "a `Text` node with the text string \"`</script>`\"", and a comment that "contains \"`-->`\"".

For a writer this means: escaping text is correct only for normal elements; for the literal-text parents listed above there is no escaping that makes untrusted text safe, and the writer must refuse or validate instead.

### Element kinds

- "There are six different kinds of elements: void elements, the `template` element, raw text elements, escapable raw text elements, foreign elements, and normal elements." (`w3c:html§13.1.2`).
- Raw text elements: "`script`, `style`". Escapable raw text elements: "`textarea`, `title`". (`w3c:html§13.1.2`).
- "Escapable raw text elements can have text and character references, but the text must not contain an ambiguous ampersand." (`w3c:html§13.1.2`).
- The rule for both kinds: "The text in raw text and escapable raw text elements must not contain any occurrences of the string \"`</`\" (U+003C LESS-THAN SIGN, U+002F SOLIDUS) followed by characters that case-insensitively match the tag name of the element followed by one of U+0009 CHARACTER TABULATION (tab), U+000A LINE FEED (LF), U+000C FORM FEED (FF), U+000D CARRIAGE RETURN (CR), U+0020 SPACE, U+003E GREATER-THAN SIGN (>), or U+002F SOLIDUS (/)." (`w3c:html§13.1.2.6`).

### Tokenizer states: what distinguishes the contexts

- "The state machine must start in the data state." and "In some cases, the tokenizer state is also changed by the tree construction stage." (`w3c:html§13.2.5`).
- The tool's outline lists 84 numbered states, 13.2.5.1 "Data state" through 13.2.5.84 "Numeric character reference end state". The content states are the first five: "Data state", "RCDATA state", "RAWTEXT state", "Script data state", "PLAINTEXT state" (`w3c:html§13.2.5.1` to `§13.2.5.5`).

What each content state does with `&` and `<`, read from the states themselves:

| State | Ampersand | Less-than | Ref |
| --- | --- | --- | --- |
| Data | "Switch to the character reference state." | "Switch to the tag open state." | `w3c:html§13.2.5.1` |
| RCDATA | "Switch to the character reference state." | "Switch to the RCDATA less-than sign state." | `w3c:html§13.2.5.2` |
| RAWTEXT | no entry; falls under "Anything else" | "Switch to the RAWTEXT less-than sign state." | `w3c:html§13.2.5.3` |
| Script data | no entry; falls under "Anything else" | "Switch to the script data less-than sign state." | `w3c:html§13.2.5.4` |
| PLAINTEXT | no entry | no entry | `w3c:html§13.2.5.5` |

So character references are decoded in data and RCDATA and nowhere else among these five; in RAWTEXT and script data an `&amp;` stays five literal characters, which is why escaping there corrupts the content instead of protecting it.

- In RCDATA a `<` only matters when it begins the matching end tag: "Emit a U+003C LESS-THAN SIGN character token. Reconsume in the RCDATA state." for anything but a solidus (`w3c:html§13.2.5.9`), and the end tag must be "an appropriate end tag token", defined as "an end tag token whose tag name matches the tag name of the last start tag to have been emitted from this tokenizer" (`w3c:html§13.2.5`).
- Which elements switch the state: "if the algorithm that was invoked is the generic raw text element parsing algorithm, switch the tokenizer to the RAWTEXT state; otherwise the algorithm invoked was the generic RCDATA element parsing algorithm, switch the tokenizer to the RCDATA state" (`w3c:html§13.2.6.2`); for `script`, "Switch the tokenizer to the script data state." (`w3c:html§scriptTag`, step 9).
- Which tag names invoke which algorithm I have only from search snippets, not from reading the sections: the snippet for `w3c:html§13.2.6.4.4` shows "one of: \"noframes\", \"style\"** Follow the generic raw text element parsing algorithm" and "tag whose tag name is \"title\"** Follow the generic RCDATA element parsing algorithm"; the snippet for `w3c:html§13.2.6.4.7` shows `textarea` with "Switch the tokenizer to the RCDATA state."

Script data has its own sub-machine. The outline lists seventeen further script-data states, from 13.2.5.15 "Script data less-than sign state" to 13.2.5.31 "Script data double escape end state", including "Script data escaped state" and "Script data double escaped state". I did NOT read their bodies, so I cannot state from the text what `<!--` and `<script` do inside a script. That alone is reason for a writer to treat script content as a context it does not interpolate into.

### Attribute value states

The outline lists "Attribute value (double-quoted) state" (13.2.5.36), "Attribute value (single-quoted) state" (13.2.5.37) and "Attribute value (unquoted) state" (13.2.5.38).

- Double-quoted ends only at the quote: "U+0022 QUOTATION MARK (\")" then "Switch to the after attribute value (quoted) state."; the ampersand goes to "the character reference state"; everything else is "Append the current input character to the current attribute's value." (`w3c:html§13.2.5.36`). So `"` and `&` are the two characters that matter there, and `<` and `>` are ordinary data to the tokenizer.
- Unquoted ends at whitespace or `>`: tab, LF, FF and space "Switch to the before attribute name state." and "U+003E GREATER-THAN SIGN (>)" does "Switch to the data state. Emit the current tag token." (`w3c:html§13.2.5.38`).
- In the unquoted state the characters `"`, `'`, `<`, `=` and the grave accent are "an unexpected-character-in-unquoted-attribute-value parse error. Treat it as per the \"anything else\" entry below." (`w3c:html§13.2.5.38`): an error, but still appended.
- The authoring rule: an unquoted value "must not contain any literal ASCII whitespace, any U+0022 QUOTATION MARK characters (\"), U+0027 APOSTROPHE characters ('), U+003D EQUALS SIGN characters (=), U+003C LESS-THAN SIGN characters (<), U+003E GREATER-THAN SIGN characters (>), or U+0060 GRAVE ACCENT characters (`), and must not be the empty string" (`w3c:html§unquoted`).
- Single-quoted: the value "must not contain any literal U+0027 APOSTROPHE characters (')" (`w3c:html§13.1.2.3`). The five escaping steps do not touch the apostrophe, so they do not make a single-quoted value safe.
- Attribute names: "Attribute names must consist of one or more characters other than controls, U+0020 SPACE, U+0022 (\"), U+0027 ('), U+003E (>), U+002F (/), U+003D (=), and noncharacters." (`w3c:html§13.1.2.3`). Names need validation, not escaping.
- "There must never be two or more attributes on the same start tag whose names are an ASCII case-insensitive match for each other." (`w3c:html§13.1.2.3`). This is also the duplicate-attribute case CSP3 section 7.2.1 worries about.

### The contexts an HTML writer must distinguish, from the above

1. Data (text in a normal element): the five escaping steps, text mode.
2. Double-quoted attribute value: the five steps in attribute mode. This is the only attribute form the steps cover.
3. RCDATA (`title`, `textarea`): character references work, so the same escaping is usable; the closing-tag restriction of 13.1.2.6 is then met because `<` is escaped.
4. RAWTEXT (`style`) and script data (`script`): no character references, so no escaping exists; the only rule the text gives is the closing-tag restriction of 13.1.2.6, and script data has further states I did not read.
5. Unquoted and single-quoted attribute values: not covered by the escaping steps; the `html.writer` row's choice to have no way of emitting an unquoted attribute is consistent with the text.
6. Comments, attribute names and tag names: written raw by the serializer; a writer must validate them.

Item 3's last clause and the numbered list as a whole are my reading of the quoted rules, not a statement in the standard.

---

## Not read, or not available

- Fetch Metadata 2.1, 2.2, 2.4 (the value lists of `Sec-Fetch-Dest`, `Sec-Fetch-Mode`, `Sec-Fetch-User`); 2.3 was not re-read; section 6 (IANA) not read.
- The Fetch Standard itself (where the headers are attached, CORS for event streams, forbidden header names). I did not look for it in the collection.
- CSP3: 6.1.10 (not re-read), 6.1.11 `script-src-elem`, 6.8.4 "Should fetch directive execute" (the fallback from `script-src-elem` and `script-src-attr` to `script-src` and `default-src`), 6.7.1 script pre-request and post-request checks (nonces on external scripts), 8.1, 8.2, 8.4, section 3 (header syntax and delivery), section 2.2 (policy parsing). Nonce rules for external `script src` are therefore not covered here.
- HTML: the `nonce` attribute section that CSP3 7.2.2 points to; the bodies of tokenizer states 13.2.5.11 onward except 13.2.5.36 and 13.2.5.38 (so the script-data escaped and double-escaped states, the single-quoted attribute state, comment states and the character reference states are known by name only); 13.1.3 Text, 13.1.4 Character references (including the definition of "ambiguous ampersand"), 13.1.6 Comments; 13.2.6.4.4 and 13.2.6.4.7 beyond search snippets; the second half of 13.1.2; 9.1 `MessageEvent`.
- No erratum or change-log check was made for any of the three documents. Two are Working Drafts and one is a Living Standard snapshot, so every quotation is tied to the dates in the table at the top.
