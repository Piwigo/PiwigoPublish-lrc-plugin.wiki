# Plug-in Extras Menu

The plugin adds commands to Lightroom’s **Plug-in Extras** menu for maintenance and diagnostics.

## Accessing the Menu

In the **Library** module:

**Library → Plug-in Extras → Piwigo Publisher**

## Available Commands

### Validate Publish State

**Purpose:**
- Verifies consistency between Lightroom publish state and Piwigo albums

**Use When:**
- Publish results appear incorrect
- Albums appear out of sync

---

### Rebuild Album Cache

**Purpose:**
- Refreshes cached Piwigo album information

**Notes:**
- Does not upload or remove photos
- May be time-consuming for large servers

---

### Enable / View Debug Logging

**Purpose:**
- Enables verbose logging for troubleshooting
- Displays or opens the log file location

## SDK Notes

- Plug-in Extras commands run outside the publish pipeline
- They do not have access to `processRenderedPhotos()`
- Long-running tasks use `LrTasks` and progress scopes
