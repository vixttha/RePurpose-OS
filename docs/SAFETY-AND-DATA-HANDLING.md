# Safety and Data Handling Policy

This repository is public. Device inspection evidence must be sanitized before it is committed.

## 1. Owner control

The phone belongs to the owner. Codex may inspect only after the owner physically connects/unlocks the device and authorizes the relevant connection.

The owner must separately approve destructive actions. A general request to prepare the project or inspect a phone is not permission to erase it.

## 2. Phase 1 is read-only

Allowed after owner authorization:

- Read basic Android build/model properties.
- Read display size/density.
- Read basic battery diagnostics.
- Confirm ADB connection state.
- Record non-sensitive compatibility observations.

Not allowed:

- Read personal files, photos, messages, contacts, call history, browser history, app content, or account data.
- Copy files off the phone.
- Install, uninstall, disable, or update applications.
- Change device settings.
- Reset, root, unlock, flash, or otherwise modify the device.

Do not store ADB serials, IMEI/MEID, phone numbers, Wi-Fi identifiers, account names, or other unique identifiers in GitHub.

## 3. Phase 2 is destructive

Before a factory reset, the owner must confirm:

- Required data is backed up or may be permanently lost.
- Google/Samsung or Apple account credentials are available as required.
- FRP or Activation Lock will not prevent legitimate setup.
- SIM/eSIM and removable storage choices are understood.
- The correct physical device has been identified.

The reset is performed through the supported Settings workflow by the owner. Codex must not automate destructive reset commands.

A clean device still needs its native operating system. Do not remove Android/iOS, essential system applications, drivers, boot components, or security services.

## 4. Account and lock protections

Never bypass or attempt to defeat:

- Google Factory Reset Protection.
- Apple Activation Lock / Find My.
- Device passcodes or biometrics.
- Mobile-device-management enrollment.
- Carrier locks or ownership controls.

If a legitimate account or ownership check blocks setup, stop and ask the owner to resolve it through the official account/device process.

## 5. Remote desktop security

- Use a trusted local network for initial testing.
- Require authentication for remote desktop sessions.
- Do not use blank/default passwords.
- Do not expose VNC, websockify, or the client service to the public internet.
- Do not create router port-forwarding rules.
- Keep credentials and pairing tokens out of Git.
- Provide a visible disconnect action.
- Test that an unpaired device cannot control the Pi.

## 6. Evidence and logs

- Commit only sanitized technical summaries.
- Do not commit raw ADB dumps without reviewing them for identifiers and personal data.
- Do not capture screenshots containing notifications, account details, messages, or personal content.
- Keep local logs minimal and avoid recording screen contents, clipboard data, typed text, or personal phone activity.

## 7. Recovery

The prepared phone must remain recoverable:

- The user can exit the client and return to Android/iOS.
- The phone can reconnect after Wi-Fi interruption.
- No bootloader or firmware modification is required for the first proof of concept.
- The owner retains the ability to factory-reset through the official vendor process if needed.


## Official vendor references

- [Samsung: factory reset a Galaxy phone or tablet](https://www.samsung.com/us/support/answer/ANS10002030/) — backup, reset flow, account requirements, and Google Factory Reset Protection.
- [Apple: erase iPhone](https://support.apple.com/guide/iphone/erase-iphone/iph7a2a9399b/ios) — backup, Erase All Content and Settings, account authentication, and eSIM choice.
- [Android Debug Bridge](https://developer.android.com/tools/adb) — USB debugging authorization.
