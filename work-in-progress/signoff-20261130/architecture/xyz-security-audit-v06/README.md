# Frozen work-in-progress snapshot

This draft preserves xyz-security-audit-v06 source. Read-only audit preservation; findings remain open; no exploit execution or cryptographic acceptance. Binary artifacts listed separately if any.

Extraction: parse each source-payload*.json file. For each files entry, encode content as UTF-8 and verify its SHA-256 and byte count against MANIFEST.json. Write to the original relative path in a separate empty checkout, preserving mode. Review paths before extraction; do not overwrite current source. Reconcile the original base with the current target before integration. No CI, merge or runtime acceptance is implied by this archive.
