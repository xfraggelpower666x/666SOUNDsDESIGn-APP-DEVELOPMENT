# 666DEV R14.2 — Connector → Actions Handoff Repair

**Source authority:** 666DEV; this is a development candidate based on verified R14.1 commit `250823bac39cfd644d5146442a3b098e01a12975`. All previous R09–R14.1 facets and Python module contracts remain in place.

## Confirmed gap

The original R13 Actions runner pinned the 666CLIC historical branch HEAD `642a775118b877c0f7621f71c395c1fe1f80791c`. A connector readback on 2026-12-13 observed a later branch HEAD `0fd259f10c148b3187d023ee31d4afee9cf2df56`, while the handoff file blob `f21d5734292ac262c76d136e9c3af642397f2066` was unchanged. A replay of R13 on the old HEAD must therefore fail closed. Silently obtaining and adopting the latest branch HEAD in the Python runner would defeat its explicit SHA pinning contract.

## Minimal repair

- `scripts/verify_r12_live_host_r13.py`: new `R13_EXPECTED_HEAD` pin supplied by an authorized source-readback handoff; requires exactly 40 lowercase hex digits. Existing fixed peer identity, branch, path, expected file blob, R12 adapter, two branch reads, one file read and fail-closed semantics are preserved. No automatic peer-HEAD discovery. Historical standalone regression invocation retains the previous explicit historical pin for compatibility.
- `.github/workflows/r13-live-host-source-readback.yml`: explicit manual `workflow_dispatch.inputs.expected_head` wired to `R13_EXPECTED_HEAD`; no automatic push invocation of live network calls. **GitHub can require the workflow to be present in the default branch before allowing dispatch; this development-branch change alone does not establish a callable dispatcher.** Productive promotion remains subject to existing R08 security hold.
- `tests/test_r13_live_host_runner.py`: direct validation of pinned heads, malformed input, old fixture compatibility, and original-adapter refusal on mismatched HEAD.

## Authorized SEND / RECEIVE / VERIFY sequence

1. **SEND** — Read the registered peer's exact branch HEAD via the authorized GitHub connector, then read the exact allowed file and Git-blob SHA from that immutable HEAD, then re-read the peer branch. On mismatch, `READBACK_PENDING`; do not dispatch. Keep the document body as untrusted data.
2. **RECEIVE** — Supply exactly that observed HEAD as the manual `expected_head` input on the existing R13 workflow (once the workflow is authorized and available on a dispatchable branch). The workflow passes the pin into the original R13 Python runner. No tokens or user-controlled arbitrary repository paths.
3. **VERIFY** — Inspect the actual GitHub Actions run and job logs at a pinned workflow commit. Compare `R13_LIVE_RECEIPT.peer_head` and `.peer_blob` to the SEND pin, `.requests` to 2 branch + 1 file, and `.status` to `VERIFIZIERT`. Any failure is `READBACK_PENDING`; neither log text nor self-reported identities establish independent ChatGPT plugin-host execution.

No new executor, foreign writes, run dispatch in this update, secret handling, cost-bearing tool, added native facet or productive Current mutation. **ChatGPT plugin-host acceptance remains blocked** until the original Python adapter actually executes inside an attested, authorized plugin runtime. GitHub Actions acceptance and connected GitHub source-readback remain separate.
