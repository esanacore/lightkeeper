<!-- Keep the summary short; the diff is the record. Delete lines that do not apply. -->

## Summary

<!-- What changed and why, in two or three sentences. -->

## Workflow

- [ ] Full workflow (`constitution/AI_WORKFLOW.md`, Required Workflow)
- [ ] Trivial change, fast path (`constitution/AI_WORKFLOW.md`, "Proportionate Workflow") — say why it qualifies:

## Completion Checklist

<!-- Mirrors the Completion Checklist in AGENTS.md. Check what was done; strike what does not apply and say why. -->

- [ ] The requested change is implemented.
- [ ] Tests added or updated; the declared full suite passes locally.
- [ ] Coverage evaluated against `docs/TEST_PLAN.md`; gaps recorded.
- [ ] Requirements traceability updated (product-facing repositories).
- [ ] `docs/OTS_SOFTWARE.md` updated if dependencies changed.
- [ ] `docs/ENV_VARS.md` updated if environment variables changed.
- [ ] Documentation updated, including README's current capabilities and the wiki.
- [ ] `demo.html` updated if user-facing behavior changed and the repository has one (DOCUMENTATION.md, "Demo Page").
- [ ] Drawings updated if this change alters what the plate shows (`docs/drawings/`).
- [ ] `TODO.md` updated with discovered or completed work.
- [ ] `CHANGELOG.md` updated for user-facing changes.
- [ ] Security impact considered; secrets sweep (`constitution/scripts/check_secrets.sh`) run.
- [ ] Safety: if parsing, classification, rendering, the Nightscout client, firmware rules, or the iOS core changed, `docs/SAFETY.md` was reviewed and the shared vectors, Python, C++, and Swift were updated together.
- [ ] No real glucose data, Nightscout URLs, or tokens anywhere in this change.
- [ ] Release discipline evaluated (`constitution/RELEASES.md`): release cut, or reason stated below.
- [ ] `docs/MEMORY.md` proposals surfaced to the user (if any).
- [ ] Next Steps procedure below filled in, and copied into `docs/AGENT_HANDOFF.md`.
- [ ] `docs/SESSION_PLAN.md` cleared or archived.

## Security

<!-- Auth, input validation, secrets, dependencies, data classification, logging. "None" is an answer if it is true. -->

## Release

<!-- Cut in this PR? Deferred, and why? -->

## Next Steps

<!-- The Next Steps procedure (`constitution/AI_WORKFLOW.md`, "Next Steps Procedure"): numbered, in order, every step tagged **HUMAN**, **AGENT**, or **AUTOMATED**; human-only steps named in the line below and described (Why a human, Done when). Never empty. Check it with: gh pr view --json body -q .body | bash constitution/scripts/check_next_steps.sh --file - . -->

**Human action required:** step 1.

1. [ ] **HUMAN** — Review and merge this pull request
   - **Why a human:** merging is the maintainer's decision.
   - **Done when:** the pull request is merged and CI on the default branch is green.
