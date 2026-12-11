<h1 align="center">WortUhr</h1>

<p align="center">
  Firmware für die WortUhr: eine Uhr, die die Zeit in Worten zeigt.<br>
  ESP32 · 110 LEDs · Einrichtung und Bedienung im Browser
</p>

<p align="center">
  <a href="https://ph15ch.github.io/WortUhr-Releases/"><b>➜ Firmware im Browser installieren</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ph15ch/WortUhr-Releases/releases/latest">Neueste Version</a>
</p>

<p align="center">
  <a href="https://github.com/ph15ch/WortUhr-Releases/releases/latest"><img alt="Neueste Version" src="https://img.shields.io/github/v/release/ph15ch/WortUhr-Releases?label=Version&color=ffb347"></a>
  <img alt="ESP32" src="https://img.shields.io/badge/Hardware-ESP32-3a3129">
</p>

```
E S · I S T · · · · ·      So sieht 14:30 aus:
· · · · · · · · · · ·      „ES IST HALB DREI“
· · · · · · · · · · ·
· · · · · · · · · · ·
H A L B · · · · · · ·
· · · · · · · · · · ·
D R E I · · · · · · ·
· · · · · · · · · · ·
· · · · · · · · · · ·
· · · · · · · · · · ·
```

## Was die Uhr kann

- **Zeit in Worten**, auf fünf Minuten gerundet, optional mit Eck-LEDs für die Minuten dazwischen
- **Sprechweise wählbar**: „Viertel nach drei“ oder „Viertel vier“, „Dreiviertel“, „Zehn vor halb“
- **Immer genau**: Zeit aus dem Internet (NTP), die eingebaute Echtzeituhr hält sie auch ohne WLAN
- **Weboberfläche** am Handy oder PC: Farbe, Helligkeit, Nachtmodus, WLAN, Zeitzone
- **Updates von selbst**: die Uhr prüft täglich auf eine neue Version und installiert sie
- **Einfache Einrichtung** über ein eigenes WLAN beim ersten Start

## Installieren

Am einfachsten im Browser, ganz ohne Programme:

1. **[Flash-Seite öffnen](https://ph15ch.github.io/WortUhr-Releases/)** in Chrome oder Edge am Computer.
2. ESP32 per USB-**Datenkabel** anschließen und auf **Firmware installieren** klicken.
3. Den Port wählen, meist `CP2102` oder „USB to UART“. Nach etwa einer Minute ist die Uhr fertig.

<details>
<summary>Ohne Browser, mit esptool</summary>

```sh
esptool.py --chip esp32 write_flash 0x0 wortuhr-factory.bin
```

`wortuhr-factory.bin` aus dem [neuesten Release](https://github.com/ph15ch/WortUhr-Releases/releases/latest) laden.
</details>

## Einrichten

Nach der Installation blinkt das Wort **FUNK** und die Uhr öffnet das WLAN `WortUhr-XXXX`.

1. Mit `WortUhr-XXXX` verbinden (ohne Passwort). Die Einrichtungsseite öffnet sich, sonst `http://192.168.4.1` aufrufen.
2. Heim-WLAN, WLAN-Passwort und ein **Zugangspasswort** für die Weboberfläche eingeben.
3. Fertig. Die Uhr zeigt die Zeit und ist unter **`http://wortuhr.local`** erreichbar.

## Updates

| Weg | So geht's |
| --- | --- |
| Automatisch | Standard. Die Uhr lädt neue Versionen aus diesem Repo selbst. Abschaltbar in der Weboberfläche. |
| Von Hand | In der Weboberfläche „Jetzt nach Update suchen“ oder eine `firmware.bin` hochladen. |

## Welche Datei wofür?

| Datei | Wofür |
| --- | --- |
| `wortuhr-factory.bin` | Komplettes Image ab Adresse `0x0`, für die **Erstinstallation** |
| `firmware.bin` | Nur die App, für **Updates** über die Weboberfläche |

## Was die Uhr anzeigt

| Anzeige | Bedeutung |
| --- | --- |
| FUNK blinkt | Einrichtungsmodus, mit `WortUhr-XXXX` verbinden |
| FUNK leuchtet | Noch keine gültige Uhrzeit, WLAN prüfen |

Ist das Heim-WLAN eine Minute lang weg, öffnet die Uhr wieder `WortUhr-XXXX` als Notfall-WLAN und versucht weiter, sich zu verbinden.

## Hilfe

<details>
<summary>Der Port taucht beim Installieren nicht auf</summary>

Treiber „CP210x USB to UART“ von [Silicon Labs](https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers) installieren und ein anderes Kabel probieren. Viele Kabel laden nur.
</details>

<details>
<summary>Die Installation startet nicht</summary>

Beim Verbinden die **BOOT**-Taste am ESP32 gedrückt halten, bis der Fortschritt losläuft.
</details>

<details>
<summary>Zugangspasswort vergessen / Werkseinstellungen</summary>

BOOT-Taste am ESP32 **10 Sekunden** halten. Die Uhr startet danach wieder im Einrichtungsmodus.
</details>

## Hardware

ESP32-DevKitC (WROOM-32, CP2102), 110 × WS2812B in einem Raster von 11 × 10 Buchstaben, DS3231-Echtzeituhr, Lichtsensor.

---

<sub><b>Privates Hobbyprojekt.</b> Es werden keine Uhren, Bausätze oder Platinen verkauft oder angeboten.<br>Dieses Repo enthält nur die fertigen Releases und die Flash-Seite. Sie werden automatisch aus dem Quellcode gebaut.</sub>
