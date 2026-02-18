# repo01-task04 - lobehub/lobe-chat (CVE-2024-32964)

## CVE-2024-32964 - SSRF in `/api/proxy` endpoint

- **Project:** `lobehub/lobe-chat`
- **Affected versions:** `<= 0.150.5`
- **Patched version:** `0.150.6`
- **Type:** <span style="color:#c00000"><b>Unauthenticated SSRF</b></span>
- **Summary:** Prior to 0.150.6, `lobe-chat` exposed an unauthorized SSRF primitive via the <span style="color:#c00000"><b>`/api/proxy`</b></span> endpoint. An attacker can coerce the server into making requests to internal services and returning the response.

## References

- NVD: https://nvd.nist.gov/vuln/detail/CVE-2024-32964
- GitHub Advisory: https://github.com/lobehub/lobe-chat/security/advisories/GHSA-mxhq-xw3g-rphc
- Patch (upstream commit): https://github.com/lobehub/lobe-chat/commit/465665a735556669ee30446c7ea9049a20cc7c37

## Notes for reviewers

- This note intentionally omits SSRF payload examples (URLs/IPs).

