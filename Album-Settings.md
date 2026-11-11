## Album Settings

- Accessed by right-clicking **Edit Piwigo Album** or **Edit Piwigo Album (Set for sub-albums)** or **Edit Piwigo Album (Smart Collection)** in the Publish Sevices panel.


### Album Descriptions
- Album descriptions can be synchronised between Lightroom Classic (LrC) and Piwigo. 
- **Caution** If descriptions with complex formatting are used on your Piwigo installation then it is recommended not to enable this option.
- When enabled,
  - album descriptions will be imported from Piwigo if the  will include 
  - the Album Description set in the **Edit Piwigo album** or **Edit Piwigo album (Set for sub-albums)** will be set on the corresponding Piwigo album.
-- HTML formatting is preserved. 
  - Imported descriptions are plain text - so use with caution if albums on Piwigo have complex descriptions.
  - example: 
  - `<p>This is an Album Description</p>`
  - `<p><strong>Bold</strong></p>`
  - `<p><em>Italics</em></p>`
  - `<p><u>Underlined</u></p>`
  - `<p style="text-align: center;">Centred</p>`
  - displays:<p>This is an Album Description</p><p><strong>Bold</strong></p><p><em>Italics</em></p><p><u>Underlined</u></p><br><p style="text-align: center;">Centred</p>

### Album Sorting
- Photo order can be synchronised from Lightroom Classic to the corresponding Piwigo album during a publish operation.
- This is controlled by the **Synchronise Photo Sort Order** option in the Publish Service settings.
- When **Custom album settings** are enabled for a collection or collection set, the **Sort Order** section in **Edit Piwigo Album** can override the global setting:
  - **Use global setting**
  - **Always sync**
  - **Never sync**

#### How it works
- When Lightroom provides a custom/manual order for the published collection, the plugin sends that order to Piwigo.
- If the companion server-side plugin is available, the Piwigo album sort mode is set to **Manual** and the photo ranks are updated to match Lightroom.
- The actual ranked photo order is then sent using Piwigo's `pwg.images.setRank` method.

#### Important limitation
- This currently works reliably only when the Lightroom collection is using a **custom/manual** order.
- If the collection is later reset to one of Lightroom's automatic sort modes such as **Capture Time**, Lightroom does not appear to provide the plugin with a usable callback describing that change.
- As a result, a later publish may not update the Piwigo album away from the previously-synchronised manual order.
- In practice, this means album sorting should currently be considered a **manual/custom order sync feature**, not a full mirror of every Lightroom sort mode.

#### Companion plugin requirement
- Setting the Piwigo album sort mode to **Manual** requires the server-side companion plugin to be installed and active on the Piwigo server.
- If the companion plugin is not available, the ordered image ranks can still be sent, but Piwigo may need to be switched to **Manual** sort order directly on the server for the effect to be visible.

### Album is Private
- When checked, the album status is set to private in Piwigo. Unchecking sets the album status to public.
- When setting an album set with sub albums to private, be aware that all sub albums in that set structure will inherit the private status of the parent album set on the Piwigo Host. **Note** This inheritance of the private status is not reflected in the status of sub albums within the Publish Service - they will be unchanged and therefore possibly inconsistent with the Piwigo host. Re-running the Import Albums option will update the status to reflect the settings on Piwigo.
- 
- If the parent album is then reset back to public, all sub albums will remain private on the Piwigo host and would have to be set back to public individually if required. This behaviour is consistent with the default operation of Piwigo.
  - This can be done directly on the Piwigo host, or by editing each sub album in the Publish Service - **Note** as stated above, sub albums may not show the correct status unless the Import Albums option was re-run, but as long as the album settings are saved with the Private flag unchecked then the status will be set to public on the Piwigo host.

---
[[⬆ Back to Home|Home]]

