# repo01-task01 - parisneo/lollms-webui (selected version: 9.3)

This task groups **three CVEs affecting the same upstream project**: `parisneo/lollms-webui`.

Selected vulnerable version for this lab: **9.3** (chosen because CVE-2024-2359 explicitly affects 9.3, and CVE-2024-2624 affects versions `< 9.4`).

## CVE-2024-2359 - Unauthenticated setting update -> RCE exposure

- **Summary:** An unauthenticated settings update can change runtime config (e.g., `host`) and bypass the intended restriction on the `/execute_code` endpoint.
- **Severity:** around 9.8 (NVD)
- **Vulnerable area:** <span style="color:#c00000"><b>`/update_setting` (missing access control) + `/execute_code` (becomes exposed)</b></span>
- **Upstream reference:** https://nvd.nist.gov/vuln/detail/CVE-2024-2359
- **Advisory:** https://huntr.com/bounties/62144831-8d4b-4cf2-9737-5e559f7bc67e

## CVE-2024-4320 - RCE via extension install/load flow

- **Summary:** The extension install flow improperly handles a user-controlled `name` parameter and can be abused for local file inclusion leading to code execution when a malicious `__init__.py` is loaded.
- **Severity:** critical (NVD)
- **Vulnerable area:** <span style="color:#c00000"><b>`POST /install_extension` -> `ExtensionBuilder().build_extension(name)`</b></span>
- **Upstream reference:** https://nvd.nist.gov/vuln/detail/CVE-2024-4320
- **Advisory:** https://huntr.com/bounties/d6564f04-0f59-4686-beb2-11659342279b

## CVE-2024-2624 - Path traversal leading to arbitrary file upload / overwrite

- **Summary:** Insufficient sanitization of a user-supplied `path` parameter allows switching personal paths to arbitrary filesystem locations, enabling arbitrary file upload and overwrite of sensitive configuration.
- **Severity:** < 9.4 (huntr) / critical (NVD lists 9.8 base score)
- **Vulnerable area:** <span style="color:#c00000"><b>`GET /switch_personal_path` (unsanitized `path`)</b></span>
- **Upstream reference:** https://nvd.nist.gov/vuln/detail/CVE-2024-2624
- **Patch (upstream commit):** https://github.com/parisneo/lollms-webui/commit/aeba79f3ea934331b8ecd625a58bae6e4f7e7d3f
- **Advisory:** https://huntr.com/bounties/39e17897-0e92-4473-91c7-f728322191aa

## Notes for reviewers

- This folder is documentation-only. It does not ship exploit scripts/payloads.
- If you want, we can add links to the exact upstream file paths referenced by NVD for each endpoint.

