# Release Notes

## 0.10.7

- If someone cannot sign up because of their state, the GrowSurf Window shows the message you set for your program.

## 0.10.6

- `GrowSurfCampaignReward` adds optional `groupId`: the reward group the reward belongs to (`grp_…`), or `null` for Default.

## 0.10.5

- `getCampaign(participantToken)` and `getCampaignResponse(participantToken)` take an optional mobile participant token. With it, a participant in a reward group gets that group's rewards. The SDK uses the token for that call only.
- `addParticipant` keeps the pending `grsf_group` code when your app passes its own attribution without `groupCode`, so the signup still sends the group code.

## Correction (2026-11-17)

- This note corrects the 0.10.4 entry below. Before sign-in, the GrowSurf Window and `getCampaign` show Default rewards. A referral link (`ref`) or a reward group signup code (`groupCode`, from `grsf_group`) alone does not reveal a group's private rewards or grant membership. Joining requires verified identity matching the group's email or domain rules.

## 0.10.4

- Reads a reward group signup code (`grsf_group`) from a referral link. Before signup, the GrowSurf Window shows that group's rewards, and the new participant joins the group. `GrowSurfAttribution` adds optional `groupCode`.
- Keeps an earlier pending referrer when a later link has only `grsf_group`.
- Shows the GrowSurf logo in the "Powered by" footer in the Window's secondary text color.

## 0.10.3

- Shows each saved earned-reward description once while keeping the full earned count.
- Shows only approved, non-cancelled rewards in the participant window.
- Resolves saved reward metadata in window copy, including metadata for rewards outside the visible list.
- Preserves large earned-reward amounts.

## 0.10.2

- Shows an optional bold title above each How It Works step, and an uploaded step image in place of the step number, as the web GrowSurf Window does.
- Fills `{{campaignReward['<id>']['<key>']}}` tokens in Window copy from Campaign Reward metadata, as the web GrowSurf Window does.
- Shows saved referral reward descriptions in Rewards. `GrowSurfReward` adds optional `description` and `rewardValue`.
- Makes `GROWSURF_SDK_VERSION` public, like `growSurfSDKVersion` on iOS.
- Keeps the app framework a referral visit was recorded with when the SDK sends that visit later, so React Native visits stay labeled after an app update.

## 0.10.1

- Rounds fractional money amounts to the nearest smallest currency unit, such as a cent, in the Affiliate Summary, Leaderboard, Commissions, and Payouts. Before, the SDK dropped the fraction instead of rounding it.
- Loads each native GrowSurf Window section only from its own Mobile API endpoint, and reads a reward's ID only from `rewardId`, as the Mobile API sends it.

## 0.10.0

- Adds referral status badges, status tooltips, and a sort and filter menu to the native GrowSurf Window.
- Adds an optional referral status filter to referral list requests. Use the returned `nextOffset` to load the next filtered page.
- Displays starter reward icons and the default gift on an accent-colored plate while uploaded reward images keep their full image area.
- Uses the program's button colors for numbered How It Works steps.

## 0.9.1

- Reports `MISSING_PARTICIPANT_TOKEN` through `onError` when the native Window needs a backend-issued participant token for an existing participant.

## 0.9.0

- Keeps participant language changes in place when the native Window refreshes.
- Adds response methods that return the Mobile API JSON from the same request, alongside the existing typed methods.
- Identifies React Native requests and saved activity while preserving the iOS or Android platform and the referral relationship.
- Preserves participant resource data when forwarding Window responses to React Native.

## 0.8.0

- Adds program language configuration and participant language selection in the native GrowSurf Window.
- Sends device language preferences and displays dates, numbers, and country names in the program language.

## 0.7.0

The native GrowSurf Window adds invitation follow-up and invited email visibility.

- Participants can confirm a Follow up action to send an invitation again when the program uses Company as the Invite Email sender and the three-day waiting period has passed. Contacts who have signed up do not show the action.
- When the program allows invited email visibility after sign-in, participants can see the full email addresses of people they invited. Other referral email addresses stay masked, and long addresses wrap onto more lines.
- Participant and referral models add optional `leadCount`, follow-up availability fields, and `displayStatus`. Existing participant constructors and `copy` calls stay compatible.

## 0.6.0

This source-compatible release adds receipt-aware referral-only signup and improves the native GrowSurf Window.

- `addReferredParticipant` can submit signed visit receipts when a later referral code is missing or invalid. Its `referredBy` result reflects the referrer credited by the API.
- `GrowSurfParticipant.referredBy` exposes the server-selected referrer when the API includes it.
- Section changes preserve Window content and pull-to-refresh behavior. Cancelled first-page loads do not report an error to the host app.
- The Window adds coordinated motion for selections, headline counts, and earned rewards, with Reduce Motion support.
- Older campaign payloads receive a fallback Venmo availability notice. Configured campaign copy still takes priority.

## 0.5.0

The native GrowSurf window now shows one section at a time in tabs and adds a participant Traffic report. This is a source-compatible upgrade from 0.4.0; apps do not need new SDK calls.

- Participants can choose a section in the Stats and affiliate Rewards tabs. List layouts keep their separate detail screens.
- When a program enables Traffic, participants can view visits over time, choose a share link and date range, and see where visits came from. The report uses the program's configured labels and messages.
- Traffic breakdown rows show source marks, country flags, or site icons where available. Privacy settings suppress site icon requests.
- Scrolling section and breakdown controls keep the selected item visible on narrow screens.

## 0.4.0

Mobile visit attribution, participant sign-in, multi-provider payout destinations, and expanded participant data in the native GrowSurf window. This release contains source-breaking API cleanup from 0.3.3; review the changed and removed fields below.

- Adds versioned mobile visit attribution with UTM context, safe destination data, stable visit IDs, durable retry, and signed first-visit and last-visit receipts. `clearPendingAttribution()` and `shutdown()` clear queued visits and receipts. A transient `PROCESSING` response stays queued for retry.
- Adds `GrowSurfAttributionUtm`, `GrowSurfAttributionUrl`, `GrowSurfAttributionTrigger`, `GrowSurfAttributionProvider`, and `GrowSurfVisitAttribution`. `GrowSurfAttributionResponse` now includes visit acceptance, availability, uniqueness, and receipt fields.
- Expands participant metadata from `Map<String, String>` to `Map<String, Any?>` so custom metadata can contain JSON-compatible values.
- Adds fields to public campaign reward, participant, participant creation, attribution, invite, and payout data classes. Recompile consumers and prefer named properties when constructing or reading these models.
- Adds participant sign-in to the native window. Its Sign in sheet uses the program's configured form and status copy, then emails a link that opens the hosted web portal. It does not authenticate the native app; native sessions still use participant tokens created by the app's backend.
- Adds a payout destinations view under Settings > Payouts when a campaign offers more than one payout provider: per-provider connection status, the confirmed payout email, and a prompt to choose how to get paid. Campaigns that only use PayPal keep the existing PayPal UI unchanged.
- Adds `requestPayoutDestinationConfirmation(provider)` to email a participant a confirmation link for a payout provider.
- Aligns the Sign in and signup sheets with the web window: leading-aligned copy, campaign-themed inputs, and a full-width themed button.
- Removes `GrowSurfLeaderboardResponse.offsetKey`. The API never returned it, so it was always `null`. Use `nextKey` for the leaderboard cursor. The `offsetKey` argument on `getLeaderboard()` is unchanged.
- Removes `GrowSurfTaxInfo.vatCountryCode`. The API never returned it, so it was always `null`. Read `GrowSurfTaxInfo.residencyCountryCode` for the participant's saved country of tax residence. It was the fifth parameter of that data class, so build `GrowSurfTaxInfo` with named arguments if you construct or destructure it.
- Removes `GrowSurfReward.title`, `GrowSurfReward.description`, and `GrowSurfWindowResponse.beta`. The mobile API does not return these fields.
- Changes `GrowSurfTaxInfo.payoutSettings` from `GrowSurfPayoutSettings?` to `GrowSurfTaxInfoRefreshPayoutSettings?`. The refresh response exposes only `hostedActions` and `requiredActions`.
- Changes `saveTaxVat(vatNumber, vatCountryCode)` to `saveTaxVat(vatNumber)`. The VAT country was always a copy of the saved residence country, so the argument carried no new information. Drop the second argument at your call site.
- Moves the SDK's encrypted token and window-cache storage onto Android Keystore AES-256-GCM directly, under a GrowSurf-specific key so it no longer shares a key with other libraries in your app. This also removes the `androidx.security:security-crypto` dependency. The preference file names your backup rules exclude are unchanged, and there are no public API or installation changes.
- Upgrading from 0.3.x discards the SDK's locally stored tokens once, because the previous storage format cannot be read without the removed dependency. The session token is re-minted automatically and the window cache re-fetches; supply the participant token again with `setParticipantToken` if your app holds one.
- Recovers automatically when the Android Keystore key cannot be restored, which happens after a device restore or transfer. The SDK clears only its own token and window-cache files and continues.

## 0.3.3

Native GrowSurf window payout UI polish. Source-compatible upgrade from 0.3.2; no public API changes.

- Adds a PayPal "Connected" badge and confirmation note in the native window once a participant's PayPal payout email is confirmed, plus a PayPal brand icon.
- Adds info-tooltips explaining each commission status (pending, approved, paid, reversed) and payout status (upcoming, queued, issued, failed).
- Adds a refresh control for payout status.
- Copy from the campaign payload takes precedence over the SDK's English defaults where available.

## 0.3.2

Version alignment with the iOS 0.3.2 release. No functional or public API changes from 0.3.1.

## 0.3.1

Tax Documentation support in the native GrowSurf window, Google Contacts and QR fixes, and internal cleanup. Source-compatible upgrade from 0.3.0.

- Adds support for the Tax Documentation hosted action: when a campaign requires tax forms, the native window's participant settings expose a **Tax Forms** row that opens the secure hosted W-9 / W-8 flow (tax IDs never touch the app). Call `requestTaxInfoSession()` if you build a custom settings UI instead.
- Adds a native residency / VAT picker and an expanded country list (including Kosovo) for the hosted tax flow.
- Surfaces a clear "try again later" message when a tax-form submission hits a transient backend error.
- Fixes a silent failure in the native-window Google Contacts authorization flow.
- Improves the in-window QR code.
- Internal correctness fixes, campaign-driven copy, and parity; no breaking public API changes.

## 0.3.0

Public API cleanup. Clean break from 0.2.1 (no shipped consumers, no back-compat shims).

- Participant-scoped methods no longer take a `participantId` argument. The SDK now decodes the participantId from the stored participant JWT and fills the URL path internally, so `(participantToken, participantId)` can no longer drift out of sync. Affected: `getParticipant`, `updateParticipant`, `getParticipantReferrals`, `getParticipantRewards`, `sendInvites`, `updateVanityLinks`, `getParticipantCommissions`, `markParticipantCommissionsRead`, `getParticipantPayouts`, `markParticipantPayoutsRead`, `getParticipantAffiliateSummary`, `getParticipantReferralSummary`, `requestPaypalConfirmEmail`, `markParticipantRewardsRead`, `trackShare`, `triggerReferral`.
- Adds `suspend fun getCurrentParticipantId(): String?` (plus a `GrowSurfCallback<String?>` overload) returning the participantId from the stored participant JWT, or `null` if none.
- Removes the public `createParticipant(...)` method and its callback overload; use `addParticipant(...)`.
- Removes the `updateParticipant(input: GrowSurfParticipantInput)` convenience overload; use the `GrowSurfParticipantUpdateInput` form.
- Collapses `updateVanityLink` + `updateVanityLinks` into a single `updateVanityLinks(vanityKeys: List<String>)`.
- `createSession()` (and its callback overload) is now `internal`; the SDK manages the campaign session itself. `recordAttribution(...)` is public so host apps can report attributions captured outside the built-in deep-link / deferred flows.
- Adds an `X-GRSF-SDK-VERSION` request header (sourced from a single SDK version constant) alongside the existing platform header.
- Adds `fun close()` (and folds the same teardown into `shutdown()`) to cancel the SDK's internal callback scope.
- Raises `minSdk` to 24 and the Java/Kotlin bytecode target to 17.
- `onParticipantCreated` in `GrowSurfWindowCallbacks` is now `(GrowSurfParticipant, String?) -> Unit`, passing the new participant token alongside the participant.
- The four in-memory store classes (`MemoryGrowSurf*`) are now `internal`. Protocols and production defaults stay public.
- Server contract is unchanged; URL paths still carry `:participantId`, now filled locally from the JWT.
- `POST /session` now includes the device's `mobileInstanceId` in the request body so the server can scope the session rate limit per device instead of per IP. Multiple devices behind one NAT (office Wi-Fi, dev box + emulator + phone, CGNAT carrier) no longer share a single bucket. The SDK also retries `/session` once after a 1.5 s delay on a 429 response so a single hairline trip is absorbed silently instead of surfacing the raw rate-limit message in the GrowSurf window UI. Older servers that don't read `mobileInstanceId` ignore the field and continue per-IP limiting.


## 0.2.1

Security hardening for the native GrowSurf window cache and the in-window image loader.

- Encrypts the window cache via `EncryptedSharedPreferences` (AES-256-GCM values, AES-256-SIV keys, MasterKey-wrapped) so participant data no longer sits in plaintext `SharedPreferences`. Legacy `growsurf_window_cache` entries are cleared on first use.
- Re-validates every redirect hop in the in-window remote image loader against the supported scheme allow-list and propagates an `https`-required flag through the chain to block `https → http` downgrade attempts.
- No public API or installation changes. Source-compatible upgrade from 0.2.0.

## 0.2.0

Adds the native GrowSurf window beta and expands attribution adapter coverage.

- Adds `com.growsurf:growsurf-android-sdk-attribution-singular:0.2.0`.
- Adds native GrowSurf window support for sharing, invites, referrals, rewards, leaderboard, affiliate summary, commissions, payouts, participant settings, FAQ, how-it-works, and terms sections.
- Keeps participant sharing centered on the canonical `shareUrl`.
- Publishes the core SDK and optional Branch, Adjust, AppsFlyer, and Singular adapter artifacts to Maven Central.

The release workflow creates a Central Portal user-managed deployment. Release the deployment in Central Portal after validation passes before announcing the Maven coordinates broadly.

## 0.1.0

Initial public release of the GrowSurf Android SDK on Maven Central.

- Defines the Maven Central coordinates for the core Android SDK.
- Defines optional Branch, Adjust, and AppsFlyer attribution adapter coordinates.
- Documents Kotlin DSL and Groovy Gradle installation snippets.
- Keeps implementation source private while pointing public metadata at this distribution repository.
