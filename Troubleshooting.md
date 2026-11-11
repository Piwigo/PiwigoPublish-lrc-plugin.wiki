# Troubleshooting

## Connection problems

| Symptom | Things to check |
|---|---|
| Cannot connect or sign in | The API key is entered as `ID:secret`, with a colon between the two parts and no spaces. The key has not expired,  been deleted, or revoked in Piwigo. |
| Message about the Piwigo version | The plugin needs Piwigo **16.5.0 or later**. Update Piwigo, or stay on plugin 2.x. See [Upgrading to 3.0](Upgrading-to-3.0). |
| Site not found or no response | The site address is correct and reachable from your computer. If Piwigo is behind a proxy or tunnel, the Piwigo API path must be reachable. If you are using Cloudflare note that the plugin does not work if the 'Under Attack Mode' is turned on in the Cloudflare dashboard. |
| Worked before, now fails after upgrading | Version 3.0 no longer uses your username and password. Create an API key and enter it. See [Connecting to Piwigo](Connecting-to-Piwigo). |

**TODO:** add the actual error messages shown by 3.0.0 and what each means.

## Still stuck?

Open an issue on the [issue tracker](https://github.com/Piwigo/PiwigoPublish-lrc-plugin/issues) and include:

- Plugin version, Lightroom Classic version and Piwigo version
- The exact error message
- The Lightroom plugin log, if you have one. **TODO:** where to find it
