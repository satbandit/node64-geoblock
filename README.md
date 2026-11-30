# node64-geoblock – Ländersperre, Login-Wächter und Speedtest für node64

Ein Zusatz-Stack für den Reverse-Proxy **node64** (PROXY64): eine Oberfläche, mit der sich die Ländersperre
**aller Proxy-Hosts und Streams auf einmal** setzen lässt, eine **AS-Sperre**, ein **Login-Wächter**, der
Brute-Force-Versuche auf Dienste hinter dem Proxy erkennt, und eine **Speedtest-Seite** mit mehreren Messstellen –
alles direkt im node64-Menü.

*Add-on stack for the node64 reverse proxy: bulk country blocking for all proxy hosts and streams, AS blocking,
a login watcher that turns failed logins on proxied apps into node64 bans, and a multi-location speed test page,
all integrated into the node64 menu. Documentation in German.*

```
Browser ──► node64 (Proxy-Host der Oberfläche) ──► node64-geoblock :80 ──► node64-Oberfläche
                                                        │   + Menüpunkte „Ländersperre“ und „Speedtest“
                                                        ├──► node64-API (je Node, Key bleibt im Container)
                                                        ├──► RIPEstat (Netze einer AS-Nummer)
                                                        └──► node64-speedtest (eine oder mehrere Messstellen)
node64 access.log ──► node64-loginwatch ──► proxy64-logins.log ──► Honeypot64 Log-Sensor ──► Sperre
```

## Bestandteile

| Dienst | Image | Aufgabe |
|---|---|---|
| `node64-geoblock` | `nginx:1.27-alpine` | Oberfläche *Ländersperre* und *Speedtest*, reicht die node64-Oberfläche durch und fügt die Menüpunkte ein |
| `node64-loginwatch` | `busybox` | zählt fehlgeschlagene Logins im Zugriffs-Log und lässt node64 die IP sperren |
| `node64-speedtest` | `alpine` | Speedtest (Ookla-CLI) nach Zeitplan, liefert die Ergebnisse an die Speedtest-Seite |
| `node64-speedtest-tunnel` | `busybox` | optional: Ergebnisse zusätzlich über eine Tunnel-Adresse ausliefern |
| [`speedtest/`](speedtest/) | `alpine` | eigenständige Messstelle für weitere Server oder Netze |

Kein eigenes Image: Alles ist Shell-Skript in der `compose.yaml` und läuft auf amd64 und arm64.

## Funktionen

**Ländersperre** (`/geoblock/`)
- Länder **sperren** oder **nur bestimmte Länder zulassen**, für alle Hosts und Streams einer Node auf einmal
  (Vorgabe: nur Deutschland zulassen; Schnellauswahl DACH).
- Tabelle aller Hosts und Streams mit aktuellem Stand; Abweichungen von der Vorgabe werden markiert,
  Ausnahmen pro Eintrag möglich, Änderungen nur auf markierte Einträge.
- Optional die **Zugriffsliste** (Access-List) mehrerer Hosts gleichzeitig setzen.
- **AS-Sperre:** AS-Nummern eintragen – die Netze kommen live von RIPEstat und landen in der eigenen Sperrliste
  der Node (gilt für alle Hosts und Streams). Von Hand eingetragene Einträge der Sperrliste bleiben erhalten.
- **Mehrere Nodes** (bis zu 6) mit Umschalter. Die API-Keys stehen nur in der `.env`; ein eingebauter Proxy hängt
  sie an und lässt nur die nötigen Aufrufe durch (Hosts/Streams lesen und schreiben, Sperrliste, Zugriffslisten lesen).
- Private Netze, CGNAT und die Freigabeliste von node64 werden nie gesperrt.
- Hell/Dunkel folgt der node64-Oberfläche.

**Login-Wächter** (`node64-loginwatch`)
- Liest das Zugriffs-Log von PROXY64 mit und erkennt Fehlversuche, u. a. für Immich, Emby/Jellyfin, Vaultwarden,
  Proxmox/PBS sowie allgemein POST-Anfragen auf Login-/Auth-/Token-Pfade mit 401/403.
- Ab `LOGIN_MAX` Fehlversuchen in `LOGIN_FENSTER_MIN` Minuten schreibt er Zeilen in ein Log, das der
  **Honeypot64-Log-Sensor** von node64 liest – dessen Brute-Force-Regel schlägt sofort an und node64 sperrt die IP.
- Kein Netz (`network_mode: none`), läuft als unprivilegierter Benutzer, greift nicht in node64 ein.

**Speedtest** (`/geoblock/speedtest/`)
- Messung nach Zeitplan (Minute und Abstand in Stunden einstellbar), Knopf „Jetzt messen“.
- Je Messstelle eine Kachel mit Download, Upload, Ping, Verlauf als Diagramm und Tabelle der letzten Messungen
  (mit Link zum Ergebnis bei speedtest.net), Aufbewahrung 90 Tage.
- Beliebig viele Messstellen: der eigene Server plus weitere Server/Netze mit [`speedtest/`](speedtest/).

## Voraussetzungen

- **node64** läuft in Docker; der Name seines Docker-Netzes ist bekannt (`docker network ls`).
- Ein **API-Key** je Node (node64 → Einstellungen → API).
- Für den Login-Wächter: In PROXY64 das Zugriffs-Log als Datei einschalten
  (*PROXY64 → Log → „Zugriffs-Log als Datei“*), es liegt dann unter `<node64-Daten>/cdn64/access.log`.

## Einrichtung

1. Repository holen und Einstellungen anlegen:
   ```bash
   git clone https://github.com/tbreitha/node64-geoblock.git && cd node64-geoblock
   cp einstellungen.beispiel .env && chmod 600 .env
   ```
   In der `.env` mindestens `NODE64_NETWORK`, `NODE1_URL` und `NODE1_KEY` eintragen, für den Login-Wächter
   `NODE64_DATA` (Datenordner von node64 auf dem Host). Alle Einstellungen sind in der Datei erklärt.

2. Starten:
   ```bash
   docker compose up -d && docker logs node64-geoblock
   ```
   Im Log erscheint je Node `Node 1 "…" -> …` und am Ende `bereit unter /geoblock/`.

3. **In node64** den Proxy-Host der Oberfläche (z. B. `node64.example.com`) auf
   **`http://node64-geoblock:80`** zeigen lassen. Danach stehen in der node64-Oberfläche die Menüpunkte
   **Ländersperre** und **Speedtest** (unter Monitor64).
   Ohne Durchreichen (`INJECT_MENU=false`) sind die Seiten unter `/geoblock/` und `/geoblock/speedtest/` erreichbar.

4. **Login-Wächter mit node64 verbinden:** *Honeypot64 → Einstellungen → Log-Sensor*, Datei
   `/data/logs/proxy64-logins.log`, Format **nginx**. Prüfen: `docker logs node64-loginwatch` zeigt die Regeln
   und jeden erkannten Fehlversuch.

## Weitere Speedtest-Messstellen

Auf jedem weiteren Server (z. B. im Heimnetz oder auf einem zweiten VPS) nur den Ordner `speedtest/` verwenden:

```bash
cd speedtest
cp einstellungen.beispiel .env      # Port und Messminute anpassen
docker compose up -d
```

Dann auf dem Server mit node64-geoblock die Messstelle in `SPEEDTEST_QUELLEN` ergänzen und neu starten
(`docker compose up -d`):

```
SPEEDTEST_QUELLEN=lokal|VPS|http://node64-speedtest:8080;heim|Heimnetz|http://203.0.113.20:8099
```

Tipps:
- **Firewall:** Den Port der Messstelle nur für den Server mit node64-geoblock freigeben
  (z. B. `ufw allow from 198.51.100.7 to any port 8099 proto tcp`).
- **Messminuten versetzen** (z. B. VPS `:05`, Heimnetz `:35`), damit sich die Messungen nicht gegenseitig stören.
- Messung **durch ein VPN** (z. B. Gluetun): Messstelle mit `network_mode: container:<vpn-container>`,
  `SPEEDTEST_HTTPD=0`, `SPEEDTEST_NETZ_NEUSTART=1` und einen kleinen Webserver-Container, der
  `<SPEEDTEST_DATA>/www` ausliefert.
- `SPEEDTEST_STUNDEN=3` misst nur alle drei Stunden – spart Datenvolumen auf VPS mit Traffic-Grenze.
- `SPEEDTEST_SAMMEL` liefert unter `/cgi-bin/alle` die letzten Werte mehrerer Messstellen in einer Antwort
  (praktisch für eine Kachel in einem Dashboard wie Homepage).

## Einstellungen

Alle Einstellungen stehen in der `.env` – die `compose.yaml` muss nicht angepasst werden. Die wichtigsten:

| Variable | Bedeutung |
|---|---|
| `NODE64_NETWORK` | Docker-Netz von node64 (muss existieren) |
| `NODE1_NAME` / `_URL` / `_KEY` / `_HOST` | Node 1: Name, API-Adresse, API-Key, Hostname der Oberfläche; weitere Nodes `NODE2_…` bis `NODE6_…` |
| `INJECT_MENU` | `true` = node64-Oberfläche durchreichen und Menüpunkte einfügen |
| `NODE64_UI_UPSTREAM` | durchgereichte Oberfläche (leer = `NODE1_URL`) |
| `NODE64_DATA` | Datenordner von node64 auf dem Host (für den Login-Wächter) |
| `LOGIN_MAX` / `LOGIN_FENSTER_MIN` | Sperre ab so vielen Fehlversuchen in so vielen Minuten (Standard 5 in 10) |
| `LOGIN_AUSNAHMEN` | Hosts für die Regel „Alle Logins“, z. B. `!auth.example.com` (eigener SSO-Anbieter) |
| `SPEEDTEST_QUELLEN` | Messstellen der Speedtest-Seite: `id\|Name\|URL;…` |
| `SPEEDTEST_DATA` | Datenordner des Speedtests auf dem Host |
| `SPEEDTEST_MINUTE` / `SPEEDTEST_STUNDEN` / `SPEEDTEST_TAGE` | Zeitplan und Aufbewahrung |
| `SPEEDTEST_SERVER` | feste Ookla-Server-ID (leer = automatisch) |
| `COMPOSE_PROFILES=tunnel` + `SPEEDTEST_TUNNEL_IF` / `_IP` / `_PORT` | optionaler Tunnel-Webserver |

Die Login-Regeln selbst (`LOGIN_RULES`) stehen kommentiert in der `compose.yaml` und lassen sich dort erweitern.

## Hinweise

- **Nicht mit Portainer „Recreate“/„Duplicate/Edit“ neu erstellen:** Portainer zerlegt das mehrzeilige
  Startskript an Leerzeichen, der Container startet dann in einer Schleife ohne Log. Immer mit
  `docker compose up -d` (oder einem Compose-Werkzeug wie Dockge) aus der `compose.yaml` starten.
- Die Ookla-Speedtest-CLI wird beim ersten Start von `install.speedtest.net` geladen; mit dem Start werden
  deren Lizenz- und Datenschutzbedingungen akzeptiert (`--accept-license --accept-gdpr`).
- Die `.env` enthält API-Keys – nie veröffentlichen (per `.gitignore` ausgeschlossen).
- node64 und PROXY64/Honeypot64/Monitor64 sind Produkte von ipv64.net; dieses Projekt ist davon unabhängig.

## Lizenz

MIT – siehe [LICENSE](LICENSE).
