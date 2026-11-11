# PiwigoPublish LRC Plugin Wiki - Copilot Instructions

## Purpose
This repository contains the GitHub Wiki pages for the Piwigo Publish Plugin for Lightroom Classic.

## Scope
- Edit and add `.md` wiki pages only.
- Use standard Markdown links: `[Title](Page-Name.md)`.
- Keep wording user-facing and practical.
- Prefer updating existing pages over creating new pages when content fits naturally.

## Key Pages
- `Home.md`: entry point and top-level contents.
- `Overview.md`: feature summary.
- `Installation-and-Setup.md`: setup flow and settings links.
- `Album-Settings.md`: album-level behavior and options.
- `Server-Side-Companion-Plugin.md`: role of the companion plugin.

## Current Sorting Behavior Notes
- Sort order sync to Piwigo is reliable for Lightroom custom/manual order.
- Lightroom automatic sort mode changes (for example Capture Time) are not always surfaced to the plugin as a usable callback.
- Documentation should clearly state this limitation so user expectations are accurate.

## Writing Style
- Use concise headings and bullet points.
- Keep terminology consistent: Lightroom Classic (LrC), Piwigo, Publish Service, Published Collection.
- Add `[⬆ Back to Home](Home.md)` at end of pages.
- Avoid speculative statements; document observed behavior and known limits.
