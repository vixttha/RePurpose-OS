# Sam-to-Pi Architecture

## 1. Core idea

The Raspberry Pi is the computer. The smartphone is a terminal/peripheral.

The phone retains its native Android or iOS operating system and runs a client in its browser (or, only if later justified, a small platform-specific client). The client receives the Pi's display and sends touch/pointer/keyboard input back to the Pi.

This avoids trying to install iOS or Raspberry Pi OS on a phone and avoids depending on the phone's charging connector as a video-input standard.

## 2. Initial architecture: browser-based remote desktop

```text
Samsung / iPhone
  Mobile browser (Chrome / Safari)
       |  local Wi-Fi or validated local network
       |  HTTPS page + WebSocket session
       v
Raspberry Pi host (V-Pi-Lab environment)
  noVNC web client
       |  WebSocket via websockify (or equivalent)
       v
  VNC server
       |
       v
  Raspberry Pi desktop session
```

[noVNC](https://github.com/novnc/noVNC) is a strong first proof-of-concept candidate because its project documentation states that it runs in modern mobile browsers on iOS and Android, supports touch gestures, and requires a VNC server plus WebSocket support (or a WebSocket-to-TCP proxy such as websockify).

The exact VNC server depends on the Raspberry Pi OS version and display stack selected in V-Pi-Lab. Do not select or install one until the host OS/display environment is inspected.

## 3. Transport strategy

### First choice: local Wi-Fi

- The phone and Pi join the same trusted local network.
- The Pi hosts the remote-desktop service.
- The phone opens a local address supplied by the Pi.
- No cloud account or public internet connection is required for the local session.
- A later milestone may let the Pi create its own Wi-Fi access point for standalone use.

### USB: optional, not the baseline

- USB-C is useful for the initial Samsung-to-Windows ADB inspection and charging.
- Samsung Android supports USB file-transfer and USB-tethering modes when the model and software support them; tethering is a possible alternate network path to validate later.
- USB tethering shares a network connection. It is not the same as sending HDMI video into the phone.
- Do not assume Lightning or USB-C phones accept arbitrary wired video input from the Pi.
- Do not buy adapters until a concrete device-specific need is demonstrated.

### Bluetooth

Bluetooth may be useful for accessory pairing or low-bandwidth controls. It is not the first choice for streaming a desktop display.

## 4. Product modes

### Mode A — Phone Screen

- Stream/mirror the Pi's current desktop to the phone.
- Convert phone touch gestures into pointer and click input.
- Support portrait and landscape layouts where practical.
- Provide a visible disconnect/reconnect control.
- Treat this as a remote display of the same desktop, not a physically attached HDMI monitor.

### Mode B — Phone Touchpad

- Display a dedicated touch surface.
- One-finger movement controls the pointer.
- Tap/click and two-finger scroll are supported where the browser/client can reliably interpret them.
- This mode should work without continuously streaming the full desktop.

### Mode C — Multi-Phone (later)

- Allow multiple authorized phones to connect.
- Define whether each phone mirrors the same desktop or receives a separate control/session.
- Enforce per-session authorization and clear disconnect controls.

### Mode D — Extended Display (later research)

An extended display means a separate desktop workspace, not a mirror of the existing Pi desktop. It requires the Pi host to create and manage a separate virtual display/output and a client session for it. This is a later research item; do not claim it is delivered by ordinary VNC mirroring.

## 5. Security model

- Bind remote desktop services to the trusted local network only.
- Require authentication; never ship with an empty/default password.
- Do not configure router port forwarding or public internet exposure.
- Prefer HTTPS/WSS for browser access, especially if the session could cross an untrusted network.
- Show which phone is connected and provide a one-action disconnect.
- Keep pairing secrets out of source control.
- Do not log screen contents, clipboard contents, typed text, or personal phone data.
- Test that an unauthorized device on the network cannot take control.

## 6. Host/client responsibility split

### Sam-to-Pi owns

- Device inspection workflow.
- Safe reset/preparation checklists.
- Android/iOS compatibility notes.
- Browser client launch and pairing experience.
- Phone-side screen/touchpad usability tests.
- Device-specific troubleshooting records with personal identifiers removed.

### V-Pi-Lab owns

- Raspberry Pi host setup and lifecycle.
- Desktop/display session.
- VNC server and WebSocket service configuration.
- Local network/access-point configuration when approved.
- Host-side security, service health, and performance measurements.

Sam-to-Pi should document integration requirements and coordinate with V-Pi-Lab. It must not silently write to or change V-Pi-Lab.

## 7. First proof-of-concept acceptance criteria

The first Samsung-to-Pi proof of concept is successful when:

1. The Samsung can join the same trusted Wi-Fi network as the Pi.
2. The Samsung browser can open the Pi-hosted client page.
3. The Pi desktop is visible and scaled correctly on the Samsung.
4. Touch input can move the pointer and activate controls.
5. Disconnecting and reconnecting does not require resetting either device.
6. The session requires authentication and is not exposed to the public internet.
7. The phone remains usable as a recoverable Android device outside the client session.

Apple compatibility should be tested separately in Safari on an iPhone. The same browser-first architecture is intended to support it, but device/browser-specific behavior must be verified rather than assumed.


## 8. Reference sources

- [noVNC upstream project and browser requirements](https://github.com/novnc/noVNC) — mobile browser support, touch gestures, VNC/WebSocket requirements, and currently documented browser minimums.
- [Android Debug Bridge](https://developer.android.com/tools/adb) — Android's official device-debugging connection and authorization model.
- [Samsung Galaxy USB connection options](https://www.samsung.com/us/support/answer/ANS10002546/) — USB file transfer and USB tethering options; availability varies by model/software.
- [Samsung Developer Options](https://www.samsung.com/us/support/answer/ANS10003430/) — how to enable Android Developer Options on Galaxy devices.
- [Android Lock Task Mode](https://developer.android.com/work/dpc/dedicated-devices/lock-task-mode) — Android's managed kiosk-style mode and its device-policy requirements.
