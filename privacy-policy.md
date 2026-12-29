# SimpleSports Privacy Policy

Last updated: December 28, 2026

Overview

SimpleSports ("the App"), formerly Fantasy Sports for Watch, shows sports scores, schedules and standings, and your fantasy leagues from ESPN, Sleeper and Yahoo, on iPhone, iPad and Apple Watch. This privacy policy explains what data we collect, how it is stored, and how it is used.

Data We Collect

The App collects the following information, provided directly by you:

• ESPN Authentication Tokens: Your SWID and espn_s2 cookie values, used to authenticate with the ESPN Fantasy API on your behalf.
• Sleeper Username: Used to look up your Sleeper user ID and retrieve your league data from the Sleeper API.
• Yahoo Sign-In: You sign in on Yahoo's own page. Yahoo gives the App tokens that let it read your fantasy leagues. The App never sees your Yahoo password.
• League IDs: Identifiers for the fantasy leagues you choose to track.
• Favorites: The teams, leagues, and games you choose to follow.
• App Preferences: Settings such as your selected season, display name, and low data mode preference.

The App does not collect analytics, usage data, device identifiers, or any data beyond what you explicitly provide.

How Your Data Is Stored

On your device:

• ESPN authentication tokens (SWID and espn_s2) and Yahoo tokens are stored in the iOS/watchOS Keychain, which is encrypted by the operating system.
• League IDs, Sleeper usernames, favorites, and app preferences are stored in UserDefaults and App Group shared containers (for communication between the iPhone app, Watch app, widgets, and complications).
• Score changes of your fantasy matchups are stored on your device, so a finished matchup can be replayed.

In your own iCloud:

• Your teams, leagues, followed players, and settings (iCloud key-value storage), and your ESPN and Yahoo sign-ins (iCloud Keychain), so your devices match. This is in your own iCloud account: we can't see it. Turn it off in Settings › iCloud Sync, where you can also delete it from iCloud.

On our server (only if you use Live Activities for fantasy matchups):

To keep Live Activities on your Lock Screen and Dynamic Island up to date while the App isn't open, our server keeps a small amount of information about each matchup you are following:

• Push notification tokens issued by Apple, which let the server update your Live Activities and briefly wake the App to refresh them. These identify the activity or app installation, not you.
• What the Live Activity shows: team names, league name, scores, and the names, positions, and points of players in the lineups.
• Information needed to calculate live scores: league and roster identifiers, lineups (players, lineup positions, pro teams, projected and actual points), and your league's scoring rules.

Your ESPN and Yahoo tokens and your Sleeper username are never stored on the server. This information is deleted automatically: Live Activity records 12 hours after their last update, automatic-start settings after 14 days without use, and records for ending activities after 2 days. It is also removed when you end a Live Activity.

Third-Party Services

The App communicates with the following third-party services to retrieve scores and your fantasy league data:

• ESPN Fantasy API (lm​-api​-reads​.fantasy​.espn​.com, fan​.api​.espn​.com): Your ESPN authentication tokens are sent directly to ESPN's servers to fetch your league, roster, and matchup data. ESPN's own privacy policy governs their handling of this data.
• Sleeper API (api​.sleeper​.app): Your Sleeper username and league IDs are sent to Sleeper's public API to fetch league data. No authentication tokens are required. Sleeper's own privacy policy governs their handling of this data.
• Yahoo Fantasy Sports API (fantasysports.yahooapis.com, api.login.yahoo.com): Your Yahoo tokens are sent to Yahoo to read your leagues. Signing in, and renewing the sign-in, passes through our server, which does not store the tokens. Yahoo's own privacy policy governs their handling of this data.
• Public scoreboards (such as ESPN's): The App asks them for scores, schedules, and standings. Your fantasy accounts and sign-in details are not part of these requests. As with any internet request, the provider can see your IP address.
• Cloudflare Workers (fantasy​-watch​-backend​.amiracle​.workers​.dev): Our server, hosted on Cloudflare. It relays league data requests to ESPN and Sleeper for the widgets, complications, and the Offload Processing setting; for those requests your ESPN authentication tokens pass through it to ESPN and are not stored. It also keeps Live Activities up to date as described above, using ESPN's and Sleeper's public data. Cloudflare may keep short-lived operational logs of requests.
• Apple Push Notification service: Used to deliver Live Activity updates to your device.
• Apple iCloud: Keeps your teams, leagues, settings, and sign-ins the same on your own devices, as described above.
• Hugging Face (huggingface.co): Only if you choose to download the Announcer voice, the App gets the voice's files from there. As with any internet request, they can see your IP address; nothing about you, your teams, or your leagues is sent. The voice then runs on your device.
• Apple Weather: If you turn on weather for games, the App asks Apple for the weather at the stadium. Your own location is never used.

Data Sharing

We do not sell, rent, trade, or share your personal data with any third parties. Your data is only transmitted to ESPN, Sleeper, Yahoo, and our server (and, for Live Activities, Apple's push service) for the sole purpose of retrieving and displaying your scores and fantasy league information.

Data Retention and Deletion

Uninstalling the App removes the data it stored on your device, including your Sleeper username, league IDs, favorites, and preferences. iOS can keep Keychain items, such as your ESPN and Yahoo tokens, after an app is removed: to delete them, sign out of ESPN and Yahoo in the App's settings before uninstalling. What iCloud Sync keeps in your iCloud stays there for your other devices; to delete it, use Delete from iCloud in Settings › iCloud Sync before uninstalling. Any Live Activity information on our server is deleted automatically within the periods above.

You can also clear your ESPN, Yahoo, or Sleeper sign-in from within the App's settings at any time without uninstalling.

Children's Privacy

The App is not directed at children under the age of 13 and does not knowingly collect personal information from children.

Changes to This Policy

We may update this privacy policy from time to time. Any changes will be reflected by updating the "Last updated" date at the top of this page.

Contact

If you have any questions or concerns about this privacy policy, please contact us at:

[azeltzdev@gmail.com]

# About SimpleSports

SimpleSports, formerly Fantasy Sports for Watch, brings live scores and your ESPN, Sleeper, and Yahoo fantasy leagues to iPhone, iPad, and Apple Watch.
