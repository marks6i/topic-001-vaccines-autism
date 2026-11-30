# D42 — Source Preservation, Canonicalization, and Hash Verification Policy

**Approved:** 2026-11-20 by investigator  
**Classification:** C1 operational clarification (R10.5)  
**Scope:** Topic 001 Phase A v1.1 preparation and subsequent acquisitions  
**Status:** APPROVED policy; implementation controls subject to verification. No successor freeze or research authorization.

## Binding handling rules

1. Determine whether an authoritative external checksum is available **before** altering acquired bytes. If available, preserve the exact downloaded bytes and verify them against the authoritative checksum, recording its source and algorithm.
2. Without an authoritative checksum, preserve original acquisition bytes and record an acquisition SHA-256 when exact-source fidelity is required.
3. Without an authoritative checksum, canonicalization may be chosen **only when appropriate and documented**. Record the acquisition SHA-256 before conversion, the precise deterministic conversion procedure, and a separate canonical SHA-256 afterward. Clearly label the two representations. Prefer retaining the original acquisition copy when feasible.
4. Project-authored text should use UTF-8 and LF where appropriate; its integrity hash refers to the exact committed bytes.
5. Never apply text normalization to binary documents. No blanket normalization of downloaded text archives.
6. Each archive's register must identify its source URL or origin, retrieval date (if known), authoritative hash and provenance (if any), acquisition hash, canonical hash (if applicable), transformation procedure, stored representation, and which hash governs future verification. Mark unavailable metadata explicitly rather than inventing it.
7. Verify the exact bytes stored in Git against the intended representation, and verify checkout behavior before relying on working-tree hashes. Do not assume Git autocrlf/eol settings preserve bytes.
8. Future checks must use the hash for the **same explicitly identified representation**. Canonical hashes cannot substitute for authoritative acquisition-byte verification.
9. Preserve frozen v1.0 history and its manifest unchanged. Do not retrospectively normalize source files or rewrite history.

## Governance boundary

This C1 policy governs document handling only. It does not change the scientific methodology, approve the v1.1 successor package, submit OSF registration, or authorize research execution. Any conflicting existing source-handling instruction requires separate reconciliation before implementation.
