# Installation and Initial Setup

## Who This Page Is For

Use this page when creating a new Piwigo Publish Service in Lightroom Classic (LrC), or when validating settings on an existing service.

## Prerequisites

- Plugin installed in Lightroom Classic.
- Piwigo URL and credentials available.
- User account on Piwigo has webmaster permissions.

See [Compatibility and Requirements](Compatibility-and-Requirements.md) for tested versions and environment notes.

## Visual Walkthrough

Add screenshots for the steps below using the suggested filenames:

- `img/setup/setup-plugin-manager-add.png`
- `img/setup/setup-create-publish-service.png`
- `img/setup/setup-initial-connection.png`
- `img/setup/setup-import-albums.png`
- `img/setup/setup-other-settings.png`

## 1. Install the Plugin

1. Download the `.lrplugin` folder from the GitHub repository
2. Open **Lightroom Classic**
3. Go to **File → Plug-in Manager**
4. Click **Add**
5. Select the `.lrplugin` folder
6. Ensure the plugin status shows **Enabled**
7. Select required logging options

## 2. Register the Publish Service

After installation:

1. Open the **Library** module
2. Locate **Publish Services** in the left panel
3. Click **Add** under Publish Services
4. Select **Piwigo Publisher**
5. Configure the initial connection settings

## 3. Configure Initial Connection

Typical first-time configuration includes:

- Piwigo server URL
- Authentication (username/password)
  - if the user has 2FA enabled then authentication currently requires the following workaround:
    - **Username:** Enter the API key ID (starting with `pkid-…`)
    - **Password:** Enter the secret associated with the API key
  - user must have **webmaster** permissions for the plugin to operate

**Important:** Once the initial connection has been made, save the Publish Service before changing additional settings.

## 4. Run First-Time Service Setup Actions

These actions are available in the Publish Service configuration flow.

### Import Albums

Creates a local representation of Piwigo albums without downloading photos.

- **Published Collection Sets** and **Published Collections** are created in the **Publish Services** panel to match albums and sub-albums in Piwigo.
- **Can be re-run**
- Album descriptions are imported.  
- **Note:** Photos are **not** downloaded from Piwigo, nor are existing catalog photos automatically added.
- See [Managing Albums and Album Sets](Album-Management.md)

### Check and Link Existing Collections to Piwigo Structure

Ensures local collections match the Piwigo host structure.

- Compares local LrC Published Collections with Piwigo albums.
- **Can be re-run**
- Creates missing Piwigo albums and corrects incorrect links.  
- Useful for collections created with tools like **jb Collection Tools**.  
- Photos in such collections **are not linked to existing Piwigo photos**. The first time publishing is run, duplicates of existing images on Piwigo may be created.
- See [Managing Albums and Album Sets](Album-Management.md)

### Clone Existing Publish Service

Quickly replicate another service's structure and images.

- Clones structure and images from another Publish Service into this one.  
- **Cannot be re-run** in the same publish service
- Works differently depending on whether the source service is Piwigo-connected and which host it uses.
- See [Clone Publish Service](Clone-Service.md) for details.  

### Create Special Collections

- Allows photos to be published to albums containing sub-albums.  
- **Can be re-run** 
- See [Special Collections Notes](Album-Management.md)

## 5. Configure Service Options

### Metadata Settings

- Metadata and keywords exported to Piwigo regardless of EXIF/IPTC content.  
- Export methods:  
  - **Publish**  
  - **Library ▸ Plug-in Extras** (metadata-only)  
- Fields populated:  
  - `author` ← **Creator**  
  - `date_creation` ← **Capture Date / Original Date / Created Date** or file creation date if missing  
  - `title` ← **Title**  (see Tokenised Metadata below)
  - `description` ← **Caption** (see Tokenised Metadata below)

#### Tokenised Metadata

- Use `{{token}}` placeholders in *title* and *description*.  
- Supports all metadata from `photo:getFormattedMetadata` and `photo:getRawMetadata`.
- [Full Details](Tokenised-Metadata.md)

### Keyword Settings

- Respects **Include on Export**.  
- Options: **Include Full Keyword Hierarchy**, **Include Keyword Synonyms**.  
- Automatically creates missing keywords in Piwigo.  
- Keywords on Lightroom vs Piwigo
  - Piwigo keywords are **case-insensitive** and **accents are ignored**.  
  - e.g., `"This Is A Keyword"` = `"this is a keyword"`
  - and `"Hérémence"` = `"Heremence"`


### Other Settings

#### Synchronise Album Descriptions
- Enables synchronisation of album descriptions between Lightroom and Piwigo.
- [Full details](Album-Settings.md)

#### Synchronise Photo Sort Order
- Enables synchronisation of Lightroom custom/manual photo order to the corresponding Piwigo album during publish.
- [Full details](Album-Settings.md)

#### Synchronise comments as part of a Publish Process
#### Only include Published Photos
- Full details of the comments synchronisation mechanism can be [seen here](Comments.md)



#### Private

#### Comments
- Comments can be synchronised between Piwigo and Lightroom.
- [Full details](Comments.md)

## Expected Result

After completing the steps above, the Publish Service is connected, the album structure can be imported/linked, and publishing plus metadata/comment workflows are ready.

## Known Limits

- Sort order sync should currently be treated as a manual/custom-order sync feature.
- See [Known Limitations](Known-Limitations.md) for details.


---
[⬆ Back to Home](Home.md)