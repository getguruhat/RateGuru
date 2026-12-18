# Google Play listing: RateGuru

## Store listing
App name: RateGuru
Short description: Ad-free travel currency converter that works offline
Category: Finance (Tools also fits)
Contact email: hello@guruhat.com
Website: https://guruhat.com/apps/rateguru/
Privacy policy: https://guruhat.com/apps/rateguru/privacy/

### Full description
A currency converter for travelers, with no ads. It works offline, needs no account, and doesn't ask for location access.

• Many currencies at once. Up to 8 on one screen, all converting together. Tap any row to type in it, and tap a flag to change or remove that currency.
• Opens on the currency you need. RateGuru picks the local currency from the mobile network and puts it at the top.
• Simple keypad. Four rows, like a classic converter. The calculator key adds + - x / % for quick sums or a tip.
• Works offline. It keeps the last rates it downloaded and ships with a snapshot of 166 currencies.

Mid-market rates, updated once a day, come from Exchange Rate API, with a mirror of fawazahmed0/exchange-api as a fallback. Banks, cards and exchange booths add their own margin on top.

## Graphics (this folder)
- icon-512.png
- feature-graphic.png (1024x500)
- screenshot-1.png to screenshot-3.png (1080 px wide, phone screenshots with the status and navigation bars cropped)

## App content answers (check the wording in Play Console)
- App or game: App. Price: Free
- Ads: No
- App access: everything is available without a login
- Target audience: 13 and over (not designed for children)
- Content rating questionnaire: utility app, no to all content questions
- Data safety: no data collected or shared. The app has no account or analytics. It downloads rates from
  open.er-api.com (backup: cdn.jsdelivr.net), which sees the IP address as with any web request.
  The mobile network country code is read on the device only.
- Government app: No. Health features: none
- Financial features: currency conversion only; no payments, loans, trading or crypto services

## Build
GitHub > Actions > "Build Play bundle" > Run workflow, with the release version. Download the
RateGuru-play-aab artifact and upload the .aab to a closed testing track.
The "play" flavor has no self-updater and targets API 36.

## Before the first upload
- Play App Signing: the first upload's key is your upload key. By default Google makes a separate app
  signing key, so people with the GitHub APK must uninstall before installing from Play.
  To avoid that, choose to provide your own app signing key (needs the .p12 file).
- Test the API 36 build on a phone before inviting testers.
