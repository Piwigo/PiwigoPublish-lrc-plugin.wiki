# Plugin Overview

## Purpose

The Piwigo Publish Plugin adds a Lightroom Classic (LrC) Publish Service for publishing photos and metadata to a Piwigo server.

## What the Plugin Does

- Creates a Piwigo Publish Service in Lightroom Classic.
- Publishes new and updated photos to Piwigo albums.
- Tracks publish state for re-publish and remove workflows.
- Maps LrC Published Collections to Piwigo albums.
- Synchronises metadata such as title, caption, and keywords.
- Supports comments synchronisation workflows.
- Supports tokenised metadata templates for title and description fields.
- Shows publish-related state in [Custom Metadata](Custom-Metadata.md).

## Key Behavior Notes

- Album sort order sync is designed around Lightroom custom/manual order.
- Automatic Lightroom sort mode changes may not always trigger usable callbacks for sync.
- Some enhanced album behavior requires the [Server-Side Companion Plugin](Server-Side-Companion-Plugin.md).

See [Known Limitations](Known-Limitations.md) for complete details.

## Compatibility

See [Compatibility and Requirements](Compatibility-and-Requirements.md) for tested versions and prerequisites.

## Where to Go Next

- New setup: [Installation and Setup](Installation-and-Setup.md)
- Album workflows: [Managing Albums and Album Sets](Album-Management.md)
- Album options: [Album Settings](Album-Settings.md)
- Troubleshooting: [Troubleshooting](Troubleshooting.md)

---
[⬆ Back to Home](Home.md)
