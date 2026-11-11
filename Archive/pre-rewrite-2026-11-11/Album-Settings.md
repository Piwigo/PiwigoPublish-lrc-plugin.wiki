## Album Settings

## Who This Page Is For

Use this page when editing a specific album, album set, or smart collection in the Piwigo Publish Service.

## Where to Access

In the Publish Services panel, right-click one of the following:

- **Edit Piwigo Album**
- **Edit Piwigo Album (Set for sub-albums)**
- **Edit Piwigo Album (Smart Collection)**

## Visual Walkthrough

Add screenshots for these key dialogs:

- `img/albums/albums-edit-dialog.png`
- `img/albums/albums-sort-order-options.png`
- `img/albums/albums-private-setting.png`

## Album Descriptions

- Album descriptions can be synchronised between Lightroom Classic (LrC) and Piwigo.
- If descriptions with complex formatting are used on Piwigo, it is recommended not to enable this option.
- When enabled:
  - Descriptions can be imported from Piwigo.
  - Description values saved in the edit dialog are pushed to the corresponding Piwigo album.

### Formatting Note

- Imported descriptions should be treated as plain text.
- If albums on Piwigo rely on advanced HTML formatting, use caution.

## Album Sorting

- Photo order can be synchronised from Lightroom Classic to the corresponding Piwigo album during publish.
- This is controlled by **Synchronise Photo Sort Order** in Publish Service settings.
- When **Custom album settings** are enabled, **Sort Order** in the edit dialog can override the global setting:
  - **Use global setting**
  - **Always sync**
  - **Never sync**

### How It Works

- When Lightroom provides a custom/manual order for the published collection, the plugin sends that order to Piwigo.
- If the server-side companion plugin is available, album sort mode is set to **Manual** and image ranks are updated.
- Ranked order is sent using Piwigo method `pwg.images.setRank`.

### Important Limitation

- This works reliably for Lightroom **custom/manual** order.
- If the collection is reset to an automatic sort mode (for example, **Capture Time**), Lightroom may not provide a usable callback for that change.
- A later publish may therefore not update the Piwigo album away from previously synced manual order.
- In practice, album sorting should currently be treated as a manual/custom-order sync feature.

See [Known Limitations](Known-Limitations.md) for details.

### Companion Plugin Requirement

- Setting Piwigo album sort mode to **Manual** requires the server-side companion plugin.
- Without the companion plugin, ordered ranks may still be sent, but Piwigo may need manual sort selection on the server UI to show the expected order.

## Album Is Private

- When checked, album status is set to private in Piwigo.
- Unchecking sets album status to public.
- For album sets, private status can propagate to child albums on Piwigo.

### Important Behavior

- Status inheritance is not always reflected immediately in LrC child item states.
- Re-running **Import Albums** refreshes status visibility.
- If a parent is changed back to public, child albums may remain private and must be set back individually if required.

---
[⬆ Back to Home](Home.md)

