# ❓ FAQ – Enpal Solar Integration

## 🔍 Häufig gestellte Fragen (FAQ)

---

### ❓ Wie finde ich die IP-Adresse meiner Enpal Box im Heimnetzwerk?

Die Integration benötigt Zugriff auf die lokale Weboberfläche der Enpal-Box (z. B. `http://192.168.178.178/deviceMessages`) zur Datenauslesung.

#### 🛠 Methode 1: Router-Webinterface

1. Öffne das Webinterface deines Routers (z. B. FritzBox unter `http://fritz.box`)
2. Suche unter **"Netzwerkgeräte"** oder **"Heimnetz"**
3. Suche nach Gerätenamen wie `enpal`, `enpal-gateway`, `enpalbox`
4. Die IP-Adresse steht daneben (z. B. `192.168.178.178`)

#### 🛠 Methode 2: Fing App

1. Installiere die Fing App (Android/iOS)
2. Führe einen Netzwerkscan durch
3. Suche nach unbekannten Geräten mit Enpal im Namen

---

### ❓ Die Webseite der Box ist nicht erreichbar – was tun?

- Stelle sicher, dass dein Gerät im **gleichen Netzwerk** wie die Enpal Box ist
- Verwende `http://[IP]/deviceMessages`
- Teste alternativ von anderen Geräten (Smartphone, PC)
- Deaktiviere ggf. AP-Isolation im Router

---

### ❓ Werden Daten an die Cloud gesendet?

**Nein.** Die Integration arbeitet **rein lokal** – keine Cloud, kein externer Dienst.

---

### ❓ Was tun bei Firmware-Änderungen?

Falls Sensoren fehlen oder Fehler auftreten:

1. Erstelle ein GitHub-Issue: https://github.com/derolli1976/enpal/issues
2. Hänge die neue HTML-Datei (`deviceMessages`) anonymisiert an

---