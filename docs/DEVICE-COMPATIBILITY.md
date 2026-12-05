# Device Compatibility Matrix

## Design principle

Compatibility is based primarily on the phone's operating system, browser, display/touch behavior, and network support—not on its charging connector.

The first version uses a browser-based client over local Wi-Fi. The phone's USB port is not treated as an HDMI video input.

| Device family | Initial connection | Client | Inspection route | Status |
|---|---|---|---|---|
| Samsung Galaxy USB-C | Local Wi-Fi; USB-C for initial ADB inspection | Chrome or compatible browser | Android ADB after owner authorizes USB debugging | First target; not yet tested |
| Other Android USB-C | Local Wi-Fi | Chrome or compatible browser | ADB where supported and authorized | Planned |
| Older Android Micro-USB | Local Wi-Fi; cable/adapter only if needed for inspection | Compatible mobile browser | ADB where supported and authorized | Planned |
| iPhone Lightning | Local Wi-Fi | Safari | Owner-visible iOS settings and supported Apple Devices/Finder workflows; no ADB | Planned |
| iPhone USB-C | Local Wi-Fi | Safari | Owner-visible iOS settings and supported Apple Devices/Finder workflows; no ADB | Planned |

## Capability expectations

| Capability | Android | iPhone |
|---|---|---|
| Browser-based Pi desktop client | Targeted; verify per browser/version | Targeted; verify Safari/version |
| Touch input to Pi | Targeted through client/browser | Targeted through client/browser |
| Dedicated home-screen launch | Browser/device dependent | Add to Home Screen behavior is iOS-version dependent |
| Kiosk-like restriction | Varies; full Android lock-task mode generally requires device-owner/DPC management | Guided Access can restrict use of an app/session, but is not equivalent to unrestricted system kiosk management |
| ADB inspection | Yes, after USB debugging and RSA authorization | No |
| USB file transfer | Device and Android mode dependent | Apple-supported tools and access restrictions apply |
| USB tethering/network | Model/software dependent | Must be separately validated; not baseline |
| Replace phone OS with Raspberry Pi OS | Not part of this project | Not supported |
| Use phone charging port as generic Pi HDMI input | Not assumed | Not assumed |

## Connector notes

- **USB-C:** may carry charging, USB data, or supported alternate modes depending on hardware. Its presence alone does not guarantee video input or a remote-display path.
- **Micro-USB:** may support USB data/OTG on some models, but it is not required for the Wi-Fi client architecture.
- **Lightning:** does not change the browser-first network design. It is not treated as a universal wired video-input connector.

## First supported feature set

The initial Samsung proof of concept targets:

1. Browser access to the Pi-hosted page over local Wi-Fi.
2. Display of the Pi desktop.
3. Touch gestures mapped to pointer/click input.
4. Keyboard input where supported by the browser/client.
5. Manual launch and reliable disconnect/reconnect.

The following remain later milestones: fully managed kiosk deployment, native Android/iOS apps, USB-only transport, separate extended desktop, multiple simultaneous phone clients, and remote wake/power control.


## Browser-version caveat

The noVNC project currently documents Chrome 89 and Safari 15 among the minimum browser versions it is aware of. This means "all old phones" cannot be promised without inspection: an older phone may no longer support a sufficiently recent browser or operating-system update. Phase 1 must record the Samsung browser/OS version, and each iPhone must be checked separately. If a device is below the supported browser baseline, treat it as a compatibility investigation rather than assuming the standard client will work.

Reference: [noVNC upstream browser requirements](https://github.com/novnc/noVNC).
