<h1 align="center">
  <br>
  🖥️ Remote Mac
  <br>
</h1>

<p align="center">
  <strong>Controlling a Mac from Linux has always meant settling for plain VNC.</strong><br>
  Laggy tiles. No sound. Blurry text. A pointer that stops dead at the screen edge.<br>
  <strong>Remote Mac speaks the same protocol as Apple's own Screen Sharing app: HEVC video on your GPU, sound, HDR, clipboard and file drag and drop.</strong>
</p>

<p align="center">
  <a href="https://github.com/lucid-fabrics/remotemac/actions/workflows/ci.yml">
    <img alt="CI" src="https://github.com/lucid-fabrics/remotemac/actions/workflows/ci.yml/badge.svg">
  </a>
  <img alt="Linux" src="https://img.shields.io/badge/Linux-GNOME%20%7C%20KDE%20%7C%20sway%20%7C%20X11-FCC624?logo=linux&logoColor=black">
  <img alt="GTK 4" src="https://img.shields.io/badge/GTK%204-libadwaita-4A86CF?logo=gnome&logoColor=white">
  <img alt="macOS" src="https://img.shields.io/badge/macOS-Screen%20Sharing-111111?logo=apple&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/License-GPLv3-blue">
  <a href="https://ko-fi.com/lucidfabrics">
    <img alt="Support on Ko-fi" src="https://img.shields.io/badge/Support-Ko--fi-FF5E5B?logo=ko-fi&logoColor=white">
  </a>
  <a href="https://buymeacoffee.com/lucidfabrics">
    <img alt="Buy Me a Coffee" src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?logo=buymeacoffee&logoColor=black">
  </a>
</p>

---

## 🧰 Your Mac Deserves Better Than a VNC Viewer

Every Mac ships with a Screen Sharing server that can stream its screen as hardware-encoded HEVC, with sound and HDR. Apple's own app uses all of it. Linux VNC clients get the old fallback path instead: compressed picture tiles, no sound, a password typed every time and a pointer that hits a wall at the screen edge.

Remote Mac is a native GNOME app that talks to that server the way Apple's app does.

**You get:**
- **HEVC video decoded on your GPU** (VA-API on Intel and AMD) and handed to the compositor as a DMA-BUF, with a software decoder and picture tiles as fallbacks
- **Sharp text in color** with HEVC 4:4:4 on GPUs that decode it
- **HDR (PQ)** from a virtual display of the Mac, on an HDR screen under Wayland
- **Sound from the Mac**, with a jitter buffer and a mute key
- **Clipboard both ways** (text and images) and **file transfer** by drag and drop
- **Sign in with your Mac account**, saved in GNOME Keyring or KWallet, plus a list of the Macs found on your network
- **Exclusive mode**: the keyboard (Super, Alt+Tab, everything) goes to the Mac and the pointer is locked to the window, on X11 and Wayland
- **A virtual display at your window size**, so the Mac renders at exactly the resolution you see
- **An optional Mac helper** that gives games and 3D tools real relative mouse motion with no screen edge

### How It Compares

| | Generic VNC client | Remote Mac |
|---|---|---|
| Picture | Compressed tiles | HEVC on the GPU (tiles as fallback) |
| Color | 4:2:0 or less | HEVC 4:4:4 where the GPU supports it |
| HDR | Never | PQ on a virtual display |
| Sound | Never | Yes (AAC-ELD) |
| Clipboard | Text, when it works | Text and images, both ways |
| File transfer | Never | Drag and drop, both ways |
| Mac resolution | Whatever the Mac's screen is | A virtual display at your window size |
| Games and 3D tools | Pointer stops at the edge | Relative mouse through the Mac helper |
| Desktop integration | Varies | GTK 4 and libadwaita, Flatpak |

<p align="center">
  <strong>If this is what you've been missing on Linux, ⭐ star the repo and help other people find it.</strong><br><br>
  <a href="https://ko-fi.com/lucidfabrics">
    <img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support on Ko-fi">
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/sponsors/lucid-fabrics">
    <img src="https://img.shields.io/badge/Sponsor-GitHub-EA4AAA?logo=github&logoColor=white" alt="Sponsor on GitHub">
  </a>
</p>

---

## 🚀 Quick Start

**1. On the Mac**, turn on System Settings > General > Sharing > **Screen Sharing**.

**2. On Linux**, install [Go 1.26.8 or newer](https://go.dev/dl/) and the build dependencies, then build it. Ubuntu 26.04 and Debian 14:

```bash
sudo apt install gcc pkg-config libgtk-4-dev libadwaita-1-dev libgirepository1.0-dev \
  libx11-dev libxfixes-dev libxi-dev libwayland-dev libavcodec-dev libswscale-dev \
  libva-dev libepoxy-dev libpulse-dev
git clone https://github.com/lucid-fabrics/remotemac.git && cd remotemac
go build -o remotemac ./cmd/remotemac
make install-linux        # icon and desktop entry under ~/.local/share
```

**3. Run it:**

```bash
./remotemac                    # the list of saved Macs and Macs on your network
./remotemac you@mac.local      # straight to one Mac
```

Sign in with your account on the Mac. That's it.

> Built solo and maintained in my free time. If it saves you from another VNC session, [a coffee helps](https://ko-fi.com/lucidfabrics) or a [coffee on BMC](https://buymeacoffee.com/lucidfabrics). ☕

### 📦 Flatpak Alternative

Want it on a machine without the build dependencies? Build the Flatpak once and install the single file anywhere. The build machine needs `flatpak`, `flatpak-builder` and Go:

```bash
sudo apt install flatpak flatpak-builder
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
packaging/flatpak/build.sh                     # writes dist/remotemac.flatpak
flatpak install --user dist/remotemac.flatpak
flatpak run com.lucidfabrics.RemoteMac [you@mac.local]
```

The build runs offline from vendored Go modules and pulls the GNOME 50 runtime from Flathub on first use. HEVC needs `org.freedesktop.Platform.codecs-extra//25.08-extra` and VA-API on Intel needs `org.freedesktop.Platform.VAAPI.Intel//25.08`; Flatpak installs both with the app when they apply.

---

## 📋 Requirements

### Linux

You need GTK **4.16** or newer and libadwaita **1.7** or newer.

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| GTK | 4.16 | 4.20 (draws software-decoded video from planar YUV) |
| libadwaita | 1.7 | latest |
| Go (to build) | 1.26.8 | latest |
| GPU | Any (software decoding) | Intel Gen 11+ or AMD with VA-API |
| Session | X11 or Wayland | Wayland (needed for HDR) |
| Sound | PipeWire or PulseAudio | PipeWire |
| Keyring | None (password typed each time) | GNOME Keyring or KWallet |

### GPU Features

| GPU | HEVC | 4:4:4 color | HDR |
|-----|------|-------------|-----|
| Intel Gen 11+ (`intel-media-va-driver`) | VA-API | Yes | Yes (on an HDR screen) |
| Intel Gen 9-10 (Skylake to Comet Lake) | VA-API | No | No |
| AMD (Mesa radeonsi) | VA-API | No | No |
| None or unsupported | Software | No | No |

The app probes your GPU at start and the Preferences window says what it found.

### Mac

- Screen Sharing turned on, with an account you can sign in with (or a VNC password)
- Tested on macOS 27. Other versions are untested.

---

## ⌨️ Using It

Open **Preferences** (Ctrl+comma) for quality, the Command key (Super or Alt), natural scrolling, the clipboard and the download folder.

**Exclusive mode** hands the whole keyboard (Super and Alt+Tab included) to the Mac and locks the pointer to the window. Press **Ctrl+Alt+Esc** to get them back. Losing focus or hiding the window releases the lock too.

### Shortcuts

Hold **Ctrl+Alt+Shift** and press:

| Key | Action |
|-----|--------|
| M | Cycle view, control, exclusive |
| H | Stats card (decoder, timing, drops, sound delay) |
| F | Fullscreen |
| U | Quality |
| D | Display |
| V | Virtual display at window size |
| X | HDR |
| N | Mute the Mac's sound |
| R | Refresh |
| T | Type the local clipboard on the Mac |
| G | Fetch files the Mac is dragging |
| S | Screenshot |
| Q | Quit |

Run `remotemac -h` for every command-line flag.

### Environment Variables

| Variable | What it does |
|----------|--------------|
| `REMOTEMAC_VIDEO=auto\|always\|software\|off` | Choose the video path (same as `-video`) |
| `REMOTEMAC_VAAPI_DEVICE=/dev/dri/renderD129` | Pick the VA-API device on a machine with several GPUs |
| `REMOTEMAC_THREADS=N` | Threads for the software decoder |
| `REMOTEMAC_DMABUF=0\|1` | Force the read back or the DMA-BUF path |
| `REMOTEMAC_OFFLOAD=0` | Turn off graphics offload |
| `REMOTEMAC_444=off` | Keep the video at 4:2:0 |
| `REMOTEMAC_HDR_GPU=on\|off` | Force the GPU path for big HDR pictures on or off |
| `REMOTEMAC_SOUND=off` | No sound for the next connection |
| `REMOTEMAC_PASSWORD` | Password for scripted connections |

---

## 🖱️ Mac Mouse Helper (Optional)

Screen Sharing only carries absolute pointer positions: "the pointer is at x, y". That's fine for a desktop, but games and 3D tools need to know how far the mouse moved, with no edge.

[`machelper/`](machelper/) is a small menu bar app for the Mac. In Exclusive mode Remote Mac sends raw mouse motion to it over an encrypted UDP link and it posts that as ordinary relative mouse events. The keyboard always stays on Screen Sharing; the helper never posts a key.

- You pair each Linux computer at the Mac with a six-digit code shown on both screens
- **Allow raw mouse** is off every time the app starts and nothing remote can switch it on
- **Stop now** in its menu, or the kill switch **Ctrl+Opt+Cmd+Esc**, stops it at once
- If the helper stops answering, the mouse goes back to ordinary Screen Sharing within about a quarter of a second

A chip in the session header shows its state ("Helper active", "Helper waiting", "Helper off on the Mac" and so on); hover it for what to do. Install, use and uninstall steps are in [machelper/README.md](machelper/README.md).

---

## 🔧 Troubleshooting

Not sure what's going on? Open the stats card with **Ctrl+Alt+Shift+H**. It names the decoder (`HEVC (VA-API)`, `HEVC (software)` or tiles), how long each picture took, how it reached the screen and what was dropped.

<details>
<summary><strong>I get picture tiles instead of video</strong></summary>

- The Mac shows several displays at once: video carries one display, so pick one in the Display menu (or `-display ID`).
- The window is drawn by the CPU (llvmpipe, Cairo) and the picture is bigger than about 2.2 megapixels. Repainting that 60 times a second costs several cores, so `auto` keeps the tiles. Use `-video always` to force video.
- This machine can't decode HEVC at all. Check Preferences, Video.
</details>

<details>
<summary><strong>No sound</strong></summary>

Sound rides on the video stream, so it only plays while video is in use, not with the tiles. It starts about 2 seconds after connecting. Check that **Preferences, General, Sharing, Sound from the Mac** is on and that **Mute sound** isn't set in the session menu.
</details>

<details>
<summary><strong>The HDR switch is greyed out</strong></summary>

The reason is written under the switch. HDR needs all of these:
- a GPU that decodes HEVC 4:4:4 10-bit (VA-API `VAProfileHEVCMain444_10`)
- a Wayland session with `wp_color_manager_v1`
- the window on a screen that really shows HDR

A switch turned on in a running window needs a restart. Moving the window to another screen doesn't change a running session: reconnect to start HDR on an HDR screen.
</details>

<details>
<summary><strong>My Mac isn't in the "On this network" list</strong></summary>

The list comes from mDNS (`_rfb._tcp`). Networks that block multicast, VPNs and some Wi-Fi access points hide it. Connect directly with `remotemac you@192.168.x.x`; the Mac is saved after the first connection.
</details>

<details>
<summary><strong>It asks for my password every time</strong></summary>

There's no Secret Service running (GNOME Keyring or KWallet). Connections still save, but the password isn't stored without one.
</details>

<details>
<summary><strong>Exclusive mode only grabs the keyboard</strong></summary>

Your compositor is missing the pointer-constraints or relative-pointer protocol (Wayland) or XInput 2 (X11). The button says so. GNOME, KDE and sway have them.
</details>

---

## 🔬 Under the Hood

<details>
<summary><strong>Video pipeline</strong></summary>

When the Mac offers its media stream (the one the Apple apps call High Performance), Remote Mac asks for HEVC and decodes it with libavcodec instead of drawing picture tiles: far less CPU and network when the screen moves. It picks the decoder by probing the machine: VA-API on the GPU (Intel with `intel-media-va-driver`, AMD with Mesa's radeonsi), software libavcodec otherwise, and picture tiles when the Mac has no media stream or this machine can't decode HEVC.

A GPU picture is exported as a DMA-BUF and wrapped in a `GdkDmabufTexture`, drawn inside a `GtkGraphicsOffload` so a Wayland compositor can scan it out directly. That only happens when a GPU draws the window; under a software renderer the picture is read back into a memory texture and the stats card says `GPU copy`.

`mockapple -video` (in `cmd/remotemac/internal/mockapple`) plays a canned HEVC clip as the Mac's stream, so all of this can be tried without a Mac.
</details>

<details>
<summary><strong>4:4:4 color</strong></summary>

In standard range Remote Mac also offers HEVC 4:4:4 8-bit (full range). The Mac sends it whenever it's offered, so fine colored text and thin lines keep their color instead of being blurred by 4:2:0. It's only offered when the GPU decoded a tiny 4:4:4 stream at start (VA-API `VAProfileHEVCMain444`, Intel Gen 11 and newer). A GPU that fails on 4:4:4 mid-session makes the viewer restart the video asking for 4:2:0 only. The GPU's video processor converts the decoded surface to `XRGB8888` for GDK, so no chroma sample is lost on the way to the screen.
</details>

<details>
<summary><strong>HDR</strong></summary>

With HDR on, Remote Mac offers HEVC 4:4:4 10-bit and the Mac answers with PQ (P3 primaries, full range) from a virtual display; a physical display of the Mac stays standard range. GNOME and KDE offer the color manager on standard range screens too, so the viewer reads the screen's image description (PQ or HLG, or a peak luminance well above reference white) to decide if the screen really shows HDR.

GTK color management is opt-in, so the viewer starts with `GDK_DEBUG=color-mgmt` (and `GSK_RENDERER=gl` unless you set one) and takes both out of its environment once the window is up, so nothing it launches inherits them. Pictures reach GTK as three 10-bit planes with the stream's color state or, for a big picture decoded on an Intel GPU, as a P010 DMA-BUF made by the GPU's video processor. The stats card says `HEVC 4:4:4 10-bit HDR (PQ, VA-API)`.
</details>

<details>
<summary><strong>Sound</strong></summary>

The Mac's sound is AAC-ELD on the same media stream, decoded with libavcodec and played through PipeWire or PulseAudio (via the PulseAudio API). A jitter buffer holds back 40 ms and the sound device another 40 ms. A Mac whose clock runs fast has its oldest packets dropped past 90 ms, and a gap plays silence until the buffer refills. The stats card shows the delay to the speakers, the gaps and the drops.
</details>

<details>
<summary><strong>Flatpak sandbox</strong></summary>

The sandbox gets the network (the Mac and the mDNS browse), Wayland and X11, the GPU, PulseAudio, the Secret Service for saved passwords and the Downloads folder (the default for "Files from the Mac"). Files you send come from the file chooser or a drag, and another download folder is picked through the file chooser, so no other folder is opened up. `flatpak info --show-permissions com.lucidfabrics.RemoteMac` lists them.
</details>

<details>
<summary><strong>Mac helper: your keys and what protects them</strong></summary>

The helper trusts a Linux device only after you paired it at the Mac and compared the code on both screens. Its own key and the list of paired devices live in your login Keychain.

A program that already runs as your macOS user can delete and replace those Keychain items and make itself a paired device. macOS only prevents that for apps signed with a real Apple developer team, and this helper is signed ad hoc. That's a known limit, accepted on purpose: it's the same trust model as the keys in `~/.ssh`, and malware running as you is out of scope. The helper does try to notice: when its keys change outside the app it ends every session, switches "Allow raw mouse" off and asks you to compare the "was" and "now" fingerprints before it accepts any session.

Restoring an old copy of your keychain brings back devices you removed since then, so look at the paired list after a restore. **Reset helper keys...** in its menu starts fresh; every Linux device then pairs again.
</details>

<details>
<summary><strong>Testing without a Mac</strong></summary>

`cmd/remotemac/Dockerfile` builds the app on Debian 14 and runs a check under Xvfb against two mock servers: `cmd/remotemac/internal/mockrfb`, a tiny RFB server (`-size WxH`, `-damage N`), and `mockapple`, which plays the Mac's side with video.

```bash
docker build -f cmd/remotemac/Dockerfile -t remotemac .
docker run --rm remotemac remotemac-check
```
</details>

---

## 🚧 Known Limits

- Tested against one Mac (macOS 27) with an Intel UHD 770, on X11 with XFCE and on Wayland with sway. Other Macs, GPUs and desktops are untested, so reports are welcome.
- HDR has never been tested on a real HDR screen, and HDR stays at 4:2:0 (P010).
- Sound needs the video stream and starts about 2 seconds after connecting.
- The ad hoc signed Mac helper needs Accessibility access again after every rebuild.
- No packaged releases yet: build from source or build the Flatpak.

---

## ❓ FAQ

<details>
<summary><strong>Do I need to install anything on the Mac?</strong></summary>

No. Remote Mac connects to the Screen Sharing server that's already on the Mac. There's nothing to install on the Mac unless you want the optional mouse helper.
</details>

<details>
<summary><strong>Is this related to Apple?</strong></summary>

No. Mac and macOS are Apple's trademarks and this project isn't affiliated with or endorsed by Apple.
</details>

<details>
<summary><strong>Where did it come from?</strong></summary>

The protocol work underneath is [nekohasekai/open-screen-sharing](https://github.com/nekohasekai/open-screen-sharing): the reverse-engineered Screen Sharing protocol, the Go core (`internal/rfb`, `libsharing`) and the iOS and macOS apps. Remote Mac adds the Linux client on top of that core and isn't affiliated with or endorsed by its author. If you want the Apple apps, go there.
</details>

<details>
<summary><strong>It used to be called sharelinux</strong></summary>

Yes, until November 2026. Saved Macs and passwords carry over on the first start. The Mac helper has to be reinstalled and paired again once; see [machelper/README.md](machelper/README.md).
</details>

---

## ⚖️ License

GPLv3, the same as the code it builds on (see [LICENSE](LICENSE)). The upstream license adds that no derivative work may use the upstream application's name or imply association with it, so Remote Mac uses its own name and claims no association.

```
Copyright (C) 2026 by nekohasekai <contact-sagernet@sekai.icu>
Linux client: Copyright (C) 2026 Lucid Fabrics
```

---

<p align="center">
  If it saved you from another VNC session, a coffee keeps it going:<br><br>
  <a href="https://ko-fi.com/lucidfabrics">
    <img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support me on Ko-fi">
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/sponsors/lucid-fabrics">
    <img src="https://img.shields.io/badge/Sponsor-GitHub-EA4AAA?logo=github&logoColor=white" alt="Sponsor on GitHub">
  </a>
  &nbsp;&nbsp;
  <a href="https://buymeacoffee.com/lucidfabrics">
    <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee">
  </a>
  <br><br>
  ⭐ <a href="https://github.com/lucid-fabrics/remotemac">Star this repo</a> to help other people find it.
</p>

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=lucid-fabrics/remotemac&type=Date)](https://star-history.com/#lucid-fabrics/remotemac&Date)
