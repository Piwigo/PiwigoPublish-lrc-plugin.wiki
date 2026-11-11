# Plugin Overview

## Purpose

The **Piwigo Publish Plugin** is a Lightroom Classic Publish Service that allows photographers to publish images and metadata from Lightroom directly to a Piwigo server while maintaining synchronization between Lightroom and Piwigo.

## Main Functionality

The plugin provides:

- A Lightroom **Publish Service** for Piwigo
- Creation and management of Piwigo albums from Lightroom
- Incremental publishing (new, modified, and removed photos)
- Upload of image files and metadata
- Mapping between Lightroom collections and Piwigo albums
- Optional synchronization of titles, captions, and keywords

## Lightroom SDK Integration

This plugin is implemented using the Adobe Lightroom Classic SDK and relies on:

- `publishServiceProvider` for publish service integration
- `publishSettings` for persistent configuration
- `processRenderedPhotos()` for image export and upload
- Lightroom’s publish lifecycle:
  - Initial publish
  - Republish modified photos
  - Remove deleted photos

Due to SDK constraints, the plugin strictly separates:
- **Render phase**
- **Upload / synchronization phase**

## Supported Platforms

- Lightroom Classic *(minimum supported version)*
- macOS (primary development platform)
- Windows (supported unless otherwise noted)

## Known Limitations

- Lightroom publish services are single-threaded per publish operation
- Publish state is managed by Lightroom and cannot be overridden by the plugin
- Some Piwigo features may not have a direct Lightroom equivalent
