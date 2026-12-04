# Saved Workflow Review

**SKU:** CAIN-A75-072  
**Development:** #72 Reusable user-defined workflow skills  
**Product status:** DELIVERABLE  
**Engine:** `saved_workflow` (`cain_a75_engines/savedworkflow/engine.py`)  
**Profile:** `saved_workflow_package`  
**Generated:** 2026-12-04T12:00:04Z UTC

## Result

VERIFIED: saved-workflow package digest, digest-bound static scan and default-deny sandbox run, independent human approval and a time-limited grant inside the manifest recomputed; 25/25 failure cases as expected

- **saved_workflow_package**: VERIFIED
- **honest_skill_review**: SOUND
- **narrower_grant_than_manifest**: SOUND
- **undeclared_network_host**: UNSOUND
- **undeclared_tool_in_code**: UNSOUND
- **reads_outside_declared_folder**: UNSOUND
- **reads_undeclared_secret**: UNSOUND
- **shell_used_but_not_declared**: UNSOUND
- **dynamic_code_loading**: UNSOUND
- **sandbox_ran_with_open_network**: UNSOUND
- **file_changed_after_review**: UNSOUND
- **file_added_after_review**: UNSOUND
- **scan_of_another_package**: UNSOUND
- **grant_for_another_version**: UNSOUND
- **path_escapes_the_package**: UNSOUND
- **author_reviewed_own_skill**: UNSOUND
- **review_not_approved**: UNSOUND
- **grant_issued_before_review**: UNSOUND
- **grant_never_expires**: UNSOUND
- **grant_from_an_agent**: UNSOUND
- **grant_wider_than_manifest**: UNSOUND
- **grant_data_scope_beyond_manifest**: UNSOUND
- **wildcard_host_does_not_cover_lookalike**: UNSOUND
- **unknown_claim**: UNSOUND
- **wrong_schema**: UNSOUND
- **garbage**: UNSOUND

## Limits of this run

Reviews the saved workflow's review record. It does not execute the workflow, and a capability neither stage observed is not proven absent. The run is Ed25519-signed; pin the issuer key out of band.

This is a bounded run on a sample. It is not an assessment of any production system, not a
certification, and not a signed attestation. The accompanying `manifest.json` records SHA-256
hashes so a recipient can detect a changed file. The manifest is not a signature and not an
attestation; it does not prove who produced the artifact.

## What this is not

- Not a vendor integration, partnership or endorsement.
- Not legal, tax, clinical, insurance or safety advice.
- Not a third-party audit, SOC 2 report, ISO certification or patent filing.
- Not a production write action: no downstream tool was called.

Prices and packaging are proposals. Built by a three-person team.
