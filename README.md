# HyperDebloat

> Tested so far on a Redmi 9 Prime (MIUI 12, Android 10), a Redmi Turbo 5 / POCO X8 Pro (HyperOS 3, Android 16) and a POCO X8 Pro Max (HyperOS 3). Reports from other phones are welcome (run with `-DryRun -SaveRaw` and attach `raw_adb_output.txt` and the report CSV to an issue).

A device-aware debloater for Xiaomi, Redmi and POCO phones running HyperOS or MIUI. Windows only, no root, no install.

It reads every package and running process on **your** phone and rates each package from what the phone itself reports about it. Community debloat lists are used only to describe packages and to cross-check the phone's verdict.

| Colour | Rating | Meaning |
|---|---|---|
| 🟢 Green | SAFE | Independent app. Removing it breaks nothing else. |
| 🟡 Yellow | MODERATE | A minor feature may stop working. |
| 🟠 Orange | HIGH | A notable or core feature may stop working. |
| 🔴 Red | UNSAFE | Can stop the phone booting or working properly. |
| ⚪ Grey | FLAGGED | Unknown to every list, contradicts the lists, or the phone gave no data. Never ticked for you; in Custom you can tick it after a warning. |
| 🔵 Blue | APP | Ordinary app (not a system app). Never ticked for you; setup-installed apps are tagged. |

## How to use

1. On the phone: **Settings > About phone**, tap **OS version** 7 times. Then **Settings > Additional settings > Developer options > USB debugging: ON**.
2. Connect the phone to the PC by USB and tap **Allow** on the phone.
3. Open the apps you rely on (file manager, camera, gallery, payment apps), so the scan can see what they use.
4. Put `HyperDebloat.ps1` and `Run-HyperDebloat.bat` in the same folder and double-click `Run-HyperDebloat.bat`.
5. The home window opens. Choose an action:
   - **Recommended** shows every green package, all ticked. Untick anything you want to keep and press **Remove selected**.
   - **Custom** opens the full colour-coded list, with the same packages ticked as in Recommended. Pick a **Category** (Ads & tracking, Google apps, Xiaomi & phone apps...) or type a name to narrow it, tick what you want and press **Remove selected**. Red and grey packages ask for an extra confirmation.
   - **Restore** asks the phone what has been removed or disabled, by this tool or any other (Xiaomi ADB/Fastboot Tools, UAD, plain adb), and puts back what you tick. Removed system apps are reinstalled, disabled apps are re-enabled, and ordinary apps whose file was deleted get their Play Store page opened on the phone.
   - **Rescan phone**, **Open reports folder** and **Quit**.

   Every list has a **< Back** button, and after each action you return to the home window. Progress is shown in the console window behind it.

To see the ratings without changing anything, run `.\Run-HyperDebloat.bat -DryRun` from a terminal in that folder. Add `-SaveRaw` to also save the phone's raw output (`raw_adb_output.txt`), which helps when reporting a wrong rating.

If ADB is missing, the script offers to download Google's platform-tools for you.

## How ratings are decided

### Step 1: what depends on it, according to the phone

| Signal (read over ADB) | Effect |
|---|---|
| Persistent (Android keeps it running) | Red |
| Current default launcher, dialer, SMS app or keyboard | Red |
| Device administrator | Red |
| Provides location services (network/fused location, geocoding, geofencing) | Red |
| Another app is using its services or content providers right now | Orange |
| Active overlay on the Android framework, System UI or Settings | Orange |
| 5 or more other apps hold permissions it defines | Orange |
| 1 to 4 other apps hold permissions it defines | Yellow |
| Installed with the hardware drivers (`vendor` or `odm` partition) | Yellow at least |

No dependency means green. How a package is built (signed with the platform key, privileged, no app icon, running as a system user) is shown in the report for information but does not count against it: on Xiaomi phones nearly every package, junk included, looks like that.

### Step 2: cross-check with the lists

The lists are [UAD-ng](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation), [fadeltd/xiaomi-debloater](https://github.com/fadeltd/xiaomi-debloater) and [ovsky/hyperos-debloater](https://github.com/ovsky/hyperos-debloater), downloaded fresh on every run. If GitHub is unreachable, the last saved copy is used.

- A list rates it higher than the phone does: the rating goes up to the list's rating.
- All three lists say it is junk and nothing red applies: green, or yellow if other apps clearly rely on it or it sits with the hardware drivers.
- The two lists that know it both say safe and nothing is using it right now: one step lower.
- Only one list knows it: never green, because it cannot be cross-checked.
- No list knows it: flagged grey, because nothing says what it does. Recommended never offers it; Custom lets you tick it after a warning.

### Ordinary apps and setup junk

Apps that are not system apps (games like Block Blast and Tile Smash, and anything you installed) are listed in blue. An app installed within 2 hours of the first app on the phone is tagged **Installed during setup**: on Xiaomi phones that is when the preloaded junk arrives. Apps restored from your backup arrive at the same time, so blue apps are never ticked for you; Recommended lists the setup ones so you can tick what you don't want. Ordinary apps are removed completely, so Restore can only open their Play Store page.

Recommended ticks green background components automatically. Green apps with an icon (Gmail, YouTube, Calculator...) are listed but not ticked, because you may use them. YouTube, Chrome, Google Lens, Google Meet, WhatsApp, Instagram, Google Drive and Gmail are never ticked for you, even on phones where they have no icon; tick them yourself to remove them.
Before anything is removed, the confirmation names every ticked app that has an icon on the home screen.

### Categories

Each package also gets a category from its name, its list description, whether it has an app icon and where it is installed. Categories only help you find things; they do not change the rating.

| Category | What it holds |
|---|---|
| Ads & tracking | Ad, telemetry and usage-data services (MSA, Analytics, Daemon, Quick Apps, Facebook stubs) |
| Google apps / Google services | Google apps with an icon / Google background services |
| Xiaomi & phone apps | Other apps with an icon (Notes, Calendar, Scanner, GetApps, Themes...) |
| Xiaomi services | Xiaomi background services |
| Android system | Android background components |
| Themes & overlays | Colour, icon, navigation-bar and resource overlays |
| Hardware & drivers | Chipset, fingerprint and factory test packages, and anything on the `vendor`/`odm` partition |
| Third-party preloads | Preinstalled apps from other companies |

## Limits

- Tested on a Redmi 9 Prime (MIUI 12, Android 10), a Redmi Turbo 5 / POCO X8 Pro (HyperOS 3, Android 16) and a POCO X8 Pro Max (HyperOS 3). Other models have not been tested yet.
- The live-connection check is a snapshot. It only sees apps that are open or running during the scan.
- Green ratings are reliable; yellow and orange are informed warnings, not guarantees. After removing anything beyond green, reboot and test what you rely on.

## Safety

- System apps are removed for your user only and can always be restored. Ordinary apps (blue) are removed completely, so Restore can only open their Play Store page; they are never ticked for you.
- Packages are removed for user 0 only (`pm uninstall -k --user 0`). Nothing is deleted from the system partition, OTA updates keep working, and a factory reset restores everything.
- Restore does not depend on this tool's logs: it reads the phone's own record of removed, disabled and frozen packages, so removals from earlier sessions or other tools can be undone. It checks each app is really back, and if one is not, it says so and offers to open its Play Store page on the phone; your app data is kept.
- After each removal the tool checks the app is really gone; some HyperOS versions answer `Success` and keep the app.
- Some packages are protected by MIUI/HyperOS and refuse removal over USB (`Failure [-1000]`). For these, the tool offers to open the phone's own uninstall screen for them (the same one Settings uses); tap OK on the phone and it checks the app is gone. An app removed that way is removed completely (or only its update, for a system app), so Restore may not bring it back; reinstall it from a store. Anything still refused after that is frozen (see below).
- Every run saves a dated report in `Documents\HyperDebloat\<model>_<build>\`: phone model, HyperOS build, every rating, the phone's evidence, the lists' ratings and the final reasoning. Removals are logged in the same folder.

## Keeping removed apps gone

Without root, no tool can stop Android putting an app back: something on the phone can always reinstall it for your user. HyperDebloat does what the phone allows:

1. **Update removed first.** If a system app runs an update from the Play Store or GetApps (Google TV, for example), the update is removed before the app (`pm uninstall-system-updates`, the same idea as Canta's *Reset to factory version*). Android 11 and newer only; on older versions this command would reset every system app, so it is skipped.
2. **Frozen if the phone will not remove it.** If the phone refuses the removal, keeps the app despite `Success`, or reinstalls it within seconds, the app is frozen instead (`pm suspend`): it stays on the phone with a greyed-out icon, cannot open, and its notifications are hidden. Other debloaters disable apps here, but HyperOS refuses that for every system app over USB (`Cannot disable system packages`) and refuses hiding too, so suspend is the only option left.
3. **Removed again if it comes back, frozen if it comes back twice.** Every scan checks the apps you removed. The first time one returns, it is removed again. If it returns a second time, removing clearly does not stick, so it is frozen in place: whatever keeps reinstalling it then has nothing left to do. You see a notice listing what was done, and the phone's log from that moment is saved as `came_back_<date>.txt` in the reports folder.

Frozen apps are left out of the scan list; Restore unfreezes them. If you want an app back that you removed, use Restore (not the Play Store), so the tool knows to leave it alone. Turning off auto-update in the Play Store for apps you remove also helps.

## Credits

Made by **kayyesr**, perfected by **Claude** (Anthropic, Claude Opus 5.5).

Package descriptions and cross-check data come from the [UAD-ng](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation), [fadeltd/xiaomi-debloater](https://github.com/fadeltd/xiaomi-debloater) and [ovsky/hyperos-debloater](https://github.com/ovsky/hyperos-debloater) projects and their contributors. The lists are downloaded at run time and are not included in this repository.

## Licence

MIT - see [LICENSE](LICENSE). Use at your own risk: removing system packages can break features, and in the worst case may need a factory reset.
