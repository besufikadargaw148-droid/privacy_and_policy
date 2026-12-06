# Zemare Tewahedo (ዝማሬ ተዋሕዶ)

## Privacy Policy

**Effective date:** 6 December 2026  
**Last updated:** 6 December 2026

### Introduction

Zemare Tewahedo ("we", "us", "our") is a mobile application for browsing, streaming, downloading, searching, reading, and practicing Ethiopian Orthodox Tewahedo mezmur (spiritual hymns). It is developed and maintained by **Yared Studio (ያሬድ ስቱዲዮ)**, reachable at besufikadargaw148@gmail.com.

This Privacy Policy explains what information the App collects, why it is collected, who it may be shared with, how it is used, how long it may be retained, and what choices you have.

It applies to the Zemare Tewahedo mobile application on Android (`com.yaredstudio.zemare`).

Zemare Tewahedo has no user accounts. You do not register or sign in, and we do not ask you to provide your name, email address, phone number, or precise location in order to use the App. Information stored for your personal devotional use remains on your device.

### What we collect

#### 1. Information stored only on your device

Your favorites, downloaded hymns, personal hymn notes, local voice practice recordings, exported lyric cards/videos, listening streak records, search history, chosen theme palette, language preference (`Amharic`, `English`, `Tigrinya`, `Afaan Oromo`), lyric font size, and playback preferences are saved in the App's local storage and/or your device's file storage.

This information is not sent to us as part of the ordinary use of these features.

Uninstalling the App or clearing its application data removes locally stored application information.

Files you export to shared device media directories (such as saved lyric cards, videos, or audio files set as ringtones) may remain in locations managed by your operating system or file manager unless you remove them separately.

#### 2. A random installation identifier and App integrity

The App generates a random installation identifier (a UUID such as `f47ac10b-58cc-…`) stored locally on your device, and uses **Firebase App Check** (backed by Google Play Integrity on release builds) when communicating with our backend endpoints.

This identifier is not your device's hardware identifier, advertising identifier, phone number, email address, or name, and we do not use it to identify you personally.

The random installation identifier (`X-Zemare-Install-ID`) and App Check verification token are sent with backend submission requests solely to verify authentic app requests and enforce rate limits against automated abuse or spam.

Clearing the App's data or reinstalling the App generates a new random installation identifier.

#### 3. Content you choose to submit

Some features allow you to voluntarily submit information to us:

- **Mezmur suggestions** — the hymn title, optional singer name, and optional hymn lyrics you enter.
- **App feedback** — the star rating and written feedback comment you choose to send.

Submissions are validated by our Firebase backend services, stored in Firebase Realtime Database, and forwarded through a Telegram bot to our editorial channel for review.

Everything in this section is voluntary. If you do not use these submission features, none of this information is submitted.

Please do not include personal information about yourself or another person in hymn suggestions or feedback unless it is strictly necessary.

#### 4. Optional usage analytics and sanitized crash diagnostics

By default, automated usage analytics and crash reporting are **disabled** (`OFF`) until you choose to enable them in:

**Settings → የአጠቃቀም ስታቲስቲክስ (Analytics)**

If you explicitly opt in:

- **Firebase Analytics** may collect general app-interaction events (such as app opens, hymn playback, offline downloads, search terms, shares, app version, and language/audience properties).
- **Sanitized crash diagnostics** may collect technical failure details (exception type, thread name, device manufacturer, Android SDK level, app version, and stack trace) after automatically scrubbing emails, phone numbers, URLs, file paths, and tokens on the device before transmission.

You can disable this setting at any time in **Settings**, which stops future collection and clears any unsent diagnostic telemetry waiting in the device's offline queue.

#### 5. Advertising and consent data (Google AdMob)

Offline hymn downloads may be unlocked by watching a short rewarded advertisement served directly through **Google AdMob** (Google Mobile Ads SDK).

To serve, measure, personalize where permitted, prevent fraud, and improve advertising services, Google AdMob and participating Google advertising partners may process information such as:

- Advertising ID and other device or advertising identifiers;
- IP address;
- device model and operating system;
- network and carrier information;
- ad impressions, video completion/reward status, clicks, and other ad interactions; and
- diagnostics and technical device/performance information.

Zemare Tewahedo does not intentionally send your religious affiliation, religious beliefs, or sensitive devotional notes to advertising providers for ad targeting.

Where required, Google AdMob processes data for personalized or non-personalized advertising according to your consent choices and applicable law.

We do not control the individual advertisements shown by third-party advertising providers, and we do not endorse the products or services advertised.

#### 6. Technical information from ordinary use

When the App checks for hymn catalog updates, loads remote configuration, streams audio, or downloads hymns, our hosting and media delivery infrastructure may automatically receive standard technical information associated with HTTPS network requests.

This may include:

- IP address;
- request date and time; and
- standard HTTP device/network metadata required to deliver the requested file or catalog response.

We use this information to deliver content, operate the service, maintain security, and keep streaming and syncing reliable. We do not use ordinary network request metadata to build personal profiles.

#### 7. Voluntary support information display

The App's Support modal displays voluntary donation details (such as Telebirr and Commercial Bank of Ethiopia account details) so you can copy them manually if you choose to support the project outside the App. Zemare Tewahedo does not process payments, collect bank or mobile-money credentials, or store financial transactions.

### What we do not collect

Zemare Tewahedo does not require you to provide:

- your name;
- your email address;
- your phone number;
- your contacts;
- your calendar;
- your photo or media library contents (except an individual background photo you explicitly choose in the system picker for a lyric card/video, which stays on your device);
- your precise GPS location; or
- payment card or banking credentials.

We do not sell your information.

We do not intentionally share your information with unrelated third parties for their own independent marketing purposes outside the advertising and infrastructure services described in this Privacy Policy.

### Your advertising choices and consent

Where required by applicable privacy law — including in the European Economic Area (EEA), United Kingdom, Switzerland, and applicable US jurisdictions — Zemare Tewahedo uses **Google's User Messaging Platform (UMP)** to obtain and manage advertising and privacy consent before ad requests are made.

The consent interface allows you to review Google advertising partners and processing purposes and, depending on your choices and applicable law:

- consent to personalized advertising;
- decline certain purposes or partners; or
- receive non-personalized or limited advertisements where supported.

You can review or change your advertising privacy choices whenever required in your region from:

**Settings → የማስታወቂያ ግላዊነት ምርጫ ("Privacy & Consent Options")**

Google privacy information:  
https://policies.google.com/technologies/partner-sites

On Android, you can also reset or delete your device's Advertising ID at any time through your device's system settings (**Settings → Privacy / Google → Ads**).

You are never required to purchase an advertising product or pay us to use the App.

### Permissions the App asks for

| Permission / capability | Why it is used |
|---|---|
| Internet / Network state (`INTERNET`, `ACCESS_NETWORK_STATE`) | Fetch the hymn catalog and announcements, stream and download audio, submit optional suggestions/feedback, and load rewarded ads |
| Notifications (`POST_NOTIFICATIONS`) | Optional (Android 13+); notify you when new hymns are added and display media playback controls |
| Media foreground service & Wake lock (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`, `WAKE_LOCK`) | Keep audio playback and downloads running smoothly when the screen is off or you switch apps |
| Startup rescheduling (`RECEIVE_BOOT_COMPLETED`) | Reschedule periodic background checks for new hymns after your device restarts |
| Microphone (`RECORD_AUDIO`) | Optional; used **only** if you explicitly record your own vocal practice notes in the Hymn Reader/Editor. Recordings stay locally on your device and are never uploaded |
| Modify system settings (`WRITE_SETTINGS`) | Optional; used **only** when you explicitly choose the option to set a hymn clip as your phone ringtone, notification, or alarm tone |
| Legacy storage & System file/photo picker (`WRITE_EXTERNAL_STORAGE` on Android 9 and older) | Save exported cards/audio on older Android versions or let you choose a single background image for sharing lyric cards/videos locally |

If you decline an optional permission (such as Microphone, Notifications, or Modify System Settings), only the feature requiring that permission is unavailable, while the rest of the App continues to function normally.

Zemare Tewahedo does not request camera or location permissions.

### Who your information is shared with

| Provider | What it may receive | Purpose |
|---|---|---|
| **Google AdMob / Google** | Advertising ID, IP/network metadata, ad interactions, diagnostics, and technical device data as permitted by your consent choices | Serving, measuring, personalizing where permitted, and protecting rewarded advertisements |
| **Google Firebase** (Realtime Database, Cloud Functions, App Check / Play Integrity, optional Firebase Analytics) | Random installation ID (`X-Zemare-Install-ID`), Play Integrity attestation token, voluntary suggestions/feedback payloads, optional opt-in analytics & scrubbed crash logs | Delivering hymn catalog & remote configuration, abuse protection, rate limiting, and opt-in app diagnostics |
| **Internet Archive (`archive.org`) / Public Audio Origins** | IP address and standard HTTPS audio-stream request metadata | Streaming and downloading hymn audio recordings |
| **Telegram Bot API** | Only the text of voluntary hymn suggestions or app feedback you choose to submit | Forwarding editorial suggestions and feedback to our review team |
| **Google Play** | Information collected directly by the Google Play platform | App distribution, updates, Play Integrity security, and in-app review prompts |

Each third-party provider processes information according to its own privacy policy and legal obligations.

Relevant third-party privacy information:

- Google Privacy Policy: https://policies.google.com/privacy
- Google Ad Services & Partner Sites: https://policies.google.com/technologies/partner-sites
- Firebase Privacy and Security: https://firebase.google.com/support/privacy
- Internet Archive Privacy Policy: https://archive.org/about/terms.php
- Telegram Privacy Policy: https://telegram.org/privacy

### International data transfers

Third-party infrastructure and advertising providers (such as Google and Firebase) may process information on servers located outside Ethiopia, including in the United States and the European Union.

Where required by applicable law, those providers rely on legally recognized safeguards and standard contractual mechanisms for cross-border transfers.

Zemare Tewahedo does not rely on your general use of the App as a substitute for any specific consent required by applicable law.

### How long information is kept

The retention period depends on the type of information and service involved:

- **Information stored on your device:** Remains until you delete it in the App, remove exported files manually, clear App data, or uninstall the App.
- **Mezmur suggestions and feedback:** Retained for as long as reasonably necessary to review hymn requests, improve the catalog, troubleshoot reported issues, and maintain moderation records.
- **Abuse-protection & rate-limiting metadata:** Stored temporarily in protected server buckets for sliding-window abuse prevention and deduplication.
- **Opt-in analytics and crash reports:** Retained according to Firebase Analytics retention settings or as reasonably necessary for stability monitoring and bug resolution.
- **Advertising data processed by Google AdMob:** Retained according to Google's retention practices and privacy policies.

### Your rights

Depending on where you live, you may have rights to:

- access information associated with your requests;
- request correction of inaccurate information;
- request deletion of information;
- object to or restrict certain processing;
- withdraw consent where processing is based on consent; and
- lodge a complaint with your relevant data protection authority.

Some rights may be subject to limitations under applicable law depending on the data type and which provider controls it.

### In practice, for Zemare Tewahedo

- **Local library, downloads & voice notes** — you can remove downloaded hymns, clear notes/favorites, or clear App data directly in Android Settings or uninstall the App.
- **Analytics & crash diagnostics** — toggle **Settings → የአጠቃቀም ስታቲስቲክስ (Analytics)** off at any time.
- **Advertising consent** — adjust your choices using **Settings → የማስታወቂያ ግላዊነት ምርጫ** (when applicable in your region) or reset your Advertising ID in Android Settings.
- **Suggestions & feedback** — contact us using the details below if you wish to request deletion of a specific submission (please describe the approximate date and hymn title/comment so we can locate it, since the App uses no accounts).
- **Third-party advertising data** — where Google processes data directly as an independent controller, you may also exercise privacy controls via Google's privacy tools.

We aim to respond to valid privacy requests within 30 days unless a different period is required by applicable law.

### Children

Zemare Tewahedo is not directed specifically at children under 13, or the equivalent minimum age required in your jurisdiction.

We do not knowingly collect personal registration data from children, and the App requires no user account. Children should not submit personal information through feedback or suggestion forms. If you believe a child has submitted personal information, please contact us so we can review and delete it appropriately.

### Security

All network communication between Zemare Tewahedo and Firebase / audio endpoints uses encrypted HTTPS/TLS connections (`usesCleartextTraffic="false"`).

Backend submission endpoints enforce Firebase App Check verification, rate limiting, strict schema checks, and read-locked Realtime Database access rules for user submissions, while device crash logs redact emails, phone numbers, URLs, file paths, and tokens prior to storage.

No method of transmission or electronic storage is completely immune from risk, so we cannot guarantee absolute security.

### Changes to this Privacy Policy

We may update this Privacy Policy from time to time. When we do, we will update the "Last updated" date at the top of this page and, where required by applicable law, provide appropriate notice within the App.

### Contact

Questions, privacy requests, or concerns about this Privacy Policy can be sent to:

**Developer:** Yared Studio (ያሬድ ስቱዲዮ)  
**Email:** besufikadargaw148@gmail.com  
**Telegram:** https://t.me/besufikadargaw

---

# Terms of Service

**Effective date:** 6 December 2026

Welcome to Zemare Tewahedo. These Terms govern your access to and use of the Zemare Tewahedo mobile application.

By using the App, you agree to these Terms to the extent permitted by applicable law. If you do not agree, please do not use the App.

### 1. What Zemare Tewahedo is

Zemare Tewahedo is a devotional application providing Ethiopian Orthodox Tewahedo spiritual hymns, lyrics, audio playback, offline downloads, and personal study notes without requiring a user account.

### 2. Content and intellectual property

The App software, visual design, interface layout, logo, and original code belong to **Yared Studio (ያሬድ ስቱዲዮ)**, except where third-party or open-source licenses apply.

The hymns, recordings, lyrics, and liturgical texts accessible through the App belong to their respective singers, composers, choirs, churches, publishers, or rights holders. Zemare Tewahedo does not claim ownership over third-party spiritual works made accessible through the App.

If you are a rights holder of any recording, lyric, or artwork and believe it should be credited differently or removed, please contact `besufikadargaw148@gmail.com` with details identifying the material so we can review your request promptly.

Unless authorized by the applicable rights holder, content accessed through Zemare Tewahedo is provided strictly for personal, devotional, educational, and non-commercial study use. You may not commercially redistribute, sell, or repackage third-party hymns or recordings accessed through the App.

### 3. Suggestions, feedback, and user-created notes

Your personal devotional notes and voice practice recordings stored locally remain yours on your device.

When you voluntarily send a hymn suggestion or app feedback, you are responsible for ensuring the content is lawful, accurate to the best of your knowledge, appropriate for a devotional application, and non-infringing. By submitting suggestions or feedback, you grant us permission to review and use the submission to improve or expand the App's catalog and features.

### 4. Advertisements and voluntary support

Rewarded advertisements provided via Google AdMob may be shown to unlock certain optional features such as offline audio downloads. You agree not to artificially click ads, use automated impression/click tools, or interfere with advertising systems.

Optional Telebirr or CBE donation information is displayed strictly for voluntary community support with zero obligation.

### 5. Acceptable use

You agree not to use Zemare Tewahedo to:

- violate any applicable law or infringe third-party rights;
- attempt unauthorized access to backend databases, Cloud Functions, or rate-limited infrastructure;
- flood suggestion or feedback endpoints with spam, abusive content, or malicious code;
- bypass or tamper with App Check security controls or advertising delivery systems; or
- disrupt normal operation of the service for other users.

### 6. Service availability and disclaimer

Zemare Tewahedo relies in part on third-party infrastructure (such as Firebase and Internet Archive audio origins). Recordings, lyrics, or network features may be updated, changed, or temporarily unavailable due to maintenance or external outages.

To the fullest extent permitted by applicable law, the App is provided **"as is"** and **"as available"**, without warranties of uninterrupted availability or error-free transcription of lyrics or metadata.

### 7. Limitation of liability

To the fullest extent permitted by applicable law, Yared Studio is not liable for indirect, incidental, special, or consequential damages resulting from your use of, or inability to use, the App, including loss of locally stored data, downloaded hymns, or temporary third-party outages. Nothing in these Terms limits liability that cannot legally be excluded.

### 8. Changes and termination

We may update, suspend, or discontinue features of the App or update these Terms from time to time by revising the effective date above.

### 9. Contact

Questions regarding these Terms:

**Email:** besufikadargaw148@gmail.com  
**Telegram:** https://t.me/besufikadargaw

---

## Third-party privacy links

- Google Privacy Policy: https://policies.google.com/privacy
- Google Ad Services & Partner Sites: https://policies.google.com/technologies/partner-sites
- Firebase Privacy and Security: https://firebase.google.com/support/privacy
- Internet Archive Terms & Privacy: https://archive.org/about/terms.php
- Telegram Privacy Policy: https://telegram.org/privacy

---

## Important notice

Keep this document and your Google Play Console **Data safety** declarations synchronized whenever SDKs, permissions, or backend data flows change in future updates of Zemare Tewahedo. This document is provided for informational and product-documentation purposes.
