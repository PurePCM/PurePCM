# Installing Addons in PurePCM

PurePCM works with any plugin that implements the [HTTP Addon Protocol v1](addon-protocol.md).

## How to Add a Plugin

1. Open **PurePCM** on your Android device.
2. Navigate to **Home → Plugins → Add Plugin**.
3. Paste the plugin's `manifest.json` URL (for example: `https://my-addon.example.com/v1/manifest.json`).
4. Tap **Add / Install**.
   - If the plugin requires an API key or access token, PurePCM will open a configuration dialog and ask for it before saving.
   - If authentication is optional, the plugin installs immediately. You can add or update an optional token anytime by tapping **Configure** on the plugin card.

## Managing Installed Plugins

- **Enable / Disable:** Toggle a plugin off if you want to temporarily hide its catalogs or stop querying it for streams.
- **Check Health:** Tap **Check** on a plugin card to verify it is reachable and see its response latency.
- **Configure:** Update optional or required tokens/settings declared by the plugin.
- **Remove:** Uninstall a plugin at any time.

## Local LAN / Self-Hosted Testing

By default, PurePCM requires `https://` URLs for all plugins, endpoints, and audio streams.

If you are developing or running a plugin on your home network, you can enable **"Allow local LAN HTTP plugins"** in the Plugins Manager. Plain `http://` is only permitted for private hosts (`localhost`, `127.0.0.1`, `10.x.x.x`, `192.168.x.x`, and `172.16.x.x–172.31.x.x`).

## Privacy & Security

- Plugin tokens are stored securely on your device and sent **only** to that plugin's own origin.
- PurePCM never sends your account credentials to third-party plugins.
- Only install plugins from sources you trust.
