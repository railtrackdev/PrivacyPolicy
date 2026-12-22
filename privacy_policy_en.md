# Privacy Policy for Railtrack

Last updated: December 19, 2026

## 1. Introduction
Railtrack is committed to protecting your privacy. This privacy policy explains how we collect, use, and share your data when you use the Railtrack app.

## 2. Data Collection
The Railtrack app collects the following types of data:

### a. Device Location
The app uses location services (GPS) to identify the nearest train station to your current location. This data is processed locally on the device to provide relevant suggestions and is NEVER sent to or stored on our servers. An approximate location may be stored locally under the terms set out in point c.

### b. Device and Usage Information
When you voluntarily submit a bug report or feedback through the app, we collect the following information to help us diagnose and resolve issues:
- Android version
- Device brand and model
- App version
- Report timestamp
- Title and description provided by the user

#### Reporting errors from the error pop-up
When the app shows an error message, you can choose to tap "Report this problem". **Nothing is sent automatically:** before sending, you are asked for an explicit confirmation that lists the data that will be transmitted. If you confirm, the report automatically includes:
- the error and its technical details (error type, message, address and method of the network request, status code and the beginning of the server's response, error trace);
- the part of the app where it happened and what you were doing (for example the station, train or text you searched for, the origin and destination of a journey and the chosen time);
- Android and system version, device brand, model and technical characteristics (hardware, architecture, whether it is a physical device);
- app version and build, build type and app language;
- date, time and time zone.

This data does not include your name, your email address, your GPS location or advertising identifiers. The searched text and station or train codes may still be included, as they are part of the error's context. If you do not tap the button or do not confirm, nothing is sent.

Additionally, third-party advertising services may collect device identifiers (such as the Android Advertising ID or, on iOS, the Identifier for Advertisers, IDFA), usage data about the ads shown and interacted with, and an approximate location derived from the IP address, for ad delivery, measurement and personalization purposes. On iOS, the IDFA is accessed only if you allow it in the "Allow tracking" request (App Tracking Transparency) shown by the app; you can change your choice at any time in iOS Settings > Privacy & Security > Tracking. The advertising SDK and Firebase may also collect crash reports and technical diagnostic and performance data to keep the services stable and working.

### c. Locally Stored Data
The app stores the following data exclusively on your device to enable its functionality and improve your user experience:
- Stations and trains marked as favorites
- Recent search history
- Theme settings (Light, Dark, or System)
- Onboarding completion status
- Last viewed changelog version
- Notification and auto-refresh preferences
- Real-time tracking log: date and generic type (with no time of day and no information about the train, the location or the device) of the times your phone slowed down or interrupted background updates
- Usage data for the stations and trains consulted: the item consulted, date and time and, where location permission has already been granted, an approximate location. Such data is stored in encrypted form and may be included in the device backup managed by the user with their own provider (Google or Apple), always in encrypted form
- Trip statistics: the trips followed with real-time tracking (train, category and operator, boarding, alighting and intermediate stations, scheduled times, delays, arrival platform, number of alerts received, whether the trip was started by an automation), the days and times of day the app is used, the stations, trains and routes consulted with the number of days they were consulted, the number of searches, favorites added and journeys saved, the widgets used and the days of national rail strikes. They are used solely to compute personal statistics about your trips and your use of the app, are stored in encrypted form only for the current and the previous year, and may be included in the device backup, always in encrypted form. You can turn their collection off in Settings > Trip statistics and delete them at any time with "Delete usage data"

This data resides solely in your smartphone's local memory and is never synchronized with external cloud services managed by us.

### d. Real-time tracking on iOS (Live Activity)
When you start tracking a train on iPhone (Live Activity / Dynamic Island), the device opens a temporary session on our tracking server (hosted on Cloudflare Workers / Durable Objects) sending:
- the details of the tracked trip (train number, origin/departure/arrival stations, initial delay, language, and refresh/notification preferences);
- the temporary Live Activity **push token** issued by Apple to deliver updates;
- the device's **IP address**, read automatically from the request to the server.

This data is used solely to periodically query train status and deliver Live Activity updates via **Apple Push Notification service (APNs)**. To allow the public ViaggiaTreno/Trenitalia APIs to respond as if the request came from the phone, the IP address is temporarily forwarded (via `X-Forwarded-For` / `CF-Connecting-IP`) through our web proxy for the duration of the tracking session and is never used for profiling or analytics. All session data (trip details, push token, and IP address) is automatically and permanently deleted when the train reaches its destination, when you stop tracking, or at most after 12 hours.

If trip statistics are on, when the session starts the device also sends its token for ordinary notifications, generated by Apple; when the trip ends the server sends the device the trip's outcome (train, stations travelled, scheduled times, delays, arrival platform) through a silent APNs notification and immediately afterwards deletes all session data, token included. The outcome is then kept only on the device, as described in point c.

If you enable **scheduled automations on iOS** (automatic Live Activity start via *push-to-start*), the server also stores your automation rules, tracking preferences, push-to-start token, and device IP address so it can query ViaggiaTreno at the scheduled time and start the tracking session. The IP address associated with automations is automatically deleted after **7 days** without updates from the app, while the rules and token are automatically deleted when you disable all automations, when you remove them from the app, or after 30 days without updates from the app.

Automations on iOS are reserved for **RailTrack+** subscribers. To check this, when you send your automations the app passes the server the subscription receipt signed by Apple (it contains the transaction identifier, the product and the purchase and expiry dates) or, for subscriptions we activate directly, the Firebase installation identifier. The server checks the receipt with Apple (App Store Server API) or the activation on Firebase and keeps only the subscription type, the expiry date and the transaction or installation identifier, which are deleted together with the rest of the automation data.

## 3. Data Processing and Purpose
Data is processed exclusively to:
- Provide core app functionality (e.g., searching for nearby stations).
- Improve app stability and fix bugs through submitted reports.
- Verify, exclusively locally on the device, that real-time tracking works correctly.
- Personalize, exclusively locally on the device, the presentation of the app's content based on usage habits.
- Compute, exclusively locally on the device, personal statistics about your trips and your use of the app.
- Display relevant advertisements through third-party services.

We use modern encryption methods (HTTPS) for the transmission of any data to our cloud services.

## 4. Third-Party Services
Railtrack uses the following third-party services for its operation:

- **Google Firebase (Cloud Firestore, Remote Config & Installations):** Used for receiving bug reports, for dynamic app configuration and to check RailTrack+ subscriptions activated directly by us: at launch the app reads, through its Firebase installation identifier, only its own installation's activation, if any.
- **Google AdMob:** Used to display advertisements. AdMob may collect usage data and device identifiers for ad personalization. See [Google's Privacy Policy](https://policies.google.com/privacy) for more details.
- **Cloudflare (Workers & Durable Objects):** Used for the web proxy and the temporary iOS Live Activity tracking server. The proxy only forwards requests to the rail and strike services listed below and is used by the iOS tracking server and by the web version of the app; the device's IP address is forwarded to those services for the single request only and is not stored. See [Cloudflare's Privacy Policy](https://www.cloudflare.com/privacypolicy/) for more details.
- **Apple Push Notification service (APNs):** Used on iOS to deliver real-time updates to the Live Activity via its temporary push token.
- **Apple App Store Server API:** Used on iOS to check the RailTrack+ subscription that automations require.
- **Strike information services (Italian Ministry of Infrastructure and Transport and the Strike Guarantee Commission, CGSSE):** The app reads the public transport strike calendars; no user data is sent beyond the ordinary network request.
- **ViaggiaTreno/Trenitalia (including LeFrecce) and Trenord APIs:** The app (and, on iOS during an active Live Activity, the tracking server) queries public APIs to provide real-time train information. No user account or identifying profile data is sent; on iOS, the tracking server temporarily forwards the device's IP address during the active session solely for the technical purpose of fetching train status.

## 5. Data Sharing
We do not sell your personal data to third parties. Data is shared with the service providers mentioned above only to the extent necessary for app functionality and advertising services. Data may only be shared if required by law or to protect our legal rights.

## 6. Data Retention and Deletion
- **Local Data:** Preferences and data stored locally can be deleted at any time by clearing the app data from Android settings or by uninstalling the app.
- **Usage Data:** It is kept for a maximum of 180 days and can be deleted at any time from the app's settings.
- **Reports:** Reports, whether manual or generated by the "Report this problem" button in the error pop-up, sent via Firestore are kept for the time necessary to resolve the reported issue. You can request the deletion of any submitted data by contacting us at the address provided below.
- **iOS tracking sessions (Live Activity):** Server-side session data (trip details, push token, and IP address) is automatically and permanently deleted when the train arrives at its destination, when you stop tracking, or at most after 12 hours.
- **iOS automations:** The IP address associated with automations is automatically deleted after **7 days** without updates from the app; automation rules, the push-to-start token and the subscription check data are deleted from the server when you disable all automations, when you delete them from the app, or automatically after 30 days without updates from the app.

## 7. User Rights
In accordance with GDPR and other applicable data protection laws, you have the right to access, rectify, or request the deletion of your data. Since the app does not require account creation, most data is manageable directly through your device.

## 8. Contact Us
For questions or requests regarding your privacy, you can contact us at:
railtrack.dev@gmail.com

---
*Note: This policy is subject to change. We recommend checking it regularly.*
