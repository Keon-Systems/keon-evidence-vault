# Keon Evidence Vault

**Evidence archive**

This repository contains archived evidence files. The checksum procedure below compares supplied bytes with an expected digest. It does not establish what happened, who authorized it, or whether records are missing.

See [`LICENSE.md`](./LICENSE.md) for permitted and prohibited use.

---

## What Is an Evidence Vault?

The intended archive policy is to retain previous artifacts and add corrections as new records. That policy is not proof of repository protection or immutability. References to immutability in dated artifacts describe that policy, not an independently established storage guarantee.

---

## What This Repository Is

This repository contains:
- Sealed evidence packs (`sealed.zip`)
- Deterministic receipts (`receipts.jsonl`)
- Human decision records (`directive_receipts.json`)
- Policy versions applied during execution
- Integrity manifests and cryptographic hashes

These files are supplied records. Neither Git placement nor a checksum establishes their producer, execution authority, or the outcome.

---

## What This Repository Is Not

- ❌ Not source code
- ❌ Not documentation meant for reuse or modification
- ❌ Not an open-source library
- ❌ Not a narrative record or marketing artifact

The archive is not a source of independent authorization or outcome evidence by itself.

---

## Repository Structure

```
evidence/
  <workflow-id>/
    <run-id>/
      sealed.zip
      seal-manifest.json
      summary.json
      receipts.jsonl
      decisions/
        directive_receipts.json
        file_decisions.jsonl
  policies/
    policy.<name>.yaml
ledger/
  VAULT_LEDGER.jsonl
```

- Each workflow run lives in its own directory
- Corrections result in **new runs**, not edits
- Meaning follows placement. Placement follows governance.

---

## The Evidence Ledger (VAULT_LEDGER.jsonl)

`VAULT_LEDGER.jsonl` indexes listed evidence packs. Its contents do not establish completeness.

Each entry records:
- timestamp of sealing
- workflow ID and run ID
- source repository and commit SHA
- policy ID, version, and hash
- sealed archive hash
- manifest hash

Use the ledger to locate listed artifacts. It is an index, not an authority. Obtain any reference digest and trust material independently before relying on a match.

---

## How to Verify an Evidence Pack

This is an integrity check, not independent verification of a workflow.

### 1. Locate the Evidence Pack
Each run directory contains:
- `sealed.zip`
- `seal-manifest.json`

---

### 2. Verify the Sealed Archive

```bash
sha256sum sealed.zip
```

Compare the result to the hash recorded in seal-manifest.json.

A match checks the supplied bytes against that digest. If both are obtained from the same source, this comparison does not authenticate their provenance.

### 3. Verify Individual Artifacts (Optional)

```bash
unzip sealed.zip
sha256sum <filename>
```

Confirm hashes match those recorded in the manifest.

### 4. Review Receipts and Decisions

- receipts.jsonl — deterministic workflow receipts
- directive_receipts.json — records presented as directives
- file_decisions.jsonl — recorded action decisions
- Review what those files say. They do not independently establish the identity, authority or participation of a person.

---

## Archive policy

Retain existing artifacts and add new records for corrections. No independently evidenced write-once guarantee is stated here.

---

## Referenced By

Evidence in this vault is referenced by:

- Keon documentation (keon-docs, keon-docs-internal)
- OMEGA workflows (omega-docs, omega-docs-internal)
- Governed remediation and categorization workflows
- Repositories reference evidence by hash and path, not by trust.

---

## Why This Exists

The archive provides records for inspection. Establish provenance, authorization and outcomes separately before relying on them.
