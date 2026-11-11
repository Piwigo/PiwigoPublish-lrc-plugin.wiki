# Connecting to Piwigo

From version 3.0 the plugin signs in to Piwigo with an **API key**, not a username and password. You create the key in Piwigo and paste it into the plugin settings in Lightroom.

You need Piwigo **16.5.0 or later**. The plugin checks this when it connects.

## 1. Create an API key in Piwigo

1. Log in to your Piwigo site with the account the plugin should use. This account must have webmaster permissions.
2. Open your user profile and find the API keys section.
3. Create a new API key and give it a recognisable name, such as "Lightroom". You also need to set a Duration at this stage - the API key will cease to work beyond this date and a new one must be created.
4. Piwigo gives you two values: a key **ID** and a **secret**. Copy both - you will not be able to see these details again once the Generate API Key window is closed.

Store the secret somewhere safe, such as a password manager.

## 2. Enter the key in Lightroom

1. In Lightroom Classic, open the **Publish Services** panel and open the settings for your Piwigo publish service (or create one). **TODO:** exact steps and field names.
2. Enter the address of your Piwigo site. **TODO:** whether the protocol (`https://`) is needed.
3. In the API key field, enter the **ID and secret joined by a colon**, with no spaces:

   ```
   <ID>:<secret>
   ```

4. Save or connect. The plugin checks the connection and your Piwigo version.

## If the connection fails

The plugin reports why the connection failed. See [Troubleshooting](Troubleshooting) for common causes.

## Revoking access

If a key is lost or exposed, delete it in Piwigo and create a new one. Then update the key in the plugin settings.
