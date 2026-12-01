# MAC SESSION — building osmotr_query (one-page instruction, EN)

Bring with you: the `osmotr_query_fork` folder (USB stick). Test iPhone + cable.

1. Install Xcode (App Store), open it, accept the licence.
2. Xcode → Settings (⌘,) → Accounts → "+" → sign in with your Apple ID
   (the free one is enough). A "Personal Team" will appear.
3. Open `osmotr_query_fork/worse_query.xcodeproj`.
4. In the left panel select the project worse_query → TARGET worse_query →
   the "Signing & Capabilities" tab:
   - ✅ Automatically manage signing
   - Team: select your Personal Team
   - If Xcode complains about the App Group `group.zz.osmotr.query` —
     photograph the error text and send it to the agent (fixed in a minute).
5. Connect the TEST iPhone by cable. On the phone:
   Settings → Privacy & Security → Developer Mode → ON (asks for a restart).
   On the first launch from Xcode press "Trust".
6. At the top of Xcode select your device (your iPhone) and press ▶ (Run).
   The "osmotr_query" app installs and opens.
7. Verification (on the test phone):
   - the screen must show green/orange "iOS version in range"
     (if red "not supported" — the iOS version is outside 26.0–26.7.2/27.2);
   - press "DUMP: все контейнеры приложений → Documents/dumps"
     — discovery starts (a few minutes), then copying;
   - the Log shows lines `[dump] ... bundle_id ... ok: X MB`;
   - at the end: `[dump] ГОТОВО: N контейнеров`.
8. Take the .ipa for future installs from Windows:
   - in Xcode: Product → Build (if not built yet), then in the left navigator
     Products → worse_query.app → Right-click → Show in Finder;
   - in Finder: create a folder `Payload`, put `worse_query.app` inside it,
     zip the Payload folder → rename the zip to `osmotr_query.ipa`
     (this is an unsigned container — we sign it on Windows via Sideloadly);
   - copy `osmotr_query.ipa` + the whole fork folder to the USB stick.
9. Done. The Mac is no longer needed (only to reinstall every 7 days via
   Xcode, if the Sideloadly route fails).

⚠ Test phone only, owner's consent, record the installation in the report.
