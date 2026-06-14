# Raspberry-PI-Bullseye-VNC-Viewer-Setup
Raspberry PI (Bullseye) VNC Viewer Setup
# Raspberry Pi VNC Setup Guide (Bullseye)
**Remote desktop access on your local network using RealVNC**

---

## Prerequisites

- Raspberry Pi running Raspberry Pi OS Bullseye
- Pi connected to your home network via Ethernet or WiFi
- Another device (laptop, desktop, phone) on the same network
- Basic familiarity with the terminal

---

## Step 1 — Update the Pi

Before anything else, make sure the Pi is fully up to date:

```bash
sudo apt update && sudo apt full-upgrade -y
```

---

## Step 2 — Enable VNC on the Pi

RealVNC Server is built into Raspberry Pi OS Bullseye — you just need to enable it.

```bash
sudo raspi-config
```

Navigate using arrow keys:

```
Interface Options → VNC → Enable → Finish
```

VNC Server starts immediately and will start automatically on every boot.

---

## Step 3 — Set a Headless Resolution (if no monitor is connected)

If your Pi runs without a monitor plugged in, VNC may show a tiny or blank screen by default. Fix this by setting a fallback resolution:

```bash
sudo raspi-config
```

Navigate to:

```
Display Options → VNC Resolution → Select your preferred resolution (e.g. 1920x1080)
```

Then reboot:

```bash
sudo reboot
```

---

## Step 4 — Find the Pi's IP Address

After rebooting, find the Pi's local IP address:

```bash
hostname -I
```

Note the IP address shown (e.g. `192.168.1.100`). You will need this to connect.

**Tip:** Consider setting a static IP for your Pi so the address never changes. You can do this via a DHCP reservation in your router's admin page — find the Pi's MAC address with `ip link show`, then bind it to a fixed IP in your router's DHCP settings.

---

## Step 5 — Install RealVNC Viewer on Your Other Device

Download RealVNC Viewer on the device you want to connect from:

- **Windows / macOS:** https://www.realvnc.com/en/connect/download/viewer/
- **iOS / Android:** Search "VNC Viewer" in the App Store or Google Play
- **Linux (Arch/CachyOS):**
  ```bash
  paru -S realvnc-vnc-viewer
  ```

**Important:** When RealVNC Viewer prompts you to sign in, skip it. You do not need a RealVNC account for local network connections.

---

## Step 6 — Connect to the Pi

1. Open RealVNC Viewer
2. In the address bar at the top, enter your Pi's IP address (e.g. `192.168.1.100`) or hostname (`raspberrypi.local`)
3. Press Enter
4. When prompted for credentials, enter your Pi's username and password (default username is `pi` or the one you set during setup)
5. Click OK — the Pi's desktop will appear

---

## Step 7 — Adjust Scaling (Optional)

If the Pi's desktop appears larger than your viewer window and you have to scroll around, enable scaling:

In RealVNC Viewer while connected, move your mouse to the top-center of the window to reveal the toolbar and select the scaling/fit-to-window option.

Alternatively right-click the connection entry and go to:

```
Properties → Options → Scaling → Scale to fit window
```

---

## Troubleshooting

**"Connection refused" error:**
- Confirm VNC is enabled: run `sudo raspi-config` and check Interface Options → VNC is set to Enabled
- Check VNC Server is running: `sudo systemctl status vncserver-x11-serviced`
- Restart VNC Server: `sudo systemctl restart vncserver-x11-serviced`

**Blank or tiny screen:**
- No monitor is connected and no resolution was set — follow Step 3 to set a headless resolution

**Can't find the Pi on the network:**
- Run `hostname -I` on the Pi to confirm its current IP
- Try connecting to `raspberrypi.local` instead of the IP address
- Make sure both devices are on the same WiFi/network

**Wrong credentials:**
- Use the Pi's system username and password, not a RealVNC account password

**Third-party VNC viewers (TigerVNC, Remmina) fail to connect:**
- RealVNC Server uses its own authentication by default that third-party viewers can't handle
- Stick with RealVNC Viewer, or reconfigure the Pi's VNC server to use standard VNC password authentication via `sudo raspi-config` → Interface Options → VNC → Authentication

---

## Privacy Notes

- On a local network, VNC traffic goes directly between your devices — it never touches RealVNC's servers
- Skipping the RealVNC sign-in ensures no external service is involved
- Without port forwarding on your router, the Pi is not accessible from outside your home network

---

## Quick Reference

| Task | Command |
|------|---------|
| Enable VNC | `sudo raspi-config` → Interface Options → VNC |
| Find Pi's IP | `hostname -I` |
| Restart VNC Server | `sudo systemctl restart vncserver-x11-serviced` |
| Check VNC status | `sudo systemctl status vncserver-x11-serviced` |
| Set headless resolution | `sudo raspi-config` → Display Options → VNC Resolution |
