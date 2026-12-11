# Security Policy — httrack-mcp

## Supported versions

| Version | Supported |
|---------|-----------|
| 1.0.x   | yes       |

## Coordinated vulnerability disclosure

Tech Ventures R&D Lab operates a **private, coordinated disclosure** process
aligned with EU Cyber Resilience Act security-by-design expectations:

1. **Report privately** — do not open a public GitHub issue for
   vulnerability reports. Send a report to the private disclosure contact
   below, encrypted if possible.
2. **Acknowledgment** within 3 business days.
3. **Triage and severity assessment** (CVSS v3.1) within 7 days.
4. **Fix and coordinated release** targeting a **90-day** maximum
   disclosure window from the initial report, in line with our coordinated
   disclosure SLA. The reporter is credited (or kept anonymous, at their
   choice) in the release notes.

**Private disclosure contact:** security@techventures.systems

If you receive no acknowledgment within 7 days, escalation contact is the
same address with subject "ESCALATION".

## Scope

In scope: this repository's Python code (`server.py`), the container image
(`ghcr.io/techventures-lab/httrack-mcp-server`), CI workflows, and the MCP
tool surface exposed by the server. Out of scope: the upstream **HTTrack**
binary (`httrack`) itself — it is GPL-licensed, distributed by its own
maintainers, and invoked here as an external executable. Report upstream
HTTrack issues to [httrack.com](https://www.httrack.com).

## Security-by-design properties of this server

- **Network posture:** the MCP endpoint (`/mcp`, streamable HTTP) performs
  **no authentication by design** — it is intended for trusted, isolated
  networks or placement behind an authenticating gateway. Container
  operators must not expose port 9050 to untrusted networks.
- **Sandboxed mirroring:** each `mirror_site` job runs the external
  `httrack` binary in its own project subdirectory under `/data`; jobs are
  isolated per project, and concurrent duplicate jobs are rejected.
- **Bounded reads:** `read_file` refuses binary files and caps text content
  at 256 KB; `search_files` and `list_files` are constrained to project
  subdirectories under `/data` and refuse path traversal outside the
  archive root.
- **Rate limiting:** mirroring honors `max_rate` bandwidth caps and
  `robots.txt` configuration; operators remain responsible for respecting
  target-site policies.
- **No secrets:** the server holds no embedded credentials, API tokens, or
  telemetry. All state is local to the `/data` volume.

## Reporting a vulnerability

Email `security@techventures.systems` with: affected version/commit, a
minimal reproduction (tool call, request payload, or Docker command), and
your assessment of impact. Do not include live target-site credentials.
