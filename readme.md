# ⚡ Circuit Boards & Grain – ESP Web-Flasher

Browserbasierter **1-Klick-USB-Web-Flasher** (auf Basis von **ESP Web Tools** / WebSerial) für alle **ESP8266 „Smart Pro“** DIY-Projekte von **[Circuit Boards & Grain](https://github.com/MLin2133)**.

👉 **[Web-Flasher jetzt im Browser öffnen](https://mlin2133.github.io/Smart-Pro-Flasher/)**

---

## ✨ Features

* **Keine Software-Installation nötig:** Flashe deinen Wemos D1 Mini (ESP8266) oder ESP32 direkt aus **Google Chrome**, **Microsoft Edge** oder **Brave** per USB-Kabel.
* **Plug & Play ohne Code-Änderung:** Alle Einstellungen (WLAN, API-Keys, Passwörter, Grenzwerte und `ntfy`-Push-Kanäle) werden nach dem Flashen bequem über den browserbasierten Einrichtungs-Assistenten vorgenommen.
* **Alle Projekte an einem Ort:** Wähle einfach das gewünschte Projekt aus dem Dropdown-Menü aus und starte die Installation mit einem Klick.

---

## 📦 Enthaltene Firmwares

| Projekt | Hotspot nach dem Flashen | Lokales Web-Dashboard |
| :--- | :--- | :--- |
| **⛽ Smarter Tankpreis-Monitor Pro** | `Tankpreis-Setup` | `http://benzin.local` |
| **⚡ Smarter Strompreis-Monitor Pro** | `Strompreis-Setup` | `http://strom.local` |
| **📈 Smarter Aktien-Monitor Pro** | `Aktien-Setup` | `http://aktien.local` |
| **🕰️ Smarte Fallblattuhr Pro (12V)** | `Fallblattuhr-Setup` | `http://fallblattuhr.local` |
| **🔔 Smarte Türklingel Pro** | `Tuerklingel-Setup` | `http://klingel.local` |
| **🐷 Smarte Spardose Pro** | `Spardose-Setup` | `http://spardose.local` *(RX/TX beim Flashen kurz abziehen)* |

---

## 📥 Firmware-Dateien (`.bin`) direkt herunterladen

Falls du die Firmware lieber manuell (z. B. über das Web-Dashboard unter *Einstellungen → Firmware-Update* oder per `esptool`) einspielen möchtest, kannst du die aktuellen `.bin`-Dateien hier direkt herunterladen:

| Projekt | Firmware-Download (`.bin`) |
| :--- | :--- |
| **⛽ Smarter Tankpreis-Monitor Pro** | **[tankpreis.bin herunterladen](RAW_URLtankpreis.bin)** |
| **⚡ Smarter Strompreis-Monitor Pro** | **[strompreis.bin herunterladen](RAW_URLstrompreis.bin)** |
| **📈 Smarter Aktien-Monitor Pro** | **[aktien.bin herunterladen](RAW_URLaktien.bin)** |
| **🕰️ Smarte Fallblattuhr Pro (12V)** | **[fallblattuhr.bin herunterladen](RAW_URLfallblattuhr.bin)** |
| **🔔 Smarte Türklingel Pro** | **[tuerklingel.bin herunterladen](RAW_URLtuerklingel.bin)** |
| **🐷 Smarte Spardose Pro** | **[spardose.bin herunterladen](RAW_URLspardose.bin)** |

---

## 🚀 Kurzanleitung

1. Öffne den **[Circuit Boards & Grain Web-Flasher](https://mlin2133.github.io/Smart-Pro-Flasher/)** in einem Chromium-basierten Browser (**Chrome**, **Edge** oder **Brave**).
2. Verbinde deinen **Wemos D1 Mini** per Daten-USB-Kabel mit dem Computer.
3. Wähle das gewünschte Projekt aus, klicke auf **„Firmware jetzt per USB flashen“** und wähle den passenden USB-COM-Port (`CH340` / `CP2102`) aus.
4. Verbinde dich nach dem Neustart mit dem angezeigten WLAN-Hotspot und schließe die Einrichtung im Browser ab.

---

## ☕ Unterstützung & ⚠️ Haftungsausschluss

* **Freiwillige Unterstützung:** Wenn dir meine Projekte gefallen und du meine Arbeit freiwillig mit einem Kaffee unterstützen möchtest, freue ich mich sehr darüber: **[GitHub Sponsors – Kaffee spendieren](https://github.com/sponsors/MLin2133)**
* **Haftungsausschluss:** Die bereitgestellten Firmware-Dateien werden ohne Gewährleistung zur Verfügung gestellt. Das Flashen und der Betrieb der Hardware erfolgen vollständig auf eigene Gefahr.
