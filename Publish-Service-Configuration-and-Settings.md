# Publish Service Configuration and Settings

How to use this file: each `##` section below is one wiki page. The line under the heading gives the wiki filename. Fill in the `TODO` prompts, then split each section into its own `.md` file in the wiki clone. Delete the notes in *italics* as you go.

---

## Parent page

File: `Publish-Service-Configuration-and-Settings.md`

**Screenshot:** TODO: full panel with the six buttons and five sections labelled


**Intro:** TODO: where the panel is (below the connection details) and how it relates to [Connecting to Piwigo](Connecting-to-Piwigo)

**Recommended order for a new setup:** 
1. [Connect to Piwigo](Connecting-to-Piwigo)
2. [Import existing album structure from Piwigo](Import-Albums) 
3. TODO

### Publish Serivce Setup

The group of six buttons immediately under the connection details help set the publish service up.

![Service Set up Options](./img/pwp-service-setup.png)

| Button | What it does |
|---|---|---|
| [Import Albums](Import-Albums)  | Import album structure from Piwigo |
| [Check and Link Piwigo Structure](Check-and-Link-Piwigo-Structure)  | Check Piwigo against local collection structure and fix errors | 
| [Clone Service](Clone-Service)| Clone the structure and contents of an existing publish service |  
| [Special Collections](Special-Collections) | Create special collections |
| [Album Summary](Album-Summary) | Display summary of current collection structure |  |
| [Server Info](Server-Info)  | Display details of the Piwigo host |

### Settings sections

| Section | What it controls | Page |
|---|---|---|
| Metadata Settings | TODO | [Metadata Settings](Metadata-Settings) |
| Keyword Settings | TODO | [Keyword Settings](Keyword-Settings) |
| Keyword Filtering Settings | TODO | [Keyword Filtering Settings](Keyword-Filtering-Settings) |
| Album Association and Per Album Export Settings | TODO | [Album Association and Per-Album Settings](Album-Association-and-Per-Album-Settings) |
| Other Settings | TODO | [Other Settings](Other-Settings) |

---

# Button pages

*Template for each button page: what it does, when to use it, steps, what it changes, cautions.*

## Import Albums

File: `Import-Albums.md`

- **What it does:** TODO
- **When to use it:** TODO
- **Steps:**
  1. TODO
- **What it changes:** TODO (Lightroom / Piwigo / both)
- **Cautions:** TODO
- **Screenshot:** TODO

## Check and Link Piwigo Structure

File: `Check-and-Link-Piwigo-Structure.md`

- **What it does:** TODO
- **When to use it:** TODO
- **Steps:**
  1. TODO
- **What it changes:** TODO (Lightroom / Piwigo / both)
- **Cautions:** TODO
- **Screenshot:** TODO

## Clone Existing Publish Service

File: `Clone-Service.md` *(reuse the existing page; rename the intro to match the button)*

- **What it does:** TODO
- **When to use it:** TODO
- **Steps:**
  1. TODO
- **What it changes:** TODO (Lightroom / Piwigo / both)
- **Cautions:** TODO
- **Screenshot:** TODO

## Create Special Collections

File: `Special-Collections.md`

- **What it does:** TODO
- **What the special collections are, and why you'd want them:** TODO
- **Steps:**
  1. TODO
- **What it changes:** TODO (Lightroom / Piwigo / both)
- **Cautions:** TODO
- **Screenshot:** TODO

## Album Summary

File: `Album-Summary.md`

- **What it shows:** TODO
- **How to read it:** TODO
- **When it's useful:** TODO
- **Screenshot:** TODO

## Server Info

File: `Server-Info.md`

- **What it reports:** TODO
- **When it's useful:** TODO (e.g. include it when reporting a bug; link from [Troubleshooting](Troubleshooting))
- **Screenshot:** TODO

---

# Settings pages

*Template for each settings page: a short intro, then one table row per option (name, what it does, default, example), then worked examples for anything not obvious.*

## Metadata Settings

File: `Metadata-Settings.md` *(merges Custom-Metadata and Tokenised-Metadata)*

**Intro:** TODO: what metadata is sent to Piwigo

| Option | What it does | Default | Example |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

### Custom fields
TODO

### Tokens
*Reference table of every token.*

| Token | Meaning | Example output |
|---|---|---|
| TODO | TODO | TODO |

### Worked examples
TODO

## Keyword Settings

File: `Keyword-Settings.md`

**Intro:** TODO: how Lightroom keywords map to Piwigo tags

| Option | What it does | Default | Example |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

**See also:** [Keyword Filtering Settings](Keyword-Filtering-Settings)

## Keyword Filtering Settings

File: `Keyword-Filtering-Settings.md`

**Intro:** TODO: which keywords are excluded or included, and how filtering interacts with Keyword Settings

| Option | What it does | Default | Example |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

**See also:** [Keyword Settings](Keyword-Settings)

## Album Association and Per Album Export Settings

File: `Album-Association-and-Per-Album-Settings.md` *(probably replaces Album-Settings; may absorb parts of Album-Management)*

**Intro:** TODO: how Lightroom collections are associated with Piwigo albums

### Album association
TODO

### Per-album export settings

| Option | What it does | Default | Example |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

## Other Settings

File: `Other-Settings.md` *(decide whether Comments belongs here or under Metadata Settings)*

| Option | What it does | Default | Example |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

### Comments
TODO

---

# Housekeeping checklist

- [ ] Keep `Clone-Service`, `Album-Settings`, `Custom-Metadata`, `Tokenised-Metadata` and `Comments` as short stubs pointing to the new pages, so old links keep working
- [ ] Update `_Sidebar.md` with a "Publish Service" group, parent page first
- [ ] Change the "Using the plugin" list on `Home.md` to link to the parent page
- [ ] Mention Server Info in the issue-reporting section of `Troubleshooting.md`
- [ ] Search all files for `TODO` before publishing