# Fantasy Sports for Watch Privacy Policy

Last updated: November 19, 2026

Overview

Fantasy Sports for Watch ("the App") is a companion app for Apple Watch and iPhone that displays your fantasy sports league data from ESPN, Sleeper and Yahoo. This privacy policy explains what data we collect, how it is stored, and how it is used.

Data We Collect

The App collects the following information, provided directly by you:

• ESPN Authentication Tokens: Your SWID and espn_s2 cookie values, used to authenticate with the ESPN Fantasy API on your behalf.
• Sleeper Sign-In: If you sign in with Sleeper, the session token Sleeper's website issues when you log in, and your Sleeper username and user ID. The token is used only to read your leagues' Lock-In picks in Sleeper basketball Lock-In leagues. If you choose to enter only a username instead, just the username is kept.
• Yahoo Sign-In: If you sign in with Yahoo, the access and refresh tokens Yahoo issues. They grant read-only access to your Yahoo Fantasy Sports data (Yahoo's "fspt-r" permission) and nothing else in your Yahoo account. The App never sees your Yahoo password.
• Lock-In Picks You Enter: In Sleeper Lock-In leagues, if you mark which game a player was locked in for, those picks are kept on your devices.
• League IDs: Identifiers for the fantasy leagues you choose to track.
• App Preferences: Settings such as your selected season, display name, and low data mode preference.

The App does not collect analytics, usage data, device identifiers, or any data beyond what you explicitly provide.

How Your Data Is Stored

On your device:

• ESPN authentication tokens (SWID and espn_s2), the Sleeper session token and the Yahoo tokens are stored in the iOS/watchOS Keychain, which is encrypted by the operating system. The iPhone sends copies to your paired Apple Watch so it can load your leagues on its own.
• League IDs, Sleeper usernames, Lock-In picks you enter, and app preferences are stored in UserDefaults and App Group shared containers (for communication between the iPhone app, Watch app, widgets, and complications).

On our server (only if you use Live Activities):

To keep Live Activities on your Lock Screen and Dynamic Island up to date while the App isn't open, our server keeps a small amount of information about each matchup you are following:

• Push notification tokens issued by Apple, which let the server update your Live Activities and briefly wake the App to refresh them. These identify the activity or app installation, not you.
• What the Live Activity shows: team names, league name, scores, and the names, positions, and points of players in the lineups.
• Information needed to calculate live scores: league and roster identifiers, lineups (players, lineup positions, pro teams, projected and actual points), and your league's scoring rules.

Your ESPN authentication tokens, your Sleeper username and session token, and your Yahoo tokens are never stored on the server. For Sleeper Lock-In leagues and Yahoo leagues, the server doesn't calculate the Live Activity's scores: it wakes the App during games so your device can refresh it with your own sign-in. This information is deleted automatically: Live Activity records 12 hours after their last update, automatic-start settings after 14 days without use, and records for ending activities after 2 days. It is also removed when you end a Live Activity.

Third-Party Services

The App communicates with the following third-party services to retrieve your fantasy league data:

• ESPN Fantasy API (lm​-api​-reads​.fantasy​.espn​.com, fan​.api​.espn​.com): Your ESPN authentication tokens are sent directly to ESPN's servers to fetch your league, roster, and matchup data. ESPN's own privacy policy governs their handling of this data.
• Sleeper API (api​.sleeper​.app, api​.sleeper​.com): Your Sleeper username and league IDs are sent to Sleeper's public API to fetch league data and per-game player stats. No authentication tokens are required for these.
• Sleeper website sign-in (sleeper​.com): If you sign in with Sleeper, you log in on Sleeper's own website inside the App, and the App reads the session token Sleeper's website stores. It then sends that token directly to Sleeper (sleeper​.com/graphql) to read your leagues' Lock-In picks. Sleeper's own privacy policy governs their handling of this data.
• Yahoo (api​.login​.yahoo​.com, fantasysports​.yahooapis​.com): If you sign in with Yahoo, you log in on Yahoo's own page and approve read-only access to your fantasy data. Your devices then use the tokens to read your leagues directly from Yahoo's Fantasy Sports API. You can revoke the App's access at any time in your Yahoo account settings. Yahoo's own privacy policy governs their handling of this data.
• Cloudflare Workers (fantasy​-watch​-backend​.amiracle​.workers​.dev): Our server, hosted on Cloudflare. It relays league data requests to ESPN and Sleeper for the widgets, complications, and the Offload Processing setting; for those requests your ESPN authentication tokens pass through it to ESPN and are not stored. It also keeps Live Activities up to date as described above, using ESPN's and Sleeper's public data. When you sign in with Yahoo, and when the App renews Yahoo's hourly token, the request passes through our server so it can add the App's Yahoo credentials; your Yahoo tokens are returned straight to your device and not stored. Your Sleeper session token is never sent to our server. Cloudflare may keep short-lived operational logs of requests.
• Apple Push Notification service: Used to deliver Live Activity updates to your device.

Data Sharing

We do not sell, rent, trade, or share your personal data with any third parties. Your data is only transmitted to ESPN, Sleeper, Yahoo, and our server for the sole purpose of retrieving and displaying your fantasy league information.

Data Retention and Deletion

Uninstalling the App removes all data stored on your device, including your ESPN tokens, Sleeper and Yahoo sign-ins, league IDs, Lock-In picks, and preferences. Any Live Activity information on our server is deleted automatically within the periods above.

You can also sign out of ESPN, Sleeper or Yahoo, or clear your Sleeper username, from within the App's settings at any time without uninstalling. You can revoke the App's Yahoo access from your Yahoo account settings.

Children's Privacy

The App is not directed at children under the age of 13 and does not knowingly collect personal information from children.

Changes to This Policy

We may update this privacy policy from time to time. Any changes will be reflected by updating the "Last updated" date at the top of this page.

Contact

If you have any questions or concerns about this privacy policy, please contact us at:

[azeltzdev@gmail.com]

# About Fantasy Sports for Watch

Fantasy Sports for Watch brings your ESPN, Sleeper and Yahoo fantasy leagues to your wrist. View live matchup scores, rosters, standings, and player stats — all from Apple Watch. Supports football, basketball, baseball, and hockey.
