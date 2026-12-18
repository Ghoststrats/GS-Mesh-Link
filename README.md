# GS Mesh Link v1.2

![GS Mesh Link V1 desktop workspace in demo mode](./gs-mesh-link-v1.png)

GS Mesh Link is a local-first desktop app for **Meshtastic, MeshCore, and Reticulum**. It brings messages, connection status, and last-reported radio positions into one workspace. You can keep more than one network connected at the same time, but they stay separate: a message on one network is **not** automatically repeated on another.

**v1.2 is the current desktop release.** Start with USB for radios and Local Wi-Fi / Ethernet for Reticulum. You can try **See Demo** without connecting any hardware.

## What's new in v1.2

- **Meshtastic direct replies:** Open **DMs** and click **Reply** on an incoming Meshtastic DM. The reply uses the original sender, original channel, and same radio. If Mesh Link can't resolve that route, the send stops; it never falls back to broadcast. A radio submission is not a delivery receipt.
- **Easier RNode setup on Windows:** Choose a paired Bluetooth LE device instead of typing its name or MAC. Manual entry is still available. Copy MHz and kHz from Sideband into the radio profile converter, review the settings, and confirm before connecting. RNode operation is still experimental.
- **Four optional Comms Desk backdrops:** Signal Fade, Violet Server Room, Deep Water, and Dusk Contours. Choose one in **Appearance → Chat backdrop**. The default remains Mountain Ghost and existing selections are preserved.
- **Windows and Linux x64 packages:** The Windows direct-reply workflow worked on real radios in testing. Both Linux packages passed a launch and offline asset check; physical Linux radio and the new Windows RNode picker still need hardware verification.

## Download and install

Get the files from the [official v1.2 GitHub release](https://github.com/Ghoststrats/GS-Mesh-Link/releases/tag/v1.2). All v1.2 desktop downloads are **x64**, not ARM.

| Platform | Pick this file | How to start |
| --- | --- | --- |
| Windows 10/11 | `GS-Mesh-Link-v1.2-Windows-x64-Setup.exe` | Installs the app and adds Windows shortcuts. |
| Windows, no install | `GS-Mesh-Link-v1.2-Windows-x64-Portable.exe` | Run it from your download folder. Close any other Mesh Link copy first. |
| Debian / Ubuntu | `GS-Mesh-Link-v1.2-Linux-amd64.deb` | Open it in your software installer, or run `sudo apt install ./GS-Mesh-Link-v1.2-Linux-amd64.deb` from the download folder. Launch **GS Mesh Link** from the app menu. Debian packaging was checked; Ubuntu was not directly tested. |
| Other x64 desktop Linux | `GS-Mesh-Link-v1.2-Linux-x64.tar.gz` | Extract it and run `./gs-mesh-link` inside the extracted folder. No installer or administrator access is required. |

The app opens in a dedicated window using a compatible browser. On Linux, use a Chromium-based browser such as Chromium, Chrome, Edge, or Brave. A browser account isn't required. The Windows EXEs are unsigned. Use the official release and compare the download against its platform's SHA-256 file before running it. Don't ignore an unexpected security warning or use a copy from an unknown mirror.

- **Windows:** Use `Get-FileHash -Algorithm SHA256 .\YOUR-DOWNLOAD.exe` in PowerShell and compare it with the entry for that file.
- **Linux:** Use `sha256sum YOUR-DOWNLOAD` and compare it with the matching entry in the Linux checksum file.

### Do I need Python?

**Windows:** No separate Python install is needed. The installer and portable EXE include their own Reticulum runtime; they do not change system Python or require a first-run package download.

**Linux:** Meshtastic, MeshCore, and the main workspace don't need Python. Reticulum is optional and needs a one-time setup. Install Python 3 with venv support (on Debian/Ubuntu: `sudo apt install python3-venv`). Then, with internet access, run `gs-mesh-link-setup-reticulum` for the installed package or `./setup-reticulum.sh` for the extracted portable build. This downloads dependencies into a user-only environment. Local messaging can work without internet once setup is complete.

## Connect a radio

1. Plug your radio in with a **USB data cable**. Close other apps or browser tabs that are using that radio.
2. For **Meshtastic**, click **Connect Meshtastic**. For **MeshCore**, click **Connect MeshCore** and use a compatible **Companion** device.
3. Pick the matching serial port. On Windows this is a `COM` port; on Linux it's typically `/dev/ttyACM0` or `/dev/ttyUSB0`. If you're unsure, note the list, unplug the radio, and see which port returns when you plug it back in.
4. Confirm the **protocol's status inside Mesh Link**. A Windows Bluetooth pairing or a generic connected banner doesn't mean the app has a working radio session.
5. Send one short test on the intended channel or to the intended peer, and verify it on a second device.

Where the app offers Bluetooth, select your exact device in the picker. Bluetooth is experimental. The Meshtastic connection status is shared between the header and Comms. After an eligible Bluetooth drop the app makes a limited number of attempts to reconnect to the same radio. It never automatically resends your messages, and messages missed during the gap may not be recovered. If it stays disconnected, reconnect manually or try USB. MeshCore and Reticulum connections are independent.

## Connect Reticulum

### Local Wi-Fi / Ethernet (default)

1. Put both devices on the same **trusted, non-guest local network**. No RNode or public internet gateway is needed.
2. In Mesh Link, open **Reticulum → Local Wi-Fi / Ethernet** and start the local connection. On the other device, enable local-network connectivity in a compatible client such as **Sideband**.
3. Use **Announce** in both apps, then refresh peers if needed. An announcement helps reachable peers discover your identity; it does not send a chat message. If the app is still computing an anti-spam stamp, allow it time to finish.
4. Choose **Reticulum** under **Send via**, pick the peer by name, and send a short text. Confirm it arrives in the other app, then send a reply back.

### Direct LAN (fallback)

If automatic discovery doesn't work, start the **Direct LAN** listener in Mesh Link. On the other client, use the exact local TCP host and port shown by Mesh Link. In Sideband, apply the TCP settings, restart its Reticulum services if prompted, then announce again. A TCP connection or a cached announcement is not proof that messages are getting through; test in both directions. **Do not port-forward the listener or expose it to the public internet.**

### RNode Radio Beta (optional)

Reticulum over an RNode is separate from local networking and remains experimental. On Windows, pair your RNode in Windows Bluetooth settings, then use **Radio Beta → Bluetooth RNode** to select it. Use **Open radio profile** to copy the values from Sideband or enter your verified settings. The list is the Windows paired BLE inventory; it may show devices that aren't RNodes. On Linux, use manual Bluetooth entry where supported or start with USB. GS Mesh Link does not flash your radio or automatically select an RF profile. Compatible peers need matching radio parameters. There is no universal U.S. or worldwide preset. If you're not sure whether a profile is authorized, leave Radio Beta off and use the local network option.

## Chat, broadcasts, and map

- **Send and reply:** The feed labels which network carried each message. Before you send, check **Send via** and the destination. On an incoming Meshtastic DM, **Reply** targets the original sender. On a Reticulum incoming message, **Reply** tries to use a verified return route without displaying the long sender address by default. If no route can be verified, don't assume the reply went out.
- **Delivery status:** Reticulum shows **Pending**, **Delivered**, **Failed**, or **Unconfirmed**. **Delivered** means the app received a protocol receipt, not that the person read it. **Unconfirmed** means the app couldn't verify what happened. For radio traffic, app submission alone doesn't prove another radio received it.
- **OmniLink Broadcast:** This is an explicit public send, not a bridge. After you confirm, it submits one copy to each selected public Meshtastic or MeshCore radio channel, with one channel per radio. Reticulum is skipped; it uses direct LXMF in this build. There is no automatic forwarding or retry. Don't put private information on public channels.
- **Offline map:** Green pins are Meshtastic; blue pins are MeshCore. A pin is the **last position reported by the node**, not live tracking. Dim pins are last known, not a fresh fix. A node without reported coordinates won't appear as a pin. Reticulum chats don't create map pins.
- **Appearance:** The workspace background and chat backdrop can be changed independently. The GhostStrats startup video plays silently and opens into the app. You can turn it off or replay it in Appearance.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| No radio or serial port | Try a USB data cable, another USB port, and close other clients. Select the right protocol for the radio's installed firmware. |
| Linux says permission denied | Check the actual port's group with `ls -l /dev/ttyACM0` (substitute your port). If it's owned by `dialout`, run `sudo usermod -aG dialout "$USER"` and sign out and back in. Other distributions may use a different group. Do not run Mesh Link itself as root. |
| Bluetooth is paired but Comms says disconnected | Trust the in-app network status. Wait for its reconnect attempt, reconnect manually if needed, then compare against USB using the same radio. |
| Reticulum can't find a peer | Confirm both clients are on the same LAN, check local connectivity is enabled, and make a fresh announcement on both. Guest networks or client isolation can block local discovery or traffic. Try Direct LAN on a trusted network instead of lowering firewall protections. |
| No reply or delivery receipt | Check the selected peer and route. Try one new short message each way. A stale announcement, a connected indicator, or a submitted message is not proof of delivery. |
| Node listed but no pin | Request or wait for a fresh position report from that radio. Connection status and a GPS fix are separate. |

## FCC and radio-use disclaimer

**GS Mesh Link is software. It does not certify a transmitter, grant a license, or decide whether a radio setting is legal.** Before transmitting, verify your exact radio or module, antenna, firmware, configuration, and region against the manufacturer's instructions and applicable rules. A menu preset, a channel name, or seeing “915 MHz” doesn't establish compliance.

- **United States:** For equipment operated under FCC Part 15, check the equipment authorization, including any installation, antenna, power, and RF exposure conditions that apply to your device. A frequency being within the 902–928 MHz band doesn't mean every radio, antenna, power level, bandwidth, or operating mode is allowed. Part 15 devices must not cause harmful interference and must accept interference received. If the FCC directs you to stop because of harmful interference, stop until the issue is corrected.
- **Amateur radio:** If you operate under amateur rules instead, use the appropriate license and follow the requirements for the band, identification, permitted traffic, and restrictions on messages encoded to obscure their meaning. Don't assume a mesh firmware's encryption settings are allowed for amateur operation.
- **Outside the United States:** Follow your local regulator's rules for equipment and spectrum use. Frequencies, power, antenna limits, permitted modes, and duty-cycle limits can differ. Don't copy settings from another country without checking.

Official references: [FCC equipment authorization search](https://apps.fcc.gov/oetcf/eas/reports/GenericSearch.cfm), [47 CFR § 15.5 (Part 15 conditions)](https://www.ecfr.gov/current/title-47/section-15.5), [§ 15.203 (antennas)](https://www.ecfr.gov/current/title-47/section-15.203), [§ 15.247 (certain spread-spectrum and digitally modulated devices)](https://www.ecfr.gov/current/title-47/section-15.247), and [§ 97.113 (amateur prohibited transmissions)](https://www.ecfr.gov/current/title-47/section-97.113). This is general information, not a determination for your equipment or legal advice.

## Privacy and limits

- Local-first does not mean anonymous. Treat public radio traffic, node names, announcements, and shared positions as information other people may see. Review any exports, screenshots, or logs before sharing. Remove private messages, node IDs, addresses, locations, and identity keys.
- Settings and Reticulum data are stored locally. On Windows, the portable EXE also uses `%LOCALAPPDATA%\GS Mesh`. On Linux, settings normally live in `~/.config/gs-mesh-link` or under `$XDG_CONFIG_HOME`. Back up your Reticulum identity privately, not in an issue report.
- The Windows Bluetooth reconnect patch passed simulated tests. Physical Windows reconnect and physical Linux radio tests are not yet verified. Reticulum image and prerecorded audio controls are experimental; v1.2 does not include live calls or in-app voice recording.
- **Not for emergency or life-safety reliance.** Delivery and range are not guaranteed. Use an established emergency communications method where available.

## Source, notices, and bug reports

Use the **matching v1.2 Source ZIP** on the [v1.2 release page](https://github.com/Ghoststrats/GS-Mesh-Link/releases/tag/v1.2), not GitHub's automatically generated source archives. The Windows archive includes the Windows build instructions and bundled runtime materials; use the Linux source for Linux builds. See the included build guides, third-party notices, and map attributions.

For a useful [issue report](https://github.com/Ghoststrats/GS-Mesh-Link/issues), include the app version, OS, radio model and firmware, USB or Bluetooth, what you expected, and the exact error with private information removed. If the problem is reconnect or delivery, say what a second device actually received.

