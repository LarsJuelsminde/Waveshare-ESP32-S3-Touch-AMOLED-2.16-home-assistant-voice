# 🤖 Panel AMOLED

ESPHome-firmware til **Waveshare ESP32-S3-Touch-AMOLED-2.16**. Boardet bliver til et touchpanel til Home Assistant med et levende ansigt og en lokal stemmeassistent.

![Ansigterne](faces_preview.png)

## ✨ Funktioner

| | |
| --- | --- |
| 😊 Ansigt | 9 udtryk: glad, griner, søvnig om natten, overrasket, forelsket, blink, mistænksom, sur og svimmel. Øjnene følger bevægelse, og panelet bliver svimmelt, hvis man ryster det |
| 🎙️ Stemme | Lokalt vækkeord ("Okay Nabu", "Hey Jarvis") og Assist fra Home Assistant |
| 🔌 Kontakter | 4 felter til tænd/sluk |
| 💡 Lys | 4 felter til lys |
| 🎵 Musik | Titel, kunstner, play/pause, frem/tilbage og lydstyrke |
| 📊 Sensorer | Batteri, spændinger, temperaturer, hældning, bevægelse, Wi-Fi, RTC og oppetid |
| 🔋 Strøm | Skærmen dæmpes og slukker. Den vågner ved berøring, bevægelse, knap eller stemme |

Swipe til venstre og højre mellem siderne: **Ansigt → Kontakter → Lys → Musik → Sensorer**. Tryk på ansigtet for at tale, og hold fingeren på det for at se det næste udtryk.

## 🧰 Det skal du bruge

| | Krav |
| --- | --- |
| 🖥️ Board | Waveshare ESP32-S3-Touch-AMOLED-2.16 |
| ⚙️ ESPHome | 2026.12 eller nyere |
| 🏠 Home Assistant | ESPHome-integrationen og en stemme-pipeline (Assist) |
| 🌐 Internet under build | Buildet henter skrifttyper, ikoner, vækkelyd og vækkeordsmodeller |
| 🔋 Batteri | Valgfrit. Uden batteri skjuler batteri-ikonet sig selv |

## ✅ Skal ændres før første build

- [ ] **🔐 Lav `secrets.yaml`** ved siden af konfigurationen. Brug `secrets.example.yaml` som skabelon, og kopiér aldrig andres værdier.

  | Nøgle | Indhold |
  | --- | --- |
  | `api_encryption_key` | 32 tilfældige bytes som base64 (44 tegn, slutter på `=`). Lav en med `openssl rand -base64 32` |
  | `ota_password` | Et stærkt kodeord til opdateringer over Wi-Fi |
  | `wifi_ssid` | Navnet på dit Wi-Fi (2,4 GHz) |
  | `wifi_password` | Kodeordet til dit Wi-Fi |
  | `fallback_password` | Kodeord til reserve-hotspottet (mindst 8 tegn) |

- [ ] **🏷️ Enhedsnavn:** `name` og `friendly_name` øverst i filen. Hver enhed på netværket skal have sit eget navn.
- [ ] **🔌 Entiteter til felterne:** `k1_entity` til `k4_entity` (Kontakter) og `l1_entity` til `l4_entity` (Lys). Alle tænd/sluk-entiteter virker: `switch.`, `light.`, `fan.` og `input_boolean.`.
- [ ] **✏️ Navne på felterne:** `k1_name` til `l4_name`. Cirka 12 tegn kan være der.
- [ ] **🎵 Musikafspiller:** `music_entity` (en `media_player.`) og `music_name` (rummet, der vises på siden).

Alt det, du normalt retter, står samlet i `substitutions:` øverst i `panel-amoled.yaml`. Resten af filen behøver du ikke røre.

## 🏠 Opsætning i Home Assistant

1. ⚡ Flash første gang via USB-C. Senere opdateringer kan ske over Wi-Fi.
2. ➕ Tilføj enheden, når Home Assistant finder den, og indtast din `api_encryption_key`.
3. ☑️ Gå til **Indstillinger → Enheder og tjenester → ESPHome → din enhed → Konfigurer**, og sæt flueben i **Tillad enheden at udføre Home Assistant-handlinger**. Uden det sker der ingenting, når du trykker på felterne og musikknapperne.
4. 🗣️ Vælg en stemme-pipeline til enhedens Assist-satellit.

## 🔍 Bør tjekkes

| | Indstilling | Standard | Ændr den, hvis |
| --- | --- | --- | --- |
| 🌍 | Sprog på skærmen | Dansk | Du vil have et andet sprog. Teksterne står under Texts og sidetitlerne øverst. Statusord for musik, batteri og sensorsiden står i lambdaerne længere nede |
| 🕐 | Tidszone | `Europe/Copenhagen` under `time:` | Du bor et andet sted |
| 🌙 | Nattetimer (søvnigt ansigt) | `night_from: 23`, `night_to: 6` | Dine nætter ser anderledes ud |
| 🎨 | Ikoner | Material Design Icons, skrevet som `"\U000F109F"` | Du vil have andre ikoner. Find dem på [pictogrammers.com](https://pictogrammers.com/library/mdi/) |
| 👀 | Øjnenes retning ved tilt | `tilt_sign_x`, `tilt_sign_y`, `spin_sign` | Øjnene bevæger sig den forkerte vej. Sæt fortegnet til `"-1"`. Er op/ned og venstre/højre byttet om, så byt `ax` og `ay` i face-tick-lambdaen |
| 🗣️ | Vækkeord | `okay_nabu`, `hey_jarvis` | Du vil have andre fra ESPHomes micro-wake-word-modeller |

## 🎛️ Valgfri finjustering

- ⏱️ **Skærmens timeouts** i sekunder (0 = aldrig): `bat_dim_s` 20, `bat_off_s` 60, `usb_dim_s` 300, `usb_off_s` 0.
- 📶 **Strømbesparelse på Wi-Fi:** `power_save_mode: light` sparer på batteriet. Sæt den til `none`, hvis svar eller musik hakker.
- 🔋 **Vækkeord på batteri:** kontakten "Vækkeord på batteri" i Home Assistant slår vækkeordet fra, når panelet kører på batteri.
- 😜 **Sjove ansigter:** `mood_every_s`, `mood_chance` og `mood_hold_s`.
- 🌀 **Følsomhed for bevægelse:** `gyro_wake_dps` (øjnene begynder at følge med) og `gyro_dizzy_dps` (svimmelt ansigt).
- 🎨 **Farver:** `c_`-værdierne øverst, som hex RGB.

## ⚠️ Kendte begrænsninger og fejlfinding

- 📐 Antallet af sider og felter ligger fast. Du kan ændre, hvad de styrer, men ikke hvor mange der er.
- ⏳ Første build tager 5 til 15 minutter. Advarsler om GPIO45, tflite "shadows a parameter" og OTA-kodeordet er harmløse.
- 🔈 Mikrofon og højttaler deler ét I2S-ur, så lyden kører med 16 kHz. Det er fint til tale, men musik lyder tyndt.
- 🔋 Batteri-%, spændinger og PMU-temperatur læses direkte fra registrene i AXP2101. Ser en værdi forkert ud, er det de lambdaer, du skal kigge på.
- ❌ `Invalid key format`: din `api_encryption_key` er ikke gyldig base64. Lav en ny.
- 🚫 `not permitted to perform Home Assistant actions`: lav trin 3 under Opsætning i Home Assistant.

## 🔒 Før du deler din egen kopi

- [ ] Del kun `panel-amoled.yaml`, aldrig `secrets.yaml`. Læg `secrets.yaml` i `.gitignore`.
- [ ] Tjek, at der ikke står kodeord eller nøgler direkte i YAML-filen. Alt skal være `!secret`.
- [ ] Skift dine egne entitets-ID'er ud med neutrale eksempler, hvis filen bliver offentlig. De viser, hvilke enheder du har derhjemme.

## 📁 Filer

| Fil | Indhold |
| --- | --- |
| `panel-amoled.yaml` | Hele ESPHome-konfigurationen |
| `secrets.example.yaml` | Skabelon til din egen `secrets.yaml` |
| `faces_preview.png` | Skitse af de 9 ansigter |
| `.gitignore` | Holder `secrets.yaml` og build-filer ude af git |
