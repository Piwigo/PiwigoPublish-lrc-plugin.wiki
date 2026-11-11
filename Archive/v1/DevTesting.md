## Development and Testing

This plugin has been developed on a macOS platform running on Apple silicon.

### Development and Test Environments

The plugin has been developed and tested using the following environments:

#### Lightroom Classic

- **Lightroom Classic 15.0.1**
  - Apple macOS Tahoe 26.1 (Apple silicon)
- **Lightroom Classic 14.1**
  - Windows 11 Pro running under Parallels on an Apple ARM-based processor

#### Piwigo

The plugin has been tested against the following Piwigo versions, all running on **Ubuntu 22.04.5 LTS**:

- Piwigo 15.7.0
- Piwigo 16.0.0
- Piwigo 16.1.0
- Piwigo 16.2.0

### Authentication Notes (Piwigo 16.x)

Support for API-key-based authentication using the `X-PIWIGO-API` HTTP header—introduced in **Piwigo 16.0.0** to enable API keys and 2FA—is not yet available.

As a result, when using Piwigo 16.0.0 or later, if 2FA is enabled then authentication currently requires the following workaround:

- **Username:** Enter the API key ID (starting with `pkid-…`)
- **Password:** Enter the secret associated with the API key

This approach allows the plugin to function with API keys until native support for the `X-PIWIGO-API` header becomes available.
