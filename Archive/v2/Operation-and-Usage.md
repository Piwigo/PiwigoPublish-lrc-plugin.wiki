# Operation and Usage

## Lightroom Publish Workflow

The plugin follows Lightroom’s standard publish service model:

1. Photos are added to a publish collection
2. Lightroom tracks publish state:
   - New Photos to Publish
   - Modified Photos to Republish
   - Deleted Photos to Remove
3. User clicks **Publish**

## Publish Phases (SDK)

During publishing, Lightroom invokes:

- `processRenderedPhotos()`
  - Images are rendered
  - Metadata is collected
  - Uploads to Piwigo occur here

Important SDK constraint:
- No persistent Lua state exists between publish runs
- All required state must come from `publishSettings` or `exportContext`

## Incremental Publishing

- Lightroom determines *what* needs publishing
- The plugin determines *how* it is synchronized with Piwigo
- Republishing occurs when:
  - Image pixels change
  - Relevant metadata changes

## Album Mapping Behavior

- Publish collections map to Piwigo albums
- Nested collections may map to album hierarchies
- Album creation behavior is configurable

## Error Handling

- Errors are reported through Lightroom dialogs
- Partial failures may leave photos marked as “Modified”
- Logs should be consulted for detailed diagnostics
