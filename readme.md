# ⚡ Circuit Boards & Grain – ESP Web-Flasher

Browserbasierter **1-Klick-USB-Web-Flasher** (auf Basis von **ESP Web Tools** / WebSerial) für alle **ESP8266 „Smart Pro“** DIY-Projekte von **[Circuit Boards & Grain](https://github.com/MartinMakesTech)**.

👉 **[Web-Flasher jetzt im Browser öffnen](https://martinmakestech.github.io/Smart-Pro-Flasher/)**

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

## 🚀 Kurzanleitung

1. Öffne den **[Circuit Boards & Grain Web-Flasher](https://martinmakestech.github.io/Smart-Pro-Flasher/)** in einem Chromium-basierten Browser (**Chrome**, **Edge** oder **Brave**).
2. Verbinde deinen **Wemos D1 Mini** per Daten-USB-Kabel mit dem Computer.
3. Wähle das gewünschte Projekt aus, klicke auf **„Firmware jetzt per USB flashen“** und wähle den passenden USB-COM-Port (`CH340` / `CP2102`) aus.
4. Verbinde dich nach dem Neustart mit dem angezeigten WLAN-Hotspot und schließe die Einrichtung im Browser ab.

---

## ☕ Unterstützung & ⚠️ Haftungsausschluss

* **Freiwillige Unterstützung:** Wenn dir meine Projekte gefallen und du meine Arbeit freiwillig mit einem Kaffee unterstützen möchtest, freue ich mich sehr darüber: **[GitHub Sponsors – Kaffee spendieren](https://github.com/sponsors/MartinMakesTech)**
* **Haftungsausschluss:** Die bereitgestellten Firmware-Dateien werden ohne Gewährleistung zur Verfügung gestellt. Das Flashen und der Betrieb der Hardware erfolgen vollständig auf eigene Gefahr.
