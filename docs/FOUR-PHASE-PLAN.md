# Four-Phase Delivery Plan

## Scope

Prepare one existing Samsung Galaxy phone with a USB-C charging/data port to act as a touchscreen client for a Raspberry Pi. Design the workflow so it can later be repeated for Apple iPhones (Lightning and USB-C) and other Android devices.

The phone is not being converted into a Raspberry Pi computer. It retains its native operating system and becomes a display/input terminal for the Pi.

## Phase 1 — Codex inspects the Samsung

**Purpose:** Identify the exact device and its capabilities before making changes.

### Owner setup

1. Connect the Samsung to the Windows PC using a known data-capable USB-C cable.
2. If needed, install Google's official [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools).
3. On the Samsung, enable Developer Options and USB debugging only when ready to authorize the PC.
4. Unlock the phone and approve the Android debugging authorization prompt for this PC.

### Read-only inspection

Codex may collect only the minimum technical inventory needed:

- Manufacturer and model.
- Android release and SDK level.
- Build fingerprint/version (do not publish unique identifiers).
- Screen resolution and density.
- Battery state/health information available through standard diagnostics.
- Browser availability/version where visible.
- USB connection/ADB availability.
- Wi-Fi capability and general connectivity observations.

Possible read-only ADB checks include:

```powershell
adb devices -l
adb shell getprop ro.product.manufacturer
adb shell getprop ro.product.model
adb shell getprop ro.build.version.release
adb shell getprop ro.build.version.sdk
adb shell wm size
adb shell wm density
adb shell dumpsys battery
```

These commands are examples for inspection, not a command bundle to run blindly. Verify the connected device is the intended Samsung first. Redact the ADB serial and any unique identifiers from reports.

### Phase 1 prohibited actions

- No factory reset.
- No uninstalling packages.
- No app-data inspection or personal file browsing.
- No copying photos, messages, contacts, or documents.
- No account changes.
- No root, bootloader unlock, firmware flash, or recovery operation.
- No persistent settings changes.
- No writing device identifiers or personal information into this public repository.

### Deliverable and gate

Produce a sanitized Samsung Device Inspection Report with model, Android version, screen dimensions, connection result, likely client route, known limitations, and unresolved questions.

**Phase 1 is complete only after the owner reviews the report.**

---

## Phase 2 — Clean the phone

**Purpose:** Remove the previous owner's personal data and prepare a clean, dedicated Android installation.

### Required pre-reset checks

- Owner confirms that all wanted photos, files, messages, authenticator access, and other data are backed up or intentionally disposable.
- Owner confirms access to the Google account and Samsung account previously used on the phone.
- Check Google Factory Reset Protection (FRP) and Samsung account requirements before reset.
- Decide whether any SIM/eSIM or microSD card should be retained, removed, or separately erased.
- Confirm the phone is not subject to an employer/school management lock or other ownership restriction.
- Charge the phone sufficiently and keep it connected to reliable power.

### Reset method

Use the Samsung-supported factory data reset flow from the phone's Settings app. Menu names vary by model/software; Samsung's general route is:

`Settings → General management → Reset → Factory data reset`

Review the erase summary and complete the final confirmation on the phone.

A factory reset removes personal data, downloaded applications, and settings while retaining Android and essential system software. It is not a request to delete Android or uninstall system components.

### Apple equivalent (future device track)

For an iPhone, the equivalent is Apple's **Erase All Content and Settings** process. The owner must understand Apple Account/Find My requirements and decide what to do with any eSIM. iPhones do not use ADB.

### Phase 2 prohibited actions

- Codex must not initiate a reset through ADB, recovery, or shell.
- Do not bypass FRP, Activation Lock, passcodes, or account verification.
- Do not remove system packages or disable essential Android services.
- Do not erase an eSIM or removable storage without a separate explicit decision.

### Deliverable and gate

A clean phone at its initial Android setup screen, with the owner able to complete setup legitimately.

**The reset is destructive and requires a separate, explicit owner confirmation after the pre-reset checklist is complete.**

---

## Phase 3 — Prepare it for V-Pi-Lab

**Purpose:** Configure the cleaned Samsung as a dedicated, recoverable Raspberry Pi client.

### Preparation goals

- Complete Android setup without restoring unnecessary personal apps/data.
- Connect to a trusted local Wi-Fi network.
- Use a supported mobile browser for the first client.
- Add the Pi client page to the home screen if supported.
- Configure display orientation, brightness, and screen timeout for practical use.
- Keep the phone awake while connected to power where the device supports a safe setting.
- Provide a clear way to exit the client and return to normal Android.
- Record battery, heat, touch, scaling, and reconnect behavior.

### First client technology

Evaluate noVNC as the first browser-based remote-desktop client. It supports mobile browsers on iOS and Android and touch gestures, but the Pi must provide a compatible VNC server and WebSocket service.

Do not install the host server on the phone. The Pi is the host; the Samsung is the browser client.

### Phase 3 deliverable and gate

A prepared Samsung that can open a local placeholder/client page and report its screen/touch characteristics. No connection to the Pi is considered complete until Phase 4 passes.

---

## Phase 4 — Connect Samsung to Pi

**Purpose:** Demonstrate the first real Samsung-to-Raspberry-Pi session.

### Connection sequence

1. Prepare the Pi host in V-Pi-Lab, including its desktop session and selected VNC/WebSocket services.
2. Connect the Pi and Samsung to the same trusted local network.
3. Open the Pi-hosted client URL on the Samsung.
4. Authenticate and start the remote session.
5. Verify desktop rendering, scaling, orientation, touch gestures, pointer movement, clicks, scrolling, and keyboard input if supported.
6. Test disconnect/reconnect and recovery after Wi-Fi interruption.
7. Measure responsiveness, battery drain, and heat during a sustained session.
8. Confirm that no remote-desktop service is publicly exposed.

### Acceptance criteria

- Samsung can display the Pi desktop.
- Samsung touchscreen input controls the Pi session.
- The connection is stable enough for a practical demonstration.
- The user can disconnect and return to Android.
- Authentication is required.
- No personal phone data is required for normal operation.
- The result is reproducible from documented steps.

### Phase 4 deliverable

A tested Samsung-to-Pi proof of concept, evidence report, setup instructions, known limitations, and a list of changes needed before supporting the next phone.

---

## Apple and other-phone expansion

After the Samsung path is demonstrated, repeat the same four-phase structure for an iPhone:

- **Apple Phase 1:** identify model, iOS version, screen dimensions, Safari behavior, Wi-Fi capability, and activation/account status using owner-visible settings and supported Apple tools. No ADB.
- **Apple Phase 2:** owner-approved Erase All Content and Settings after backup and Apple Account/Find My/eSIM checks.
- **Apple Phase 3:** prepare Safari as a dedicated web client; evaluate Add to Home Screen and Guided Access where appropriate.
- **Apple Phase 4:** connect to the same Pi host and validate screen/touch behavior in Safari.

The same network/browser architecture should make Lightning versus USB-C largely irrelevant to the first version. This is a design target, not a claim that every iPhone/browser version has already passed testing.


## Official setup references

- [Android Debug Bridge](https://developer.android.com/tools/adb)
- [Android: run apps on a hardware device](https://developer.android.com/studio/run/device)
- [Samsung: enable Developer Options](https://www.samsung.com/us/support/answer/ANS10003430/)
- [Samsung: factory reset a Galaxy phone or tablet](https://www.samsung.com/us/support/answer/ANS10002030/)
- [Apple: erase iPhone](https://support.apple.com/guide/iphone/erase-iphone/iph7a2a9399b/ios)
- [noVNC: browser support and touch gestures](https://github.com/novnc/noVNC)
