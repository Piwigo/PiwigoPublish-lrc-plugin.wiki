# PiwigoPublish-lrc-plugin Wiki

Piwigo Publisher is a Lightroom Classic plugin that publishes photographs to a Piwigo host via the Piwigo API.

---

## ⚡ Overview

The plugin provides:

- **Publishing photographs**  
  - Photos added to the Publish Service are published to the corresponding Piwigo album.  
  - Metadata and keywords are transferred according to the **Publishing Manager** settings.

- **Compatibility**  
  - Piwigo ≥ 15.7  
  - Lightroom Classic ≥ 14

---

## 🛠 Setup & Initialisation - Lightroom Publishing Manager

### 1. Connection to Piwigo host
 - Fill in Piwigo Host, User Name and Password fields.
 - Click 'Check Connection' button
 - A successful connection will display a message 
  
  Connected to Piwigo Gallery at <em>piwigohost</em> as webmaster - Piwigo version <em>nn.n.n</em>.
   
   - the user must have **webmaster** permissions for the plugin to operate

---

### Piwigo Publish Service Configuration and Settings

These steps are typically performed when configuring a new Publish Service.

### 1. Download Existing Album Structure

> **Info:** Creates a local representation of your Piwigo albums without downloading photos.

- **Published Collection Sets** and **Published Collections** are created in the **Publish Services** panel to match albums and sub-albums in Piwigo.  
- Album descriptions are imported.  
- **Note:** Photos are **not** downloaded from Piwigo, nor are existing catalog photos automatically added.



### 2. Check and Link Existing Collections to Piwigo Structure

> **Important:** Ensures local collections match the Piwigo host structure.

- Compares local LrC Published Collections with Piwigo albums.  
- Creates missing Piwigo albums and corrects incorrect links.  
- Useful for collections created with tools like **jb Collection Tools**.  
- ⚠️ Photos in such collections **are not linked to existing Piwigo photos**. The first time Publishing is run, duplicates of exisiting imaages on Piwigo may be created.


### 3. Clone Existing Publish Service

> **Tip:** Quickly replicate another service’s structure and images.

- Clones structure and images from another Publish Service into this one.  
- See [Clone Publish Service](clonePublishService.md) for details.  
- Works differently depending on whether the source service is Piwigo-connected and which host it uses.


### 4. Create Special Collections

- Allows photos to be published to albums containing sub-albums.  
- See [Special Collections Notes](LrcPiwigoAlbums.md)

---
## 🛠 Service Configuration


### 5. Metadata Settings

- Metadata and keywords exported to Piwigo regardless of EXIF/IPTC content.  
- Export methods:  
  - **Publish**  
  - **Library ▸ Plug-in Extras** (metadata-only)  
- Fields populated:  
  - `author` ← **Creator**  
  - `date_creation` ← **Capture Date / Original Date / Created Date** or file creation date if missing  
  - `title` ← **Title**  (see Tokenised Metadata below)
  - `description` ← **Caption** (see Tokenised Metadata below)

---

#### Tokenised Metadata

- Use `{{token}}` placeholders in *title* and *description*.  
- Supports all metadata from `photo:getFormattedMetadata` and `photo:getRawMetadata`.
- [Full Details](tokenisedMetadata.md)

### 6. Keyword Settings

- Respects **Include on Export**.  
- Options: **Include Full Keyword Hierarchy**, **Include Keyword Synonyms**.  
- Automatically creates missing keywords in Piwigo.  
- Keywords on Lightroom vs Piwigo
  - Piwigo keywords are **case-insensitive** and **accents are ignored**.  
  - e.g., `"This Is A Keyword"` = `"this is a keyword"`
  - and `"Hérémence"` = `"Heremence"`

---

### 7. Other Settings

- Synchronise Album Descriptions

## 📷 Image & Album Management

### 4. Image Comments

- Optionally synchronise comments between LrC and Piwigo.  
- [More details](imagecomments.md)

---

### 7. Album Management

- Set album cover from a Published Collection photo.
  - **Library ▸ Plug-in Extras** 
- Edit album descriptions via right-click in **Publish Services** panel.  
  - HTML formatting is preserved. 
  - Imported descriptions are plain text - so use with caution if albums on Piwigo have complex descriptions.
  - example: 
  - `<p>This is an Album Description</p>`
  - `<p><strong>Bold</strong></p>`
  - `<p><em>Italics</em></p>`
  - `<p><u>Underlined</u></p>`
  - `<p style="text-align: center;">Centred</p>`
  - displays:<p>This is an Album Description</p><p><strong>Bold</strong></p><p><em>Italics</em></p><p><u>Underlined</u></p><p style="text-align: center;">Centred</p>
- Set/clear **Private** status of album

---

## 📝 Metadata & Keywords



---



### 11. Location Metadata

- GPS data exported via EXIF only.  
- Users of the **OpenStreetMap** plugin must enable location data in the Publishing Manager.

---

### 12. Custom Metadata

- Maintains **Piwigo Publisher Metadata**, storing latest publish details per photo.  
- Available for plugin ≥ **20251224.16**.

---

## 🚀 Publish Behaviour

- Modifying photos triggers **Re-Publish**.  
- Removing photos from a collection removes them from Piwigo.  
- Moving, renaming, creating, or deleting collections updates corresponding Piwigo albums.  
- Orphaned photos are deleted; photos in other albums are retained.

---

## 🔗 Publish Services

- Multiple services, connecting to the same or different Piwigo hosts are supported.
- Ensure unique names are used for service connecting to the same Piwigo host.
- Service name defaults to user@PiwigoHost if not set in the Lightroom Publishing Manager.
- Deleting a service does **not** delete albums or photos on the server.

---

> 💡 **Tip:** Perform appropriate **Setup & Initialisation** steps (Download, Check & Link, or Clone) before publishing to ensure collections and albums are correctly linked.
