# SHOOTING FIRE 1.0.0: build and release
Technology: HTML, CSS, JavaScript, Three.js r128, Web Audio, localStorage. Android wrapper: Capacitor 8.

## Before the first build
- Change appId in capacitor.config.json to one you own (e.g. com.yourname.shootingfire). It is permanent once on Play.
- Put your email in website/privacy.html.

## Build with GitHub (no Android Studio)
1. Create a repository and upload this whole folder, including the hidden .github folder.
2. Actions tab > Android build > Run workflow.
3. Download shooting-fire-builds. It contains the debug APK (testing only).

## Signed release APK and AAB
1. On a computer with Java: keytool -genkeypair -v -keystore key.jks -alias shootingfire -keyalg RSA -keysize 2048 -validity 10000
2. Use one password for store and key. Back up key.jks and the password; never commit them.
3. Base64 the file (Linux: base64 -w0 key.jks).
4. Repository Settings > Secrets and variables > Actions: add KEYSTORE_BASE64 and KEYSTORE_PASSWORD.
5. Run the workflow again. You get app-release.apk and app-release.aab.

## Build locally instead
Install Node 22+, JDK 21 and Android Studio with SDK 36, then:
npm install && npx cap add android && npx capacitor-assets generate --android && npx cap sync && npx cap open android
In Android Studio: Build > Generate Signed App Bundle or APK.
For vibration add the VIBRATE permission to AndroidManifest.xml.

## Test the APK
Copy it to a phone, open it, allow "install unknown apps" for that file manager, install. Check:
- Icon, name, splash screen
- Airplane mode: game still starts
- Joystick + Fire + drag together; Dash
- All fighters and maps; waves; game over; restart
- Sound, music, mute; audio stops when app is in background
- Android Back: pauses, leaves screens, exits from menu
- Close and reopen: coins, skins, scores kept
- 10 minutes on Low and High: smoothness, heat
- Portrait, landscape, notch

## Publish the website
Upload the contents of website/ to an HTTPS host. Copy the SIGNED release APK there as shooting-fire.apk; the button then enables itself.

## Google Play (check Play Console for current rules)
- Developer account: one-time US$25, identity verification.
- Personal accounts created after 13 Nov 2023: closed test with 12+ testers opted in for 14 continuous days, then apply for production access.
- New apps must target API 36. Upload the AAB; enable Play App Signing.
- Store listing: name, descriptions, 512x512 icon (website/icon.png), 1024x500 feature graphic (not included), 2+ phone screenshots.
- Privacy policy URL, Data safety form, content rating questionnaire (declare cartoon violence), target audience, ads: none.
- Website APKs: Google is rolling out developer verification for apps installed outside Play; check whether it applies to you.

## Not included
Online multiplayer and global leaderboard (need a server).
