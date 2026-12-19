# audit:verify example assets

Synthetic, deterministic inputs for the walkthrough in
[`docs/audit-verify-command.md`](../../audit-verify-command.md#end-to-end-local-workflow)
and the outcome comparison below.

- `payload.json` — unsigned payload with the fixed timestamp `2026-01-01T00:00:00.000Z`
- `payload-schema.json` — schema accepted by `audit:verify --schema`

No key material is stored here. The walkthrough generates throwaway test keys
in a temporary directory with `glassbox audit:keygen`.

## Command reference

`glassbox audit:verify` accepts the following flags:

| Flag | Purpose |
| --- | --- |
| `--audit-log <path>` | Path to the signed audit log to verify (required). |
| `--public-key <hex>` | Hex-encoded Ed25519 public key (64 hex characters) used to verify the log signature; overrides the key embedded in the log. PEM text or a file path is rejected. |
| `--schema <path>` | JSON schema the payload must satisfy. |
| `--json` | Emit machine-readable JSON instead of human-readable text. |
| `--previous-signature-hash <hex>` | Expected hash of the previous log entry (chain continuity). |
| `--trust-roots <path>` | PEM file of trusted root CA certificates, or an inline PEM string. |
| `--allowed-issuers <list>` | Comma-separated list of allowed certificate issuer DN substrings. |
| `--check-validity` | Enforce certificate validity windows; the reference time is the log's own timestamp. |
| `--revoked-certs <list>` | Comma-separated certificate serial numbers (hex), or a path to a text file with one serial per line. |
| `--revocation-mode <mode>` | `strict` (the default when `--revoked-certs` is set) fails on revoked certificates; `none` is informational only. Any other value is rejected before the log is read. |
| `--policy-config <path>` | JSON `TrustPolicyConfig` file applied during verification; CLI flags take precedence over file values. |

The trust-policy flags affect only the **Trust Policy** section of the report;
they never change the cryptographic checks. With no policy flags set, the
command runs in cryptographic-only mode and omits the policy section (and the
`policy` field in `--json` output). See
[`docs/audit-verify-command.md`](../../audit-verify-command.md#trust-policy-evaluation).

## Comparing outcomes

The commands below reuse the signed logs produced by the walkthrough
(`$WORK/trusted.signed.json`, `$WORK/other.signed.json`, and `$TRUSTED_HEX`).
Assumptions: run from the repository root on any OS with a `glassbox` binary on
`PATH`; no network access or credentials are required. Human-readable output
lists each check as `[PASS]`/`[FAIL]` under **Cryptographic Verification** (and
**Trust Policy** when a policy is active), then ends with a `Result:` line. A
non-`VALID` result exits non-zero.

### Success — `VALID`

```sh
glassbox audit:verify --audit-log "$WORK/trusted.signed.json"
```

Expected exit code: `0`.

```text
Cryptographic Verification
  [PASS] Payload hash
  [PASS] Signature

Result: VALID — audit log integrity confirmed.
```

Adding `--schema docs/examples/audit-verify/payload-schema.json` inserts a
`[PASS] Schema` line between `Signature` and the result.

### Partial failure — intact log, untrusted signer

The log is unmodified, so the payload hash still passes; only the signature
check fails because `--public-key` pins a key that did not sign it:

```sh
glassbox audit:verify --audit-log "$WORK/other.signed.json" --public-key "$TRUSTED_HEX"
```

Expected exit code: non-zero (e.g. `1`).

```text
Cryptographic Verification
  [PASS] Payload hash
  [FAIL] Signature

Result: INVALID — audit log failed verification.
```

A schema mismatch on an otherwise valid log produces the same shape: `Payload
hash` and `Signature` pass and a `[FAIL] Schema` line appears.

### Policy failure — cryptography passes, policy fails

The software-signed logs from the walkthrough carry no certificate chain, so
any certificate-dependent policy check fails even though the signature is
valid:

```sh
glassbox audit:verify --audit-log "$WORK/trusted.signed.json" --check-validity
```

Expected exit code: non-zero (e.g. `1`).

```text
Cryptographic Verification
  [PASS] Payload hash
  [PASS] Signature

Trust Policy
  [PASS] Trust root
  [PASS] Issuer
  [FAIL] Validity
  [PASS] Revocation
  Issue: no certificates present to check validity window

Result: INVALID — audit log failed verification.
```

`--allowed-issuers "<DN substring>"` fails the same way with `[FAIL] Issuer`
and the issue `no certificates present to evaluate issuer allowlist`.
Certificate checks fail closed when the log has no `provenance.certificate_chain`;
`--revoked-certs` alone does not fail because there are no serials to match.

### Scripting note

In human-readable mode an `INVALID` result exits non-zero. With `--json` the
command emits the result object — including `hash_valid`, `signature_valid`,
and (when a policy is active) a `policy` object — and exits `0` once the log
has been parsed, even when `valid` is `false`. Scripts must read the `valid`
field. Errors raised before a result exists (bad flags, unreadable file,
missing required fields) still exit non-zero in both modes. See
[`docs/json-output.md`](../../json-output.md).

## See also

- [`docs/audit-verify-command.md`](../../audit-verify-command.md) — full flag reference, walkthrough, and chain verification
- [`docs/audit-verify-policy.md`](../../audit-verify-policy.md) — directory-level verification with `audit:verify-dir`
- [`docs/json-output.md`](../../json-output.md) — `--json` conventions across commands
