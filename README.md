# 🌐 Miriho6643-Website

Willkommen im Repository der offiziellen Website von **Miriho6643**.

Dieses Projekt ist eine statische Website (geeignet für GitHub Pages), deren Inhalte dynamisch aus **YAML-Konfigurationsdateien** geladen und dargestellt werden.

## ✨ Funktionen

- 🧩 **YAML-gesteuerte Inhalte** statt mehrfach vorhandener HTML-Inhalte
- 👥 **Dynamische Team- und Profilseiten** über `userpages/users.yml`
- 🗂️ **Gruppenseiten** für beispielsweise Helfer und Lehrlinge über einen gemeinsamen Darsteller
- 🔗 **Konfigurierbare Linkseite** mit sortierbaren Einträgen
- 📡 **Flexible Ausgabe der Serveradresse** über `config/ip.yml`:
  - `json` – Abruf aus einer externen JSON-Quelle
  - `fixed` – festgelegte Adresse
  - `domain` – festgelegte Domain
- 📅 **Wiki-Veranstaltungen aus YAML** über `wiki/events.yml`
- 🎨 Einheitliches Design und Discord-Widget-Integration

## 🏗️ Projektstruktur

```text
.
├─ index.html                  # Startseite
├─ links/
│  ├─ index.html               # Linkübersicht
│  ├─ links.js                 # Darsteller für links.yml
│  └─ links.yml                # Linkkonfiguration
├─ minecraft/
│  └─ index.html               # Minecraft-Seite (ehemalige Startseite)
├─ userpages/
│  ├─ index.html               # Übersicht und Profilansicht (?user=...)
│  ├─ users.js                 # Team- und Profildarsteller
│  ├─ group.js                 # Darsteller für Gruppenseiten
│  ├─ users.yml                # Zentrale Benutzer- und Gruppenkonfiguration
│  ├─ helper/index.html        # Gruppenseite (data-group-id="helper")
│  └─ azubis/index.html        # Gruppenseite (data-group-id="azubis")
├─ wiki/
│  ├─ index.html               # Wiki-Seite inklusive Veranstaltungsbereich
│  └─ events.yml               # Veranstaltungsdaten
├─ config/
│  └─ ip.yml                   # Konfiguration der Adressquellen
└─ media/
   ├─ style.css                # Allgemeine Gestaltung
   ├─ discord-widget.css       # Gestaltung des Discord-Widgets
   └─ discord-widget.js        # Discord-Widget
```

## ⚙️ Konfiguration

### 👥 Team und Profile (`userpages/users.yml`)

Die Datei `users.yml` enthält die zentrale Konfiguration für Benutzer und Gruppen.

- `team_groups`: Definiert Gruppenkarten, beispielsweise für Helfer und Lehrlinge.
- `members`: Definiert Mitglieder einschließlich Sichtbarkeit, Sortierung und Profilverknüpfungen.
- `order`: Legt die Anzeigereihenfolge fest (aufsteigend).
- `enabled`: Aktiviert oder deaktiviert die Anzeige in Listen.
- `profile_enabled`: Aktiviert oder deaktiviert die jeweilige Profilseite.

Beispiel:

```yml
team_groups:
  - id: "helper"
    title: "Helferteam"
    order: 1
    enabled: true

members:
  - id: "miriho6643"
    name: "Miriho6643"
    group: "core"
    order: 1
    enabled: true
    profile_enabled: true
```

### 📡 Serveradresse und Domain (`config/ip.yml`)

Mit `ip_source` wird festgelegt, aus welcher Quelle die angezeigte Serveradresse geladen wird.

Verfügbare Einstellungen:

- `json`: Lädt die Adresse aus einer externen JSON-Datei. Die Felder `json_url` und `json_field` bestimmen die Quelle und das auszulesende Datenfeld.
- `fixed`: Verwendet eine fest eingetragene Adresse aus `fixed_ip`.
- `domain`: Verwendet eine fest eingetragene Domain aus `domain`.

Beispiel:

```yml
ip_source: "json" # json | fixed | domain

json_url: "https://json.extendsclass.com/bin/948068a1fd08"
json_field: "ip"

fixed_ip: ""
domain: ""
```

### 🔗 Discord-Einladungsweiterleitung (`config/ip.yml`)

Weitere Informationen dazu findest du im Repository [Discord Bots](https://github.com/miriho6643/Discord-bots).

Sowohl die Weiterleitungsseite der Website als auch der Einladungsserver des Bots verwenden den Abschnitt `discord_invite` aus derselben YAML-Datei.

Der Bot lädt diese öffentlich zugängliche YAML-Datei über `WEBSITE_URL` in seiner `vars.py` herunter. Dadurch müssen die Verbindungseinstellungen nicht an mehreren Stellen separat gepflegt werden.

**Wichtig:** Zugangsdaten und andere private Informationen dürfen nicht in dieser öffentlich zugänglichen Datei gespeichert werden.

Beispiel:

```yml
discord_invite:
  protocol: "https"
  host: "" # Öffentlicher Hostname des Backends ohne Protokoll und Port
  port: 443
  endpoint: "/"
  listen_host: "0.0.0.0"
  listen_port: 57
  allowed_origins:
    - "https://miriho6643.github.io"
```

GitHub Pages verwendet HTTPS. Deshalb muss für öffentliche Besucher `protocol: "https"` eingestellt sein.

Der interne Listener des Bots kann einen separaten Port verwenden. Ein Reverse-Proxy kann die öffentliche HTTPS-Verbindung anschließend an `listen_host` und `listen_port` weiterleiten.

Solange noch kein öffentlicher Hostname, HTTPS-Reverse-Proxy und entsprechende Netzwerkweiterleitung eingerichtet sind, zeigt die Weiterleitungsseite eine Fehlermeldung an, anstatt eine unsichere HTTP-Verbindung (Mixed Content) zu versuchen.

Wenn die Website unter einer weiteren Domain erreichbar ist, muss deren exakter Ursprung ebenfalls in `allowed_origins` eingetragen werden.

### 📅 Wiki-Veranstaltungen (`wiki/events.yml`)

**Wichtig:** Jeder Veranstaltungseintrag muss das Feld `datetime` enthalten. Dieses wird vom Datenlader benötigt.

Beispiel:

```yml
events:
  - title: "Community-Veranstaltung"
    description: "Treffen auf dem Server."
    datetime: "2026-03-15T19:00:00"
```

## 🧪 Lokal starten

Da die Website die JavaScript-Funktion `fetch()` verwendet, kann sie nicht direkt über eine lokale Datei (`file://`) geöffnet werden.

Stattdessen muss ein lokaler Webserver verwendet werden.

### Möglichkeit A: VS Code Live Server

1. Die Erweiterung **Live Server** installieren.
2. Rechtsklick auf `index.html`.
3. **Open with Live Server** auswählen.

### Möglichkeit B: Python

Im Hauptverzeichnis des Projekts folgenden Befehl ausführen:

```bash
python -m http.server 8080
```

Anschließend die Website im Browser öffnen:

```text
http://localhost:8080
```

## 🚀 Veröffentlichung

Das Projekt ist für GitHub Pages ausgelegt.

1. Den gewünschten Branch in das GitHub-Repository übertragen.
2. In GitHub die Repository-Einstellungen (`Settings`) öffnen.
3. Den Bereich `Pages` auswählen.
4. Als Veröffentlichungsquelle `Deploy from a branch` einstellen.
5. Den gewünschten Branch und als Verzeichnis `/ (root)` auswählen.
6. Speichern und warten, bis die Veröffentlichung abgeschlossen ist.

## 🛠️ Verwendete Technologien

- HTML5 – Struktur der Website
- CSS3 – Gestaltung und Layout
- JavaScript – Dynamische Inhalte und Funktionen
- jQuery – Bestehende JavaScript-Bibliothek
- js-yaml – Einlesen und Verarbeiten von YAML-Dateien
- Font Awesome – Symbole und grafische Elemente

## 📌 Hinweise

- Auf eine einheitliche Dateikodierung (**UTF-8**) achten, damit Umlaute und Sonderzeichen korrekt dargestellt werden.
- `order` dient ausschließlich der Sortierung und stellt kein Rangsystem dar.
- Bei `ip_source: "json"` muss die angegebene JSON-Adresse öffentlich erreichbar sein.
- Änderungen an zentralen YAML-Dateien können sich auf mehrere Bereiche der Website auswirken.
- Private Zugangsdaten dürfen niemals in öffentlich zugänglichen Konfigurationsdateien gespeichert werden.

## 🤝 Mitwirken

Beiträge und Verbesserungsvorschläge sind willkommen.

Bei größeren Änderungen sollte zunächst ein kurzes Issue oder eine Diskussion erstellt werden, damit die Projektstruktur und der bestehende Programmierstil einheitlich bleiben.

## 📄 Lizenz

Alle Rechte vorbehalten (All rights reserved).