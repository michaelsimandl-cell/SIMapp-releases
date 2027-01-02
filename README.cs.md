<div align="center">

<img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/hero_panel_cs_v1.0.4c.png" alt="SIMapp Studio Suite — Řízení divadelních představení, 60fps live media server, tmavý i světlý režim a kódovací jazyky" width="100%">

<p>
  <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest"><img src="https://img.shields.io/badge/Verze-v1.0.4-38bdf8?style=for-the-badge" alt="Nejnovější verze"></a>
  <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/releases"><img src="https://img.shields.io/badge/Edice-Private%20Neomezen%C3%A1-10b981?style=for-the-badge" alt="Veřejná edice Trial-Ready"></a>
  <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest/download/SIMapp.Setup.exe"><img src="https://img.shields.io/badge/Windows-.exe-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Stáhnout Windows instalátor"></a>
  <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest/download/SIMapp-Remote.apk"><img src="https://img.shields.io/badge/Android-.apk-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Stáhnout Android APK"></a>
  <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/releases"><img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/downloads_badge_cs_v102n.svg" alt="Celkem stažení: 68+"></a>
</p>

<p>
  <a href="README.md"><img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/flag_en.png" alt="EN" width="20" height="13">&nbsp;<strong>English</strong></a> &bull; <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/flag_cs.png" alt="CS" width="20" height="13">&nbsp;<strong>Čeština</strong>
  &nbsp;&nbsp;&bull;&nbsp;&nbsp;
  <a href="#stazeni">Stažení</a> &bull;
  <a href="#novinky">Co je nového</a> &bull;
  <a href="#moduly">Moduly</a> &bull;
  <a href="#formaty">Formáty</a> &bull;
  <a href="#pozadavky-limity">Požadavky</a> &bull;
  <a href="#technicka-dokumentace">Technické detaily</a>
</p>

</div>

> **Veřejná edice (Trial-Ready):** Oficiální veřejné vydání **SIMapp Studio Suite** pro Windows a Android s automatickými aktualizacemi (latest.yml) a připravenou licenční pojistkou.

---

<a id="stazeni"></a>
## Přímé stažení

| Platforma | Balíček | Co v balíčku najdete | Stáhnout |
| :--- | :--- | :--- | :--- |
| **Windows 10 / 11 (x64)** | `SIMapp.Setup.exe` + `.sha256` (`~125 MB`) | Kompletní desktopová sada s CZ/EN instalací, automatickým nastavením firewallu a volitelným virtuálním kabelem pro zvuk | [**Stáhnout nejnovější `.exe`**](https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest/download/SIMapp.Setup.exe) |
| **Android (6.0+)** | `SIMapp-Remote.apk` + `.sha256` (`~4 MB`) | Mobilní ovladač pro Cue, Hudební přehrávač, Tour QR skener balení, přímé míchání na pultech bez PC, kameru a mikrofon | [**Stáhnout nejnovější `.apk`**](https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest/download/SIMapp-Remote.apk) |
| **iPad / iOS (`SIMapp-Remote-iPad.ipa` &amp; Web)** | Vestavěná webová app + nepodepsaný `.ipa` | Otevřete `http://<IP-POČÍTAČE>:3000` přímo v prohlížeči — nebo stáhněte `SIMapp-Remote-iPad.ipa` z vydání | [**Procházet všechna vydání**](https://github.com/michaelsimandl-cell/SIMapp-releases/releases) |

---

# SIMapp Studio Suite

**SIMapp** je komplexní systém pro **řízení divadelních představení, živou projekci a organizaci provozu divadla** od autora **Michaela Simandla**. Místo přepínání mezi pěti různými programy v režii máte pod jednou střechou videomapping, světelné i zvukové pulty, 64padový MIDI sampler, živé kamery, titulky, automatizaci Cue i celý ferman — v čistém tmavém i světlém rozhraní a s telefonem nebo iPadem vždy po ruce.

<a id="novinky"></a>
### Co je nového v nejnovější verzi

<div align="center">
  <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/releases/latest"><img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/release_whats_new_cs_v104c.png" alt="SIMapp Co je nového v nejnovější verzi" width="100%"></a>
</div>

---

<a id="moduly"></a>
## Ukázky modulů a pracovního prostředí

<div align="center">
  <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/info_show_audit_cs_v104.png" alt="Provozní architektura SIMapp" width="100%">
  <br><sub><strong>Jak do sebe vše zapadá:</strong> Projekce na scénu, pulty v režii, divadelní pošta i mobilní ovladače v jedné síti.</sub>
</div>

<br>

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>1. My Theater — Hlavní pult &amp; Řízení programu</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/theater_v103c.png" alt="My Theater přehled a plochý panel Program Control" width="100%">
      <p>Vaše výchozí stanoviště pro představení s klikací hlavičkou (<code>Stage Plan</code>, <code>Import</code>, <code>Export</code>, <code>Smazat</code>), rychlými tlačítky <strong>Pre-Flight kontrola</strong> a <strong>Tour Bundle &amp; Show Diff</strong> i přímým vstupem do samostatného <strong>Teleprompteru</strong> v liště. Automaticky připojí uložené pulty, drží <strong>aktuální a další Cue</strong> na mezerníku (<code>GO [SPACE]</code>), hlídá odpočet, stopky jednání i Gmail IMAP/SMTP poštu a ferman.</p>
    </td>
    <td width="50%" valign="top">
      <h4>2. Tech Room — Rychlý rozcestník a výběr pultů</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/launcher_v104c.png" alt="Tech Room rozcestník s dlaždicí Teleprompter" width="100%">
      <p>Přehledný vstup do všech <strong>12 technických modulů</strong> — nově včetně samostatného <strong>Teleprompteru</strong> a <strong>Hudebního přehrávače</strong> (<code>Alt+P</code>) vedle Cue, Editoru projekcí, Světel, Zvuku, MIDI, Titulků, Smart světel, Outputu a Kamer — včetně rychlého přepínání hlavních pultů divadla.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>3. GPU Editor, videomapping &amp; 80krokové Zpět</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/editor_mapping_v102b.png" alt="SIMapp Editor plátno" width="100%">
      <p>Přizpůsobte video, obrázky, texty i živé kamery libovolné scéně pomocí 49bodové deformace mřížky, masek, štětců a tekutých efektů — nově s hlubokou <strong>80krokovou historií Zpět/Vpřed</strong> a plochým plovoucím oknem <code>Media Audio Mixer</code>. Jevištní značky (<em>Marks</em>) zůstanou skryté jen technice a přechody plynule prolínají.</p>
    </td>
    <td width="50%" valign="top">
      <h4>4. Více projekcí, Soft-Edge Blend, PJLink &amp; Nativní NDI</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/output_v104c.png" alt="SIMapp Output kalibrace, Soft-Edge Blend a PJLink" width="100%">
      <p>Posílejte obraz do více monitorů najednou přes <strong>Multi-Screen Presenter Outputs</strong> s rohovou kalibrací, víceprojektorovým <strong>Soft-Edge Blendem</strong> (<code>Blend L/R/T/B 0–45 %</code>, křivka <strong>Gamma <code>1.0–3.5&gamma;</code></strong>, <strong>Black Uplift</strong> a <code>Test: Blend</code>), přímým ovládáním projektorů <strong>PJLink (<code>TCP :4352</code> vč. Epson <code>%1INST ?</code>) &amp; Wake-on-LAN (<code>UDP :9</code> Start / Shutdown sálu)</strong>, <strong>Blackoutem</strong>, 1080p60 záznamem a nativním <strong>NDI / Spout2</strong>.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>5. Kamery, PTZ VISCA &amp; Sdílení obrazovky</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/camera_v102n.png" alt="Kamery v SIMapp" width="100%">
      <p>Dostaňte jakoukoliv kameru rovnou na projekční plátno nebo do jednotného Flat Studio náhledu vedle modulu <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/screenshare_v102n.png"><strong>Sdílení obrazovky</strong></a>: HDMI/USB karty, bezdrátové IP/RTSP kamery, přímé GoPro (USB-C, Wi-Fi, BLE probuzení), ovládání <strong>PTZ kamer (VISCA přes IP)</strong> přes <code>UDP 52381 / 1259 / TCP 5678</code> s D-Padem a presety nebo mobilní kameru přes Wi-Fi.</p>
    </td>
    <td width="50%" valign="top">
      <h4>6. 11 Světelných pultů, USB-DMX &amp; 512k DMX Monitor</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/lights_ma3_v104.png" alt="Světelná plocha MA Lighting grandMA3 v SIMapp v1.0.4" width="100%">
      <p>Vyhrazené ploché pracovní panely napříč <strong>11 řadami světelných pultů</strong> — <strong>grandMA3</strong>, <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/lights_ma2_v102n.png"><strong>grandMA2</strong></a>, <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/lights_eos_v102n.png"><strong>ETC Eos</strong></a>, <strong>High End Hog 4</strong>, <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/lights_onyx_v104.png"><strong>Obsidian ONYX</strong></a>, <strong>Avolites Titan</strong> (<code>4430</code>), <strong>ChamSys MagicQ</strong>, <strong>QLC+</strong>, <strong>Resolume Arena</strong> a <strong>Generic OSC</strong> — s pultovými šavlemi, průvodci zapojením při přepnutí, přímým výstupem <strong>USB-DMX</strong> (ENTTEC Pro / Open DMX přes WebSerial), vícevrstvým <strong>FX</strong>, lištou <strong>LIVE DESK</strong>, <strong>512k DMX Monitorem / Channel Check</strong>, <strong>Stage Planem</strong> &amp; <strong>Show Converterem</strong>.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>7. 11 Zvukových pultů, Scene Crossfade &amp; Delay Finder</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/audio_v104c.png" alt="Plochý zvukový mix Behringer X32 / M32 se Surface Overview v SIMapp" width="100%">
      <p>Čistá Světlá i Tmavá pracoviště pro <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/audio_yamaha_v104.png"><strong>Yamaha CL / QL / TF / DM</strong></a> (<code>TCP RCP 49280</code>), <strong>Soundcraft Ui12 / Ui16 / Ui24R</strong> (<code>WS 80</code>), <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/audio_ah_v102n.png"><strong>Allen &amp; Heath SQ / Avantis / dLive / Qu</strong></a> (<code>51325</code>), <strong>Behringer X32 / M32</strong> (vč. <strong>Surface Overview</strong>, plynulého <strong>Scene Crossfade &amp; Recall Safe</strong>), <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/audio_xair_v102n.png"><strong>X-Air</strong></a>, <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/audio_wing_v102n.png"><strong>WING</strong></a> a <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/audio_digico_v102n.png"><strong>DiGiCo SD / Quantum</strong></a> — s <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/audio_eq_rta_v102n.png">64pásmovým Live RTA</a>, <strong>Acoustic Delay &amp; Sub-Alignment Finder</strong> a <strong>32k směrováním ASIO/Dante</strong>.</p>
    </td>
    <td width="50%" valign="top">
      <h4>8. 64padový MIDI sampler (Pad FX + Link) &amp; AI Titulky</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/midi_v104c.png" alt="64padový MIDI sampler se Studio FX a Ableton Link" width="100%">
      <p>Spouštějte zvuky z matice 8&times;8 s <strong>FX Rackem na každý pad</strong>, bezdrátovým <strong>Ableton Linkem</strong> (<code>UDP 20808</code>), <strong>pultovými šavlemi</strong>, profily <strong>LED zpětné vazby</strong> (APC Mini/MK2, Launchpad, X-Touch), směrováním <strong>Audio Bus 1&ndash;32</strong>, výstupem <strong>MSC SysEx + MTC/LTC</strong> a diskovým streamem nad <code>48 MiB</code>. Modul <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/subtitles_v104c.png"><strong>Titulky</strong></a> nově nabízí <strong>Offline AI Auto-Follow</strong> (<code>whisper.cpp</code>/SAPI/WebSpeech), <strong>divácký QR (<code>/subtitles-live</code>)</strong>, <strong>Panic Jump (<code>Ctrl+F</code>)</strong> a <strong>Smart Teleprompter</strong>.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>9. Ferman, Inscenace, Tým &amp; Tour QR Inventář</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/ferman_v102n.png" alt="Ferman kalendář a časová osa" width="100%">
      <p>Mějte přehled o zkouškách i reprízách díky jednotnému Flat Studio kalendáři a synchronizaci s Google Tabulkami, která pohlídá kolize herců, techniky, sálů i vybavení — spolu s oddělenými <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/shows_v102n.png">kartami inscenací a čtečkou scénářů</a>, kompaktními <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/team_v102n.png">kontakty týmu</a>, <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/inventory_v102n.png">inventářem</a> včetně A4 <strong>QR štítků na zájezdy</strong> se skenerem balení v mobilu, jednotnými modály Upravit a PDF rozesíláním.</p>
    </td>
    <td width="50%" valign="top">
      <h4>10. SIMapp Remote v1.0.4 (Android APK &amp; iPad)</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/remote_v104c.png" alt="SIMapp Remote Studio UI (Android APK & Web PWA)" width="100%">
      <p>Kompletně přepracované <strong>Tmavé i Světlé Studio UI v1.0.4</strong> (skryté posuvníky, ostrý denní režim, <strong>17kapitolová CS/EN Nápověda</strong>): <strong>Pre-Flight &amp; Failover</strong> štítky se záložním převzetím, Fade/Stop Cue, <strong>Hudební přehrávač</strong> (Hot Cues <code>1&ndash;4</code>, <code>5 EQ</code> presetů, Deck A/B &amp; Tempo), mobilní <strong>MIDI Pad FX</strong> štítky, <strong>X32 Surface Overview</strong> &amp; dlaždice <strong>Teleprompteru</strong>, kamera/mikrofon a přímé mosty <strong>Direct Consoles</strong> bez PC pro <strong>11 zvukových</strong> (Yamaha RCP, Soundcraft Ui <code>DIRECT_WS</code>, A&amp;H, X32/WING, DiGiCo) a <strong>12+ světelných</strong> pultů (Hog 4, ONYX, Titan <code>DIRECT_HTTP</code>, ChamSys, QLC+, Resolume, MA3/2, Eos, Art-Net 4) i <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/info_remote_ecosystem_cs_v104.png">Multi-PC architekturou</a> (<a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/connections_v102n.png">Připojení</a>).</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>11. Cue Studio (27 úloh, MSC/PJLink), Pre-Flight &amp; Failover</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/program_v104.png" alt="SIMapp v1.0.4 Cue Studio, MSC SysEx a Zkušební přehrávač" width="100%">
      <p>Odbavujte světla, zvuk, titulky, PTZ kamery, Hudební přehrávač i videa pomocí <strong>Cue Cart padů</strong>, SVG grafu <strong>Fade &amp; Envelope</strong>, <strong>1klik Pre-Flight kontroly</strong>, <strong>Hot-Backup Failover zrcadla</strong>, exportu profilu pro <strong>Bitfocus Companion (<code>.companionconfig</code>) &amp; Stream Deck</strong>, přenosného <strong>Tour Bundle &amp; Show Diff</strong>, <strong>Poznámek režie ke Cue</strong>, <strong>Zkušebního přehrávače</strong> (<code>50–150 %</code>, <strong>Pitch Lock</strong> &amp; <code>A–B Loop</code>), výstupů <code>Ch 1–8</code> + <strong>Auto-Duckingu</strong>, <strong>SMPTE MTC/LTC</strong>, <strong>Show Book PDF</strong> a <code>Panic Fade 1.5s</code>.</p>
    </td>
    <td width="50%" valign="top">
      <h4>12. Interaktivní Stage Plot, Půdorys divadla &amp; Kabeláž</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/shows_stageplot_v102i.png" alt="SIMapp 72symbolový Stage Plot, Filtry, Poznámky, Zoom a Posun v Inscenacích" width="100%">
      <p>Nakreslete si stálý <strong>Půdorys divadla</strong> jednou (<code>Na šířku</code> či <code>Na výšku</code>) a každá show jej zdědí do <strong>Stage Plotu se 72 symboly</strong> (přímé nástroje <strong>Truss</strong> i <strong>1-Tube</strong>, <strong>Barva filtru / výplně</strong> i pro zděděná světla ze sálu, <strong>poznámky u techniky</strong> s volitelným zaškrtnutím pro tisk a PDF, kopírování <code>Ctrl+C/V</code> se zachováním velikosti a rotace, <code>FHR 500/1000/2000</code>, <code>Halogen / 500W / 1kW</code>, <code>Speaker / Line Array / Front Fill / Surround Spk</code>, přepracovaný <code>Projector</code>, <code>Snow/Fire Machine</code>, neotočené texty, velikost <code>Standard / Large / XL</code>, plynulý Zoom u kurzoru a nástroj <strong>Posun (Pan)</strong> + posuvníky &amp; <code>Expand</code>), propojte inventář bez duplicit i sloupců <code>Category / Light # / Count</code> a exportujte ostré <strong>HiDPI</strong> průhledné A4 plány do PDF.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>13. Chytrá světla (11 protokolů &amp; FX), Link &amp; Stage Mic</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/smartlights_v104c.png" alt="Chytrá světla: 11 protokolů, Ableton Link a 11 FX" width="100%">
      <p>Řiďte <strong>11 protokolů chytrých světel</strong> (WLED, Astera CRMX s Kelvin DMX, sACN E1.31, Shelly, Hue, Tapo KLAP v2, <strong>Elgato Key Light</strong>, <strong>WiZ</strong> <code>38899</code>, <strong>Govee LAN</strong> <code>4003</code>, Tuya &amp; HTTP) pomocí <strong>11 FX</strong> (<code>Cue Fade</code>, <code>BPM Beat</code>, <code>Duo</code>), <strong>Ableton Link</strong> synchronizace, Hazer Guardu, <strong>hlášení do foyer</strong> &amp; <strong>Stage Mic HPF/EQ</strong>.</p>
    </td>
    <td width="50%" valign="top">
      <h4>14. Nastavení, USB HID / Relé, 48 CI Testů &amp; 53 kapitol</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/settings_v104.png" alt="Ploché okno Nastavení, NIC Ping a USB HID ovládání" width="100%">
      <p>Zvolte konkrétní <strong>síťovou kartu (NIC)</strong> + 1klik <strong>kontrolu podsítě/Pingu/TCP</strong>, připojte přímý <strong>USB HID Stream Deck</strong> bez Companionu, <strong>USB nožní spínač</strong> &amp; <strong>4k USB sériové relé</strong>, exportujte <strong><code>.zip</code> diagnostiku</strong>, ověřte vydání sadou <strong>48 CI testů</strong> (<code>24+24</code>) a čerpejte z <strong>53kapitolové F1 Nápovědy</strong>.</p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h4>15. Hudební přehrávač Show Music Player (<code>Alt+P</code> &mdash; Playlist, Dual Deck A&harr;B, USB DJ pult &amp; Externí mix)</h4>
      <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/player_v104.png" alt="Show Music Player Studio: Playlist, WavePad, FX Rack, 10pásmový EQ a USB DJ pult" width="100%">
      <p>Přepracovaný plochý 2D hudební přehrávač se třemi režimy nad jednou drag-and-drop frontou: sekvenční <strong>Playlist</strong> (<code>Pauza po</code>, <code>Auto prolínání</code>, přejmenování kliknutím a ikony <code>.m3u/.m3u8</code> ve Windows), <a href="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/player_dual_v104.png"><strong>Dual Deck A&harr;B</strong></a> (1klik <strong>Beat <code>SYNC</code></strong>, rozsah Tempa <code>0.25&times;&ndash;4.00&times;</code> v režimech <code>4&times;/&plusmn;50 %/&plusmn;16 %</code>, chytré klávesy <code>F3</code>, 11bodové ploché knoby <code>HI/MID/LOW/FLTR</code> s výsuvným posuvníkem, pultové šavle a crossfader) i souběžné <strong>Vrstvy</strong>. Podporuje <strong>USB MIDI DJ kontrolery</strong> (Plug &amp; Play profily <code>DDJ-FLX4</code>/Universal, <strong>MIDI učení</strong>, obousměrné LED) + <strong>Externí audio mixpult</strong> (oddělené výstupy <strong>Deck A/B</strong> &amp; přemostění <code>EXT MIX</code>), rozšířený <strong>12efektový FX Rack</strong>, <strong>pultové svislé šavle Master &amp; Fade</strong>, WavePad, <strong>Interaktivní 10pásmový EQ</strong> s FFT, <code>.WAV</code> export, <code>+ Cue</code>, REST <code>/api/v1/player/*</code> a <strong>SIMapp Remote</strong>.</p>
    </td>
  </tr>
</table>

---

<a id="formaty"></a>
## Přenosné soubory představení

Každá součást vaší práce se ukládá do přehledných balíčků, které snadno zazálohujete nebo přenesete na jiný počítač v divadle.

<div align="center">
  <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/info_icons_master_v104b.png" alt="Registrované typy dokumentů SIMapp" width="760">
</div>

<details>
<summary>Formáty souborů a struktura archivů (<code>.simapp</code>, <code>.paint</code>, <code>.simcue</code>, <code>.midiset</code>, <code>.m3u</code>/<code>.m3u8</code>, <code>.zos</code>/<code>.mvr</code>/<code>.gdtf</code>/<code>.asc</code>/<code>.xml</code>, <code>.csv</code>/<code>.srt</code>)</summary>

| Přípona | Popis | Použití |
| :--- | :--- | :--- |
| **`.simapp`** | Nekomprimovaný `STORE` ZIP archiv představení (`paints.json`, `media/*`, `midi.json`, `midi_audio/*`, `subtitles.json`, `localstorage.json`, volitelně `lighting.zos`, `manifest.json`) | Horní lišta **Uložit / Načíst show** |
| **`.paint`** | Samostatný přenosný list Editoru s vrstvami, 49bodovou warp mřížkou, ořezy videa, kamerami, efekty a značkami | Editor &rarr; **Knihovna projektů** |
| **`.simcue`** | Samostatný časový scénář Cue Listu a 16 Cart padů (hnědá ikona `simcue_doc.ico`; zpětně načte i starší `.simcue.json`) | Cue List &rarr; **Uložit / Načíst Cuelist** |
| **`.midiset`** | Přenosná zvuková banka 64 padů (`manifest.json` + audio buffery + fadery, DSP FX a MIDI learn mapa); podporuje i import Ableton **`.als`** | Modul MIDI &rarr; **Uložit / Načíst sadu** |
| **`.m3u` / `.m3u8`** | UTF-8 hudební playlisty (`#EXTM3U`) s vlastní růžovou systémovou ikonou `m3u_doc.ico` a přímým otevřením do Hudebního přehrávače | Hudební přehrávač &rarr; **`.M3U` / Save** |
| **`.zos` / `.mvr` / `.gdtf` / `.asc` / `.xml`** | Soubory světelných pultů, 3D scén, profilů hlav a maker (jednotná fialová rodina ikon `zos/mvr/gdtf/asc/xml_doc.ico`) | Světelné pulty &rarr; **Show Converter / Načíst** |
| **`.csv` / `.srt`** | UTF-8 časované dvoujazyčné skripty jevištních titulků (čtečka scénářů inscenací navíc umí `.txt`/`.pdf`/`.docx`/`.doc`/`.odt`/`.fountain`/`.rtf`) | Titulky &rarr; **Načíst / Exportovat** |

</details>

---

<a id="pozadavky-limity"></a>
## Systémové požadavky, ověřený hardware a známá omezení

<div align="center">
  <img src="https://raw.githubusercontent.com/michaelsimandl-cell/SIMapp-releases/assets/info_system_requirements_cs_v104c.png" alt="Systémové požadavky, ověřený hardware a známá omezení SIMapp" width="100%">
</div>

<details>
<summary>Podrobná textová tabulka požadavků (Desktop, Síť, Mobil &amp; Známá omezení)</summary>

### Požadavky na stolní PC (`Windows x64`)

> **K uvedeným požadavkům:** Parametry vycházejí přímo z architektury SIMapp v kódu (**Electron `43.1.0`** + Chromium GPU, `--max-old-space-size=2048` limit V8 haldy, `4` vlákna dekódování videa, `512 MB + 512 MB` cache disku/médií, `D3D12VideoDecoder`, WebGL 2 PixiJS mřížky, WebRTC `10 Mbps` a nahrávání `1080p60` `.webm`).

| Oblast | Minimum (Cue, pulty &amp; 2D projekce) | Doporučeno (60fps videomapping, více kamer &amp; záznam) | Ověřené chování v kódu |
| :--- | :--- | :--- | :--- |
| **Operační systém** | **Windows 10 (64bit `x64`)** | **Windows 10 / 11 (`x64`)** | Balíčkováno pro Windows `x64` (NSIS) včetně `.sha256` součtů; hlídač jedné instance |
| **Procesor (CPU)** | `4`jádrový `x64` CPU | **`6–8+` jádrový moderní CPU** (`Intel Core i5/i7` 10.+ gen / `Ryzen 5/7` 5000+) | Runtime alokuje **`4` vlákna dekodéru videa**; rezerva pro souběžný RTSP/GoPro demux, MIDI DSP a záznam |
| **Operační paměť (RAM)** | **`8 GB` RAM** | **`16 GB+` RAM** | Hlavní V8 halda rendereru má strop **`2048 MB`** (`--expose-gc`) + OS, WebGL textury, audio buffery a video snímky |
| **Grafika (GPU &amp; dekodér)** | GPU s DirectX 12 a WebGL 2 (`d3d12.dll` v systému) | **Dedikovaná GPU (`>= 4 GB VRAM`, NVIDIA GTX/RTX / AMD Radeon)** nebo **Intel Iris Xe / Arc** | Aktivuje **`D3D12VideoDecoder`** + **`PlatformHEVCDecoderSupport`**; nouzové vypnutí v `Nastavení -> Vzhled` |
| **Diskový prostor (SSD)** | **`2 GB` volného SSD** (`~450 MB` app + `1 GB` cache) | **Rychlé NVMe/SATA SSD** s kapacitou pro vaše show | Chromium využívá `512 MB` disk cache + `512 MB` media cache; Multi-PC sync zvládá `.simapp` archivy až do **`2 GB`** |
| **Displeje &amp; projektory** | Hlavní monitor operátora `1280&times;720` | **`1920&times;1080`+ pultový monitor + `1–2` rozšířené displeje** | Oddělené výstupy HDMI/DisplayPort/USB-C napájejí bezrámečkový **Stage Presenter** a **Confidence monitor** |
| **Oprávnění &amp; zvuk** | **Správce (UAC)** při instalaci | **Správce (UAC)** + volitelný **VB-Audio Virtual Cable** | Instalátor (`perMachine: true`) zapisuje firewall pravidla, asociace přípon a volitelně `VBCABLE_Setup_x64.exe` |

### Síťové požadavky, periferie a mobilní zařízení

| Oblast | Minimální / Požadované nastavení | Poznámky a parametry z kódu |
| :--- | :--- | :--- |
| **Kabelová technická LAN** | `100 Mbps` Ethernet v režii | **`1 Gbps` kabelový LAN rozvod důrazně doporučen** mezi PC, světelným/zvukovým pultem a Wi-Fi AP pro spolehlivý OSC, Art-Net (`6454`), sACN (`5568`), TCP mosty (`3032`/`30000`/`51325`) a `10 Mbps` kamery |
| **Wi-Fi (mobily / GoPro)** | Stejná podsíť s **vypnutou izolací klientů (AP Isolation OFF)** | Doporučena vyhrazená **5 GHz Wi-Fi (802.11ac / Wi-Fi 6)**; izolace klientů blokuje mDNS (`5353`), UDP objevování (`3000`), ONVIF (`3702`) i přímé příkazy do pultů |
| **Kamery / MIDI / HID / BLE / FFmpeg** | Volitelně dle nasazení | Standardní **USB 3.0 UVC / HDMI** karty (`~30–80 ms` latence), **USB MIDI** (Akai APC Mini auto-map), **WebHID Stream Deck &amp; Footswitch**, **4k USB relé**, **Bluetooth LE** (`enable-web-bluetooth` pro probuzení GoPro), volitelný **`ffmpeg` v `PATH`** *(jen pro `Bezpečnost & Monitor` RTSP náhledy; hlavní Editor a Kamery dekódují RTSP nativně přes Node + WebCodecs)* |
| **Android APK (`SIMapp-Remote.apk`)** | **Android 6.0+ (`minSdkVersion 23`, target SDK `35`)** | Nativní Capacitor 7 Java aplikace (`~4 MB`); váže pultovou komunikaci natvrdo na **`TRANSPORT_WIFI`**; podporuje **USB-C UVC adaptéry** a `10 ms` Opus Stage Mic |
| **iPad / iOS / Webový prohlížeč** | Aktuální **iPadOS/iOS Safari** nebo **Chrome / Edge** v LAN + nepodepsaný `.ipa` | Adresa `http://<IP-PC>:3000` (nebo `https://<IP-PC>:3001` pro kameru/mikrofon); Direct příkazy předává přes hostitelské PC; CI generuje i `SIMapp-Remote-iPad.ipa` |

### Živě ověřený hardware &amp; známá omezení

| Oblast | Ověřený stav &amp; upřímné limity |
| :--- | :--- |
| **Živě ověřený hardware** | Světelné pulty (LAN TCP a UDP OSC), Behringer X32 (`UDP 10023` OSC a `/meters/0,2`), USB/HDMI UVC capture karty (`~30–80 ms` doložená latence zachycení), GoPro / RTSP IP kamery, Android APK i iPad Safari |
| **Cílové parametry přenosů** | Plátno Editoru běží na nativním VSync (nebo `30 FPS` Eco režim bez živé kamery); `.webm` záznam až `1080p60` (`14 Mbps` / `256 kbps`); mobilní WebRTC `6 Mbps` (`720p60`) / `10 Mbps` (`1080p60`), mikrofon `10 ms` / `48 kHz` / `128 kbps` Opus |
| **Známá omezení** | &bull; **Chybí syntetické benchmarky:** Výkon vícevrstvého 4K videa závisí na konkrétní GPU a HW dekodéru v počítači — v repozitáři není tabulka syntetických testů FPS.<br>&bull; **Nativní NDI / Spout2 &amp; HTTP MJPEG:** Přímé GPU sdílení přes `grandi` NDI a `@napolab/texture-bridge` Spout2/Syphon vyžaduje NDI Runtime; prohlížečová trasa `/ndi/stream.mjpg` vysílá `1280&times;720` HTTP MJPEG fallback (v tunelu a režimu schvalování chráněný přes `hasMediaOrNdiAccess`).<br>&bull; **Bezpečnostní náhled kamer:** Sekce `Bezpečnost &amp; Monitor` vyžaduje pro RTSP kamery `ffmpeg` v systémové cestě `PATH` (zatímco Editor a `Kamery / Wi-Fi Cam` dekódují RTSP nativně v Node + WebCodecs).<br>&bull; **Stage Mic HPF &amp; 3pásmový EQ:** Obsahuje **HPF (`20–250 Hz`)**, **3pásmový EQ**, Gain (`0–200 %`), potlačení ozvěny/šumu, VU metr a `setSinkId()` (bez interního kompresoru mikrofonu).<br>&bull; **Orientační pole v Nastavení:** Část polí v Nastavení (vlastní přepis portů, interval záloh `autosaveInterval`, počet rotujících záloh `backupCopies`) ukládá preferenční hodnoty — moduly v runtime používají vestavěné porty a `1500ms` IDB autosave + atomickou náhradu `.simapp_bak`.<br>&bull; **Rozsah inventáře &amp; Tour QR:** Spravuje kategorie, stavy, počty, DMX údaje a tisknutelné A4 **Tour QR štítky** se skenerem balení v Remote — neobsahuje fakturaci půjčovného. |

</details>

---

<a id="technicka-dokumentace"></a>
## Technická dokumentace (rozklikněte pro podrobnosti)

Potřebujete znát přesné síťové porty, protokoly, pravidla firewallu nebo detailní výčet funkcí? Stačí rozkliknout příslušnou sekci:

<a id="moznosti"></a>
<details>
<summary>Kompletní technický přehled funkcí (všech 12 modulů a provozních sekcí)</summary>

### 1. Pracovní prostředí, My Theater &amp; Multi-PC synchronizace
- **Architektura oken a záložek:** Integruje **12 technických modulů** (`Cue`, `Editor`, `Světelný pult`, `Zvukový pult`, `MIDI`, `Hudební přehrávač`, `Titulky`, `Kamery`, `Sdílení obrazovky`, `Smart světla`, `Output`, `Bezpečnost & Monitor`) v dokovaných záložkách nebo samostatných oknech (**Standalone** s přepínačem **Dock** a **F11 Solo Fullscreen**) a **6 provozních sekcí na Domovské obrazovce** (`Inscenace`, `Inventář`, `Tech Room`, `Ferman`, `Kontakty`, `Připojení`).
- **Vzhled, jazyk, diagnostika &amp; nápověda:** Synchronizovaný **Tmavý / Světlý motiv**, vlastní **barevný akcent pro každé divadlo/scénu**, kompletní **české a anglické (`CS`/`EN`) rozhraní**, ploché **Nastavení aplikace**, karta **Systém &amp; stav SIMapp** (doba běhu, datum instalace, poslední restart OS, živé CPU/RAM) s exportem anonymizovaného **`.zip` balíčku diagnostiky** (`diagnostics-bundle.js`), opravené vrstvení okna obnovy záloh, vyhledávací **`?` / `Ctrl+/` Klávesové zkratky**, potvrzení ukončení s tlačítkem **Uložit projekt** a **53kapitolová přepracovaná F1 Nápověda** rozdělená do 7 skupin.
- **Kokpit My Theater (`theater`):**
  - Při otevření divadla paralelně připojuje uložené světelné, zvukové, smart i Astera systémy (`10s` automatické znovupřipojení s respektováním ručního odpojení) a umí plynule přepínat mezi více divadly.
  - Sdružuje 12dlaždicový rozcestník, karty stavu připojení + QR kód, ploché **Řízení programu** (`CUR / NEXT` náhled, `GO [SPACE]`, přepínač mezerníku, tlačítko Confidence a Seznam Cue, příjem povelů z mobilu), globální **Event Log** a **vestavěnou Gmail schránku** (`IMAP :993` + Atom záloha / `SMTP :465`).
  - Časové a inspicientské nástroje: **Foyer odpočet** (oranžové varování od `30 min`, červené od `10 min`, automatický posun na další den po uplynutí více než 10 min od začátku), **Stopky jednání** (`Start`, `Přestávka`, `Pokračovat`, `Konec`, `Reset`), **Todo seznam úkolů** (export do `.txt`) a **náhled 5 nejbližších akcí z fermanu** od dnešního dne.
- **Synchronizace více PC (Multi-PC Sync):**
  - Síťová synchronizace přes LAN nebo HTTPS tunel (`/api/sync/*`, chráněno 6místným PINem, limit projektu `2 GB`) ve směru **Push** nebo **Pull** pro **7 volitelných oblastí**: Aktivní projekt `.simapp`, Inscenace, Ferman, Inventář, Kontakty &amp; tým, Profil divadla (automaticky odebírá PINy a hesla k e-mailu) a Zvukový pult &amp; mix.
  - Podporuje **Chytré sloučení (zachová unikáty)** i **Plné přepsání (zrcadlo)** a před každým importem vytváří obnovitelnou zálohu (`latest_sync_backup.json` + tlačítko **Vrátit poslední sync**).

### 2. Cue Engine (`Cue`), Timecode, Show Book &amp; Companion (`/api/v1/*`)
- **Cue List, Plochý Inspector &amp; Cart pady:** **11sloupcová tabulka Cue** doplněná o mřížku **16 Cart padů**. Tlačítko **`+ Add Cue`** otevírá dlaždicový **Tile Picker** s vyhledáváním a zakládá čisté prázdné Cue (`0s` pre-wait/duration/post-wait, manuální pokračování, `1000ms` S-křivka). Inspector obsahuje živý SVG graf **Fade &amp; Envelope** s tlačítky `Cut / 0.5s / 1.5s / 3s` a přepínačem křivky `S-Curve / Linear`.
- **Vícekanálové Cue Audio, Playlisty &amp; Panic Fade:** Na úrovni Cue `PreWait`, `Duration`, `PostWait`, u každé úlohy vlastní `Delay (s)`; ploché ikony **`GO` (`Space`)**, **`STANDBY CUE`**, **`Fade All`**, **`Panic Fade 1.5s` (`Ctrl+Shift+P`)** pro plynulé ztišení audia/playlistů/Smart světel/Stage mobilů, **`Panic`**, **`Preload` (`L`)**, **`Reset` (`R`)**, A4 export **`Show Book` PDF** (`showbook-export.js`), zelený **`Stage Plan`** náhled a `LIVE MODE`. Zvukové Cue i Playlisty umí směrování na konkrétní výstupy (`Stereo`, `Mono`, `Ch 1–8`, `Pair 3-4 / 5-6 / 7-8`) a **Auto-Ducking** (`Normal`, `Duckable`, `Trigger`).
- **SMPTE Timecode &amp; Stream Deck / Bitfocus Companion:** Modul **`timecode-engine.js`** přijímá **MIDI Timecode (MTC)**, linkový **Audio LTC** nebo interní **zkušební hodiny** (`24`, `25`, `29.97 DF`, `30 fps`) pro automatické spouštění `HH:MM:SS:FF` řádků. Vestavěné REST/WS API (`/api/v1/*` na `:3000`) spolupracuje se Stream Deckem a Companionem.
- **Externí OSC &amp; ukládání:** Poslouchá na **`UDP :53001`** příkazy `/simapp/cue/go`, `/simapp/go`, `/simapp/panic`, `/simapp/stop`, `/simapp/cue/start/<číslo>`; umí import/export samostatného **`.simcue`** (i staršího `.simcue.json`) i načítání z balíčku `.simapp`.
- **Všech 16 ověřených typů úloh (Tasks):**
  - **Světla &amp; pulty:** Lighting Console OSC, ETC Eos OSC (`eos-osc`), grandMA OSC (`gma-osc`), QLab OSC (`qlab-osc`), Smart světla (`smart-lights`).
  - **Zvuk &amp; MIDI:** Audio Cue (`audio`), Audio Playlist (`audio-playlist`), Audio pult OSC (`audio-osc`), **MIDI nota / pad sampleru** (`midi` — přímý výběr padu např. `1/2` + `Fade In / Fade Out (ms)` i klasické MIDI kanál/nota/velocity).
  - **Projekce, titulky &amp; jeviště:** **Přepnutí sheetu v Editoru** (`sheet-switch`, `next`/`prev` přes `broadcastToAllFrames` + `BroadcastChannel`), **Jevištní titulky** (`subtitles` — přesné **`goto-id` podle ID titulku**, `next`, `prev`, `blackout`, `goto`), aktualizace Confidence monitoru (`confidence-update`), Stopky jednání (`theater-timer`), Gong do foyer (`bell` 1/2/3), Interní ovládání Cue (`cue-control`) a **Stage mobil / rekvizita** (`stage-device`: text, barva, obrázek, video, zvuk, start/stop mikrofonu, stop zvuku, blackout, ping, odchod).
- **Webová plocha (`/control` &amp; PC-to-PC Bridge):** PINem chráněný přenos celé plochy SIMapp do prohlížeče i v rámci Bridge v **WebRTC GPU 60 FPS** (`VP9`/`H.264`) s automatickým záložním **MJPEG streamem** (`33ms`/30fps s přeskakováním beze změny snímků) přes LAN, HTTPS i Tailscale (`100.64.0.0/10`), přímé přihlášení bez probliku PIN klávesnice, vyvýšená telemetrická lišta (kvalita signálu/Ping/Jitter, kodek/FPS/Mbps, trasa, rozlišení/čas běhu), zadokovaná klávesnice v režimu Fullscreen a okamžité odpojení operátora.

### 3. GPU Editor (`Editor`) — Videomapping, média, kresba, efekty &amp; značky
- **5vrstvé hybridní plátno &amp; 80krokové Zpět/Vpřed (`1200&times;800`):** Kombinuje WebGL PixiJS vrstvu médií (`#media-viewport`), 2D kresbu (`#main-canvas`), procedurální 2D efekty (`#fx-canvas`), neveřejné jevištní značky (`#marks-canvas`) a náhled (`#preview-canvas`) s řízením hloubky `renderZone` (`UNDER_ALL`, `BETWEEN`, `OVER_ALL`), skupinami **`Linked Groups`** a hlubokou **80krokovou historií Zpět/Vpřed** (`Ctrl+Z` / `Ctrl+Y` i tlačítko v horní liště).
- **49bodová (`7&times;7`) nelineární deformace mřížky:** Každá vrstva média, kamery, tvaru nebo textu má vlastní síť `7&times;7` bodů (`72` trojúhelníků). Umožňuje rohové škálování, zámek poměru stran klávesou `Shift`, volnou deformaci každého uzlu přes **`Alt+Tah`**, tahání stran `N/S/E/W`, `Reset Mesh`, `Fill Sheet` a `Fit Grid` (ořez kolem neprůhledných pixelů `alpha > 4`).
- **Ořez &amp; výřez podle deformace (`Crop &amp; Slice`):** `Edges` (`0–95 %` z každé strany + rychlé půlení `1/2`), `Corners` (8bodové zkosení rohů) a `Shapes` (`Obdélník`, `36bodový kruh/ovál`, `Kosočtverec`, `Trojúhelník`), počítané přes bilineární mapování tak, aby výřez přesně sledoval i pokřivenou warp síť.
- **Maskování, booleovské operace &amp; GPU filtry:** Spojení více tvarů (**`Merge to Shape`**), vyříznutí otvoru (**`Subtract Hole`**), výplň tvaru živým FX (**`Fill Shape with Live FX`**); **Alfa maskování siluetou (`Insert Into Layer`)** pomocí vlastního shaderu `AlphaMaskMeshMaterial` s režimy `Cover`/`Contain`/`Stretch`, vnitřním zoomem `25–300 %` a posunem `X/Y`; režimy prolnutí `NORMAL`/`ADD`/`MULTIPLY`, tónování barvou a GLSL filtry `ChromaKeyFilter` (klíčování) a `GrayFilter`.
- **Video &amp; zvukový engine:** Plynulé nahrávání snímků do GPU přes `requestVideoFrameCallback` (+ ticker záloha), **rychlost videa** (`0.1x–4.0x` posuvník + předvolby `0.25x–4x` ve vlastnostech, `0.1x–10.0x` v dolní liště, zachování výšky tónu `preservesPitch`), **zpětné přehrávání (`Play Reverse`)**, smyčka `Loop`, ořezy `In`/`Out`, `Delay (ms)`, zvukové `Audio Fade In (0.5s)`, zesílení mikrofonu vzdálené kamery **`0–200 %` s VU metrem**, plovoucí mix `Media Mixer` pro všechna média na plátně a `250ms` **hlídač záseků videa** (automatický micro-seek a obnova HW dekodéru).
- **Kreslení, texty, tvary &amp; tekuté efekty:**
  - **Text (`8` efektů):** Katalog písem s kategoriemi, zarovnání, rozestupy znaků a řádků, Stín, Obrys, Pozadí a 8 stylů (`solid`, `neon`, `shadow3d`, `gradient`, `chrome`, `outline`, `glass`, `glitch`).
  - **Kreslení (`13` štětců + vlastní obrázkový štětec):** `7` klasických (`Tužka`, `Štětec`, `Zvýrazňovač`, `Kaligrafie`, `Čárkovaná`, `Šipka`, `Rovná čára`) + `6` efektových (`Neon`, `Duha`, `Třpytky`, `Laser`, `Pastel`, `Sprej`) + guma.
  - **Tvary (`10` předloh + vlastní mnohoúhelník + `8` efektů):** Kruh, Obdélník, Štít, Trojúhelník, Hvězda, Šestiúhelník, Pětiúhelník, Kosočtverec, Srdce, Kapsle a vlastní polygon převáděné do ostrých PNG vrstev.
  - **Tekuté FX efekty (`6` motorů):** `Láva`, `Krev`, `Kouř`, `Voda`, `Plazma`, `Tekutá barva` s tloušťkou, rychlostí (`0.02–4`), zpožděním startu (`0–300 s`), `Instant Line` (okamžité vykreslení) a gravitačním rozlitím klávesou **`X`** (ochranný strop `30–45` částic).
  - **Neveřejné jevištní značky (`Marks`) &amp; izolované ztlumení:** Rovné i volné značky a objekty označené příznakem `MARK` zmizí na plátně diváků po zapnutí **`Hide Marks`** nebo **`Hide in Presenter`** — a současně se ztlumí **pouze** zvuk těchto skrytých vrstev, aniž by to přerušilo ostatní média.
  - **Okamžité přejmenování &amp; plynulé přechody sheetů:** Dvojklik na název vrstvy nebo pole `Name` automaticky vybere celý text k okamžitému přepsání (`Enter` uloží). Přechody **`Cut`**, **`Dip to Black`** a VSync **`Pixi Ticker Crossfade`** (`0.0–10.0 s`, smoothstep křivka `out + in = 1.0`, čekání `<= 110 ms` pre-roll na dekódování videa, nepřerušovaný zvuk i kamery při shodném ID vrstvy), automatický posun Auto-Advance (`>= 0.5 s`) a **`85ms` ochrana krokování `Šipka nahoru/dolů`** vždy přesně po jednom sheetu.

### 4. Multi-Screen Presenter, Output kalibrace, Confidence &amp; NDI Kamera
- **Multi-Screen Stage Presenter (`presenter`):** Umožňuje otevřít nezávislé projekční výstupy `Output 1..N` na libovolných displejích s vlastní rolí (`Plné zrcadlo`, `Pouze titulky`, `Čisté plátno`, `Živá kamera`, `Výřez`), spouštět je hromadně tlačítkem `Launch All Enabled`, zapnout tichý **`Blackout (B)`** a **`Freeze (F)`**.
- **Output kalibrace (`output`), Záznam &amp; Výběr zdroje NDI:** `4&times;4` CSS `matrix3d` **8bodová projektivní homografie**, Soft-Edge Feather (`0–25 %`), korekce barev (`Black Lift 0–25 %`), předvolby `V1–V3`, HD záznam `.webm` (`1920&times;1080 @ 60 fps`) a **`1280&times;720` HTTP MJPEG stream** na `/ndi` a `/ndi/stream.mjpg` s přepínačem zdroje (`Presenter / Kamera / Oboje PiP`), samostatným výběrem webkamery a přenosem audia.
- **Confidence Monitor (`confidence`):** Backstage přehled pro jeviště s reálným časem, stopkami (`STANDBY` po `30 s` nečinnosti), aktuálním/dalším Cue, scénou, kontrolním seznamem a spuštěním **GO** mezerníkem.
- **Sdílení obrazovky (`screenshare`):** Skladač `1920&times;1080` pro rozvržení `1&times;1`, `1&times;2H`, `1&times;2V`, `2&times;2` ze zachycených oken/monitorů (`electronAPI.getDesktopSources()`) s klíčováním barvy, průhledností, rotací, převrácením, `12` režimy prolnutí a přímým vkládáním do Editoru.
- **HD záznam &amp; HTTP MJPEG LAN stream:** Nahrává výstup Presenteru v **`1920&times;1080 @ 60 fps` do `.webm`** (`VP8`/`VP9`/`H.264` + `Opus`; Editor cílí na `14 Mbps` video / `256 kbps` audio). Živý přenos do LAN běží jako **`1280&times;720` HTTP MJPEG stream (`30` nebo `60 fps`)** na trasách `/ndi` a `/ndi/stream.mjpg` (porty `3000`/`3001`, JSON stav na `/ndi/status`). *(Pozn.: Jde o čistý HTTP `multipart/x-mixed-replace` MJPEG přenos, nikoliv proprietární NewTek NDI SDK; pro klasické NDI vyhledávání v síti lze volitelně použít externí nástroje NewTek NDI Tools.)*

### 5. Kamery (`Camera`) — Jednotný 4kartový video řetězec
Dostupný v modulu `Kamery` (`1&times;1` až `2&times;2` mřížka `1920&times;1080` s klíčováním, převrácením a barevnými filtry) i přímo v nástroji `Add Camera` v Editoru:
1. **`Cam` (USB / HDMI UVC):** Lokální webkamery, virtuální kamery i HDMI capture karty (`720p60` / `1080p60`; latence capture karet typicky `~30–80 ms`).
2. **`Wi-Fi Cam` (IP / RTSP / RTMP):** Vlastní **Node `RtspStreamClient` bez povinného FFmpeg** (`rtsp`/`rtsps` přes TCP prokládaně i UDP RTP, Basic i Digest MD5/SHA-256 autorizace, H.264 / H.265 HEVC / MP2T / RFC 2435 JPEG; volitelný `ffmpeg` fallback pro starší kodeky), HTTP MJPEG, periodické snímky (`65 ms`), HLS `.m3u8`, HTTP/UDP MPEG-TS (`UDP 8555`), interní **`RTMP` server (`TCP 1935`)**, ONVIF WS-Discovery (`UDP 3702`), mDNS (`UDP 5353`), skener podsítě a HW WebCodecs `VideoDecoder` (`maxReadyQ = 2`).
3. **`GoPro` (Přímé Open GoPro):** Připojení přes USB-C (`172.2X.1YZ.51` + starší HERO8 API), Wi-Fi Hotspot (`10.5.5.9` přes systémové `netsh`), LAN/COHN HTTPS, RTMP příjem (`TCP 1935`), pasivní UDP (`:8554`) a **Web Bluetooth `BLE` probuzení kamery**; vlastní `MpegTsDemuxer`, 12bajtový RTP buffer pořadí paketů (`8 ms` flush), keepalive (`1800 ms`) a HW WebCodecs dekódování H.264/HEVC.
4. **`Remote Cam` (Mobilní WebRTC + Stage Mic):** `720p` (`6 Mbps`) nebo `1080p` (**`10 Mbps`**) `@ 60 fps` přes WebRTC (`H.264` &gt; `VP8`, zámek orientace, podpora USB-C HDMI/UVC adaptérů na Androidu, cíl video jitteru `16 ms`) + **jevištní mikrofon z telefonu** (`10 ms` / `48 kHz` / `128 kbps` Opus do WebAudio se zesílením `0–200 %`, VU metrem a směrováním výstupu např. do `VB-Cable` přes `setSinkId()`).

### 6. Světelné pulty, Show Converter &amp; Chytrá světla (`Světla`, `Smart`)
- **Samostatné plochy pultů &amp; protokoly:** Vyhrazené pracovní plochy pro **MA Lighting grandMA3** (`UDP 8000` OSC + volitelný obousměrný `SIMapp_MA3_Bridge.lua` přes `UDP 9000` + Web Remote `:8080`), **MA Lighting grandMA2** (`TCP 30000` Telnet CLI + Executory `1.1–8.10` + Web Remote `:80`), **ETC Eos Family** (`TCP 3032` SLIP/1.0 a `UDP 8000` obousměrný OSC + Direct Selects), **Art-Net DMX** (`UDP 6454`), protokoly **ChamSys MagicQ**, **Avolites Titan**, **QLC+**, **Resolume Arena** a **Generic Console** (`OSC 127.0.0.1:8000` jako výchozí stav při čisté instalaci), včetně **3krokového Show Converteru** (**MVR**, **GDTF**, **USITT ASCII**, **Eos CSV**, **grandMA3 Lua/XML**, **grandMA2 Macro XML**).
- **Oddělené režimy Channels vs. Playbacks &amp; lišta `LIVE DESK`:** Samostatná 96prvková paměť stavu pro **`CH 1–96` (modrá)** a **`PB 1–96` (rudá)** ve 4 bankách po 24 šavlích (`1–24`, `25–48`, `49–72`, `73–96`, přepínání `[` / `]`), včetně rudých tlačítek **`REC`** na jednotlivých faderových pásech, hromadného výběru `SEL`, stabilních faderů sladěných s realitou pultu, živé lišty **`LIVE DESK`** (bez duplicitních číselných štítků), příkazové řádky (`1 @ 50`) a vloženého **Remote panelu** (8 maker, 21 světelných efektů, kanály `1–512`).
- **Master Playback, cyklická smyčka Cue &amp; vícevrstvé efekty:** `GO` (`Space`), `Pause`, `Back` (`Backspace`), spolehlivé cyklické projíždění celého Cue listu přes více vln od konce zpět na `Cue 1` s ochranou proti dialogu `Edit Stack`, ukazatel `CUR / NEXT` a průběhu prolínání, Master fader + `FULL` flash, `Blackout` (`Shift+B`), záznam snímku `Record Cue (Snapshot)`, dílčí zpoždění s kruhovými oblouky, `Smooth` DMX stream (`0–3 s`), `Unmerge` okno, **Barvy** (`17` palet + Pickr kolo), **Beam** (Focus/Zoom/Iris/Strobo/Prisma/Frost), **Pozice** (`0–255` Pan/Tilt XY plocha + `6` předvoleb), **Vícevrstvé efekty** (nezávislé sloty napříč fadery bez přepisování předchozích, vypínač `No Effect`, `21` efektů + kruhové posuvníky Speed/Size/Offset + vlastní Editor efektů) a ukládání/načítání JSON `.zos` (+ rozpoznání binárních show souborů světelného pultu).
- **Chytrá světla &amp; jevištní efekty (`smartlights`):** Podporuje **11 protokolů** — **WLED** (`UDP DDP 4048`, až 1000 px), **Astera** (`Art-Net 6454` CRMX, CCT `1750–20000K`, limit baterie, pixel profily až `128ch`), **sACN E1.31** (`UDP 5568`), **Shelly Gen1–3**, **Philips Hue**, **TP-Link Tapo** (KLAP v2), **Elgato Key Light** (`:9123`), **WiZ** (`UDP 38899`), **Govee LAN** (`UDP 4003`), **Tuya Cloud** a **Generic HTTP** — přes univerzy `0–63999` a DMX kanály `1–512` s `11` divadelními efekty (+ Cue Fade/BPM Beat/Duo), **Ableton Link (`UDP 20808`)**, skupinami, scénami, **230V ochranou výrobníku mlhy (Hazer Guard)** *(chrání zásuvky před All ON/Presety/Dimmerem/FX; globální Smart `Blackout` však vypíná všechny zásuvky)* a řízením jevištního telefonu/rekvizity.

### 7. Digitální zvukové pulty (`audio`)
- **Podporované pulty (11 pracovišť + 32k Audio):** Vyhrazené čisté studio plochy bez pozadí pro **Yamaha CL / QL / TF / DM** (`TCP RCP 49280`), **Soundcraft Ui12 / Ui16 / Ui24R** (`WS 80` obousměrný most), **Allen &amp; Heath SQ / Avantis / dLive / Qu / CQ** (`TCP MIDI 51325` + Surface Overview + SoftKeys + Cue `ah:*`), **Behringer / Midas X32 &amp; M32** (`UDP 10023`), **Behringer X-Air** (`UDP 10024`), **Behringer WING** (`UDP 2223` + `User 1/2` + `,sff`), **DiGiCo SD &amp; Quantum** (`UDP 8000/8001`) a **Obecné OSC** — s jednotnými šavlemi, průvodci zapojením při přepnutí, vazbou NIC síťovky + Ping testem a **32kanálovým ASIO/Dante směrováním zvuku**.
- **Bezpečné připojení bez přepisu scény:** Kliknutí na `CONNECT` posílá pouze **čtecí dotazy bez argumentů** (`/xinfo`, `/info`, `/meters`, `/xremote`), takže pult na živém představení nepřepíše; odeslání celého mixu do hardwaru vyžaduje potvrzení tlačítka **`SYNC TO`**.
- **Mixážní plocha, Světlý/Tmavý motiv &amp; Bézierův Live RTA:** `10` bank faderů (`Ch 1–32`, `Aux 1–8`, `FX 1–8`, `Bus 1–16`, `Matrix 1–6`, `DCA 1–8`), Main LR/Mono, **Sends on Fader (`SOF` Bus 1–16)**, **Mute Groups 1–6**, skupinové propojení `Gang`, **Stereo Link** (`chlink`/`buslink`), `CLEAR SOLO`, `MUTE ALL`, **`100ms` živé VU metry + plynulý Bézierův 64pásmový RTA** (`/meters/0,1,2,15` s průsvitnými sloupci a peak-hold značkami), **Preamp** (analogový Headamp `-12..+60 dB`, `+48V`, Trim, `Ø 180°`, HPF `20–400 Hz`), grafický **4pásmový parametrický EQ** ve Světlém i Tmavém režimu, **Gate / Expander / Compressor** křivky s redukcí zisku, směrování do sběrnic/Pan, přehled Routing (AES50/Card/XLR) a vyvolání **Scén** (`/-action/goscene`).

### 8. 64padový MIDI sampler (`midi`) &amp; Jevištní titulky (`subtitles`)
- **64padový sampler &amp; DSP rack:** Pevná matice `8&times;8` (`8` sloupců &times; `8` řádků; v každém sloupci hraje 1 pad s automatickým prolínáním, celkem až 8 zvuků současně), okamžité zobrazení padů při `Load Show` bez blokování CPU (sloučené single-flight načítání, dekódování vlnky až při kliknutí, tichý sekvenční preload skladeb `<= 48 MiB` a **přímý diskový stream přes `local-media://` pro velké soubory `> 48 MiB`** s nulovou zátěží RAM), `8` sloupcových faderů (`M`/`S`/VU) + Master (`25 FPS` metry + Panic), **16 Master DSP efektů** (`Lowpass`, `Bass Boost`, `Echo`, `2.5s Reverb`, `Highpass`, `Distortion`, `Tremolo`, `Flanger`, `Trance Gater`, `Bitcrusher`, `Phaser`, `Vinyl Brake`, `Pitch Shift`, `Auto-Pan`, `Beat Repeat`, `Sub-Bass`), kvantizace na BPM (`30–300`, `none` až `8 bars`/trioly), `sine`/`cosine` Fade In/Out, smyčka/ořez `IN/OUT`, rychlost `0.1–3.0x`, ladění `±24 st`, **Web MIDI** pravý klik Learn a obousměrné LED mapování (**Akai APC Mini** auto-map), balíčky `.midiset`, import z Ableton `.als` i přehrávání na pozadí při otevřeném Editoru.
- **Jevištní titulky:** Striktě UTF-8 **`.csv` a `.srt`** soubory, dvoujazyčné zobrazení (pod sebou, vedle sebe nebo 2 samostatné boxy), **`15` písem**, tučné písmo/barva/velikost (`0.5–3.0x`)/globální X-Y i individuální styl na řádek, přesné **adresování v Cue podle ID titulku (`goto-id`)**, časovač Autoplay (`0.5–60 s`), odpočet Auto-Follow, **2krokové zhasnutí (`2-Step Blank Mode`)**, ostrá vektorová `1920&times;1080` projekce v Presenteru a čistě průhledné zobrazení v Editoru.

### 9. Provoz divadla (`Ferman`, `Inscenace`, `Stage Plot`, `Kontakty`, `Inventář`, `E-mail`)
- **Interaktivní Stage Plot (72 symbolů), Půdorys divadla &amp; Kabeláž (`Shows → Stage Plot & Wiring`):** Plnohodnotné CAD studio (`stageplot-symbols.js` + `show-stageplot.js`) s **72 divadelními symboly** ve **3 kategoriích** (*Světla & efekty (32)*, *Zvuk, mikrofony & nástroje (24)*, *Jeviště, video, napájení & rigging (16)* vč. `FHR 500/1000/2000`, `Halogen / 500W / 1kW`, `LED Wash`, `1-Tube Truss`, `Snow/Fire Machine`, reproduktorů `Speaker / Line Array / Front Fill / Surround Spk` i přepracovaného `Projector`), **barvou filtru / výplně** a **poznámkami k zařízením** (jak u světel Show, tak individuálně pro zděděná světla z plánu divadla — s volitelným zapnutím **Poznámky u techniky** pro tiskové štítky na plánku a tabulky v Print Studiu i **Show Book PDF**), přímým tažením **`Truss`** (`Box`) i **`1-Tube`** přímo z lišty, kopírováním **`Ctrl+C` / `Ctrl+V`** se zachováním velikosti a rotace, neotočenými nápisy při rotaci světel, **6 barevnými kabely**, CAD nástroji `Zóna / Jeviště` a `Zeď / Čára`, `Na šířku / Na výšku`, **velikostí sálu `Standard / Large (+40%) / XL (+75%)`**, plynulým **Zoomem** podle kurzoru, nástrojem **Posun (`Pan`)**, tažením prázdné plochy / `Mezerníkem`, viditelnými posuvníky a režimem **`Expand`**, škálováním `25 %–160 %`, ikonami bez textu, klikacími ručními čarami, děděným **Půdorysem divadla** (vč. skrytí/obnovení prvků na úrovni show), párováním inventáře bez duplicit i sloupců `Category / Light # / Count` a ostrým **HiDPI** průhledným A4 PDF tiskem bez přípon `[Venue]`. Otevírá se i přes zelený **Stage Plan** v Cue, světelných pultech i Android Remote (bez spuštěné show zůstává čistě prázdný).
- **Ferman (Rozvrh):** Lokální režim **Karet** a měsíčního **Kalendáře** plus živá vícelistá synchronizace **Google Tabulek** (`4` listy paralelně, sloučení `Všechny listy`, kopírování do lokálu), automatická detekce přelomu sezóny/roku a živá **detekce kolizí** překrývajících se časů u **Místa konání**, **Techniky (Inspice/Garant)**, **Sdílených herců**, **Inscenačního týmu** a **Přiřazeného vybavení ze skladu**.
- **Inscenace &amp; čtečka scénářů:** `5`kartový detail inscenace (`Přehled &amp; tým`, `Tech Rider`, `Stage Plot &amp; Kabeláž`, `Rozvrh &amp; inventář`, `Scénář &amp; média`) + `7`kartový editor, vestavěná **čtečka scénářů** (`.txt`, `.pdf`, `.docx`, `.doc`, `.odt`, `.fountain`, `.rtf`) a A4 **Tiskové &amp; PDF studio** (`Kompletní karta`, `Call Sheet`, `Tech Rider`, `Stage Plot &amp; Setup` včetně QR kódů).
- **Kontakty &amp; 8kategoriální inventář:** Adresář týmu obohacený o přiřazení v inscenacích, filtry rolí, kopírování kontaktů a PDF/CSV export. Inventář pokrývá **8 kategorií** (`Světla`, `Efekty`, `Zvuk`, `Video`, `Rekvizity`, `Kabely`, `Nářadí`, `Ostatní`) se stavy (`Volné`, `Přiřazené`, `Ve skladu`, `V opravě`, `Rozbité`, `Ztracené`, `Vyřazené`), hromadnými úpravami, dělením počtu kusů mezi více inscenací, DMX/Patch údaji, kompresí fotek, importem/exportem CSV/JSON a A4 PDF tiskem.
- **Divadelní e-mail &amp; čistá hlavička My Theater:** Kliknutí na čistý název či logo scény otevře okno **Edit Theater Details** (`Stage Plan`, `Import`, `Export`, `Smazat`). Přímý TLS (`465`) / STARTTLS (`587`) `AUTH LOGIN` klient nabízí bajtově přesné načítání **Gmail IMAP (`993`)**, dekódování hlaviček RFC 2047 (UTF-8/ISO-8859-2/Windows-1250) i souvislých Base64/Quoted-Printable těl bez testovacích zbytků a automatické generování A4 příloh v PDF (Inscenace, Call Sheet, Tech Rider, Ferman, Tým, Inventář).

### 10. Mobilní ekosystém (`SIMapp Remote` Android APK &amp; iPad PWA)
- **Spuštění na Uložených připojeních &amp; obnova spojení:** Aplikace vždy bezpečně otevírá seznam **Uložených připojení** (`BĚŽÍ` / `OVĚŘUJI` / `OFFLINE` sondování) se skenerem QR a 6místného PINu, zámkem obrazovky (`FLAG_KEEP_SCREEN_ON`), automatickým přechodem (`LAN -> .local mDNS -> Cloud Tunnel`), `380ms` kontrolou pultu při návratu na popředí (`DPng`) a `1600ms` watchdogen tichých polotevřených WebSocketů.
- **Samostatný Direct režim pultů v Android APK (bez spuštěného PC):**
  - Nativní Java vrstva **`NativeConsoleBridge`** (`Capacitor 7`) váže UDP i TCP sockety přímo na Wi-Fi rozhraní (`TRANSPORT_WIFI`, mimo mobilní data) a řídí pulty **zcela samostatně bez počítače**.
  - **Behringer X32/M32 (`UDP 10023`), X-Air (`10024`), WING (`2223`), ETC Eos (`3032`):** Hlasitosti v `10` bankách, Sends on Fader (`SOF`), `SOLO` (`/-stat/solosw`), `Mute Groups 1–6` (`/config/mute`), 3místný `Headamp` Gain &amp; `+48V`, interaktivní 4pásmový EQ, Gate/Comp, Stereo Link a **`140ms` živé VU metry** (`/meters/0,1,2`) s `450ms` ochranou proti ozvěně a plynulou aktualizací bez ztráty posunu.
  - **Lighting Console (Direct LAN TCP + UDP OSC):** Kanály `1–48`, Playbacky `1–48`, Master, Blackout, `GO`/`Back`, automatické načtení názvů kanálů, barevné palety / 2D HSV plocha a `20` efektů.
  - *(Webové prohlížeče a iPad PWA nemají přímé UDP/TCP sockety, proto transparentně přeposílají Direct příkazy přes připojené SIMapp PC pomocí `DIRECT_OSC`.)*
- **Stage režim, vzdálená kamera &amp; mikrofon:** Ovládání Cue GO/Stop, zrcadlení jevištních povelů/rekvizit, **`10 Mbps` 1080p60 WebRTC kamera** (na Androidu včetně externích USB-C UVC adaptérů) a **`10 ms` Opus jevištní mikrofon**.

</details>

<a id="porty"></a>
<details>
<summary>Technická tabulka podporovaných pultů, protokolů a síťových portů</summary>

| Integrace | Protokol / Přenos | Výchozí port(y) | Možnosti |
| :--- | :--- | :--- | :--- |
| **SIMapp Remote Web / Companion / Failover API** | HTTP + REST (`/api/v1/*`, `/api/failover/*`) + WS + UDP | `TCP 3000`, `UDP 3000` | Ovládání z mobilu, Stream Deck &amp; `.companionconfig` API, Hot-Backup failover zrcadlo, LAN majáky |
| **USB MIDI DJ pulty &amp; externí mixpulty** | Web MIDI + oddělené audio výstupy (`setSinkId`) | Class-Compliant USB MIDI / Audio | Startovací profily (`DDJ-FLX4`, Universal), 1klik MIDI učení, obousměrné LED a split výstupy Deck A/B |
| **Šifrovaný tunel pro kameru a mikrofon** | HTTPS + WSS (vlastní TLS certifikát) | `TCP 3001` | Vyžadováno prohlížeči pro WebRTC `getUserMedia` kameru a jevištní mikrofon |
| **Externí Cue OSC Server** | OSC přes UDP | `UDP 53001` | Příjem `/simapp/cue/go`, `/simapp/go`, `/simapp/panic`, `/simapp/cue/start/<číslo>` |
| **Behringer / Midas X32 &amp; M32** | OSC přes UDP | `UDP 10023` | Obousměrné fadery, SOF, MuteGrp 1–6, SOLO, Headamp, EQ/Dyn, `/meters` |
| **Behringer X-Air (XR12/16/18)** | OSC přes UDP | `UDP 10024` | Řízení 18 vstupů / 6 sběrnic, Headamp/+48V, živé měřáky `/meters/1` |
| **Behringer WING / DiGiCo SD** | OSC přes UDP | `UDP 2223` / `UDP 8000 / 8001` | Plné plochy WING (`User 1/2`, 4 Stereo Mains, MuteGrp) a obousměrný DiGiCo Worksurface |
| **Allen &amp; Heath SQ / Avantis / dLive / Qu** | MIDI přes TCP | `TCP 51325` | Přehled Surface Overview, NRPN šavle, SoftKeys, scény a Cue automatizace |
| **Yamaha CL / QL / TF / DM** | Yamaha RCP přes TCP | `TCP 49280` | StageMix banky, Headamp Trim, scény (`ssrecall_ex`) a přímý Wi-Fi Remote most |
| **Soundcraft Ui12 / Ui16 / Ui24R** | WebSocket / HTTP | `TCP 80` | Živý WS most (`SETD`), vícebankové šavle, Mute/Solo a synchronizace s Remote |
| **Lighting Console (TCP + OSC + Web)** | TCP binární + UDP Discovery/OSC + HTTP | Přímé LAN porty pultu | Kanály 1–96, Playbacky 1–96, CUR/NEXT cue sync, vyhledání v síti, Web UI |
| **Art-Net DMX světla &amp; Astera** | Art-Net (`0x5000` / `ArtPoll`) přes UDP | `UDP 6454` | 512kanálové DMX univerzy, živý odposlech DMX, AsteraBox ART7 CRMX |
| **Chytrá světla (WLED / sACN / WiZ / Govee / Elgato)** | DDP / E1.31 / LAN UDP / Bridge HTTP | `UDP 4048`, `5568`, `38899`, `4003`, `TCP 9123` | **11 protokolů**: WLED pásky, Astera CRMX, sACN, Shelly, Hue, Tapo KLAP v2, Elgato Key Light, WiZ, Govee LAN, Tuya, HTTP |
| **Projektory PJLink &amp; Wake-on-LAN** | PJLink Class 1/2 (TCP) + WoL Magic Packet | `TCP 4352`, `UDP 9` | Dynamické čtení vstupů `%1INST ?` (vč. Epson), napájení, shutter &amp; 1klik Start / Shutdown sálu |
| **Ableton Link synchronizace tempa** | Ableton Link (`_asdp_v` multicast UDP) | `UDP 20808` (`224.76.78.75`) | Bezdrátová synchronizace BPM a taktu mezi MIDI samplerem a Smart světly |
| **Přímé USB HID &amp; USB relé (GPIO)** | WebHID + WebSerial (`9600 baud`) | USB HID / Serial | Natívní **Elgato Stream Deck** (v2 JPEG bez Companionu), **USB Footswitch** a 4kanálové relé **LCUS / Arduino** |
| **Živé titulky pro diváky (`/subtitles-live`)** | HTTP + Server-Sent Events (SSE) + QR | `TCP 3000`, `TCP 3001` | Tiché OLED černo-bílé zrcadlení titulků přes QR kód do mobilů publika na Wi-Fi sálu |
| **MA3/2, Eos, Hog 4, ONYX, Titan, ChamSys, QLC+, Resolume** | OSC / Telnet / SLIP / HTTP WebAPI / WS | `UDP 8000/7001/7700/7000`, `TCP 30000/3032/4430/9999` | 11 vyhrazených světelných ploch, pultové šavle, návody zapojení a Direct Remote |
| **USB-DMX převodníky &amp; MIDI Show Control** | WebSerial DMX + USB MIDI SysEx / LTC | USB Serial + USB/Audio | **ENTTEC DMX USB Pro / Open DMX** (`FTDI/CP210x/CH340`), **MSC SysEx Out**, MTC/LTC výstup &amp; LED |
| **Nativní NDI &amp; Spout2 / Syphon** | NDI (`grandi`), Spout2 / Syphon (`@napolab/texture-bridge`), HTTP MJPEG | Přímé GPU + `:3000` / `:3001` | GPU výstup z hlavního procesu (`SIMAPP-PRESENTER` / `SIMAPP-SPOUT`) + prohlížečový `/ndi/stream.mjpg` fallback |
| **PTZ kamery (VISCA přes IP)** | Sony VISCA přes UDP / TCP | `UDP 52381`, `UDP 1259`, `TCP 5678` | 8směrný D-Pad, Zoom/Focus, Power, Home, Presety, automatický ping i spouštění z Cue |
| **Přímé živé GoPro** | Open GoPro HTTP + BLE + UDP / RTMP | `UDP 8554`, `TCP 1935` | USB-C (`172.2X.1YZ.51`), Wi-Fi (`10.5.5.9`), RTMP H.264, Web Bluetooth probuzení |
| **Wi-Fi / IP kamery** | RTSP / RTSPS / MJPEG / HLS / ONVIF / RTMP | `UDP 8555/3702`, `TCP 554/1935` | Čistý Node demuxer bez FFmpeg, Digest autorizace, WebCodecs H.264/HEVC, snímky |
| **Divadelní e-mailový klient** | Gmail / Seznam / O365 IMAP &amp; SMTP | `TCP 993`, `TCP 465 / 587` | Vestavěná schránka + TLS/STARTTLS odesílání příloh A4 PDF |

</details>

<a id="spolehlivost-bezpecnost"></a>
<details>
<summary>Technické detaily spolehlivosti, zabezpečení PINem, TLS certifikátu a firewallu</summary>

### Spolehlivost při představení a obnova stavu
- **Čistý start představení:** Při běžném spuštění SIMapp vyčistí rozpracovaná dočasná data show (média Editoru, MIDI sadu, rozjeté titulky), aby představení nikdy nezačínalo se zbytky minulé zkoušky — přitom bezpečně zachová uložená divadla, IP adresy pultů i Ferman.
- **Ochrana proti nechtěnému zásahu:** Blokuje nechtěný reload stránky (`F5` / `Ctrl+R`, pro vynucený restart platí `Ctrl+Shift+R`), chrání zavření okna vycentrovaným dialogem **Uložit projekt / Ukončit aplikaci**, hlídá platnost monitorů při odpojení displeje a při ukončení vrací výchozí směrování zvuku přes `SoundVolumeView.exe`.
- **Aktivní hlídače (Watchdog) a zálohování:**
  - `250ms` **hlídač záseků videa** v Editoru automaticky oživí zaseknutý hardwarový dekodér (`±0.02 s` micro-seek / obnova).
  - `4000ms` **hlídač spojení s pulty a LAN** + `250ms` bezpečnostní **detektor černého obrazu kamery** (`3 s` práh) upozorňují v modulu Bezpečnost &amp; Monitor.
  - Průběžný `1500ms` debounced IndexedDB autosave, **atomický zápis archivu `.tmp` &rarr; `.simapp_bak`** při ukládání `.simapp` a automatický **obnovitelný snímek před Multi-PC synchronizací** (`latest_sync_backup.json`).
  - Mobilní aplikace využívá Wake Lock + kontroly po návratu z pozadí (`380ms` kontrola spojení Lighting Console, `1600ms` ukončení polotevřených WebSocketů) a automatický failover (`LAN -> .local mDNS -> Cloud Tunnel`). *(Pozn.: Electron automaticky nerestartuje spadlý proces okna — před představením vždy uložte show a cue.)*

### Bezpečnost ovládání po LAN, firewall a TLS port `3001`
- **Autorizace a blokování:** Přístup k WebSocket příkazům, vzdálené ploše `/control` (podepsané `HttpOnly` session cookies), Multi-PC synchronizaci `/api/sync/*`, Companion `/api/v1/*`, odchozímu `FETCH_URL` proxy (SSRF blokace privátních rozsahů) i bezpečnostnímu API chrání kryptografický **6místný PIN** (`crypto.timingSafeEqual`). Pět chybných pokusů během 10 minut vyvolá `60s` prodlevu na localhostu nebo **trvalé zablokování IP** (`blockedDevices`), doplněné volitelným **schvalováním operátorů**, serverově vynucenou rolí **`Ovládání` vs `Pouze náhled (Monitor)`**, CORS/CSRF kontrolou a okamžitým vyhozením klienta (`4001`).
- **Varování samopodepsaného certifikátu (`:3001`):** Protože mobilní prohlížeče vyžadují šifrované HTTPS/WSS pro kameru a mikrofon (`getUserMedia()`), SIMapp generuje vlastní lokální **RSA 2048bitový samopodepsaný X.509 certifikát** (`simapp-tls-cert.json`, platnost 365 dní) na portu `3001`. Prohlížeče v telefonu při prvním otevření `:3001` zobrazí varování nedůvěryhodného certifikátu, které stačí jednorázově potvrdit — případně lze použít Android `.apk` nebo HTTPS tunel.
- **Nešifrované protokoly pultů &amp; MJPEG náhled:** Protokoly pro divadelní pulty (X32/X-Air OSC, Art-Net, přímý Lighting Console TCP/UDP, HTTP `:3000`) jsou z povahy nešifrované a určené do oddělené technické LAN sítě. Náhledové trasy `/ndi`, `/ndi/stream.mjpg` a `/api/stage-media/:id` procházejí kontrolou `hasMediaOrNdiAccess()` (přes Cloud Tunnel nebo při zapnutém schvalování vyžadují PIN a schválení, v přímé lokální LAN zůstávají pohodlně dostupné pro přijímače). Webové mobilní záložky neukládají PIN trvale do paměti a exporty divadel automaticky odstraňují hesla.
- **Pravidla firewallu:** Instalátor `SIMapp.Setup.exe` (`perMachine` NSIS) a první spuštění serveru registrují pravidla Windows Defenderu pro `SIMapp.exe` a technické TCP/UDP porty (`3000`, `3001`, `1935`, `3032`, `3702`, `4048`, `5353`, `5568`, `6454`, `8000`, `8001`, `8554`, `8555`, `8810`, `8811`, `8830`, `9000`, `10023`, `10024`, `2223`, `30000`, `51325`, `53000`, `53001`), soubory obsahují i dávkové pomocníky (`oprava_firewallu.bat`, `Povolit_Firewall_SIMapp.bat`) a odinstalátor pravidla uklidí.

### Podpis kódu a kontrolní součty
- **Windows (`SIMapp.Setup.exe`):** Instalátor je aktuálně **nepodepsaný** (bez komerčního EV Authenticode podpisu v CI). **Windows SmartScreen** proto může při stažení zobrazit varování o neznámém vydavateli. CI automaticky generuje samostatné soubory kontrolních součtů **`.sha256`** pro Windows, Android i iPad, a veřejný kanál `SIMapp-releases` využívá také **SHA-512** (`latest.yml`).
- **Android (`SIMapp-Remote.apk`) &amp; iPad (`.ipa`):** Android APK je v CI podepisováno stabilním PKCS12 klíčem (`signingConfigs.simapp`), díky čemuž aktualizace zachovávají uložené pulty a PINy; CI rovněž vytváří nepodepsaný balíček `SIMapp-Remote-iPad.ipa` + `.sha256`.

</details>

<a id="jazyky"></a>
<details>
<summary>Kódovací jazyky, technologie, přehled verzí a licence</summary>

| Oblast aplikace | Kódovací jazyky a klíčové technologie |
| :--- | :--- |
| **Zastoupení kódovacích jazyků** | **JavaScript (65,9 %)**, **HTML (25,4 %)**, **CSS (7,8 %)**, **Java (0,8 %)**, **PowerShell / NSIS (0,2 %)** *(15,2 MB čistého autorského kódu bez zrcadlené kopie a cizích knihoven)* |
| **Desktop aplikace** | **JavaScript (ES6+)**, **Electron `43.1.0`**, **Express 5**, **HTML5**, **CSS3**, `electron-builder` (Windows NSIS `x64` + `.sha256`), `electron-updater` |
| **Grafika &amp; video engine** | **PixiJS / WebGL** (`AlphaMaskMeshMaterial`, 49bodová warp síť, GLSL filtry), **`D3D12VideoDecoder`**, **WebCodecs (`VideoDecoder`)**, `grandi` NDI + `@napolab/texture-bridge` Spout2/Syphon |
| **Síť, kamery &amp; pulty** | **Node.js** (`dgram`, `net`, `ws`, vlastní `MpegTsDemuxer`, `RtspStreamClient`, `RtmpIngestServer`, `PtzViscaManager`, 512k `dmx-monitor.js`), **Lighting Console TCP/OSC**, **OSC**, **Art-Net DMX**, **BLE**, **WebRTC + WebAudio (`10 ms` Opus + HPF/EQ)**, **Web MIDI** |
| **Mobilní aplikace** | **Capacitor 7** (nativní Android `.apk` + nepodepsaný iOS/iPad `.ipa`), **PWA** (`sw.js`, iPad/iOS a mobilní prohlížeč) |

### Přehled verzí a licence
- **`v1.0.4` (Aktuální vydání):** **11 Zvukových &amp; 11 Světelných pultů, Scene Crossfade, Soft-Edge Blend, PJLink &amp; Acoustic Delay** (samostatné studio pulty pro **Yamaha CL/QL/TF/DM** [`TCP RCP 49280`], **Soundcraft Ui12/16/24R** [`WS 80`], **Allen &amp; Heath SQ/Avantis/dLive/Qu** [`51325`], X32 **Surface Overview** + plynulý **Scene Crossfade &amp; Recall Safe**, i světelné plochy **Hog 4** [`7001`], **Obsidian ONYX** [`8000`], **Avolites Titan** [`WebAPI 4430`], **ChamSys MagicQ**, **QLC+**, **Resolume Arena**; ploché pultové šavle i v **Přehrávači** + **12efektový FX Rack**; víceprojektorový **Soft-Edge Blend** [`1.0–3.5&gamma;`] &amp; Black Uplift; **PJLink Class 1/2 [`:4352` vč. Epson `%1INST ?`] + Wake-on-LAN [`:9`] Start / Shutdown sálu**; a **Acoustic Delay &amp; Sub-Alignment Finder** [`chirp TOF ms/m`, otočení polarity, zápis zpoždění do X32/sběrnic]); **USB-DMX, NIC Probe, USB HID Stream Deck / Relé, Ableton Link &amp; Offline AI Titulky** (512k **USB-DMX** přes `WebSerial` [**ENTTEC Pro / Open DMX**], **NIC Binding** &amp; kontrola podsítě/Ping/TCP, **MSC SysEx** &amp; **SMPTE MTC/LTC Out**, profily LED zpětné vazby, **MIDI Pad FX Rack**, **Ableton Link [`UDP 20808`]**, **Ch 1–32** ASIO/Dante zvuk; přímý **USB HID Stream Deck** [`WebHID JPEG` bez Companionu], **USB Footswitch** a **4k USB sériové relé**; přepracované **Smart Studio s 11 protokoly** [`+Elgato :9123`, `WiZ :38899`, `Govee :4003`, `11 FX` vč. Cue/BPM/Duo, Astera Kelvin DMX]; **Offline AI Auto-Follow** titulky [`whisper.cpp` / Windows SAPI / WebSpeech] + **divácký QR `/subtitles-live`**; a **27 typů akcí v Cue** s formuláři pultů, PJLink &amp; USB relé); **SIMapp Remote v1.0.4 parita &amp; 48 Automatických CI Testů** (**11 Zvukových** [`DIRECT_TCP`/`DIRECT_WS`] + **12+ Světelných** [`DIRECT_HTTP`] Direct pultů přes `TRANSPORT_WIFI`, mobilní **MIDI Pad FX**, **X32 Overview**, **Hot Cues 1&ndash;4**, **5 EQ presetů**, dlaždice **Teleprompter** v Tech Room i mobilu, **Pre-Flight / Failover** štítky, **17kapitolová nápověda** &amp; skryté lišty; `npm test` [**24** testů jádra/protokolů] + `npm run test:ui` [**24** živých UI testů = **48** celkem] v CI; ikony `.simcue`/`.m3u`/`.mvr/.gdtf/.asc/.xml`; **53kapitolová F1 Nápověda**; Windows `.exe`, Android `.apk`, iOS `.ipa` &amp; `.sha256`). Kompletní seznam vydání v [**Releases**](https://github.com/michaelsimandl-cell/SIMapp-releases/releases).
- **`v1.0.3`:** **Přepracovaný plochý 2D Hudební přehrávač Show Music Player (`Alt+P`), Beat SYNC, USB MIDI DJ pult &amp; Externí mixpult** (3 režimy nad jednou frontou: **Playlist** s `Pauza po`, `Auto prolínání`, přejmenováním kliknutím a ikonou `.m3u/.m3u8` `m3u_doc.ico`; **Dual Deck A&harr;B** s 1klik **Beat `SYNC`** BPM + fáze, rozsahem Tempa `0.25&times;&ndash;4.00&times;` [`4&times;/&plusmn;50 %/&plusmn;16 %`], chytrým ovládáním klávesnicí [`F3`], plochými 11bodovými knoby `HI/MID/LOW/FLTR` s výsuvným posuvníkem a pultovými šavlemi + crossfaderem; a souběžné **Vrstvy**; plus **USB MIDI DJ kontrolery** [profily `Pioneer DDJ-FLX4 / DDJ-400`, `Universal 2-Deck MIDI`, 7/14bit CC, relativní jogy + dotyk talíře, 1klik **MIDI učení**, obousměrná LED odezva &amp; `Test LED`], **Externí mixpult** [oddělené audio výstupy **Deck A/B** + `EXT MIX` Unity 0 dB bypass], WavePad, masteringový **10pásmový EQ** s FFT, REST `/api/v1/player/*` &amp; sync se **SIMapp Remote**); **Spolehlivost show, Pre-Flight, Failover, Companion, Tour Bundle &amp; Teleprompter** (**1klik Pre-Flight kontrola** Cue/Přehrávače/MIDI/Editoru/Displejů/Titulků/Pultů; **Hot-Backup Failover** zrcadlo s tichým držením &amp; převzetím; generátor **Bitfocus Companion (`.companionconfig`) &amp; Stream Deck** nad `/api/v1/*`; samostatná karta **Teleprompter** oddělená od **Confidence Monitoru** + **Panic Jump v Titulkách [`Ctrl+F`]** + mobilní ovládání; **Portable Tour Bundle** na USB + **Show Diff** porovnání a sloučení Cue; **Poznámky režie ke Cue** synchronizované se **SIMapp Remote** + HTML/schránka export); **Zkušební přehrávač v Cue, Foyer hlášení, Stage Mic EQ &amp; Tour QR** (tempo `50&ndash;150 %` s **Pitch Lockem** &amp; `A&ndash;B Loop`; **Hlášení do foyer**; **Stage Mic HPF `20&ndash;250 Hz` + 3pásmový EQ**; A4 **QR štítky inventáře**); **Živý 512k DMX Monitor, Profily světel &amp; VISCA PTZ** (Art-Net/sACN `4&times;128` monitor &amp; **Channel Check**, **Mini knihovna profilů**, **VISCA PTZ** přes `UDP 52381/1259`, `TCP 5678`); **Nativní NDI / Spout2, Diagnostika ZIP &amp; 44kapitolová Nápověda** (hlavní `grandi` NDI + `@napolab/texture-bridge` Spout2, **Systém &amp; stav SIMapp** + 1klik anonymizovaný `.zip` log, oprava vrstvení zálohy, **44kapitolová F1 Nápověda** s čerstvými náhledy &amp; `.sha256` kontrolní součty). Kompletní seznam vydání v [**Releases**](https://github.com/michaelsimandl-cell/SIMapp-releases/releases).
- **`v1.0.2`:** **Vícevrstvé světelné efekty, monitor `LIVE DESK`, cyklická smyčka Cue &amp; plynulý Bézierův Audio Live RTA** (nezávislé sloty světelných efektů napříč více fadery bez přepisování předchozích kanálů, vypínač `No Effect`, kruhové oblouky u posuvníků Speed/Size/Offset/Fade/Delay, stabilní fadery sladěné s realitou pultu, živá lišta `LIVE DESK` bez duplicitních číselných štítků, spolehlivé cyklické projíždění celého Cue listu přes více vln od konce zpět na `Cue 1` s ochranou proti dialogu `Edit Stack`, plynulá Bézierova křivka **64pásmového Audio Live RTA** s průsvitnými sloupci a peak-hold značkami na živých datech pultu + ověřený Světlý i Tmavý motiv a CS/EN překlady napříč Zvukem i Světly na PC a Android Remote); **Kompletní plochý Studio redesign celé aplikace, Titulky, Kontakty &amp; 90&deg; fadery Světel a MIDI** (jednotný Studio vzhled modulů **Kamery**, **Sdílení obrazovky**, **Smart světla**, **Rozcestník**, **Připojení**, **Bezpečnost &amp; Monitor**, **Inventář**, **Ferman** a kompaktní `26&times;26` tlačítka akcí v **Kontaktech**; čistý **Flat Studio** modul **Titulků** bez rušivých prvků; podbarvené 16padové **Cue Cart** boxy; otočené **90&deg; ploché fadery** u světelných pultů a v **MIDI**; odstraněná 3D tlačítka napříč aplikací; sjednocený **Pickr** kruhový výběr barvy, posuvníky a scrollbary na desktopu i mobilu; oddělená záložka **Stage Plotu** od karty **Inscenace**; jednotná okna **Upravit inscenaci / inventář / ferman / přiřazení** a stabilita MIDI Web Audio DSP); **Přesná telemetrie CPU/RAM dle Správce úloh Windows &amp; Hloubkové uvolnění RAM napříč `<iframe>` moduly** (měření CPU podle `% Processor Utility` s centrálním 2s samplerem a rozpadem zátěže SIMapp v tooltipu, funkční progress bar pro SIMapp Working Set i hloubkový úklid V8 GC / `webFrame.clearCache()` / neaktivních MIDI, Audio a Editor bufferů); **Okamžité načítání velkých show v MIDI &amp; Diskový Audio Stream** (odstraněny souběžné reloady napříč `workspace.html` / `midi.js` / `main.js`, okamžité vykreslení matice padů při `Load Show`, dekódování waveformy v Editoru až na kliknutí u skladeb `<= 48 MiB` s jemným sekvenčním preloadem na pozadí a **přímý diskový stream přes `local-media://`** pro velké soubory `> 48 MiB` bez zatížení RAM/CPU); **Přepracovaný PC-to-PC SIMapp Bridge &amp; Web Remote Desktop `/control`** (**WebRTC GPU 60 FPS** přenos s automatickým **MJPEG** záložním režimem `33ms`/30fps, okamžité přihlášení z uložených připojení bez probliku PIN klávesnice pomocí `streamToken` i kompatibility se staršími hostiteli, podpora Tailscale `100.64.0.0/10`, vyvýšená telemetrická lišta oddělená barevnou linkou s ukazateli Signál/Ping/Jitter, Kodek/FPS/Mbps a Uptime, pozadí sladěné s motivem SIMapp a zadokovaná klávesnice ve Fullscreenu); interaktivní **72symbolový Stage Plot &amp; Kabeláž** v **Shows** (přímé nástroje **`Truss`** i **`1-Tube`**, **Barva filtru / výplně** a **poznámky k zařízením** jak u světel show, tak pro zděděná světla ze sálu s volitelným zapnutím **Poznámky u techniky** pro tisk/PDF, kopírování **`Ctrl+C`/`Ctrl+V`** se zachováním velikosti a rotace, `FHR 500/1000/2000`, `Halogen / 500W / 1kW`, `Speaker / Line Array / Front Fill / Surround Spk`, přepracovaný `Projector`, `Snow/Fire Machine`, neotočené texty při rotaci světel, velikost sálu `Standard / Large / XL`, plynulý Zoom u kurzoru, nástroj **`Posun (Pan)`** / tažení prázdného místa / `Mezerník` + viditelné posuvníky + `Expand`, škálování `25%–160%`, výběr ručních čar, skryté názvy, **HiDPI** průhledný A4 PDF tisk bez `[Venue]`, **párování inventáře** bez duplicit i sloupců `Category / Light # / Count`) + děděný **Půdorys divadla** (`Na šířku/výšku`, CAD zóny a stěny, okamžité uložení na disk přes `Save Floor Plan` s ochranou proti přeplnění úložiště a úsporným JSON bez duplicitních PNG); čistá klikací hlavička **My Theater** (`Stage Plan`, `Import`, `Export`, `Smazat` v okně Upravit) + opravený **Gmail IMAP/SMTP MIME/Base64** dekodér s čistými výchozími údaji; jednoklikový zelený náhled **Stage Plan** v Cue, světelných pultech i SIMapp Remote (čistě prázdný bez spuštěné show); **tlačítko `Load Show`** a celočerné tlačítko hlavního menu v liště + čistý start aplikace + sjednocené EN/CS tooltipy + bezpečnostní audit (podepsané `HttpOnly` `/control` cookies, NDI/média PIN, SSRF ochrana, Monitor RBAC); A4 **Show Book PDF** (`showbook-export.js`) včetně kompletních polí inventáře; přepracovaný **SIMapp Remote Studio UI** (plný denní **Světlý i Tmavý režim** pro Audio, Světla, MIDI a Launcher s `Inter` `font-display: swap`, 6záložková spodní lišta s tlačítkem `Uložené`, přímý start přes vektorové logo rovnou na Uložená připojení, Cue Live Fade/Stop, Editor Redo + Presenter lišta, **Kapesní Stage Hub** a sjednocené CS/EN překlady Remote i SIMapp PC) a přímé samostatné Android Wi-Fi UDP i TCP mosty bez PC (**A&amp;H SQ/Avantis** `51325`, **DiGiCo** `8000`, **grandMA3/MA2**, **ETC Eos** `3032 SLIP`, **Art-Net** `6454`, **X32/X-Air/WING**); **SMPTE Timecode** (`MTC` / `Audio LTC` / `Zkušební hodiny` v `24–30 fps`) a vestavěné REST/WS API pro **Stream Deck &amp; Bitfocus Companion** (`/api/v1/*` na `:3000`); **Multi-Screen Presenter Outputs** (`Zrcadlo` / `Titulky` / `Čisté plátno` / `Kamera` / `Výřez`) + samostatný přepínač **NDI Kamery / PiP** s lokální volbou kamery a přenosem audia; vícekanálové směrování audia **`Ch 1–8`**, **Auto-Ducking**, **Audio Playlisty** a jemný **`Panic Fade 1.5s`** (`Ctrl+Shift+P`); **80kroková historie Zpět/Vpřed** v Editoru + plochý `Media Audio Mixer`, proporčně přizpůsobené dokované **MIDI** (`4/4` bez ořezu), položka **Minimalizovat na lištu** v hlavním menu pod Zmenšit okno, responzivní `/control` lišta, dlaždicový **Tile Picker**, živý SVG graf **Fade &amp; Envelope**, aktualizovaná F1 i mobilní nápověda a nové hladce **zaoblené squircle ikony (28 %)** pro Windows plochu, instalátor i Android/PWA. Kompletní seznam vydání v [**Releases**](https://github.com/michaelsimandl-cell/SIMapp-releases/releases).
- **`v1.0.1`:** Dedikované plochy v plochém designu pro **grandMA3** (`OSC` + Lua Bridge + Web Remote), **grandMA2** (`Telnet 30000` + Web Remote) a **ETC Eos** (`TCP 3032` SLIP + Direct Selects); 3krokový **Show Converter** mezi světelnými pulty (MVR, GDTF, USITT ASCII, Eos CSV, MA3/MA2 XML); samostatné zvukové pulty **Behringer X-Air** (`10024`), **Behringer WING** (`2223` + přímé mobilní ovládání v APK), **Allen &amp; Heath SQ/Avantis** (`TCP MIDI 51325` + Cue `ah:*`) a **DiGiCo SD/Quantum** (`8000/8001`); výchozí režimy **Generic / Generic OSC** po instalaci; sjednocený zelený Switcher zcela vlevo s ikonkou hvězdičky u všech pultů; firewall pravidla pro TCP `3032/30000/51325`; 40kapitolová Nápověda s mapami tlačítek; plochý redesign **Program Control**, **Nastavení aplikace**, **Klávesových zkratek**, dialogu ukončení s tlačítkem **Uložit projekt**, **lišty přehrávání videa**, **posuvníků v Properties** a okna **NDI &amp; IP Stream Manager**; a responzivní **fadery světelných i zvukových pultů**. Kompletní seznam vydání v [**Releases**](https://github.com/michaelsimandl-cell/SIMapp-releases/releases).
- **`v1.0.0`:** Sjednocené číslování desktopu i Android APK; opravy přímého ovládání Lighting Console a Behringer X32 Direct (`SOLO`, `MuteGrp`, 3místný `Headamp`, `/meters` VU, vazba Wi-Fi LAN a `262 KB` UDP buffer); barevné oddělení Channels (modrá) a Playbacks (rudá); čistá Cue bez předvyplněných akcí, MIDI Pady `1/2` + fade a vazba titulků přes ID; plynule rolovací seznam 13+ listů Google Sheets ve Fermanu; v Editoru izolované ztlumení jen skrytého média, přepis názvu dvojklikem, rychlost videa `0.1x–4.0x` + zpětný chod, `85ms` jednokrokové `Šipky nahoru/dolů`, VSync ticker Crossfade (`<= 110ms` video pre-roll) a vzdálená cloudová pojistka Ed25519 (režim Trial &amp; povinné aktualizace).
- **Licence a podmínky veřejné edice:** **SIMapp Studio Suite** a **SIMapp Remote** jsou proprietární software autora **Michaela Simandla** (**všechna práva vyhrazena**). Veřejná vydání obsahují automatické aktualizace a připravený režim Trial/Licence.

</details>

<br>

<div align="center">
  <sub><strong>SIMapp Studio Suite</strong> &bull; Autor: <strong>Michael Simandl</strong> &bull; Veřejná vydání: <a href="https://github.com/michaelsimandl-cell/SIMapp-releases/releases">github.com/michaelsimandl-cell/SIMapp-releases/releases</a></sub>
</div>
