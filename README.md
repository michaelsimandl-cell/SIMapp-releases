<div align="center">

<img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/hero_banner.png" alt="SIMapp Studio Suite — Theater Show Control & 60fps Live Media Server" width="100%">

<br><br>

<p>
  <a href="https://github.com/michaelsimandl-cell/SIMapp-releases#readme">
    <img src="https://img.shields.io/badge/Language-English%20(Active)-38bdf8?style=for-the-badge" alt="English (Active)">
  </a>
  &nbsp;
  <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/blob/main/README.cs.md">
    <img src="https://img.shields.io/badge/Jazyk-%C4%8Ce%C5%A1tina-1e293b?style=for-the-badge" alt="Čeština">
  </a>
</p>

<p>
  <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/michaelsimandl-cell/SIMapp-releases?style=for-the-badge&color=38bdf8&label=Latest%20Release" alt="Latest Release">
  </a>
  <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/releases">
    <img src="https://img.shields.io/github/downloads/michaelsimandl-cell/SIMapp-releases/total?style=for-the-badge&color=10b981&label=Total%20Downloads" alt="Total Downloads">
  </a>
  <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest/download/SIMapp.Setup.exe">
    <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11 x64">
  </a>
  <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest/download/SIMapp-Remote.apk">
    <img src="https://img.shields.io/badge/Android-SIMapp%20Remote%20APK-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Android APK">
  </a>
  <a href="#downloads">
    <img src="https://img.shields.io/badge/iPad%20%2F%20Web-PWA%20Remote-6366f1?style=for-the-badge&logo=safari&logoColor=white" alt="iPad PWA Remote">
  </a>
</p>

<p>
  <strong>Built With &amp; Core Tech Stack:</strong><br>
  <img src="https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Electron-v43-47848F?style=flat-square&logo=electron&logoColor=white" alt="Electron">
  <img src="https://img.shields.io/badge/Node.js-Backend%20Bridges-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/HTML5%20%26%20CSS3-UI%20Architecture-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5 & CSS3">
  <img src="https://img.shields.io/badge/PixiJS%20%2F%20WebGL-60fps%20GPU%20Canvas-E91E63?style=flat-square" alt="PixiJS WebGL">
  <img src="https://img.shields.io/badge/D3D12%20%26%20WebCodecs-H.264%20%2F%20HEVC-0ea5e9?style=flat-square" alt="D3D12 & WebCodecs">
  <img src="https://img.shields.io/badge/WebRTC-10Mbps%20%2B%20Opus%2010ms-10b981?style=flat-square&logo=webrtc&logoColor=white" alt="WebRTC">
  <img src="https://img.shields.io/badge/Capacitor-Android%20Mobile%20App-119EFF?style=flat-square&logo=capacitor&logoColor=white" alt="Capacitor">
  <img src="https://img.shields.io/badge/Protocols-DMX%20%E2%80%A2%20Art--Net%20%E2%80%A2%20OSC%20%E2%80%A2%20MIDI%20%E2%80%A2%20RTSP-8b5cf6?style=flat-square" alt="Stage Protocols">
</p>

<p>
  <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/languages_bar_en.png" alt="SIMapp Codebase Languages (60.0% JavaScript, 32.1% HTML, 6.6% CSS)" width="840">
</p>

<p>
  <a href="#downloads"><strong>Direct Downloads</strong></a> &nbsp;&bull;&nbsp;
  <a href="#whats-new"><strong>What's New</strong></a> &nbsp;&bull;&nbsp;
  <a href="#screenshots"><strong>Modules &amp; UI Tour</strong></a> &nbsp;&bull;&nbsp;
  <a href="#ports"><strong>Consoles &amp; Ports</strong></a> &nbsp;&bull;&nbsp;
  <a href="#formats"><strong>File Formats</strong></a> &nbsp;&bull;&nbsp;
  <a href="#tech-stack"><strong>Languages &amp; Tech Stack</strong></a>
</p>

</div>

> **Note:** This public repository hosts verified **SIMapp** installers (`.exe` / `.apk`), auto-update feeds (`latest.yml`), visual release infographics, and product documentation. The application source code is maintained privately in `michaelsimandl-cell/SIMapp`.

---

<a id="downloads"></a>
## Direct Downloads

| Platform | Package | Description | Download |
| :--- | :--- | :--- | :--- |
| **Windows 10 / 11 (x64)** | `SIMapp.Setup.exe` | Full Desktop Suite (NSIS Installer, EN/CS setup, auto-updater, firewall rules) | [**Download Latest `.exe`**](https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest/download/SIMapp.Setup.exe) |
| **Android (Phone / Tablet)** | `SIMapp-Remote.apk` | Mobile Remote Control, Desk Faders, Remote Camera (WebRTC) &amp; Stage Mic | [**Download Latest `.apk`**](https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest/download/SIMapp-Remote.apk) |
| **iPad / iOS / Any Browser** | Built-in LAN Web App + PWA | Open `http://<PC-IP>:3000` (or HTTPS `:3001` for camera/mic) directly from SIMapp | [**Browse All Releases**](https://github.com/michaelsimandl-cell/SIMapp-releases/releases) |

---

# SIMapp Studio Suite

**SIMapp** is an all-in-one **Theater Show Control, 60 fps Live Media Server &amp; Production Management System** developed by **Michael Simandl**. It unites live projection mapping, DMX/Art-Net lighting consoles, digital audio desks, 64-pad MIDI sampling, wireless cameras (GoPro, RTSP/Wi-Fi, WebRTC Mobile Remote), dual-language surtitles, show cue automation, and production scheduling inside one GPU-accelerated desktop app with synchronized Android &amp; iPad mobile control.

<a id="whats-new"></a>
### Latest Release Infographic (What's New)

<div align="center">
  <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest">
    <img src="https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest/download/release_whats_new_en.png" alt="SIMapp Latest Release What's New Infographic" width="100%">
  </a>
</div>

---

<a id="screenshots"></a>
### Core Modules &amp; Live UI Showcase

<div align="center">
  <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/info_show_audit.png?v=2" alt="SIMapp Operational Architecture" width="100%">
  <br><sub><strong>SIMapp Operational Architecture:</strong> Presenter display pipeline, console sync, IMAP/SMTP theater email, and Mobile/LAN ecosystem.</sub>
</div>

<br>

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>1. My Theater Cockpit &amp; Show Caller</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/theater.png" alt="My Theater Cockpit" width="100%">
      <p>Single-screen live show hub with parallel auto-connect to lighting &amp; audio desks, <strong>GO / Standby</strong> cue readout, foyer countdown, act stopwatch, Confidence monitor trigger, Todo checklist, IMAP Email inbox, and <strong>top 5 nearest upcoming Schedule events</strong>.</p>
    </td>
    <td width="50%" valign="top">
      <h4>2. Tech Room &amp; Hardware Presets</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/launcher.png" alt="Tech Room Hardware Launcher" width="100%">
      <p>Instant launch cockpit across all <strong>11 technical control modules</strong> with fast console preset selection for <strong>Lighting Consoles</strong> (DMX, Art-Net, OSC), Audio Consoles (Behringer X32/M32/X-Air/WING, DiGiCo), and live media tools.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>3. GPU Editor, Warp Mesh &amp; Live FX Canvas</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/editor.png" alt="SIMapp Editor Canvas" width="100%">
      <p>49-point non-linear surface warping, shape masking &amp; cutouts, animated fluid FX (Lava, Blood, Smoke, Water, Plasma), private backstage Stage Marks, <strong>60 fps MP4/4K/HEVC</strong> playback, and <strong>live camera crossfades</strong> across sheets.</p>
    </td>
    <td width="50%" valign="top">
      <h4>4. 60 fps Presenter, Output &amp; NDI Stream</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/presenter.png" alt="SIMapp Stage Presenter" width="100%">
      <p>Dedicated projector output window with 1:1 shared WebGL frames, instant <strong>Blackout (B)</strong> &amp; <strong>Freeze (F)</strong>, 4-corner GPU homography calibration (<code>Output</code>), 720p HTTP/MJPEG NDI broadcast, and <code>.webm</code> show recording.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>5. Camera Studio &amp; GoPro / Wi-Fi / Remote Picker</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/camera.png" alt="Camera Studio" width="100%">
      <p>Unified 4-tab picker (<strong>Cam</strong>, <strong>Wi-Fi Cam</strong>, <strong>GoPro</strong>, <strong>Remote Cam</strong>) shared between Editor &amp; Camera Tab: 60 fps HDMI capture cards, pure-Node RTSP H.264/H.265/MJPEG, Open GoPro USB-C/Wi-Fi/RTMP/BLE, and 10 Mbps WebRTC.</p>
    </td>
    <td width="50%" valign="top">
      <h4>6. Lighting Consoles (DMX, Art-Net &amp; Remote Sync)</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/lights.png" alt="Lighting Consoles Control" width="100%">
      <p>Direct bidirectional <strong>Lighting Consoles</strong> integration (faders, playbacks, CUR/NEXT cue tracking, and channel sync) alongside Art-Net DMX universes (<code>UDP 6454</code>), custom fixture scenes, timed crossfades, and instant stage blackout.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>7. Audio Console (X32 / M32 / X-Air / WING / DiGiCo)</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/audio.png" alt="Audio Console Control" width="100%">
      <p>Safe read-only monitor or full bidirectional OSC control (Sends on Fader, DCA, Matrix buses, EQ/Preamp sync) plus integrated routing for MIDI pads, video audio, and live <strong>Phone Stage Mic</strong> (10 ms Opus).</p>
    </td>
    <td width="50%" valign="top">
      <h4>8. 64-Pad MIDI Sampler &amp; Stage Subtitles</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/midi.png" alt="64-Pad MIDI Sampler" width="100%">
      <p>8&times;8 Velocity &amp; Quantized pad grid with 8 master faders and 16 DSP FX (<a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/subtitles.png">Stage Subtitles</a> supports <code>.csv</code>/<code>.srt</code> bilingual surtitles, auto-cue timing, and custom Presenter typography).</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>9. Schedule (Call Sheet), Shows &amp; Inventory Hub</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/ferman.png?v=2" alt="Schedule Call Sheet" width="100%">
      <p>Offline Timeline/Calendar + multi-tab Google Sheets sync with cast/crew/gear conflict detection, linked <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/shows.png?v=2">Shows dossiers</a>, <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/inventory.png?v=2">8-category Inventory</a> with A4 PDF print &amp; SMTP e-mail.</p>
    </td>
    <td width="50%" valign="top">
      <h4>10. Connections, Android APK &amp; iPad Remote</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/info_remote_ecosystem.png?v=2" alt="SIMapp Mobile & Multi-PC Ecosystem" width="100%">
      <p>One-tap QR pairing for Android APK &amp; iPad PWA (<code>http://&lt;IP&gt;:3000</code> / HTTPS <code>:3001</code>), Saved Connections startup, mobile faders, Remote Camera + Stage Mic, and multi-PC workstation sync (<a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/connections.png">Connections view</a>).</p>
    </td>
  </tr>
</table>

---

<a id="ports"></a>
### Supported Consoles, Bridges &amp; Network Ports

| Integration | Protocol / Transport | Default Port(s) | Capabilities |
| :--- | :--- | :--- | :--- |
| **SIMapp Remote Web / PWA / WS** | HTTP + WebSocket | `TCP 3000`, `UDP 3000` | Mobile &amp; tablet browser control, Cue GO, live state sync |
| **Secure Camera &amp; Mic Tunnel** | HTTPS + WSS (Self-Signed TLS) | `TCP 3001` | Required for mobile WebRTC `getUserMedia` camera &amp; Stage Mic |
| **Behringer / Midas X32 / M32** | OSC over UDP | `UDP 10023` | Bidirectional faders, mutes, SOF, Matrix 1–6, DCA, EQ |
| **Behringer X-Air (XR12/16/18)** | OSC over UDP | `UDP 10024` | Full mixer channel/bus control &amp; live metering |
| **Behringer WING / A&amp;H SQ** | OSC / Console Bridge | `UDP 2223 / 51325` | Faders, channels, buses, scenes |
| **Lighting Consoles (Direct &amp; DMX)** | TCP / UDP Console Sync + OSC | `TCP 8811`, `UDP 8830 / 3032` | Playbacks, channels, CUR/NEXT cue tracking |
| **Art-Net DMX Lighting** | Art-Net over UDP | `UDP 6454` | 512-channel universes, fixture presets, crossfades |
| **Audio Consoles (DiGiCo / OSC)** | OSC over UDP | `UDP 8000` | Console cue/fader integration |
| **GoPro Direct Live** | Open GoPro HTTP + BLE + UDP / RTMP | `UDP 8554`, `TCP 1935` | USB-C, HERO7 Wi-Fi Hotspot, RTMP Server, WebCodecs H.264/HEVC |
| **Wi-Fi / IP Cameras** | RTSP (TCP/UDP) / HTTP MJPEG / ONVIF | `UDP 8555`, `TCP 554/1935` | Zero-FFmpeg Node demuxer, Basic/Digest auth, HLS, Snapshots |
| **Theater E-Mail Client** | Gmail / Custom IMAP &amp; SMTP | `TCP 993`, `TCP 465 / 587` | Built-in inbox + PDF schedule/show/inventory dispatch |

---

<a id="formats"></a>
### File Formats &amp; Project Packaging

<div align="center">
  <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/icons_lineup_en.png" alt="SIMapp Registered Document Types" width="760">
</div>

| Extension | Description | Usage |
| :--- | :--- | :--- |
| **`.simapp`** | Complete portable show bundle (`paints.json`, `midi.json`, `subtitles.json`, `lighting.zos`, `manifest.json`, media) | Topbar **Save Show / Load Show** |
| **`.paint`** | Single Editor visual slide with layers, warp meshes, video trims, cameras, FX &amp; stage marks | Editor &rarr; **Project Library** |
| **`.midiset`** | Portable 64-pad audio sample bank with volume, EQ/DSP FX, and quantize settings | MIDI Module &rarr; **Save / Load Set** |
| **`.zos`** | Saved lighting console show state / SIMapp lighting export | Lighting Consoles &rarr; **Save / Load** |
| **`.simcue.json`** | Standalone Cue List timeline automation script | Cue List &rarr; **Export / Import** |
| **`.csv` / `.srt`** | Timed bilingual stage subtitle / surtitle scripts | Subtitles &rarr; **Load / Export** |

---

<a id="tech-stack"></a>
### Codebase Languages &amp; Technology Stack

| Layer | Languages &amp; Core APIs |
| :--- | :--- |
| **Codebase Distribution** | **JavaScript (60.0%)**, **HTML (32.1%)**, **CSS (6.6%)**, **Java (0.5%)**, **Python (0.4%)**, **PowerShell / NSIS / Batch (0.4%)** |
| **Desktop Shell &amp; Packaging** | Electron 43, Node.js, `electron-builder` (NSIS Windows x64), `electron-updater` (GitHub auto-update) |
| **Frontend &amp; Stage Rendering** | Vanilla JavaScript (ES6+), HTML5, CSS3, PixiJS WebGL (`AlphaFilter`, 49-pt mesh warp), GPU `D3D12VideoDecoder` + `ANGLE D3D11` |
| **Real-Time Media &amp; Audio** | WebCodecs `VideoDecoder` (H.264/HEVC), `requestVideoFrameCallback`, WebRTC (`10 Mbps` SDP, `10 ms` Opus), WebAudio API |
| **Hardware &amp; Network Bridges** | Raw Node `dgram`/`net`/`ws` sockets (`MpegTsDemuxer`, `RtmpIngestServer`, RTSP Digest, Lighting Consoles, Art-Net, OSC, BLE) |
| **Mobile Companion App** | Capacitor 7 (Android APK) + Progressive Web App (iPad/iOS Safari), localized EN/CS mobile shell |

<br>

<div align="center">
  <sub><strong>SIMapp Studio Suite</strong> &bull; Developed by <strong>Michael Simandl</strong> &bull; Public Releases Feed: <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/releases">github.com/michaelsimandl-cell/SIMapp-releases</a></sub>
</div>
