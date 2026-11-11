# Installation and Initial Setup

## Downloading the Plugin

Download the latest release from:

- GitHub Releases: *(link)*

The plugin is distributed as a `.lrplugin` bundle (or a `.zip` containing one).

## Installing the Plugin

1. Open **Lightroom Classic**
2. Go to **File → Plug-in Manager**
3. Click **Add**
4. Select the `.lrplugin` folder
5. Ensure the plugin status shows **Enabled**
6. Select required logging options

## Registering the Publish Service

After installation:

1. Open the **Library** module
2. Locate **Publish Services** in the left panel
3. Click **Add** under Publish Services
4. Select **Piwigo**
5. Configure the initial connection settings

## Initial Connection Setup

Typical first-time configuration includes:

- Piwigo server URL
- Authentication (username/password)
  - if the user has 2FA enabled then authentication currently requires the following workaround:
    - **Username:** Enter the API key ID (starting with `pkid-…`)
    - **Password:** Enter the secret associated with the API key
  - the user must have **webmaster** permissions for the plugin to operate

**Important** Once the initial connection has been made then Publish Service **must** be saved before any further configuratation is performed.

---

### Piwigo Publish Service Configuration and Settings

These steps may be performed when configuring a new Publish Service.

### 1. Import Albums

> **Info:** Creates a local representation of your Piwigo albums without downloading photos.

- **Published Collection Sets** and **Published Collections** are created in the **Publish Services** panel to match albums and sub-albums in Piwigo.
- **Can be re-run**
- Album descriptions are imported.  
- **Note:** Photos are **not** downloaded from Piwigo, nor are existing catalog photos automatically added.
- See [Managing Albums and Album Sets](LrcPiwigoAlbums.md)


### 2. Check and Link Existing Collections to Piwigo Structure

> **Important:** Ensures local collections match the Piwigo host structure.

- Compares local LrC Published Collections with Piwigo albums.
- **Can be re-run**
- Creates missing Piwigo albums and corrects incorrect links.  
- Useful for collections created with tools like **jb Collection Tools**.  
- ⚠️ Photos in such collections **are not linked to existing Piwigo photos**. The first time Publishing is run, duplicates of exisiting imaages on Piwigo may be created.
- See [Managing Albums and Album Sets](LrcPiwigoAlbums.md)


### 3. Clone Existing Publish Service

> **Tip:** Quickly replicate another service’s structure and images.

- Clones structure and images from another Publish Service into this one.  
- **Cannot be re-run** in the same publish service
- Works differently depending on whether the source service is Piwigo-connected and which host it uses.
- See [Clone Publish Service](clonePublishService.md) for details.  

### 4. Create Special Collections

- Allows photos to be published to albums containing sub-albums.  
- **Can be re-run** 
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

#### Album Descriptions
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
  - displays:<p>This is an Album Description</p><p><strong>Bold</strong></p><p><em>Italics</em></p><p><u>Underlined</u></p><p style="text-align: center;">Centred</p>

#### Comments