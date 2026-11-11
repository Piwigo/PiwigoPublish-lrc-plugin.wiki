# Configuration Options

## Where Settings Are Stored

The plugin uses Lightroom’s configuration mechanisms:

- **Publish Service Settings**
  - Stored in `publishSettings`
  - Persist across Lightroom restarts
- **Collection-Specific Settings**
  - Stored per publish collection
- **Transient Runtime State**
  - Passed via `exportContext.exportSettings`
  - Not persisted

## Publish Service Settings

Global settings that apply to the entire Piwigo service:

- Piwigo server URL
- Authentication credentials
- Default privacy level
- Default image sizing and quality
- Metadata synchronization options

## Publish Collection Settings

Settings specific to each publish collection:

- Target Piwigo album
- Album creation behavior
- Inheritance rules for sub-albums
- Per-collection overrides

## Advanced / SDK-Related Options

- Logging and diagnostics
- Debug mode (if enabled)
- SDK workarounds and compatibility flags

## Resetting Configuration

- Remove and re-add the publish service
- Clear stored credentials
- Rebuild publish collections
