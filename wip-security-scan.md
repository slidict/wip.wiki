# wip security scan

Runs one built-in security scanner inside a declared sandbox, against a target on the same
isolated network.

```
wip security tools
wip security scan SANDBOX --tool zap|nuclei --target URL [--timeout SECONDS] [--output DIR] [--commit SHA]
                  [--zap-spider-minutes N] [--zap-spider-depth N] [--zap-spider-children N]
                  [--zap-passive-wait-minutes N] [--zap-active-scan [--zap-active-scan-minutes N]]
                  [--zap-login-url URL --zap-login-body BODY --zap-login-username VALUE
                   [--zap-login-password VALUE] [--zap-logged-in-regex REGEX] [--zap-logged-out-regex REGEX]]
```

The tools come from a fixed table (`wip security tools`); there is no plugin mechanism. Each
tool's image is pinned by SHA-256 digest, and the scanner sandbox's `image:` must use the same
digest. For the engine internals, result schema and exit codes, see
[the security scan engine](https://github.com/slidict/wip/blob/main/docs/security-scan-engine.md).

## Scan features

> [!IMPORTANT]
> **A scan never leaves the sandbox network.** The scanner and its target both run on a
> network declared with `internal: true`, and the scan only reaches sandboxes on that network.
> Before running, wip checks that the network exists, belongs to wip, and is internal, and that
> the scanner sandbox is attached to exactly that network. If any check fails, no scan starts.
> There is no unrestricted or fallback mode.
>
> Measured against WSLC, an internal network blocks external IPv4 (TCP and ICMP), public DNS,
> DNS name resolution, the host gateway, cloud metadata endpoints (`169.254.169.254`) and
> sandboxes on other internal networks
> ([network isolation](https://github.com/slidict/wip/blob/main/docs/sandbox-network-isolation.md)).
> The target must therefore be another sandbox on the same network, not a public site.

### ZAP (`--tool zap`)

By default ZAP runs a **passive** scan. It only reads the responses to normal requests:

1. A traditional spider crawls the target URL and the paths under it (by default 1 minute,
   depth 2, 10 children per node). Form submission, `robots.txt` and sitemaps are turned off,
   so the crawl stays under that path.
2. The passive scanner checks the responses (by default it waits up to 1 minute), for
   example for missing security headers or cookies without flags.

Out-of-band callbacks are removed (the `oast` add-on is uninstalled) and ZAP runs with
`-silent`, so it sends no update or telemetry requests. The bounds can be raised up to fixed
limits:

| Option | Default | Allowed |
| --- | --- | --- |
| `--zap-spider-minutes` | 1 | 1-30 |
| `--zap-spider-depth` | 2 | 1-10 |
| `--zap-spider-children` | 10 | 1-100 |
| `--zap-passive-wait-minutes` | 1 | 1-30 |

### Nuclei (`--tool nuclei`)

Nuclei runs only the signed HTTP misconfiguration templates from a pinned template commit, at
10 requests per second, with no redirects, retries or interactsh callbacks. It sends real HTTP
requests but no crawl, and it does not keep to ZAP's path subtree: templates can request other
paths on the same target.

### Logging in (ZAP)

With the `--zap-login-*` options, the spider and the active scan run as one user, using ZAP's
standard form-based authentication. The login URL must be inside the scanned target's scope,
so the login request does not leave it either. The values are written into the plan, the
scanner's argv and `--debug` output, so use only test accounts of a sandboxed target. wip does
not check that the login succeeded. See
[ZAP login](https://github.com/slidict/wip/blob/main/docs/security-scan-engine.md#zap-login).

## Active scan

`--zap-active-scan` adds ZAP's **active scan**. The passive scan only reads responses; the
active scan **attacks** the target to find flaws that only show up when it is provoked.

How it works:

1. The spider crawls first, as in the passive scan.
2. For each request the crawl found, ZAP changes the parameters and sends new requests with
   attack payloads: SQL injection, cross-site scripting, path traversal, command injection,
   malformed input and similar.
3. ZAP reads each response for signs of a flaw, such as a database error message, a reflected
   payload, or a file that should not be readable.
4. The passive wait runs after the active scan, so it also checks the responses the attacks
   produced.

Bounds and scope:

- It attacks only requests that the in-scope crawl found, with two threads per host. It stays
  inside the same scope and the same internal network as the passive scan (see
  [Scan features](#scan-features)).
- `--zap-active-scan-minutes N` sets its time limit (default 5, allowed 1-60). A scan that
  reaches the limit can leave later rules unfinished; the coverage record says so.
  `--zap-active-scan-minutes` without `--zap-active-scan` is refused.
- The whole run can take the spider, active-scan and passive-wait minutes added together, plus
  ZAP start-up. `--timeout` (default 1800 seconds) must be longer than that sum, because a
  timed-out scan keeps no partial report.

> [!WARNING]
> **An active scan can change or corrupt the target's data.** It submits requests designed to
> make the application fail. Use it only against a target you own, preferably one whose data you
> can throw away.

Results from passive and active scans are recorded under different rules identifiers
(`wip-passive-v2` and `wip-active-v1`; with a login, `wip-passive-auth-v1` and
`wip-active-auth-v1`), so they are never presented as comparable.

## Example

```yaml
version: 1
resource_namespace: example-project

networks:
  - name: scan
    internal: true

sandboxes:
  - name: target
    image: example/app:1
    network: scan
  - name: scanner
    image: ghcr.io/zaproxy/zaproxy@sha256:5ccfff9a411743ab2615136a2edd7416bec9ce41572fa94e935df38c14adb2b6
    network: scan
    command: [sleep, infinity] # keeps the detached scanner container running
```

```powershell
wip sandbox create target
wip sandbox create scanner
wip security scan scanner --tool zap --target http://<target-ip>:8080/ --zap-active-scan --timeout 1800 --output scan-results
wip sandbox destroy scanner
wip sandbox destroy target
```

The scanner sandbox needs `command: [sleep, infinity]`: the ZAP image's default command exits
at once, and `sandbox create` needs the container to keep running.

## Reading the result

`--commit SHA` records the application revision you supply as result metadata. wip does not
infer it from the sandbox.

- Every scan records the checks it did not perform and the bounds it used. They are printed
  to stderr under `Unperformed checks (raw):`, and with `--output` written to
  `unperformed-checks.txt` and the `coverage` field of `result.json`.
- **A clean report is not proof that the target is safe.** It covers only the bounded scope
  that ran: unauthenticated unless a login was given; passive unless `--zap-active-scan` was given.
- A run that could not finish is `incomplete`: `findings` is left out and the command exits
  nonzero (70, or 73 when the result could not be saved either).
