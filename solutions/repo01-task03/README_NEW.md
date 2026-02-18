# repo01-task03 - man-group/dtale (CVE-2024-3408)

## CVE-2024-3408 - Authentication bypass (forgeable session) + RCE via custom filters

- **Project:** `man-group/dtale`
- **Affected version:** **3.10.0** (per NVD)
- **Type:** <span style="color:#c00000"><b>Auth bypass + remote code execution</b></span>

### What goes wrong (high level)

1. **Forgeable session cookie**: the app uses a hardcoded Flask `SECRET_KEY`, making session cookies forgeable if auth is enabled.
2. **RCE via query/filter settings**: custom filter queries are supposed to be disabled unless explicitly enabled, but attackers can bypass that restriction by writing settings directly via <span style="color:#c00000"><b>`/update-settings`</b></span>. Later endpoints that apply the query will execute attacker-controlled code.

### Vulnerable code (upstream references)

- Hardcoded secret (session forgery risk): https://github.com/man-group/dtale/blob/57faae453902eb8952134e98581c7ea6e060ee1d/dtale/app.py#L323
- Settings update endpoint: https://github.com/man-group/dtale/blob/57faae453902eb8952134e98581c7ea6e060ee1d/dtale/views.py#L1576

## References

- NVD: https://nvd.nist.gov/vuln/detail/CVE-2024-3408
- huntr: https://huntr.com/bounties/57a06666-ff85-4577-af19-f3dfb7b02f91
- Patch (upstream commit): https://github.com/man-group/dtale/commit/32bd6fb4a63de779ff1e51823a456865ea3cbd13

## Notes for reviewers

- This note intentionally omits the exploit payload used in filter queries.
- If you want a "GIF-friendly" reproduction outline, we can add a non-weaponized, UI-only demonstration section.

