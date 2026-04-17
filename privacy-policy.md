---
layout: default
title: Privacy Policy
permalink: /privacy-policy/
---

# VidKit — Privacy Policy

*Last updated: {{ site.time | date: "%B %d, %Y" }}*

VidKit is an Android video editor. This policy explains what personal data
the app processes and how. The short version: your videos stay on your
device; our ad partner (Google AdMob) may collect advertising identifiers
and device information to serve ads.

---

## 1. Data Collection

VidKit itself does not collect, transmit, or store personal data. Projects,
clips, and exports never leave your device through our code.

Our advertising partner **Google AdMob** may collect your advertising ID,
device information, and ad-interaction data to serve and measure ads — see
**Advertising** below for details.

## 2. Internet Permission

VidKit requests `INTERNET` and `ACCESS_NETWORK_STATE` permissions. These are
used **only** to fetch ads through Google AdMob. VidKit does not send any
analytics, telemetry, or crash reports to our own servers.

## 3. Storage

Your projects, imported media, and exported videos are stored exclusively in
local app storage and system gallery locations you choose. They are never
uploaded anywhere by VidKit.

## 4. Microphone

The `RECORD_AUDIO` permission is requested at runtime and used only when you
choose to record a voiceover. Audio files are written to local storage and
never transmitted.

## 5. Media Access

VidKit reads videos and images you explicitly pick through the Android
system file picker (Storage Access Framework). It does not scan or index
your gallery in the background.

## 6. Advertising

VidKit displays ads through **Google AdMob** to support free development.
When ads are served, AdMob and Google may access or collect:

- Your Android **advertising ID** (AAID)
- Device information (model, OS version, language, IP-based coarse region)
- Ad impressions, clicks, and interaction events
- Rewarded-ad completion signals (for the "Remove watermark" feature)

**Consent (EU / EEA / UK):** On first launch, VidKit shows the Google
User Messaging Platform (UMP) consent form. Your choice controls whether
personalised ads are requested; either way, AdMob must log impression
delivery to serve ads at all.

**Opting out or resetting your ad ID:** You can change your ad preferences
at any time in Android's system Settings → Privacy → Ads. There you can
reset your advertising ID or opt out of ad personalisation.

For Google's practices, see Google's own privacy policy:
<https://policies.google.com/privacy>
and AdMob's partner list:
<https://support.google.com/admob/answer/9012903>

## 7. Third-Party Libraries

VidKit integrates the following third-party components:

- **FFmpegKit** — video encoding/decoding, runs locally.
- **Vosk** — on-device speech-to-text for caption generation.
- **Jetpack Compose** and AndroidX libraries — UI.
- **Google Mobile Ads SDK + User Messaging Platform** — advertising and
  consent only; see Section 6.

No other third-party SDK collects or transmits data.

## 8. Children's Privacy

VidKit is not directed at children under 13. If a parent or guardian
believes their child provided personal data (not applicable in the normal
course of using VidKit — we collect none directly), please contact us
so we can address the concern.

## 9. Changes to This Policy

We may update this policy when features change (new ad formats, new
integrations, etc.). The "Last updated" date above will always reflect the
current version. Continued use of VidKit after changes constitutes
acceptance.

## 10. Contact

For privacy-related questions or requests, please reach out to the
developer through the Play Store listing page.
