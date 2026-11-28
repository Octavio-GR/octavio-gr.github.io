# EVIDENCE

Toroide distinguishes between different kinds of evidence.

Nothing should become a permanent claim unless at least one form of evidence exists.

---

## Claim

A statement.

Example:

"This system reduces uncertainty."

---

## Observation

Something a visitor can directly perceive.

Examples:

- Navigation hierarchy
- Loading behavior
- Typography consistency

---

## Artifact

Something inspectable.

Examples:

- Source code
- Documentation
- ADR
- Audit
- Exhibit

---

## Measurement

Something reproducible.

Examples:

- Performance metrics
- Accessibility measurements
- Bundle size
- Validation results

---

# Current Evidence

## Architecture

Observable

- Static HTML
- Modular CSS
- No required client-side runtime for the core site
- Documentation-first development
- Reproducible local validation suite

---

## Documentation

Observable

- Rulebook
- Roadmap
- Design System
- Foundations
- Principles
- ADRs
- Audit history
- Milestone records
- Evidence registry

---

## Exhibits

Implementation status recorded in the exhibit registry; claim-level evidence is tracked separately in `PROOF.md`.

- EX-001 — Toroide Construction
- EX-002 — Zero JavaScript Runtime: core layout and navigation do not require first-party JavaScript; third-party scripts are outside this claim.
- EX-003 — Progressive Disclosure
- EX-004 — Context Stack
- EX-005 — Accessibility

An exhibit's implementation status does not automatically verify every quantitative or runtime claim associated with it.

---

## Philosophy

Partially observable

Claims:

- Reduce uncertainty
- Structure before decoration
- Evidence before opinion

Current status:

Supported through documented principles and observable project artifacts.

---

## Perception

Functional

The project exposes its architecture, evidence, and documentation through public static pages.

Further refinement remains possible as professional presentation work continues.

---

## Future Evidence

Planned

- Interactive evidence
- Project demonstrations
- Additional empirical measurements when justified by real implementation

---

## Repository Backup Hygiene — 2026-10-28

Status: Local maintenance verified; documentation and .gitignore changes committed and pushed in df9f3b3. GitHub Pages deployment verified through workflow run #295 for corrective commit 5f93d51. Subsequent deployment of commit adc1fa5 was verified through workflow run #309, and both custom-domain hostnames were independently checked from the local environment.

- 92 untracked `.bak` backup files were moved outside the repository.
- A CSV manifest was generated with 92 entries.
- Follow-up verification on 2026-11-27 independently recalculated file sizes and SHA-256 values for all 92 manifest entries; 92/92 matched with zero discrepancies.
- The archive and manifest are stored locally under the sibling `graveyard/repo-backups-20261028-204023` directory, outside the repository.
- The original cleanup check reported zero remaining `.bak` files. A subsequent audit identified five additional local `.bak` files; all are ignored by `*.bak` and none are tracked.
- The `.gitignore` rule `*.bak` was verified with `git check-ignore`.
- The `.gitignore` rule and maintenance documentation were committed and pushed in df9f3b3.
- GitHub Actions run #295 completed build, report-build-status, and deploy successfully for corrective commit 5f93d51.

Scope limitation: the local archive and manifest remain outside the public repository. GitHub Actions run #309 confirms successful build and deployment for commit adc1fa5. Local PowerShell 5.1 checks returned HTTP 200 for both https://octaviogro.xyz/ and https://www.octaviogro.xyz/; the www hostname resolved to the canonical root URL https://octaviogro.xyz/. These checks establish HTTP availability and redirection only; they are not a full security, accessibility, or performance audit.

## DNS, HTTPS and Canonical Host — 2026-11-28

Status: Completed for DNS resolution, HTTPS enforcement, and canonical-host redirection. The verification establishes the configured DNS records and observed HTTP behavior; it is not a comprehensive security audit.

Verified findings:

- The apex domain `octaviogro.xyz` returned the four GitHub Pages IPv4 addresses through public resolvers 1.1.1.1 and 8.8.8.8: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`.
- The apex domain returned the four GitHub Pages IPv6 addresses: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, and `2606:50c0:8003::153`.
- The `www` hostname CNAME points to `octavio-gr.github.io`; its resulting address records were also verified.
- GitHub Pages Enforce HTTPS is enabled.
- Six HTTP/HTTPS checks passed: apex HTTP, apex HTTPS, www HTTP, www HTTPS, GitHub Pages root, and the published checklist URL.
- HTTP entry points redirected to `https://octaviogro.xyz/`; all tested final responses returned HTTP 200.
- The `Strict-Transport-Security` response header was absent from the six tested responses. HSTS is therefore not verified as enabled.
- CAA could not be verified using the available Windows PowerShell 5.1 `Resolve-DnsName` record-type enumeration. No conclusion about CAA presence or absence is made.

Scope limitation: the results establish DNS answers, HTTPS availability, canonical redirection, and HTTP response status for the tested URLs. They do not establish HSTS enforcement, CAA configuration, a complete TLS assessment, or a comprehensive security, accessibility, or performance audit.
---
## Rule

Toroide does not ask to be believed.

Toroide asks to be inspected.

Every important statement should eventually become observable.
