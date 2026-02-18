# repo01-task02 - gaizhenbiao/chuanhuchatgpt (CVE-2024-3234)

## CVE-2024-3234 - Path traversal due to outdated gradio component

- **Project:** `gaizhenbiao/chuanhuchatgpt`
- **Type:** <span style="color:#c00000"><b>Path traversal / arbitrary file read</b></span>
- **Summary:** The application restricts user access to resources inside a `web_assets` folder, but an outdated `gradio` component is vulnerable to path traversal (linked to CVE-2023-51449). Attackers can bypass the restriction and read sensitive files (e.g., configuration containing API keys).
- **Affected versions:** upstream versions prior to the fixed release **20240305** (per NVD)

## References

- NVD: https://nvd.nist.gov/vuln/detail/CVE-2024-3234
- huntr: https://huntr.com/bounties/277e3ff0-5878-4809-a4b9-73cdbb70dc9f
- Patch (upstream commit): https://github.com/gaizhenbiao/chuanhuchatgpt/commit/6b8f7db347b390f6f8bd07ea2a4ef01a47382f00

## Notes for reviewers

- Root cause is a dependency/version issue (outdated gradio component), not necessarily a single line in the project codebase.
- This note intentionally omits PoC request strings.

