# Compatibility and Requirements

## Purpose

This page lists tested versions, required access, and setup assumptions for the Piwigo Publish Plugin.

## Core Requirements

- Lightroom Classic (LrC)
- Piwigo server reachable from Lightroom host
- User account with webmaster permissions on Piwigo
- Valid authentication credentials

## Authentication Notes

- Standard username/password is supported.
- If two-factor authentication is enabled on Piwigo and API keys are required:
  - Username field: API key ID (starts with `pkid-`)
  - Password field: associated API key secret

## Tested Environments

### Lightroom Classic

- Lightroom Classic 15.0.1
- Lightroom Classic 15.1 (macOS Tahoe 26.1, Apple silicon)
- Lightroom Classic 14.1 (Windows 11 Pro under Parallels on Apple ARM)

### Piwigo

Tested against:

- Piwigo 15.7.0
- Piwigo 16.0.0
- Piwigo 16.1.0
- Piwigo 16.2.0

Host used for test runs: Ubuntu 22.04.5 LTS.

## Optional Companion Plugin

Some server-side behavior (for example setting album sort mode to manual from Lightroom) requires the [Server-Side Companion Plugin](Server-Side-Companion-Plugin.md).

## Related Pages

- [Installation and Setup](Installation-and-Setup.md)
- [Known Limitations](Known-Limitations.md)
- [Troubleshooting](Troubleshooting.md)

---
[⬆ Back to Home](Home.md)
