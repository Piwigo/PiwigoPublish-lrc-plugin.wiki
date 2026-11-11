# Upgrading to 3.0

Version 3.0.0 changes how the plugin signs in to Piwigo. Everything else works the same way as before, so you only need to change the connection settings.

## What changed

- **API key authentication.** The plugin now uses a Piwigo API key for all access to the Piwigo API. The old username, password and cookie token sign-in is gone.
- **Piwigo 16.5.0 or later is required.** The plugin checks your Piwigo version and tells you if it is too old.
- **Clearer connection errors.** If the connection to Piwigo fails, the messages now say more about what went wrong.
- **Internal changes.** The way the plugin makes its Piwigo API calls has been reworked. This does not change how you use it.

## What you need to do

1. Make sure your Piwigo site is on **16.5.0 or later**.
2. Install the new version of the plugin ([Installation and Setup](Installation-and-Setup)).
3. Create an API key in Piwigo and enter it in your publish service settings as `ID:secret`. Full steps are in [Connecting to Piwigo](Connecting-to-Piwigo).

**TODO:** confirm whether existing publish services, collections and published photos carry over without any further steps.

## Going back to 2.x

Downgrading to a 2.x release is possible. Install the older plugin version as described in [Installation and Setup](Installation-and-Setup). Version 2.x signs in with your Piwigo username and password, so you will need to enter those again. **TODO:** confirm what happens to the settings after a downgrade.

## Need help?

See [Troubleshooting](Troubleshooting), or [open an issue](https://github.com/Piwigo/PiwigoPublish-lrc-plugin/issues).
