# PLAN: worse_query → PhoneOsmotr module (updated 01.12.2026)

Legend: 👤 = you, 🤖 = me.
**Scenario: FREE Apple ID + Mac. Cost: $0.**
(Paid account $99/year is an optional later upgrade: 1-year signature instead
of 7 days.)

## STAGE A. Preparation (👤, ~10 min)
1. On the Mac: make sure Xcode is installed (or install from the App Store).
2. Your (free) Apple ID login/password — it becomes a "Personal Team" in Xcode.
3. Pick the fork's bundle id, e.g. `zz.osmotr.query`.
   The App Group is tied to it: `group.zz.osmotr.query`
   (free accounts reliably accept groups tied to the bundle id; arbitrary
   names may be rejected).

## STAGE B. I prepare the fork IN ADVANCE (🤖, before the Mac session, no Mac needed)
4. Source changes in PhoneTools\worse_query-main:
   - app rename (osmotr_query), bundle id `zz.osmotr.query`;
   - App Group in ONE constant `group.zz.osmotr.query` (entitlements + code);
   - a "Dump" button: pathleak → match bundle ids (xattr) → copy selected
     containers into the app's OWN Documents/dumps/<bundle_id>/ + JSON manifest;
   - an iOS version gate (26.0–26.7.2 / 27.2) that refuses cleanly otherwise;
   - compile risk minimized (small, clean Swift/ObjC changes).
5. One-page Mac-session instruction — inside the fork folder.
6. I hand you the ready folder (USB/archive). Compile errors fixed remotely.

## STAGE C. Mac session (👤, 2–3 hours, ONCE)
7. Xcode → Settings → Accounts → sign in with the Apple ID (a Personal Team
   appears).
8. Open the fork project → target → Signing & Capabilities →
   Team = your Personal Team → "Automatically manage signing" ON.
   If the App Group `group.zz.osmotr.query` is rejected — send me the error
   text, I change the group name, we rebuild (the only likely snag).
9. TEST iPhone by cable → enable Developer Mode on the phone (Settings →
   Privacy & Security) → "Trust" the certificate in Xcode.
10. Product → Run — the app is on the phone. Verify a Dump of a couple of
    containers (data appears in Documents/dumps/).
11. Take the built app: in Xcode right-click the product → Show in Finder
    (DerivedData) → zip the .app as Payload/<app>.app → this is our
    .ipa container (unsigned).
12. Copy to a USB stick: the fork folder + Payload + note the build date.
    AFTER THIS THE MAC IS ONLY NEEDED TO REINSTALL EVERY 7 DAYS.

## STAGE D. Integration (🤖, Windows, one pass)
13. Signing/install on Windows (two routes):
    a) preferred: Sideloadly (free Apple ID) → signs the unsigned Payload
       container for 7 days and installs it on the phone;
    b) if Sideloadly won't handle the App Group — install straight from
       Xcode during a Mac session (Run), reinstall weekly.
14. .ipa/instructions → PhoneOsmotr_v1\exploit_ios\.
15. A checkbox on the iPhone tab "🔓 worse_query — test devices only"
    (modeled on the Android module): iOS version gate, double confirmation,
    operator prompts (open the app → Dump), afcclient pull of
    Documents/dumps → examination folder, SHA-256, cleanup (app uninstall),
    everything into the report.
16. Update README_PHONEOSMOTR.txt + the "Alohida qaydlar" procedure.

## STAGE E. Live testing (👤+🤖)
17. Test phone: Telegram dump → afcclient pull → verify → hashes → report.
18. Upgrade option: once proven, the $99 paid account gives a 1-year
    signature and freedom in the group name.

## Checkpoints / risks
- ✅ App Group on a free account: supported (widgets are built on exactly
  this). Only the group NAME is a risk → fallback `group.<bundleid>`.
- ⏳ Free signature = 7 days, max 3 sideloaded apps per device, 10 App IDs
  per week — enough for the "install-dump-remove" mode.
- ⚠ Sideloadly may choke on the App Group when re-signing → fallback: Xcode Run.
- ❌ iOS outside 26.0–26.7.2/27.2 → the gate refuses cleanly.
- ⚠ Compile error on the Mac → send me the error text, I fix remotely.
- ⚠ GPLv3 — do not distribute the fork outside without its sources.
- ⚠ Installation/Developer Mode = modifying the phone: test devices only,
  with the customer's consent, recorded in "Alohida qaydlar".
