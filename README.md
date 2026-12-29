# passive-web-audit

Point it at a site you own and it writes down what the site is telling the internet about
itself: which security headers are missing, whether HTTPS is enforced, what TLS version it
will still accept, whether cookies are marked `Secure`/`HttpOnly`, which software versions
the server is advertising, and what `robots.txt`, `sitemap.xml` and `security.txt` reveal.
Console output, JSON, and a Markdown report you can hand to a client.

It does all of that with plain `GET`, `HEAD` and `OPTIONS` requests to the site root and
three well-known files, plus a TLS handshake. No payloads, no fuzzing, no form posts, no
logins, no brute force.

Python standard library only, 3.9+, nothing to install but the package itself.

![Terminal output of a real run](docs/demo.png)

That screenshot is a scan of the deliberately weak demo server in `examples/demo_server.py`,
not of somebody else's site.

## Before you run it

Scanning a site you do not own is not a grey area you want to be in. Even a passive scan
touches someone else's server, so the CLI refuses to start without `--authorized`, which is
you stating that you own the target or hold written permission to assess it. The software
comes with no warranty; the LICENSE file says the rest.

## Running it

```bash
git clone https://github.com/ZaRedBlade/passive-web-audit
cd passive-web-audit
python -m passive_audit example.com --authorized --markdown report.md --json report.json
```

`pip install .` gives you a `passive-audit` command with the same arguments.

The target can be a hostname (`example.com`), a URL (`https://example.com/any/path`, the
path is ignored because only the root is assessed), an IPv4 address, an IPv6 address in
brackets, or a local address with a port (`http://127.0.0.1:8099`). URLs with embedded
credentials are rejected rather than silently stripped.

Options worth knowing: `--json FILE`, `--markdown FILE`, `--timeout` (default 10s),
`--delay` (default 0.5s between requests), and `--fail-on critical|high|medium|low|info`,
which exits with status 1 when a finding that severe exists, so it can gate a CI job.

## What a run covers

- **Security headers**: HSTS and whether it is long enough to matter, CSP and weak
  directives in it, clickjacking protection, `X-Content-Type-Options`, `Referrer-Policy`,
  `Permissions-Policy`, and CORS that allows more than it should.
- **HTTPS**: is it there at all, does HTTP redirect to it, and is the redirect permanent.
- **TLS**: negotiated protocol and cipher, certificate trust, hostname match, days to
  expiry (critical once expired, warnings at 30 and 14), and whether TLS 1.0/1.1 still
  complete a handshake.
- **Cookies** set by the landing page: `Secure`, `HttpOnly`, `SameSite`. Cookie values are
  never printed or stored.
- **Disclosure**: `Server`, `X-Powered-By`, `X-AspNet-Version`, `X-Generator` and friends,
  which tell an attacker which version to look up.
- **Well-known files**: `robots.txt` (sensitive-looking `Disallow` paths are reported, never
  visited), `sitemap.xml` (counted, not crawled), `/.well-known/security.txt` (Contact and
  Expires).
- **Advertised methods** from `OPTIONS`, so you know if `TRACE` or `PUT` is offered. They
  are reported, never called.

Every finding carries a severity, the evidence that produced it, and what to change. Checks
that passed are listed too, because "HSTS is present and correct" is also a result.

## Why you can believe the "passive" part

It is enforced in the structure of the code, not promised in a README:

1. `passive_audit/client.py` is the only module that speaks HTTP and `tls.py` the only one
   that opens a socket. A test walks the AST of every other module and fails if any of them
   imports a network library.
2. The client knows three methods, `GET`, `HEAD` and `OPTIONS`. Anything else raises
   `PassivityViolation`, and the request function has no body parameter at all, so a POST
   payload cannot be expressed.
3. The first request of a fetch must be `/`, `robots.txt`, `sitemap.xml` or
   `security.txt`, with no query string. Anything else raises before a socket opens.
   Redirects are followed by hand, GET only, same hostname, five hops maximum.
4. Thirty requests per scan, hard cap, with a delay between them.
5. Every request that was made appears in the report, and an integration test runs a local
   server and asserts that nothing else ever arrived.

## What it cannot tell you

A passive scan sees configuration, not application logic. It will not find injection,
broken access control, or a logic bug, and a clean report is not a clean bill of health.
Those need an authorised, active test. The report says this in its methodology section so
nobody forwards it as a security clearance.

If you scan a bare IP address, the certificate hostname and the virtual host may not match
the domain you meant. Prefer the hostname.

## Try it without touching anyone's site

```bash
python examples/demo_server.py 8099 &
python -m passive_audit http://127.0.0.1:8099 --authorized --markdown demo.md
```

The demo server is intentionally misconfigured, so the report has something to say. Two
saved runs are in `examples/output/`: one against that demo (`local-demo.*`) and one against
example.com (`example-com.*`).

## Tests

```bash
python -m unittest discover -v
```

40 tests: target parsing, every check as a pure function with recorded responses, the
passivity guarantees above, and end-to-end scans against a local HTTP server and a local
TLS server with a self-signed certificate. The TLS test needs `openssl` and skips itself
without it. CI runs the suite on every push.

MIT licensed.
