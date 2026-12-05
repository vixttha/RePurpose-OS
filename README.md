# Sam-to-Pi

**Sam-to-Pi** is a device-repurposing project that turns supported older smartphones into dedicated input/display terminals for a Raspberry Pi.

The phone keeps its own operating system. We do **not** replace Android or iOS with Raspberry Pi OS. Instead, the Raspberry Pi runs the computer session and the phone acts as its screen and touch interface (or as a touchpad).

## Initial target and long-term compatibility

- **First device:** the owner's Samsung Galaxy with USB-C.
- **Planned compatibility:** other Android phones and Apple iPhones, including Lightning and USB-C models.
- **Raspberry Pi host:** the Raspberry Pi environment developed in [V-Pi-Lab](https://github.com/vixttha/V-Pi-Lab).
- **Setup computer:** Windows PC running Codex CLI and Android Platform Tools for the first Samsung inspection.

The USB connector is not the compatibility foundation. The initial design is **browser + local network**, so a phone's Micro-USB, Lightning, or USB-C charging connector does not determine whether it can act as a client. USB may be used for Android inspection, charging, or separately validated networking, but a charging cable does not make a phone behave like an HDMI monitor.

## Product modes

1. **Phone Screen Mode** — display the Raspberry Pi desktop on the phone and send touchscreen gestures back to the Pi.
2. **Phone Touchpad Mode** — use the phone as a wireless touchpad and pointer controller.
3. **Multi-Phone Mode (later)** — connect more than one phone for separate sessions or controls.
4. **Extended Display Mode (later / research)** — provide a genuinely separate desktop display. This is not the same as mirroring the Pi desktop and is not part of the first proof of concept.

## The four phases

| Phase | Name | Main outcome |
|---|---|---|
| 1 | **Codex inspects the Samsung** | Read-only hardware, Android, display, battery, browser, and connection inventory |
| 2 | **Clean the phone** | Owner-approved factory reset after backup and account/activation-lock checks |
| 3 | **Prepare it for V-Pi-Lab** | Configure the phone as a dedicated, recoverable client for the Pi |
| 4 | **Connect Samsung to Pi** | Demonstrate a secure local connection with desktop display and touch input |

The same four-phase pattern will later be adapted for Apple devices. The Apple inspection and preparation path is different: iPhones do not use Android Debug Bridge (ADB).

See:
- [Four-phase plan](docs/FOUR-PHASE-PLAN.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Device compatibility](docs/DEVICE-COMPATIBILITY.md)
- [Safety and data handling](docs/SAFETY-AND-DATA-HANDLING.md)

## Initial technical direction

The first proof of concept should use a browser-based remote desktop client such as [noVNC](https://github.com/novnc/noVNC). noVNC documents support for modern mobile browsers on iOS and Android and touch gestures for common mouse actions. The Pi will need a VNC server and a WebSocket connection/proxy; the phone opens the client page over the local network.

This is a proposed starting point, not a locked implementation. Phase 1 must identify the Samsung model and Android version before we choose exact setup steps.

## Safety and operating rules

- Inspect first; do not change the phone during Phase 1.
- Never run a factory reset, uninstall apps, change accounts, unlock a bootloader, root, flash firmware, or run destructive ADB commands without a separate explicit owner approval.
- "Clean the phone" means erase personal data through the phone's supported factory-reset flow after backup—not delete Android/iOS or remove essential system components.
- Preserve the ability to exit the dedicated client mode and recover ordinary device operation.
- Do not bypass Google Factory Reset Protection, Apple Activation Lock, passcodes, or account security.
- Keep VNC/remote-desktop services on a trusted local network. Do not expose them to the public internet.
- This repository is public: never commit device serials, IMEI numbers, account details, passwords, Wi-Fi credentials, private screenshots, or personal files.

## Current status

**Planning foundation only.** The repository documents the intended product and safe four-phase workflow. No phone has been inspected, reset, modified, or connected. No Raspberry Pi software has been installed. The first implementation target remains the Samsung USB-C phone.

## Project boundaries

- **Sam-to-Pi:** smartphone inspection, preparation, client compatibility, and phone-to-Pi connection workflow.
- **V-Pi-Lab:** Raspberry Pi-side lab/host environment. Sam-to-Pi may integrate with it, but does not silently modify that repository.
- **Windows + Codex CLI:** development and device-inspection workstation; it is not required to remain connected during normal phone-to-Pi use.
