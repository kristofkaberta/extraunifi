#extraUniFi — Public Beta v1.1 / Minimal UI Update
Android versionCode 15. Independent, unofficial utility.

BUILD (Windows)
1. Install Android Studio with SDK Platform 35 and Temurin JDK 17.
2. Extract this ZIP in a new directory.
3. Run Build-APK.bat. The build generates extraUniFi.apk in that directory.
The debug APK is signed by the local Android debug key. Upgrades require the same
application ID and signing key as the installed copy. Back up profiles before uninstalling.
No APK is included in this source bundle.

APPEARANCE
Settings > Appearance: Dark mode toggle, five preset accent colors and System.
Native Android sans-serif instead of restricted Product Sans. UI is inspired by the
UniFi app, but is not a clone. Flat surfaces, subdued colors, fixed bottom icon bar.
Settings > App language: English, Hungarian or German. Appearance and language persist.
Save any edited credentials before leaving Settings or changing the appearance/language.

CONNECTIONS
Enter the IP, user, SSH port and password for each device separately. Save & connect
stores all four fields for that device and then performs an SSH connection test.
Save all connections validates all edited profiles and stores them together.
An empty profile can be cleared by leaving host, username and password blank, then
saving all connections. Saved passwords use AES-GCM with Android Keystore.
Saved SSH profiles remain compatible with the previous version.
Verify the SSH host key fingerprint before accepting. Local SSH is a privileged action;
use only with devices you own/administer. Do not expose SSH to the Internet.

GATEWAY
Dashboard shows the default gateway IP of the current Wi-Fi network. No model is assumed
from the IP or from the manual model selector. In Settings > Gateway connection, use
"Use detected gateway IP", enter the SSH user and password, and Save & connect.
For UniFi OS consoles the SSH user is normally root; console SSH must be enabled.
If the saved gateway IP matches the current Wi-Fi default gateway, the app reconnects
on Home and reads the actual hostname and model using ubnt-device-info model_short,
with /proc/ubnthal/system.info as a fallback. Model recognition depends on firmware.
Unknown/unverified models remain labelled accordingly. Other manually configured gateway
profiles can be connected explicitly. No password is automatically transferred to a new IP.

PRODUCT IMAGES
32 embedded transparent PNGs are used for offline device previews. The supplied photo
is used for the Pro Max 48 model family; other icons are original schematic illustrations,
not official photographs or exact physical reproductions. No runtime image download.

SWITCH
Known profiles have fixed RJ45/optical port counts. Only Custom / other Etherlighting
allows editing port counts (1–128). Counts represent managed data ports, excluding
console and out-of-band management connectors. LED numbering/driver compatibility
must still be verified per hardware and firmware. The pre-existing 74 static and 6 dynamic
themes, per-port lighting and display options remain. The display timeout edits the live
configuration; persistence/effect on the hardware is firmware-dependent.

ACCESS POINT / GATEWAY
Pre-existing AP RGB and fan controls remain capability-gated. Do not reduce automatic
cooling; boost requests are experimental. Gateway display commands depend on firmware.
The home lighting previews show local configured values, not live LED readbacks.

VALIDATION
Java parser, translation compilation, XML and RGBA assets checked. No full Android
SDK build or real device runtime validation was available in the creation environment.
Source bundle is provided as-is; it is not affiliated with Ubiquiti.

Startup hotfix (versionCode 16)
- Handles older preference value types, validates model counts, SSH ports and display brightness.
- Renders the dashboard before optional network monitoring and automatic SSH connection.
- Handles location permission availability, network callback failures and SSH library linkage errors without forcing the app to close.
- Logs failures under the ExtraUniFi tag. If dashboard rendering fails, a recovery screen offers a reset of appearance only and a copyable error trace. Saved SSH credentials and presets are not cleared.
- If a crash persists, use ADB: adb logcat -d -b crash ; adb logcat -d -s ExtraUniFi:E
- This is a source-level hotfix. Runtime behavior on a real Android device is not yet verified.

EXPRESSIVE UI UPDATE (version code 17)
- The Switch page shows static themes immediately after port controls, followed by dynamic themes and settings. Expand the full theme list when needed.
- Native sliders use a thick rounded track and a vertical handle. Light/dark and accent preferences are preserved.
- SSH timeout/refused/authentication errors are distinguished. Check the actual device address; the app never automatically changes saved IPs. An outside-subnet warning is informational, since routed VLANs may be valid. Verify port 22, SSH service, and management VLAN/firewall access.
- Manufacturer images are downloaded from the URLs in app/official-photos.json by the Gradle build, resized with their original alpha preserved, and packaged into the APK. No AI-generated product images are included. Unknown models or unavailable images use plain category icons. Combined model profiles show a representative manufacturer image. Offline Gradle builds skip fetching; you can also pass -PskipOfficialPhotos. The source archive does not contain the downloaded CDN photos. Image URLs and exact transparency may change. Check Ubiquiti's terms before distributing manufacturer artwork publicly.
- The original SSH authentication, known_hosts, and hardware capability checks remain enabled.

THEME LIBRARY UPDATE (versionCode 19)
New static GTA VI palette (peach, pink, violet, blue, cyan). My themes supports saving up to 100 named static port layouts, preview, export, import and confirmed deletion/replacement. Exported UTF-8 .extraunifi.json uses format extraUniFi.theme, version 1, rj45Ports, opticalPorts and ordered ports with RGB hex and brightness 0–100. Files do not contain passwords or commands. Import is limited to 64 KiB; imported themes must match the configured layout before loading and must be applied explicitly. Animation settings are not included. Example-Themes includes a ready-to-import 18-port theme.
Access point model list expanded to legacy UAP and AC families, Wi-Fi 5/6/7. Original profile indices preserved. New model photos fall back to a plain category icon where no official asset is available. LED support is conditional on firmware and discovered interfaces; legacy UAP/LR/Outdoor profiles show green and amber, with amber requiring an explicitly detected LED channel. Some very old SSH servers may be incompatible with modern Android SSH algorithms. No universal hardware compatibility is claimed.
