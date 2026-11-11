## Piwigo Publisher Development Roadmap

### The following functionality is under development:

* Support for Piwigo's photograph->album association so a single copy of a photograph can appear in multiple albums rather than separate copies for each album
* Per album custom settings - allowing image sizes and other settings to be set at album level, overriding the global Publish Manager settings
* Localisation for different languages

### The following functionality is planned:

* Support for the X-PIWIGO-API header instead of Authorization when sending API keys - v16.1 and above
* Metadata Check - check metadata on Piwigo matches Lrc (Title, Caption, GPS, Creator)
* User Interface Improvements
  * Consolidate menu options under Library -> Plug-in Extras -> Piwigo Publisher
  * Create single panel providing more details of current selections and button to
    * Set Piwigo Album Cover from Selected Photo
    * Send Metadata to Piwigo for Selected Photos
    * Add Special Collection to existing Collection Set
    * Convert selected Published Collection to Published Collection Set with Special Collection
* Logging Improvements
  * set logging on windows to UTF-16 
  * revise error logging to provide more relevant information

### The following functionality is under consideration:

* Create Piwigo Publisher 2.0 to fix some typos that cannot be fixed in the current version without breaking existing installations
  * Will include migration of existing services to new plugin

### The following functionality is not currently planned:
* Download images from Piwigo to local drive