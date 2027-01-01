# SIBI PHONE — Full Edition Development Build

This is a native Kotlin Android development project, targeting Android 15 / API 35.

## Implemented in source
- Dark dialer interface with keypad, Favorites, Recents and Contacts tabs.
- Contact search and starred-contact filtering.
- Recent call history display.
- Android DIAL intent handler and default dialer role request.
- Telecom InCallService registration.
- Incoming call activity with accept/reject controls.
- Active call controls for mute, speaker, hold/resume, DTMF keypad and disconnect.

## Not yet complete / not verified
- Caller photo rendering is not implemented.
- Message and Remind Me actions are placeholders.
- Favorites currently display Android starred contacts; there is no separate favorites manager.
- The code has not been built or tested on an OPPO device in this environment.
- Android default-dialer role qualification and OEM background/lock-screen behavior must be verified on-device.
- Telecom callbacks, call audio routing and permission flows require real SIM testing.

## Build
JDK 17, Android SDK 35 and Gradle 8.9:
`gradle assembleDebug`
