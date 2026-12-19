# Alt Roulette Privacy Policy

The Other Side of the Prompt · Effective December 19, 2026 · Player build 0.3.0 and private access tests 0.4.0, 0.4.1 and 0.5.0

## Your settings and cards

The character picker reads any saved settings from this browser when opened. When you change settings or choose a character, the picker uses browser local storage to remember your faction, WoW version, self-reported purchase and unlock selections and chosen combinations and their optional specializations by version. This keeps your choices available and prevents repeat picks. A reroll does not add to your history.

The player record is named `nexus.alt-roulette.v1`. It has no automatic expiry. Anyone using the same browser profile may see it. **Reset picks** removes this record for all versions. Clearing the site’s data also removes any old private beta editor overrides, which the player app ignores. Private browsing, browser cleanup or blocked storage may limit persistence. The picker offers no cross-device synchronization.

Questionnaire answers, character names and guild names are held in page memory. They are not written to the picker record. The optional faction display uses the rolled faction. Save PNG creates an image on your device. Share card opens your device’s share controls when supported. Anyone receiving the image can see the details on it. Resetting picks does not delete downloaded or shared copies.

## Hosting and sharing

The 0.3.0 picker sets no cookies and includes no advertising or analytics. It requests artwork sheets from the host. An image request can indicate a group of possible results. The picker does not submit your exact pick, questionnaire answers, names or guild details to a server. It does not read game files or ask for a game account.

The hosted page is delivered through ChatGPT Sites. The host may use cookies and process connection information such as IP addresses, browser details and request logs. See [OpenAI’s privacy policy](https://openai.com/policies/privacy-policy/). Resetting picks does not clear host logs. Links open external services with their own privacy practices.

[GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) hosts these policy pages. Your chosen sharing service handles any image you send. We do not sell personal information or use it for advertising.

## Discord access

Version 0.3.0 has no Discord sign-in and receives no Discord account, membership or role data. The separate 0.4 series uses ChatGPT Sites for private access. When you choose Verify with Discord, Alt-Picker requests Discord's guilds.members.read permission. This allows reading your membership in servers by ID. We query only WoW Forever. Discord receives the authorization request and provides a temporary code. Our server exchanges it for tokens and checks role IDs and membership screening status. The response can include a Discord ID, profile, nickname and other membership details. We do not request email, chat messages or game credentials.

The check runs on ChatGPT Sites using Cloudflare Workers. It uses your site-specific account identifier to bind the check to your signed-in account. A secure, HTTP-only cookie holds a signed check value for up to five minutes, replaced on success by a signed access result valid for up to five minutes. The test does not write Discord profiles, roles, codes or tokens to its database or application logs. It discards them after processing the request. Hosting providers may process request URLs, including transient authorization parameters, and technical logs under their own retention rules. See [Cloudflare’s privacy policy](https://www.cloudflare.com/privacypolicy/) and [Discord’s privacy policy](https://discord.com/privacy).

Version 0.4.1 serves the wheel, scripts and artwork only after the access check. While the wheel is open, it checks the signed cookie with this site every 30 seconds and when you return to the tab. This does not request your Discord profile again. As in 0.3.0, artwork requests may indicate a group of possible results. The private test uses a separate site address, so browser settings and picks do not transfer between versions. A new check is required after five minutes. Save cards before then as unsaved card details are lost on navigation.

Choose End access (End test in 0.4.0) or clear this site's cookies to remove the local result. A new check requests current role information. Role changes or revoking authorization may leave an existing result valid until it expires. Remove Alt-Picker in Discord's User Settings under Authorized Apps to revoke its authorization. Closing the test does not revoke authorization at Discord.

## Server beta 0.5 series

The same five-minute access cookie, local picker storage and server checks apply to the private server beta. Each server has a separate local picker record. We use Discord membership information for the server you select. Player and manager checks request guilds.members.read. Owner setup requests the guilds permission, which provides basic information about your Discord servers including their IDs, names and ownership flags. We use it to verify ownership of the selected server and discard the response after the request.

For player launches in version 0.5.2, the app first asks Discord to reuse an existing authorization without displaying another consent prompt. Discord may still require sign-in or consent. Every successful launch retrieves current membership information and checks roles. We do not retain Discord tokens for later reuse. Owner and manager checks remain explicit.

When you confirm a settings change, we keep the server ID, selected role IDs, available game versions, revision number, time of the latest change and whether it came from an owner or manager in Cloudflare D1. We keep current settings for the duration of the server beta or until replaced or deleted. We do not store a membership list or names of administrators. Server owners can edit these settings or request deletion by email. Please contact us if you remove the integration and want settings erased. Removing the app in Discord does not delete its stored settings automatically.

The separate commands service receives Discord-signed interactions, which can include user, role, channel, server and command details. It uses the application, server and command information to return a private link to the person invoking a command. It does not store interaction bodies in an application database or application logs. The receiver is publicly reachable, but does not serve the wheel or change settings. Service providers can process technical requests as described above.

## Private multi-server pilot 0.6.0

The same access and local storage practices apply. Each pilot server has independent settings and access starts disabled until its owner chooses roles. The Discord command receiver accepts only signed requests for approved test servers.

A native Discord role selector sends chosen role IDs and names to the receiver. It encrypts the proposed change into a short-lived link (five minutes). When an invited user opens that link, the private site temporarily records the proposal, including the site-specific account identifier, server ID, action, selected role IDs and names, and expiry. Discord authorization and a separate review and save are required before settings change. Successful saves delete the proposal; expired proposals cannot be used and are cleaned up on later proposal requests. Saved role labels may accompany current server settings. No Discord membership list, chat history, or credentials are retained. The same settings-deletion contact applies.

## Eternal Dawn community browser beta 0.6.2

This separate browser beta checks membership only in the Eternal Dawn Discord server. A member who has completed any Discord membership screening can use the wheel regardless of role; no bot installation or Discord command is needed. The initial host test was owner-only. As of December 19, 2026 the sign-in page is reachable by anyone with the URL, but game files are protected by the Discord membership check.

The worker requests guilds.members.read and tries to reuse prior consent where Discord permits. It verifies membership through Discord's current-member endpoint. Version 0.6.1 used a five-minute signed grant and discarded the access token. Version 0.6.2 keeps the short-lived access token and check/expiry timestamps encrypted and authenticated inside a Secure, HTTP-only browser-session cookie so that membership can be rechecked automatically every 30 minutes while the game is active. The application does not keep a server-side token database, refresh token, Discord profile, membership list, roles or player-history database. Authorization codes and Discord responses are discarded after processing. The encrypted session expires at the earlier of 12 hours or the Discord token's expiry; a new sign-in may be needed. No recurring checks run when the page is closed or hidden; overdue membership is checked on return. If you leave the server, access may remain valid for up to 30 minutes after the last successful check. If membership cannot be confirmed, play is paused until verification succeeds. End access clears the browser grant. Previously downloaded files cannot be recalled.

Saved selections, unlocks and accepted picks stay in this site's local browser storage. Names and guild names entered for cards are not submitted to the server. Reset picks removes browser history; separate site addresses have separate saved picks. The hosting and log caveats above still apply. No new advertising, analytics, or cross-device history is introduced by this beta.

## Community browser beta 0.6.3 (December 19, 2026)

The renamed Alt Roulette Beta expands membership-only access to two approved Discord servers (Eternal Dawn and one additional approved community). A screened member of either server is eligible regardless of role. The application checks the approved servers' current-member endpoints until it can confirm eligible membership; if neither qualifies, access is denied or paused if a check is unavailable. The 30-minute active-play renewal, 12-hour upper session limit, encrypted browser-session cookie, local-only picks and other data-handling practices described for 0.6.2 remain unchanged. Membership in both servers is not required. The new site address has separate browser-local storage; previous picks are not automatically transferred. No new Discord scopes, bot installation, server-side player storage, advertising or analytics are introduced.

## Questions, corrections and deletion

Email [theothersideoftheprompt@gmail.com](mailto:theothersideoftheprompt@gmail.com) with “Alt Roulette privacy” in the subject to ask about your data or request access, correction or deletion. Include only enough information to locate your request. Never send passwords, authorization codes or tokens. We may need to verify that the request is yours. We use your email address and message to respond and keep correspondence only as needed to resolve the issue or meet legal obligations. Email providers process these messages. We may disclose information if legally required.

We cannot remotely clear your browser or other people's copies of a card. Use the reset and device controls described above. Contact the relevant host for records it controls independently. Please report any concerns about a child's information to the same address.

We will date updates here. See the [Alt Roulette Terms of Service](terms.md).
