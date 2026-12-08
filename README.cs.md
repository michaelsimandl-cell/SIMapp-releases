<div align="center">

<img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/hero_panel_cs_v7.png" alt="SIMapp Studio Suite — Řízení divadelních představení, 60fps live media server, tmavý i světlý režim a kódovací jazyky" width="100%">

<br><br>

<p>
  <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest"><img src="https://img.shields.io/github/v/release/michaelsimandl-cell/SIMapp-releases?style=for-the-badge&color=38bdf8&label=Verze" alt="Nejnovější verze"></a>
  <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/releases"><img src="https://img.shields.io/github/downloads/michaelsimandl-cell/SIMapp-releases/total?style=for-the-badge&color=10b981&label=Sta%C5%BEen%C3%AD" alt="Celkem stažení"></a>
  <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest/download/SIMapp.Setup.exe"><img src="https://img.shields.io/badge/Windows-.exe-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Stáhnout Windows instalátor"></a>
  <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest/download/SIMapp-Remote.apk"><img src="https://img.shields.io/badge/Android-.apk-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Stáhnout Android APK"></a>
</p>

<p>
  <a href="https://github.com/michaelsimandl-cell/SIMapp-releases#readme"><img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/flag_en.png" alt="EN" width="20" height="13">&nbsp;<strong>English</strong></a> &bull; <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/flag_cs.png" alt="CS" width="20" height="13">&nbsp;<strong>Čeština</strong>
  &nbsp;&nbsp;&bull;&nbsp;&nbsp;
  <a href="#stazeni">Stažení</a> &bull;
  <a href="#novinky">Co je nového</a> &bull;
  <a href="#moduly">Moduly</a> &bull;
  <a href="#porty">Porty</a> &bull;
  <a href="#formaty">Formáty</a>
</p>

</div>

> **Poznámka:** Tento veřejný repozitář slouží k distribuci ověřených instalátorů **SIMapp** (`.exe` / `.apk`), kanálu automatických aktualizací (`latest.yml`), infografik vydání a produktové dokumentace. Zdrojový kód aplikace je uložen soukromě v `michaelsimandl-cell/SIMapp`.

---

<a id="stazeni"></a>
## Přímé stažení

| Platforma | Balíček | Popis | Stáhnout |
| :--- | :--- | :--- | :--- |
| **Windows 10 / 11 (x64)** | `SIMapp.Setup.exe` | Kompletní desktopová sada (NSIS instalátor, CZ/EN instalace, auto-update, pravidla firewallu) | [**Stáhnout nejnovější `.exe`**](https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest/download/SIMapp.Setup.exe) |
| **Android (Telefon / Tablet)** | `SIMapp-Remote.apk` | Mobilní dálkový ovladač, fadery pultů, vzdálená kamera (WebRTC) a jevištní mikrofon | [**Stáhnout nejnovější `.apk`**](https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest/download/SIMapp-Remote.apk) |
| **iPad / iOS / Prohlížeč** | Vestavěná LAN web aplikace + PWA | Otevři `http://<IP-POČÍTAČE>:3000` (nebo HTTPS `:3001` pro kameru a mikrofon) přímo ze SIMapp | [**Procházet všechna vydání**](https://github.com/michaelsimandl-cell/SIMapp-releases/releases) |

---

# SIMapp Studio Suite

**SIMapp** je komplexní systém pro **řízení divadelních představení, 60fps live media server a správu provozu divadla** od autora **Michaela Simandla**. Spojuje projekci a videomapping, ovládání světelných a zvukových pultů, 64padový MIDI sampler, bezdrátové kamery (GoPro, Wi-Fi/RTSP, mobilní WebRTC), dvoujazyčné titulky, automatizaci cue i správu fermanu, inscenací a inventáře v jedné akcelerované desktopové aplikaci s mobilní aplikací pro Android a iPad.

<a id="novinky"></a>
### Infografika nejnovější verze (Co je nového)

<div align="center">
  <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest"><img src="https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest/download/release_whats_new_cs.png" alt="SIMapp Co je nového v nejnovější verzi" width="100%"></a>
</div>

---

<a id="moduly"></a>
### Přehled hlavních modulů a funkcí

<div align="center">
  <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/info_show_audit_cs.png" alt="Provozní architektura SIMapp" width="100%">
  <br><sub><strong>Architektura SIMapp:</strong> Zrcadlení do Presenteru v reálném čase, komunikace s pulty, divadelní e-mail a mobilní ekosystém.</sub>
</div>

<br>

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>1. My Theater — Hlavní pult představení</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/theater.png" alt="My Theater přehled" width="100%">
      <p>Jednoobrazovkové stanoviště inspicienta a techniky: paralelní automatické připojení ke světelným i zvukovým pultům při otevření, tlačítko <strong>GO</strong>, náhled <em>aktuálního a dalšího Cue</em>, foyer odpočet do začátku, stopky jednání, náhledový monitor (<em>Confidence</em>), seznam úkolů (<em>Todo</em>), e-mailová schránka a dole <strong>přehled 5 nejbližších akcí z fermanu</strong>.</p>
    </td>
    <td width="50%" valign="top">
      <h4>2. Tech Room — Rychlý rozcestník a profily pultů</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/launcher.png" alt="Tech Room rozcestník" width="100%">
      <p>Okamžitý přehled všech <strong>11 technických modulů</strong> s rychlým výběrem hardwarových profilů pro <strong>světelné pulty</strong> (DMX · Art-Net · OSC), zvukové mixy (Behringer X32/M32/X-Air/WING, DiGiCo) i nástroje pro živá média.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>3. GPU Editor, deformace plátna &amp; živé FX efekty</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/editor_mapping.png" alt="SIMapp Editor plátno" width="100%">
      <p>49bodový warp pro videomapping, vyřezávání tvarů a masek, plynulé tekuté efekty (Láva, Krev, Kouř, Voda, Plazma), neveřejné jevištní značky (<em>Marks</em>), <strong>60fps přehrávání MP4 / 4K UHD / HEVC</strong> a <strong>živý Crossfade i pro všechny kamery</strong> až do jejich zmizení.</p>
    </td>
    <td width="50%" valign="top">
      <h4>4. 60fps Presenter, kalibrace výstupu &amp; NDI</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/presenter.png" alt="SIMapp Presenter výstup" width="100%">
      <p>Čistý výstup pro projektor s 1:1 sdílenou GPU texturou, okamžitým <strong>Blackout (B)</strong> a <strong>Freeze (F)</strong>, 4rohovou GPU korekcí lichoběžníku (<code>Output</code>), vysíláním 720p NDI v LAN síti a záznamem představení do <code>.webm</code>.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>5. Kamery: USB/HDMI, Wi-Fi, GoPro &amp; mobilní</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/camera.png" alt="Kamery v SIMapp" width="100%">
      <p>Jednotný 4kartový výběr v Editoru i v modulu <strong>Camera</strong>: USB/HDMI capture karty (60 fps), čistý Node RTSP H.264/H.265/MJPEG přenašeč bez FFmpeg, přímé GoPro (USB-C, Wi-Fi Hotspot <code>10.5.5.9</code>, RTMP <code>:1935</code>, BLE probuzení) i mobilní WebRTC kamera (10 Mbps).</p>
    </td>
    <td width="50%" valign="top">
      <h4>6. Světelné pulty (DMX &amp; Art-Net)</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/lights.png" alt="Světelné pulty a Art-Net DMX" width="100%">
      <p>Obousměrná synchronizace se <strong>světelnými pulty</strong> (playbacky, kanály, sledování aktuálního a dalšího cue) i vysílání Art-Net DMX (<code>UDP 6454</code>), vlastní světelné scény, časované prolínání a globální Blackout.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>7. Zvukový pult (X32 / M32 / X-Air / WING / DiGiCo)</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/audio.png" alt="Zvukový mixážní modul" width="100%">
      <p>Bezpečný monitoring jen pro čtení i plné obousměrné OSC řízení (Sends on Fader, DCA, Matrix 1–6, EQ/Preamp sync) + živý příjem zvuku <strong>jevištního mikrofonu z telefonu</strong> přes 10ms Opus WebRTC řetězec s VU metrem.</p>
    </td>
    <td width="50%" valign="top">
      <h4>8. 64padový MIDI sampler &amp; Titulky</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/midi.png" alt="64padový MIDI sampler" width="100%">
      <p>Matice 8&times;8 dynamických zvukových padů s kvantizací, 8 fadery a 16 DSP efekty. Modul <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/subtitles.png">Titulky</a> umí <code>.csv</code>/<code>.srt</code> dvoujazyčné projekční titulky s automatickým časováním a vlastním stylem.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>9. Ferman (Rozvrh), Inscenace &amp; Inventář</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/ferman.png?v=2" alt="Ferman kalendář a časová osa" width="100%">
      <p>Lokální časová osa / kalendář i vícelistá synchronizace z Google Tabulek s hlídáním kolizí herců, techniky a sálů, propojené <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/shows.png?v=2">karty inscenací</a>, <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/inventory.png?v=2">8kategoriální inventář</a> a tisk/odesílání PDF.</p>
    </td>
    <td width="50%" valign="top">
      <h4>10. Připojení, Android APK &amp; iPad Remote</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/info_remote_ecosystem_cs.png" alt="Mobilní ekosystém SIMapp Remote" width="100%">
      <p>Okamžité párování přes QR kód a 6místný PIN (Android APK i iPad PWA), spuštění přímo na uložených stanicích, ovládání cue, světel, zvuku i přenos mobilní kamery + mikrofonu (<a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/connections.png">obrazovka Připojení</a>).</p>
    </td>
  </tr>
</table>

---

<a id="porty"></a>
### Podporované pulty, síťové mosty a porty

| Integrace | Protokol / Přenos | Výchozí port(y) | Možnosti |
| :--- | :--- | :--- | :--- |
| **SIMapp Remote Web / PWA / WS** | HTTP + WebSocket | `TCP 3000`, `UDP 3000` | Ovládání z mobilu a tabletu, spouštění cue GO, živá synchronizace stavu |
| **Šifrovaný tunel pro kameru a mikrofon** | HTTPS + WSS (vlastní TLS certifikát) | `TCP 3001` | Vyžadováno prohlížečem pro mobilní WebRTC `getUserMedia` kameru a mikrofon |
| **Behringer / Midas X32 / M32** | OSC přes UDP | `UDP 10023` | Obousměrné fadery, mute, SOF, Matrix 1–6, DCA, EQ |
| **Behringer X-Air (XR12/16/18)** | OSC přes UDP | `UDP 10024` | Kompletní řízení vstupů, sběrnic i živé měřáky úrovně |
| **Behringer WING / A&amp;H SQ** | OSC / Konzolový most | `UDP 2223 / 51325` | Fadery, kanály, sběrnice, scény |
| **Světelné pulty (přímá sync &amp; DMX)** | TCP / UDP synchronizace pultu + OSC | `TCP 8811`, `UDP 8830 / 3032` | Playbacky, kanály, sledování aktuálního a dalšího cue |
| **Art-Net DMX světla** | Art-Net přes UDP | `UDP 6454` | 512kanálové DMX univerzy, presety světel, prolínání |
| **Zvukové pulty (DiGiCo / OSC)** | OSC přes UDP | `UDP 8000` | Integrace cue a faderů |
| **Přímé živé GoPro** | Open GoPro HTTP + BLE + UDP / RTMP | `UDP 8554`, `TCP 1935` | USB-C, HERO7 Wi-Fi Hotspot, RTMP server, WebCodecs H.264/HEVC |
| **Wi-Fi / IP kamery** | RTSP (TCP/UDP) / HTTP MJPEG / ONVIF | `UDP 8555`, `TCP 554/1935` | Čistý Node demuxer bez FFmpeg, Basic/Digest autorizace, HLS, snímky |
| **Divadelní e-mailový klient** | Gmail / Vlastní IMAP &amp; SMTP | `TCP 993`, `TCP 465 / 587` | Vestavěná schránka + rozesílání PDF fermanů, inscenací a inventáře |

---

<a id="formaty"></a>
### Formáty souborů a projektové balíčky

<div align="center">
  <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/icons_lineup_cs.png" alt="Registrované typy dokumentů SIMapp" width="760">
</div>

| Přípona | Popis | Použití |
| :--- | :--- | :--- |
| **`.simapp`** | Kompletní přenosný balíček představení (`paints.json`, `midi.json`, `subtitles.json`, `lighting.zos`, `manifest.json`, média) | Horní lišta **Uložit / Načíst show** |
| **`.paint`** | Samostatný vizuální list Editoru s vrstvami, warp mřížkou, ořezy videa, kamerami, efekty a značkami | Editor &rarr; **Knihovna projektů** |
| **`.midiset`** | Přenosná zvuková banka 64 MIDI padů včetně hlasitosti, EQ/DSP efektů a kvantizace | Modul MIDI &rarr; **Uložit / Načíst sadu** |
| **`.zos`** | Uložený stav světelného pultu / světelný export ze SIMapp | Světelné pulty &rarr; **Uložit / Načíst** |
| **`.simcue.json`** | Samostatný časový scénář automatizace pro Cue List | Cue List &rarr; **Export / Import** |
| **`.csv` / `.srt`** | Časované dvoujazyčné skripty jevištních titulků | Titulky &rarr; **Načíst / Exportovat** |

---

<a id="jazyky"></a>
### Kódovací jazyky a použité technologie

| Oblast aplikace | Kódovací jazyky a klíčové technologie |
| :--- | :--- |
| **Zastoupení kódovacích jazyků** | **JavaScript (60,0 %)**, **HTML (32,1 %)**, **CSS (6,6 %)**, **Java (0,5 %)**, **Python (0,4 %)**, **PowerShell / NSIS / Dávkové (0,4 %)** |
| **Desktop aplikace** | **JavaScript (ES6+)**, **Electron 43**, **HTML5**, **CSS3**, `electron-builder` (NSIS instalátor), `electron-updater` |
| **Grafika &amp; video engine** | **PixiJS / WebGL**, **`D3D12VideoDecoder` + `ANGLE D3D11`**, **WebCodecs (`VideoDecoder`)**, `requestVideoFrameCallback`, 1:1 zrcadlení Presenteru |
| **Síť, kamery &amp; pulty** | **Node.js** (`dgram`, `net`, `ws`, Express 5), vlastní `MpegTsDemuxer`, `RtmpIngestServer`, RTSP/MJPEG přenašeč, **světelné pulty**, **OSC**, **Art-Net DMX**, **BLE**, **WebRTC + WebAudio (Opus 10 ms)** |
| **Mobilní aplikace** | **Capacitor 7** (nativní Android `.apk` balíček), **PWA** (iPad / mobilní prohlížeč) |

<br>

<div align="center">
  <sub><strong>SIMapp Studio Suite</strong> &bull; Autor: <strong>Michael Simandl</strong> &bull; Veřejný kanál vydání: <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/releases">github.com/michaelsimandl-cell/SIMapp-releases</a></sub>
</div>
