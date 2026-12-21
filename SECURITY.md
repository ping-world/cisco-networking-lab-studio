# Security Policy

## Supported Versions

ENARSI Lab Studio is a single-file, client-side web application. Only the latest version on the `main` branch is maintained.

| Version | Supported |
| ------- | --------- |
| `main` (latest) | :white_check_mark: |
| Older commits | :x: |

## Architecture & Scope

- Runs 100% locally in the browser (`index.html`) with zero backend servers, third-party scripts, or outbound network requests.
- All settings, lab history, and attempt notes are stored locally in browser `localStorage` and optional user-exported JSON files.
- Relevant security issues include cross-site scripting (XSS) via pasted lab output or imported JSON files, or unsafe DOM handling.

## Reporting a Vulnerability

If you find a security issue:

1. **Private report (preferred):** Go to the **Security** tab of this repository and select **Report a vulnerability** (if enabled).
2. **Public report:** For low-impact client-side bugs, you may open a standard GitHub Issue with reproduction steps and a sample input.

This is a personal study project maintained on a best-effort basis. Expect an initial response within 7 days. Confirmed issues will be patched directly on the `main` branch.
