# Installation and Setup

The plugin is installed in **Lightroom Classic**, not on your Piwigo server.

## Requirements

| | Requirement |
|---|---|
| Lightroom | Lightroom Classic. The plugin has been tested on Lightroom Classic version 14 and newer |
| Piwigo | **16.5.0 or later** - this checked by the plugin when you connect. If you are running an earlier version of Piwigo please install the latest version 2.x of this plugin - see [GitHub releases page](https://github.com/Piwigo/PiwigoPublish-lrc-plugin/releases)
| Piwigo account | A Piwigo user with webmaster permissions and able to create an API key and manage the albums you want to publish to. |

## Install the plugin

1. Download the latest release from the [GitHub releases page](https://github.com/Piwigo/PiwigoPublish-lrc-plugin/releases) and unzip it. The filename will be PiwigoPublish=lrc-plugin-vn.n.n.zip.
2. Copy the `piwigoPublish.lrplugin` folder somewhere permanent, not your Downloads folder. Lightroom needs the folder to stay where it is.
   - macOS example: `~/Library/Application Support/Adobe/Lightroom/Modules/`
   - Windows: any permanent folder you choose.
3. In Lightroom Classic, choose **File > Plug-in Manager**.
4. Click **Add**, select the `piwigoPublish.lrplugin` folder, then click **Done**.

The Piwigo Publisher plugin should now appear in the Plug-in Manager as enabled. 

## Next step

Connect the plugin to your Piwigo site: [Connecting to Piwigo](Connecting-to-Piwigo).

## Updating the plugin

Replace the old `piwigoPublish.lrplugin` folder with the new one in the same location, then reload the plugin in the Plug-in Manager (or restart Lightroom). Upgrading from 2.x? Read [Upgrading to 3.0](Upgrading-to-3.0) first.
