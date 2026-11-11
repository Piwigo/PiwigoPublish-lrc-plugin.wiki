# Known Limitations

## Purpose

This page captures observed behavior limits so expectations are clear when configuring and operating the plugin.

## Album Sort Synchronisation

- Sort sync is reliable for Lightroom custom/manual order.
- Lightroom automatic sort mode changes (for example Capture Time) are not always surfaced to the plugin as a usable callback.
- As a result, publishing may not move a Piwigo album away from previously synced manual order.

### Practical Guidance

- Treat sort sync as a manual/custom-order sync feature.
- If using automatic Lightroom sort modes, verify resulting order on Piwigo after publish.
- Where needed, set or confirm Piwigo album sort mode directly on the server.

## Lightroom and Piwigo Model Differences

- Piwigo albums can contain both photos and sub-albums.
- Lightroom Published Collections and Published Collection Sets are split models.
- Special Collections are used to bridge this difference in some workflows.

## Duplicate Album Names

- Piwigo allows duplicate album names under the same parent.
- Lightroom does not.
- During import, duplicate-name siblings may be ignored.

## Comment Behavior Model

- Comments in Piwigo are associated with photo plus album.
- The same photo in multiple albums can have separate comment sets.
- LrC mirrors comments from Piwigo and is not the independent source of truth.

## Related Pages

- [Album Settings](Album-Settings.md)
- [Managing Albums and Album Sets](Album-Management.md)
- [Photograph Comments](Comments.md)
- [Troubleshooting](Troubleshooting.md)

---
[⬆ Back to Home](Home.md)
