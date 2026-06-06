# LinkRouter Pro Support

LinkRouter Pro is a native macOS link routing utility. It can become your default browser handler, inspect incoming HTTP, HTTPS, and mailto links, and open each link in the browser, browser profile, desktop app, or fallback browser you choose.

## System Requirements

- macOS 14.0 or later
- Apple Silicon or Intel Mac
- Installed browsers or desktop apps for any rules that target them
- App Store account for subscriptions, lifetime unlocks, and purchase restoration

## Getting Started

1. Open LinkRouter Pro.
2. Set LinkRouter Pro as the default browser when prompted, or use the setting inside the app.
3. Choose a fallback browser for links that do not match a rule.
4. Add routing rules for domains, wildcard domains, keywords, or regular expressions.
5. Optionally enable the menu bar icon, global hotkey, tracking parameter cleanup, and short-link resolution.

## Core Features

- Default browser handling for HTTP, HTTPS, and mailto links.
- Rule-based routing by exact domain, wildcard domain, URL keyword, regular expression, and source app.
- Browser profile support for Chrome, Edge, Brave, Firefox, and Zen.
- Installed browser detection for Safari, Chrome, Edge, Brave, Firefox, Arc, Zen, Opera, Vivaldi, Tor Browser, Chromium, SigmaOS, Orion, and other registered URL handlers.
- Built-in desktop client routing for meeting, productivity, design, messaging, music, and project tools.
- Custom desktop client entries with bundle ID, URL scheme, and matched domains.
- Tracking parameter removal for common marketing and analytics query parameters.
- Optional short-link resolution before routing.
- Rule import and export using JSON.
- Menu bar access, recent link actions, and clipboard-link opening.
- Premium unlock through StoreKit, with a limited free usage allowance.

## Supported Desktop Clients

LinkRouter Pro includes built-in routing templates for Zoom, Tencent Meeting, DingTalk, Feishu, Lark, WeCom, Google Meet, Microsoft Teams, Webex, LINE WORKS, Chatwork, V-CUBE Meeting, RemoteMeeting, Figma, Notion, Discord, Telegram, Spotify, Trello, Obsidian, Linear, Framer, and related link domains.

You can also add custom clients when an app is not included by default.

## Technology

LinkRouter Pro is built with:

- Swift 5.9+
- SwiftUI for the main interface
- AppKit and NSWorkspace for macOS application and URL opening integration
- StoreKit 2 for subscriptions, lifetime unlock, purchase status, and restoration
- ServiceManagement for launch-at-login support
- MVVM architecture
- UserDefaults and JSON encoding for local rules and preferences
- macOS App Sandbox entitlements
- No third-party runtime dependencies in the project

## Privacy

LinkRouter Pro is designed to process link routing locally on your Mac.

- The app does not include third-party analytics or advertising SDKs.
- Routing rules and preferences are stored locally on your device.
- Rule export and import only happen when you choose a file.
- Browser profile detection reads local browser configuration files to find profile names and paths. It does not need browser history, cookies, passwords, or page content.
- Tracking parameter cleanup happens locally before the link is opened.
- Recent link display is controlled by the app setting and can be limited or cleared.
- Store purchases and subscription status are handled through Apple StoreKit.
- If short-link resolution is enabled, the app sends a lightweight HEAD request to the short-link host so it can discover the final destination URL. This request goes to the short-link service, not to the app developer.

## Permissions

LinkRouter Pro may use the following macOS capabilities:

- Default browser registration: required so macOS can send web links to LinkRouter Pro.
- Network client access: used for optional short-link resolution and StoreKit operations.
- User-selected file read/write: used when you import or export routing rules.
- Apple Events temporary exception: used for app integration when opening links in other apps.
- Launch at login: optional, controlled by the user in settings.

## Purchases

LinkRouter Pro includes premium access through StoreKit.

- Free usage allows a limited number of link opens.
- Premium can be unlocked through monthly, six-month, yearly, or lifetime options when configured in the App Store.
- Use Restore Purchases if you reinstall the app, switch Macs, or do not see an active purchase.
- Purchases, billing, refunds, and subscription management are handled by Apple.

## Troubleshooting

### Links do not route through LinkRouter Pro

- Confirm LinkRouter Pro is set as the default browser.
- Open LinkRouter Pro settings and check the default browser status.
- Check macOS System Settings if another browser has become the default.
- Restart LinkRouter Pro after changing default browser settings.

### A browser profile does not appear

- Open the browser once and confirm the profile exists.
- Restart LinkRouter Pro to refresh detected profiles.
- For Chromium browsers, make sure Chrome, Edge, or Brave has created its local profile metadata.
- For Firefox or Zen, make sure the browser has a valid profiles.ini file.

### A desktop app link opens in the browser instead

- Confirm the target desktop app is installed.
- Check that the app bundle identifier is correct for custom clients.
- Add or adjust the matched domain for the client.
- Confirm that an earlier routing rule is not sending the link somewhere else.

### Tracking parameters are not removed

- Confirm Remove Tracking Parameters is enabled.
- Some sites require certain query parameters for login, checkout, or shared document access. LinkRouter Pro removes known marketing and analytics parameters while preserving other parameters.

### Short links do not expand

- Confirm Resolve Short URLs is enabled.
- The short-link host must be reachable from your network.
- Some services block HEAD requests or require browser-specific redirects. In those cases, LinkRouter Pro opens the original link.

### Purchase or restore fails

- Confirm you are signed in to the App Store.
- Check your network connection.
- Try Restore Purchases again.
- If Apple reports a billing or account issue, manage the subscription from your Apple ID settings.

## Data Management

- Use Export Rules to save a JSON backup of your routing rules.
- Use Import Rules to add rules from a JSON backup.
- Clear recent links from the menu when needed.
- Disable recent links if you do not want recent link entries shown in the app menu.

## Support

Support Email: chenyao6134@gmail.com
Support Link: [https://example.com/linkrouter-pro/support](https://github.com/chenyao6134/LinyRouterPro-Support/issues)

For support, use the support email, support link, App Store support channel, project repository issue tracker, or the developer contact listed with the app. Please include your macOS version, LinkRouter Pro version, the browser or app involved, and a short description of the rule or link behavior you expected.

Before publishing, replace the example email address and support link with the official LinkRouter Pro support contact.
