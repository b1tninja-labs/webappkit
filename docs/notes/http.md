# notes-http: cookies, conditional requests, ranges, Forwarded

> Reader's notes, 2026-12-27. Written by a research subagent for this plan and kept as it wrote them. The plan's
> session spot-checked the order of preconditions (RFC 9110 section 13.2.2) and the `Max-Age` grammar against the source and each held; the rest is unchecked. Where a
> note and the source disagree, the source wins. What the plan took from these notes is in `../sources.md`.

Read 2026-12-27 through the `primarysource` MCP `rfc_*` tools only. Every quotation below was copied from the tool output; refs are the tool's paragraph markers. Nothing here is from memory.

Document status (rfc_info): RFC 6265 PROPOSED STANDARD, current, obsoletes RFC 2965. RFC 9110 INTERNET STANDARD (STD 97), current. RFC 7239 PROPOSED STANDARD, current.

## 0. Coverage

Read in full:

- RFC 6265 section 5 (5.1.1 to 5.1.4, 5.2 with 5.2.1 to 5.2.6, 5.3, 5.4) and section 8 (8.1 to 8.7).
- RFC 6265 errata, all statuses (5 verified, 3 held, 6 rejected, 1 reported).
- RFC 9110 section 8.8 (8.8.1, 8.8.2, 8.8.2.1, 8.8.2.2, 8.8.3, 8.8.3.1, 8.8.3.2; 8.8.3.3 came back in the same read but was already covered and is not repeated).
- RFC 9110 section 13 (13.1.1 to 13.1.5, 13.2.1, 13.2.2) and section 14 (14.1 to 14.6).
- RFC 9110 sections 15.3.7 (206), 15.4.5 (304), 15.5.17 (416). Not in the brief, read because sections 13 and 14 hand the response-header requirements off to them.
- RFC 9110 verified errata (6).
- RFC 7239 sections 4, 5, 6, 8, and its errata (0 verified; 2 reported, 1 rejected).

Not read:

- RFC 6265 sections 1 to 3, 4.1.3, 6 (implementation limits), 7 (privacy), 9 and the appendix. Sections 4.1.1, 4.1.2, 4.2 were read earlier by someone else and are not repeated; where an erratum touches 4.1.1 it is listed only.
- RFC 9110 section 15.5.13 (412), section 17 (security; 14.2 points at 17.15 for range denial of service), section 5.6.7 (HTTP-date), section 16.5 (range unit registry), and RFC 9111 (the "[CACHING]" requirements that 13.1.2 and 13.1.3 refer to).
- RFC 7239 sections 1 to 3, 7 (7.1 to 7.5: list handling, header preservation, relation to Via, transition from X-Forwarded-For, examples), 9.
- Nothing failed to open.

Not found: `SameSite`, `__Host-` and `__Secure-` do not occur anywhere in RFC 6265 (rfc_grep over the whole document, no match). The `cookie.write` row therefore cannot cite RFC 6265 for three of its six requirements (`__Host-`, `SameSite=Strict`, and the prefix's implied "no Domain, Path=/" rule); only `Secure`, `HttpOnly`, `Path` and `Domain` are in this document. The defining document was not searched for here.

Tool caveat: the section 14 read was headed "errata: none on this section", but the errata list has a verified erratum (eid 7306) filed against 14.1.1. Call rfc_errata on the document, not only trust the section header.

## 1. RFC 6265 section 5: what the user agent does with what the server writes

Section 5 binds user agents, not servers. Its value to a server is that it says exactly how a `Set-Cookie` the server emits will be read, and how the `Cookie` field the server receives was built. It is deliberately looser than section 4: "The algorithm below is more permissive than the grammar in Section 4.1" (RFC6265§5.2¶3).

### 1.1 The Cookie field as received (5.4), for `cookie.parse`

- One field at most from a conforming agent: "the user agent MUST NOT attach more than one Cookie header field" (RFC6265§5.4¶2). A request with two is not from a conforming agent; the document does not say what a server does with it.
- Serialisation is name, "=", value, joined by "; ": "output the characters %x3B and %x20 (\"; \")" (RFC6265§5.4¶22). No attributes come back: only "the cookie's name, the %x3D (\"=\") character, and the cookie's value" (RFC6265§5.4¶21).
- The value is bytes: "the cookie-string is actually a sequence of octets, not a sequence of characters" (RFC6265§5.4¶23), and UTF-8 decoding "might fail" (same paragraph). A parser should take bytes and not assume text.
- The server cannot tell where a cookie came from. Path, domain, Secure, HttpOnly and expiry are all absent from the request, so two cookies with the same name and different paths or domains arrive as two indistinguishable pairs.
- Order is advisory: "The user agent SHOULD sort the cookie-list" (RFC6265§5.4¶15) with "Cookies with longer paths are listed before cookies with shorter paths" (RFC6265§5.4¶16), but "Not all user agents sort the cookie-list in this order" and servers that depended on it did so "(erroneously)" (RFC6265§5.4¶18). Surprise: "first one wins" on a duplicate name is not a safe rule; a duplicate session-cookie name is better treated as an error.
- The agent may send nothing: "A user agent MAY omit the Cookie header in its entirety" (RFC6265§5.4¶3).
- What an agent will store, and therefore send back, is wider than the section 4 grammar: the name and value are split at the first "=" (RFC6265§5.2¶10), only "leading or trailing WSP" is removed (RFC6265§5.2¶11), and a value may be empty ("possibly empty", RFC6265§5.2¶10). A value can contain "=", internal spaces, or DQUOTE. A pair with no "=" or an empty name is never stored by a conforming agent ("ignore the set-cookie-string entirely", RFC6265§5.2¶9 and ¶12), so receiving one is evidence of a non-conforming sender. This supports the plan's "a malformed pair is dropped, never guessed".

### 1.2 Set-Cookie as it will be parsed (5.2, 5.3), for `cookie.write`

Parsing of the pair and attributes:

- Everything up to the first ";" is the name-value pair (RFC6265§5.2¶6). A ";" inside a value truncates it and turns the rest into attributes, so a writer must never emit one.
- "attributes with unrecognized attribute-names are ignored" (RFC6265§5.2¶27). An agent implementing only RFC 6265 silently drops `SameSite`; the cookie is still stored.
- Attribute names match case-insensitively (for example "case-insensitively matches the string \"Secure\"", RFC6265§5.2.5¶1).
- When an attribute repeats, the last one wins: the store uses "the last attribute in the cookie-attribute-list" (RFC6265§5.3¶7, ¶10, ¶15, ¶33).

Expiry:

- Max-Age beats Expires whenever both are present: Expires is used only when the list "does not contain an attribute with an attribute-name of \"Max-Age\"" (RFC6265§5.3¶8).
- With neither, the cookie is a session cookie: "Set the cookie's persistent-flag to false" (RFC6265§5.3¶12), removed when "the current session is over" (RFC6265§5.3¶52), which is "as defined by the user agent".
- Deletion: Max-Age "less than or equal to zero" gives "the earliest representable date and time" (RFC6265§5.2.2¶5). But the section 4 grammar forbids a server to send `Max-Age=0` (errata 3430 and 6719 asking to allow it were both rejected; the verifier note on 3430 says the grammar "limits the server intentionally"). The conforming way to delete is an `Expires` in the past.
- A malformed Max-Age (first character not "a DIGIT or a \"-\" character", RFC6265§5.2.2¶2) or an unparseable Expires ("ignore the cookie-av", RFC6265§5.2.1¶3) drops only that attribute. Surprise: the cookie is then stored as a session cookie, not rejected; a deletion with a bad date does not delete.
- Date parsing is tolerant (5.1.1) but fails if "the year-value is less than 1601" (RFC6265§5.1.1¶17) or any of the four components is missing (RFC6265§5.1.1¶15). Two-digit years 70 to 99 become 19xx and 0 to 69 become 20xx (RFC6265§5.1.1¶11, ¶12).

Domain:

- No Domain attribute means host-only: "Set the cookie's host-only-flag to true" (RFC6265§5.3¶31), domain set to "the canonicalized request-host" (RFC6265§5.3¶32). This is the property the plan's "no `Domain`" rule buys.
- A leading dot is discarded (RFC6265§5.2.3¶4) and the value lower-cased (RFC6265§5.2.3¶7). With any Domain the cookie also goes to subdomains: the agent sends when the request-host "domain-matches the cookie's domain" (RFC6265§5.4¶10). Domain matching never applies to an IP address: "The string is a host name (i.e., not an IP address)" (RFC6265§5.1.3¶6).
- A Domain the request host does not match makes the agent "Ignore the cookie entirely" (RFC6265§5.3¶26). An empty Domain value: "the behavior is undefined" (RFC6265§5.2.3¶2).
- Public-suffix rejection is conditional on configuration ("If the user agent is configured to reject \"public suffixes\"", RFC6265§5.3¶18).

Path:

- A Path that is empty or does not start with "/" is replaced by the default-path (RFC6265§5.2.4¶2, ¶3). Surprise: the default-path is the directory of the request URI, not "/": the path "up to, but not including, the right-most %x2F" (RFC6265§5.1.4¶5). A cookie set without Path from `/app/login` is scoped to `/app`. The plan's explicit `Path=/` avoids this.
- Path matching is by segment prefix (RFC6265§5.1.4¶7 to ¶9) and by identity of the strings; held erratum 3663 notes this differs from RFC 3986 path equivalence, so two equivalent URIs can see different cookies.

Secure and HttpOnly:

- Secure gates sending on a scheme that is "\"secure\" protocol (as defined by the user agent)" (RFC6265§5.4¶12); "The notion of a \"secure\" protocol is not defined by this document" (RFC6265§5.4¶13). Surprise: in RFC 6265 nothing stops a response over plain HTTP from setting, or overwriting, a Secure cookie; section 5.3 has no such step.
- HttpOnly hides the cookie from "non-HTTP" APIs (RFC6265§5.4¶14) and stops such an API overwriting an HttpOnly cookie (RFC6265§5.3¶39).

Replacement and loss:

- Identity is the triple: a cookie "with the same name, domain, and path" is replaced (RFC6265§5.3¶37), keeping the old creation-time (RFC6265§5.3¶40). To delete or rotate a cookie the server must repeat the same name, Domain presence and Path exactly, or it creates a second cookie instead.
- The agent may refuse anything: "MAY ignore the Set-Cookie header field in its entirety" (RFC6265§5.2¶1); "MAY ignore a received cookie in its entirety" (RFC6265§5.3¶3), the example given being "cookies that exceed some size" (same paragraph).
- Eviction is allowed at any time over an "implementation-defined upper bound (such as 50 cookies)" per domain (RFC6265§5.3¶45).

### 1.3 Verified errata on section 5

- eid 4148 (Verified, 5.1.1): the trailing part of `day-of-month`, `year` and `time` is optional, "[ non-digit *OCTET ]" rather than "( non-digit *OCTET )". Only matters if webappkit ever parses a cookie-date; a server normally only writes one.
- No verified erratum on 5.2, 5.3 or 5.4.
- Not verified, for awareness: eid 8877 (Reported, 5.1.1) month names should match case-insensitively; eid 3663 (Held, 5.1.4) above.
- Verified but outside section 5: eid 3444 (4.1.1, `path-value` and `extension-av` gain a leading "*"), eid 5518 (4.1.1, editorial comma), eid 6093 (section 3, "fold" becomes "combine": do not combine several Set-Cookie fields into one), eid 7604 (section 3, "Cookie-enabled user agents").

## 2. RFC 6265 section 8: security considerations

Must-level: none. Section 8 has no MUST.

Should:

- "Servers SHOULD encrypt and sign the contents of cookies" (RFC6265§8.3¶5), "even when sending the cookies over a secure channel" (same). It "does not prevent an attacker from transplanting a cookie" or replaying it (same). An opaque random session identifier is the alternative the document describes in 8.4.
- "servers SHOULD set the Secure attribute ... for every cookie" when on a secure channel (RFC6265§8.3¶6); otherwise the channel's protection "will be largely moot" (same).
- "the server SHOULD take care to avoid \"session fixation\" vulnerabilities" (RFC6265§8.4¶3). In practice: issue a new identifier at login; never adopt one the client supplied.
- "servers SHOULD NOT both run mutually distrusting services on different ports of the same host and use cookies" for sensitive data (RFC6265§8.5¶1); the same sentence form for "different paths of the same host" (RFC6265§8.6¶2).
- "Servers SHOULD NOT rely upon user agents retaining cookies" (RFC6265§8.6¶5).

Facts an implementer should not be surprised by:

- "Cookies do not provide isolation by port" (RFC6265§8.5¶1), nor "by scheme" (RFC6265§8.5¶2), and "do not always provide isolation by path" (RFC6265§8.5¶3). Path is not a security boundary: it "does not provide any integrity protection" (RFC6265§8.6¶2).
- "Cookies do not provide integrity guarantees for sibling domains" (RFC6265§8.6¶1): a sibling host can set a Domain cookie that this server "will be unable to distinguish" from its own.
- A network attacker can inject cookies into HTTPS requests by forging an HTTP response; the server "will be unable to distinguish these cookies" (RFC6265§8.6¶3). This holds "even if example.com uses HTTPS exclusively" (same). Within RFC 6265 alone the only mitigation named is to "partially mitigate" by "encrypting and signing" (RFC6265§8.6¶4). This is the gap the `__Host-` prefix is meant to close, and RFC 6265 does not define it.
- Ambient authority and CSRF are described (RFC6265§8.2) with no cookie-level remedy in this document.
- An attacker can evict cookies by "storing a large number of cookies" (RFC6265§8.6¶5).

May: nothing in section 8 grants a server a MAY.

## 3. RFC 9110 section 8.8: validators for immutable static files

Must:

- An entity tag that is not a strong validator must be marked: "the origin server MUST mark the entity tag as weak by prefixing its opaque value with \"W/\" (case-sensitive)" (RFC9110§8.8.3¶7).
- "MUST NOT generate a Last-Modified date that is later than the server's time of message origination" (RFC9110§8.8.2.1¶4); a future file time "MUST replace that value with the message origination date" (same). Surprise for a file server: an mtime in the future has to be clamped per response.
- "An origin server without a clock MUST NOT generate a Last-Modified date" unless assigned by another system (RFC9110§8.8.2.1¶5).

Should:

- "An origin server SHOULD send an ETag for any selected representation" whose changes can be detected (RFC9110§8.8.3.1¶3).
- "An origin server SHOULD send Last-Modified" where a date "can be reasonably and consistently determined" (RFC9110§8.8.2.1¶1).
- Servers "ought to avoid backslash characters in entity tags" (RFC9110§8.8.3¶3; "ought", not a keyword).

Definitions that decide the design:

- Strong: "changes value whenever a change occurs to the representation data that would be observable in the content of a 200 (OK) response to GET" (RFC9110§8.8.1¶2), and "unique across all versions of all representations associated with a particular resource over time" (RFC9110§8.8.1¶4).
- A content hash qualifies: "A collision-resistant hash function applied to the representation data is also sufficient" (RFC9110§8.8.1¶5). For an immutable bundle the hash can be computed once at build time.
- Per-coding tags: "a validator is weak if it is shared by two or more representations of a given resource at the same time, unless those representations have identical representation data" (RFC9110§8.8.1¶9); the gzip example in that paragraph says a tag shared between a gzip and an identity variant "is weak". So each stored encoding (`static.encoding`) needs its own strong tag, or ranges and If-Range stop working.
- Only strong validators serve ranges: "Strong validators are usable for all conditional requests, including cache validation, partial content ranges" (RFC9110§8.8.1¶10); weak ones only when the client "does not require exact equality" (same).
- Comparison: strong is "both are not weak and their opaque-tags match character-by-character"; weak ignores the W/ flag (RFC9110§8.8.3.2¶2). The opaque-tag includes the quotes and is not unescaped. `ETag: ""` is a legal example (RFC9110§8.8.3¶6).
- Last-Modified is "implicitly weak unless it is possible to deduce that it is strong" (RFC9110§8.8.2.2¶1); the origin-server route needs it to know the representation "did not change twice during the second" (RFC9110§8.8.2.2¶2). An immutable build can assert that.

May: "A sender MAY send the ETag field in a trailer section" (RFC9110§8.8.3¶8); not useful for precomputed tags.

## 4. RFC 9110 section 13: conditional requests

### 4.1 When to evaluate (13.2.1)

- After normal checks and before the method: "MUST evaluate received request preconditions after it has successfully performed its normal request checks" (RFC9110§13.2.1¶1).
- Surprise: errors win. "A server MUST ignore all received preconditions if its response to the same request without those conditions ... would have been a status code other than a 2xx (Successful) or 412" (RFC9110§13.2.1¶1). A missing file is 404 even with `If-None-Match: *`; a redirect is still a redirect. Never 304 for something that would not have been 200.
- Methods without a selected representation: "MUST ignore the conditional request header fields ... such as CONNECT, OPTIONS, or TRACE" (RFC9110§13.2.1¶2).

### 4.2 Precedence (13.2.2)

"MUST evaluate the request preconditions defined by this specification in the following order" (RFC9110§13.2.2¶2). The order (RFC9110§13.2.2¶3):

1. If-Match, if present: false gives 412.
2. If-Unmodified-Since, only when If-Match is absent: false gives 412.
3. If-None-Match, if present: false gives 304 for GET/HEAD, 412 for other methods.
4. If-Modified-Since, only for GET/HEAD and only when If-None-Match is absent: false gives 304.
5. For GET with both Range and If-Range: true and applicable gives 206; "otherwise, ignore the Range header field and respond 200 (OK)".
6. Otherwise perform the method.

Surprises:

- 412 outranks 304. A GET with a failing If-Match and a matching If-None-Match is 412, not 304. A read-only static server still has to implement steps 1 and 2: the requirement is unconditional for an origin server ("the origin server MUST evaluate the If-Match condition", RFC9110§13.1.1¶7; "MUST evaluate the If-Unmodified-Since condition", RFC9110§13.1.4¶10).
- The date fields are not fallbacks that are also checked; they are skipped outright when the tag field is present: "A recipient MUST ignore If-Modified-Since if the request contains an If-None-Match header field" (RFC9110§13.1.3¶5), and likewise If-Unmodified-Since with If-Match (RFC9110§13.1.4¶5). A stale If-None-Match plus a current If-Modified-Since is 200.
- The 412 on a failed If-Match is a MAY in 13.1.1 ("MAY indicate that the conditional request failed by responding with a 412", RFC9110§13.1.1¶10) but the method "MUST NOT" be performed (same). For GET there is no "already succeeded" alternative, so 412 is the only sensible answer.

### 4.3 Per-field rules

If-Match:

- "MUST use the strong comparison function" (RFC9110§13.1.1¶2). A weak tag in If-Match never matches.
- "*" is true if the server "has a current representation for the target resource" (RFC9110§13.1.1¶9).

If-None-Match:

- "MUST use the weak comparison function" (RFC9110§13.1.2¶2). So `W/"x"` from a client matches the server's strong `"x"` and gives 304.
- False gives a fixed status: "MUST respond with either a) the 304 (Not Modified) status code if the request method is GET or HEAD or b) the 412" (RFC9110§13.1.2¶11).
- "*" is false whenever a current representation exists (RFC9110§13.1.2¶10), so `GET` with `If-None-Match: *` on an existing file is 304.
- "*" mixed with other values "is syntactically invalid" (RFC9110§13.1.2¶13; same for If-Match, RFC9110§13.1.1¶14). The document does not say what a recipient does with it.

If-Modified-Since:

- Ignored when malformed or misused: "MUST ignore the If-Modified-Since header field if the received field value is not a valid HTTP-date, the field value has more than one member, or if the request method is neither GET nor HEAD" (RFC9110§13.1.3¶6). Ignored, not 400.
- Ignored "if the resource does not have a modification date available" (RFC9110§13.1.3, second paragraph of ¶6 in the tool's numbering).
- Evaluation is "earlier or equal" gives false (RFC9110§13.1.3¶14), on "the origin server's clock" (RFC9110§13.1.3¶8). Exact-match-only is acknowledged as a server choice (RFC9110§13.1.3¶10).
- Weaker keywords than the tag path: "SHOULD evaluate" (RFC9110§13.1.3¶12) and "SHOULD generate a 304" (RFC9110§13.1.3¶15).

If-Unmodified-Since: mirror image; "MUST ignore" when not a valid HTTP-date, "including when the field value appears to be a list of dates" (RFC9110§13.1.4¶6).

If-Range:

- "A server MUST ignore an If-Range header field received in a request that does not contain a Range header field" (RFC9110§13.1.5¶6), and an origin server must ignore it for a resource "that does not support Range requests" (same).
- Tag form: "using the strong comparison function" (RFC9110§13.1.5¶12). A weak tag is always false.
- Date form: false unless strong per 8.8.2.2 (RFC9110§13.1.5¶10), and then true only if it "exactly matches the Last-Modified field value" (same). Surprise: "the If-Range comparison is by exact match ... and so it differs from the \"earlier than or equal to\" comparison" (RFC9110§13.1.5¶14).
- Tag or date is told apart "by examining the first three characters for a DQUOTE" (RFC9110§13.1.5¶5).
- False means full body, not an error: "MUST ignore the Range header field if the If-Range condition evaluates to false" (RFC9110§13.1.5¶13).

### 4.4 The 304 response (15.4.5)

- "MUST generate any of the following header fields that would have been sent in a 200 (OK) response": "Content-Location, Date, ETag, and Vary" and "Cache-Control and Expires" (RFC9110§15.4.5¶2, ¶3). A 304 without ETag and Vary is a defect.
- "SHOULD NOT generate representation metadata other than the above listed fields" (RFC9110§15.4.5¶4); Last-Modified is the named exception when there is no ETag.
- "it cannot contain content or trailers" (RFC9110§15.4.5¶6).

## 5. RFC 9110 section 14: range requests

The feature is optional: "Range requests are an OPTIONAL feature of HTTP" (RFC9110§14¶2); "A server MAY ignore the Range header field" (RFC9110§14.2¶3). Ignoring always means a normal 200.

### 5.1 When Range is ignored (must)

- Method: "A server MUST ignore a Range header field received with a request method that is unrecognized or for which range handling is not defined"; "GET is the only method for which range handling is defined" (RFC9110§14.2¶4). Surprise: HEAD with Range gets the plain 200 headers, never 206.
- Unknown unit: "An origin server MUST ignore a Range header field that contains a range unit it does not understand" (RFC9110§14.2¶5). So `items=0-5` is 200, not 416. Unit names are "case-insensitive" (RFC9110§14.1¶4).
- Not a 200: Range applies "only if the result in absence of the Range header field would be a 200 (OK) response"; "Range is ignored when a conditional GET would result in a 304" (RFC9110§14.2¶9). Preconditions first, range last.
- If-Range false (section 4.3 above).

### 5.2 What the server may refuse or ignore

- "MAY ignore or reject a Range header field that contains an invalid ranges-specifier ..., a ranges-specifier with more than two overlapping ranges, or a set of many small ranges that are not listed in ascending order" (RFC9110§14.2¶6), these being signs of "a broken client or a deliberate denial-of-service attack" (same). Ignore means 200; reject means 416, whose definition covers "an excessive number of small or overlapping ranges" (RFC9110§15.5.17¶1).
- "MAY ignore a Range header field when the selected representation has no content" (RFC9110§14.2¶7).
- The server need not send every range: "The above does not imply that a server will send all requested ranges" (RFC9110§14.2¶12).
- "MAY coalesce any of the ranges that overlap, or that are separated by a gap that is smaller than the overhead" (RFC9110§15.3.7.2¶4).
- Supporting only a single range and answering a multi-range request with 200 is within "MAY ignore" (RFC9110§14.2¶3). The plan's "a single range gives 206" is a permitted subset.

### 5.3 Byte range arithmetic

- Inclusive, zero-based: "the byte positions specified are inclusive. Byte offsets start at zero" (RFC9110§14.1.2¶2).
- Invalid: "if the last-pos value is present and less than the first-pos" (RFC9110§14.1.1¶6). One invalid spec makes the whole specifier invalid (RFC9110§14.1.1¶11). Invalid is "MAY ignore or reject", not necessarily 416.
- Clamping: a last-pos "greater than or equal to the current length" is replaced by "one less than the current length" (RFC9110§14.1.2¶6).
- Suffix longer than the file: "the entire representation is used" (RFC9110§14.1.2¶7). That is still a 206.
- Satisfiable means first-pos "less than the current length" or "a suffix-range with a non-zero suffix-length" (RFC9110§14.1.2¶11). The set is satisfiable if "at least one" spec is (RFC9110§14.1.1¶12). `bytes=-0` is valid but unsatisfiable.
- Surprise, zero-length file: "the only satisfiable form of range-spec in a GET request is a suffix-range with a non-zero suffix-length" (RFC9110§14.1.2¶12). `bytes=0-` on an empty file is unsatisfiable, while `bytes=-1` is satisfiable but has no byte to describe in a Content-Range. The MAY in 14.2¶7 exists to escape this: ignore Range on empty files and send 200.
- Overflow: "recipients MUST anticipate potentially large decimal numerals and prevent parsing errors due to integer conversion overflows" (RFC9110§14.1.2¶13).
- Content coding: ranges are "calculated with respect to the encoded sequence of bytes" (RFC9110§14.1.2¶3). A range on the gzip variant addresses gzip bytes, which is the second reason each coding needs its own strong tag.
- Verified erratum eid 7306 (14.1.1): the rule becomes `ranges-specifier = range-unit "=" OWS range-set`. Whitespace after "=" must be accepted, matching the document's own example "bytes= 0-999, 4500-5499, -1000" (RFC9110§14.1.2¶9).

### 5.4 Responses

206:

- "the server SHOULD send a 206 (Partial Content) response" when everything lines up (RFC9110§14.2¶11).
- Single part: "MUST generate a Content-Range header field ... and a content consisting of the range" (RFC9110§15.3.7.1¶1).
- "MUST generate the following header fields ... if the field would have been sent in a 200 (OK) response to the same request: Date, Cache-Control, ETag, Expires, Content-Location, and Vary" (RFC9110§15.3.7¶4).
- Other representation headers: with If-Range, "SHOULD NOT generate other representation header fields beyond those required"; "Otherwise, a sender MUST generate all of the representation header fields that would have been sent in a 200" (RFC9110§15.3.7¶6). Surprise: Content-Type and Content-Encoding are mandatory on a plain range response and discouraged on an If-Range one.
- Content-Length is "the number of octets in the content of this message" (RFC9110§15.3.7¶5), not the file length.
- "A server MUST NOT generate a multipart response to a request for a single range" (RFC9110§15.3.7.2¶5).
- Multipart, if ever built: body "MUST generate \"multipart/byteranges\" content", and "MUST NOT generate a Content-Range header field in the HTTP header section" (RFC9110§15.3.7.2¶1); each part "MUST generate a Content-Range" (RFC9110§15.3.7.2¶2); parts "SHOULD" follow request order (RFC9110§15.3.7.2¶6).
- Complete length: "a sender SHOULD indicate the complete length of the representation" (RFC9110§14.4¶5); a file server always knows it.

416:

- "the server SHOULD send a 416 (Range Not Satisfiable) response" for a valid but unsatisfiable set (RFC9110§14.2¶13).
- "SHOULD send a Content-Range header field with an unsatisfied-range value" (RFC9110§14.4¶11), of the form "bytes */1234" (RFC9110§14.4¶12).
- 200 is tolerated in its place: "many implementations will respond with the entire selected representation in a 200 (OK) response" (RFC9110§15.5.17¶6).

Accept-Ranges:

- No requirement to send it. The document says a server "can send" `Accept-Ranges: bytes` (RFC9110§14.3¶3) and "MAY send" `Accept-Ranges: none` (RFC9110§14.3¶8).

Requests carrying Content-Range:

- "A server MUST ignore a Content-Range header field received in a request with a method for which Content-Range support is not defined" (RFC9110§14.4¶4).
- Partial PUT: "An origin server SHOULD respond with a 400 (Bad Request) status code if it receives Content-Range on a PUT for a target resource that does not support partial PUT" (RFC9110§14.5¶2). Only relevant if webappkit routes PUT at all.

## 6. RFC 7239: Forwarded

What it defines: one request header field carrying, per proxy hop, what the proxy changed or hid. "\"Forwarded\" is only for use in HTTP requests and is not to be used in HTTP responses" (RFC7239§4¶1). It is "an OPTIONAL header field" and "should be turned off by default" (same; lower-case should).

Syntax (RFC7239§4¶3 to ¶5): a comma-separated list of elements, one per proxy, oldest first ("The first element in this list holds information added by the first proxy", RFC7239§4¶2); each element is a semicolon-separated list of `token "=" value` pairs, value being token or quoted-string.

Parameters (RFC7239§5¶2 to ¶5): "by" is the proxy's client-facing interface, "for" is "the node making the request to the proxy", "host" is the Host field "as received by the proxy", "proto" is the protocol used. Extensions are allowed and "SHOULD be registered" (RFC7239§5.5¶1).

Must-level rules a parser needs:

- "Each parameter MUST NOT occur more than once per field-value. The parameter names are case-insensitive." (RFC7239§4¶2). A rejected erratum (7973) confirms `For=` is acceptable.
- "an IPv6 address and any nodename with node-port specified MUST be quoted" (RFC7239§6¶12); IPv6 is "always enclosed in square brackets" (RFC7239§6.1¶2).
- An obfuscated identifier "MUST have a leading underscore" and consist of only ALPHA, DIGIT, ".", "_", "-" (RFC7239§6.3¶1). The token "unknown" is the third node form (RFC7239§6.2¶1).
- "host" "MUST conform to the Host ABNF" and "proto" "MUST conform to the URI scheme name" (RFC7239§5.3¶2, §5.4¶1).
- A proxy "MAY remove all \"Forwarded\" header fields from a request" (RFC7239§4¶10).

Surprises:

- "for" and "by" need not be addresses at all. The default "SHOULD contain an obfuscated identifier" (RFC7239§5.1¶1, §5.2¶1), "randomly generated per request" (RFC7239§8.3¶5). Code that expects an IP in `for=` must accept `_token` and `unknown`.
- The last proxy is not in the list: "The last proxy in the chain is not part of the list of \"for\" parameters" (RFC7239§5.2¶3); it is the transport peer.
- Several Forwarded fields may be present and are one list (RFC7239§4¶10).

Security considerations:

- It is unauthenticated: the field "cannot be relied upon to be correct, as it may be modified ... by every node on the way to the server, including the client making the request" (RFC7239§8.1¶1).
- Trusting known proxies has limits: "the chain of IP addresses listed before the request came to the proxy cannot be trusted" (RFC7239§8.1¶2), and the hop between proxy and endpoint must be secured (same). Consequence for a server: use only the elements appended by proxies it has been configured to trust, counted from the right, and ignore the field entirely when the transport peer is not such a proxy. The document states the weakness; the right-to-left rule is this note's inference, not a quotation.
- Do not echo it: "This header field should never be copied into response messages by origin servers or intermediaries" (RFC7239§8.2¶2), and "special care must be taken ... not to allow the TRACE request where the \"Forwarded\" field is used" (same). Both are lower-case, not BCP 14 keywords.
- It can reveal internal topology (RFC7239§8.2¶1) and the client address is "privacy sensitive" (RFC7239§8.3¶2); a proxy "SHOULD NOT use the \"Forwarded\" header field" when the request asks for privacy (RFC7239§8.3¶1).

Relevance to the obligations above: "proto" is the only in-band way a server behind a TLS-terminating proxy learns the original scheme, which decides whether a `Secure` cookie can be written; because of RFC7239§8.1¶1 that decision must rest on configuration (a named trusted proxy), never on the field alone.

Errata: none verified. Reported eid 5275 proposes spelling out OWS around the commas in the list rule; reported eid 5067 notes that "proxy" in this document also means reverse proxies.

## 7. Summary table: server obligations

Cookie parsing (`cookie.parse`):

- Must: nothing in sections 5 or 8 binds the server's parser.
- Should: treat the field as bytes; expect "; " separators; do not depend on order (RFC6265§5.4¶18, ¶23).
- May: reject duplicates and malformed pairs; RFC 6265 does not constrain it.

Cookie writing (`cookie.write`):

- Must: none in the sections read (the grammar obligations live in 4.1, read earlier).
- Should: Secure on every cookie over TLS (RFC6265§8.3¶6); sign and encrypt contents or use an opaque identifier (RFC6265§8.3¶5, §8.4); avoid session fixation (RFC6265§8.4¶3); do not rely on retention (RFC6265§8.6¶5).
- Not derivable from RFC 6265: `__Host-`, `SameSite`.

Static files (`static.cond`, `static.encoding`):

- Must: precedence order of 13.2.2; strong comparison for If-Match and If-Range, weak for If-None-Match; ignore preconditions when the unconditional answer is not 2xx; ignore Range on non-GET, unknown units, false If-Range and 304; mark non-strong tags W/; clamp future Last-Modified; 304 and 206 carry Date, ETag, Vary, Cache-Control, Expires, Content-Location when a 200 would; single-part 206 carries Content-Range; never multipart for a single range; guard integer overflow.
- Should: send ETag and Last-Modified; 206 for a satisfiable range; 416 with "bytes */length" for an unsatisfiable one; evaluate If-Modified-Since.
- May: ignore Range altogether; ignore or reject invalid, overlapping or unordered multi-range sets; ignore Range on empty files; coalesce; send Accept-Ranges.
