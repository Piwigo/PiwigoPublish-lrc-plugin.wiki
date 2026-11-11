# Server-Side Companion Plugin

## Purpose

The **PiwigoPublish LRC Companion Plugin** runs on the Piwigo server and extends Piwigo's Web Services API for features needed by the Lightroom Classic publish plugin.

In short:
- The Lightroom plugin handles UI, publish workflows, and metadata logic in Lightroom.
- The companion plugin adds server-side WS methods so Lightroom can apply album/image settings that are not covered by the standard Piwigo API.

## Why It Exists

Most publish operations work through standard Piwigo API methods. However, some advanced behaviours require dedicated endpoints.

The companion plugin provides those endpoints in a stable, versioned way instead of relying on workarounds.

## What It Currently Provides

The companion plugin registers one additional WS method:
- `pwg.categories.setSortOrder`: sets the sort expression on a Piwigo album (`image_order` field)

This is used by the custom sorting option - the album sort order has to be set to manual in Piwigo to allow the LrC plugin to send a custom sort order, and this method allows that to be set directly from the LrC plugin.

## Integration Flow

1. Lightroom plugin authenticates to Piwigo.
2. Lightroom plugin checks whether the companion plugin is available.
3. If available, Lightroom calls companion WS methods for enhanced behaviour.
4. If unavailable, Lightroom falls back gracefully and skips companion-only features.

## What It Does Not Do

- It does not upload files directly from disk on its own.
- It does not replace the Lightroom plugin.
- It does not manage Lightroom catalog state.

Its role is strictly to extend Piwigo's server-side API surface for Lightroom-driven workflows.

## Deployment Model

- Installed in Piwigo as a normal plugin.
- Versioned independently from the Lightroom plugin.
- Can be distributed as a companion plugin via GitHub releases and, ideally, through the Piwigo plugin ecosystem.

## Compatibility Notes

- Keep companion plugin and Lightroom plugin versions aligned for best results.
- For production releases, debug logging must be disabled in the companion plugin.
- WS method names must remain stable to avoid breaking Lightroom integrations.

---
[⬆ Back to Home](Home.md)
