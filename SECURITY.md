# Security Review

**Date:** 2026-12-10  
**Scope:** Repository-wide security triage focused on authentication, LDAP/AD access, password migration, and desktop panel transport.

## Findings

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | 🟠 HIGH | internal/ad/conn.go | 96 | LDAPS server-certificate validation can be disabled with `insecure_skip_verify`, allowing network interception of operator credentials | 9/10 |
| 2 | 🟠 HIGH | internal/sambadc/pwmigrate_ldb.go | 347-360 | Password migration uses plaintext LDAP/NTLM and an LDAPS fallback that disables certificate validation | 8/10 |
| 3 | 🟠 HIGH | desktop/internal/panel/panel.go | 78 | Legacy desktop configuration accepts any TLS certificate, allowing the panel and AD credentials to be intercepted | 9/10 |

## 1. AD connection certificate validation

**Affected code:** [internal/ad/conn.go](internal/ad/conn.go#L96)

The `insecure_skip_verify` option is passed directly to the LDAP TLS configuration. If enabled, an on-path attacker can present an arbitrary certificate and capture the operator password during the LDAP bind.

**Impact:** Theft of Domain Admin or operator credentials may lead to directory compromise.

**Recommended remediation:**

- Remove or isolate this option outside normal production use.
- Require a valid CA file for LDAPS.
- Fail startup or show a prominent warning when insecure certificate verification is configured.
- Add tests proving LDAP connections reject untrusted certificates and that no password is sent before transport validation.

## 2. Password migration transport

**Affected code:** [internal/sambadc/pwmigrate_ldb.go](internal/sambadc/pwmigrate_ldb.go#L347-L360)

Password migration first attempts NTLM authentication over plaintext LDAP on port 389. If this fails, it falls back to LDAPS while explicitly disabling certificate verification.

**Impact:** A network attacker may intercept or impersonate the LDAP/DC endpoint and capture credentials used for migration.

**Recommended remediation:**

- Remove plaintext LDAP fallback.
- Require LDAPS with an explicitly configured and validated CA.
- Disable password migration when secure transport is unavailable.
- Consider LDAP signing/channel binding and test untrusted, expired, mismatched-name, and missing-CA certificate scenarios.

## 3. Desktop panel certificate validation

**Affected code:** [desktop/internal/panel/panel.go](desktop/internal/panel/panel.go#L78), [desktop/internal/config/config.go](desktop/internal/config/config.go#L50-L66)

The desktop app accepts a legacy `insecure` setting that disables TLS certificate verification. This setting remains readable from configuration and still controls panel connections.

**Impact:** An attacker able to control DNS or network routing can impersonate the panel and capture operator credentials.

**Recommended remediation:**

- Remove legacy insecure configuration loading or migrate existing installations to certificate pinning.
- Preserve the default verified-TLS behavior.
- Require exact certificate-fingerprint approval before accepting a new certificate.
- Add desktop tests for invalid, changed, and expired certificates.

## UI/UX priorities

- Clarify destructive and privileged actions with consistent confirmation dialogs, target summaries, and final consequences.
- Improve loading and partial-failure states so users can distinguish connection, authorization, and validation errors.
- Add accessible labels, keyboard focus handling, focus return after dialogs, and non-color-only status indicators.
- Standardize form validation and prevent repeated submissions while write operations are in progress.
- Expand Playwright coverage around login, session expiry, settings, destructive dialogs, password flows, and desktop navigation guard behavior.

## Test priorities

- Add tests for the three TLS/certificate scenarios identified above.
- Cover session expiry, unauthorized access, protected AD objects, and audit-log completeness.
- Add API authorization and CSRF regression tests for state-changing routes.
- Continue OpenAPI route coverage and verify every route against authentication and role requirements.
- Add visual Playwright coverage for responsive layouts and the most critical user flows.
