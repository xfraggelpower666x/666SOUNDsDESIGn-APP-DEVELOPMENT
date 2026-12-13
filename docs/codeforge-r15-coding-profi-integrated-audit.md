# 666DEV R15 — Coding-Profi Audit → Evolution → Repair → Integration

Native owner: **666DEV**, repository `xfraggelpower666x/666SOUNDsDESIGn-APP-DEVELOPMENT`.
Development base: `afc67ad4a0bf7fee79531ee29c3505c318929eda` (R14.2, PR #18).
Production `666DEV` at audit entry: `e1ef4abf5830bcd3ef477543e4a626f0c4835aff`.
No Current, registry, plugin release, foreign repository or Windows executable mutation.

## Differentiated audit findings

### R15-A01 — GitHub Contents base64 line-folding mismatch (CONFIRMED SOURCE DEFECT)

- Source: `src/devhub/intelligence/codeforge_peer_readback.py`, R11 `inspect`: `base64.b64decode(found["content"], validate=True)` rejects GitHub REST's line-folded base64.
- Cross-check: Existing R13 runner `scripts/verify_r12_live_host_r13.py` already strips GitHub base64 line breaks before strict decoding. Thus the same legitimate GitHub bytes may pass via R12/R13, fail via native R11 direct REST.
- Effect: genuine public readback becomes `READBACK_PENDING`, suppressing valid source evidence; no cross-system authority risk or source corruption observed.
- Repair: strip **only** LF and CRLF line separators, then keep `validate=True`, exact byte-size, git-blob SHA-1 and SHA-256 checks.
- Counterexamples: embedded spaces, tabs, bare CR or arbitrary junk still rejected; changed bytes still quarantined; no auto HEAD update.

### R15-A02 — Unstructured provider-envelope exception (CONFIRMED SOURCE GAP)

- Source: R11 `inspect` directly called `.get` on first branch, file and second branch response.
- A malicious or faulty connector callback returning `None`, list or scalar raised uncaught `AttributeError`, bypassing the defined result-status return contract.
- Repair: verify Mapping before reading branch or file fields; consistently return `CONFLICT_QUARANTINE` without invoking later requests.
- New tests: malformed envelopes at all three invocation points, provider count checks, all authority/write flags remain false.

### R15-E01 — Handoff traceability across separate hosts (CONTROLLED EVOLUTION)

- Source: R14.2 SEND → RECEIVE → VERIFY contract and original R13 Actions receipt.
- Actions receipt already contains peer HEAD/blob but lacked a deterministic **content-free cross-host correlation fingerprint**.
- Addition: `handoff_fingerprint(head)` binds schema, registered peer, repository, branch, allowed path, pinned head and pinned blob in canonical sorted JSON SHA-256; added to R13 receipt as `source_handoff_sha256`.
- This fingerprint is not a signature, does not verify connector authentication, does not prove a plugin or native peer execution, and grants no permissions.
- Counterprobes check stable fingerprint for same source, changed hash on revised HEAD, bad head rejection, and no host status promotion.

## Real read-only source evidence (2026-12-13)

Authoritative GitHub connector read sequence for **historical CLIC staging handoff**, not CLIC Current:
1. `666CLICPRO` branch `clic-migration-rev79-staging` HEAD `0fd259f10c148b3187d023ee31d4afee9cf2df56`.
2. Immutable handoff path `666CLIC_NATIVE_RUNTIME/outbox/666DEV/CLIC-TO-666DEV-R06-20261122-01.json` Git-blob SHA `f21d5734292ac262c76d136e9c3af642397f2066`.
3. Second branch read returned the **same HEAD**. No CLIC current promotion, no foreign write, no automatic dispatch.

## Integration and source invariants

- Existing R09–R14.2 planner, native worker, peer readback, original R12 adapter, GitHub Actions runner, R14 receipt CAS/locking and all seven Operations Center facets are **preserved**.
- This candidate modifies only the shared R11 peer readback, focused regression tests, R13 receipt metadata and this audit. No new runtime or plugin.
- Existing R08 historical object exposure/security HOLD **continues**; no production merge. Windows UI host acceptance remains separate.
- SOURCE / CI / ACTIONS EXECUTION / DELIVERY / PLUGIN HOST / ADOPTION are independent. In particular `source_handoff_sha256` must **not** be promoted to `chatgpt_plugin_host_verified`.
- The R14.2 manual Actions workflow exists on a development branch. Until GitHub proves workflow dispatch is supported for that branch (often requires default-branch registration), no available or successful dispatch is claimed.

## Acceptance

- `PYTHONPATH=src python -m unittest discover -s tests -v`
- `PYTHONPATH=src python -m unittest discover -s projects/demo-monorepo/app/tests -v`
- Existing `python -m devhub.verifier --base` and Public Repository Safety guard in the normal 666DEV CI workflow.
- Independent PR CI and SHA-bound GitHub file readback required; no host acceptance assertion before a real host run.

## Handoff / next gate

After successful independent CI and direct readback, continue at the R15 development HEAD.
For a true end-to-end SEND/RECEIVE/VERIFY delivery, provide a verified connector SEND pin and run the already-existing manual Actions dispatcher **only when host availability and authority have been independently confirmed**. Compare actual workflow commit/run/job receipt and the matching SHA256 handoff fingerprint; leave plugin-host acceptance `READBACK_PENDING`.

No automatic paid calls, no third-party writes, no production Current changes.
