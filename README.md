# node64-geoblock – Ländersperre, Login-Wächter und Speedtest für node64

Ein Zusatz-Stack für den Reverse-Proxy **node64** (PROXY64): eine Oberfläche, mit der sich die Ländersperre
**aller Proxy-Hosts und Streams auf einmal** setzen lässt, eine **AS-Sperre**, ein **Login-Wächter**, der
Brute-Force-Versuche auf Dienste hinter dem Proxy erkennt, und eine **Speedtest-Seite** mit mehreren Messstellen –
alles direkt im node64-Menü.

> **Wichtig:** **node64** (mit PROXY64, Honeypot64 und Monitor64) ist ein Projekt von **Dennis Schröder** /
> **[ipv64.net](https://ipv64.net)** – alle Rechte und der Dank für die eigentliche Arbeit gehören ihm.
> node64-geoblock ist nur eine **inoffizielle Erweiterung** dafür: Sie nutzt die node64-API und ergänzt die
> Oberfläche um ein paar Menüpunkte, steht aber in keiner Verbindung zu ipv64.net. Fragen und Fehler zu diesem
> Zusatz bitte hier melden, nicht bei ipv64.net.

> **Neu hier?** Die [Anleitung für Einsteiger](ANLEITUNG.md) führt Schritt für Schritt durch die Einrichtung.

*Add-on stack for the node64 reverse proxy: bulk country blocking for all proxy hosts and streams, AS blocking,
a login watcher that turns failed logins on proxied apps into node64 bans, and a multi-location speed test page,
all integrated into the node64 menu. Documentation in German.*

*node64 is a project by Dennis Schröder / [ipv64.net](https://ipv64.net); this repository is only an unofficial
extension and not affiliated with ipv64.net.*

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
| [`speedtest-vpn/`](speedtest-vpn/) | `alpine` + `busybox` | Messstelle, die durch einen VPN-Container (z. B. Gluetun) misst, mit eigenem Webserver |
| [`auth-proxy/`](auth-proxy/) | `oauth2-proxy` | optional: Anmeldung über Pocket ID (OIDC) für beliebige node64-Proxy-Hosts |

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
  Proxmox/PBS, Password Pusher (und andere Apps mit `/users/sign_in`, Status 422) sowie allgemein POST-Anfragen auf Login-/Auth-/Token-Pfade mit 401/403.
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
   chmod 600 .env
   ```
   In der beiliegenden `.env` mindestens `NODE64_NETWORK`, `NODE1_URL` und `NODE1_KEY` eintragen, für den Login-Wächter
   `NODE64_DATA` (Datenordner von node64 auf dem Host). Alle Einstellungen sind in der Datei erklärt.

2. Starten:
   ```bash
   docker compose up -d && docker logs node64-geoblock
   ```
   Im Log erscheint je Node `Node 1 "…" -> …` und am Ende `bereit unter /geoblock/`.

3. **In node64 einbinden** – siehe [In node64 einbinden](#in-node64-einbinden-menüpunkte-einfügen) unten.

4. **Login-Wächter mit node64 verbinden:** *Honeypot64 → Einstellungen → Log-Sensor*, Datei
   `/data/logs/proxy64-logins.log`, Format **nginx**. Prüfen: `docker logs node64-loginwatch` zeigt die Regeln
   und jeden erkannten Fehlversuch.

## In node64 einbinden (Menüpunkte einfügen)

Damit die Seiten **im node64-Menü** erscheinen, wird die node64-Oberfläche nicht mehr direkt, sondern **über
node64-geoblock** aufgerufen. Der Container reicht jede Anfrage unverändert an node64 weiter und hängt nur in jede
Seite ein kleines Skript (`/geoblock/inject.js`) an, das die Menüpunkte einfügt:

```
Browser ──► https://node64.example.com ──► node64 Proxy-Host ──► node64-geoblock:80 ──► node64-Oberfläche (node64:8080)
                                                                     └─ /geoblock/…  = Ländersperre, Speedtest
```

### Schritt für Schritt

1. **Gleiches Docker-Netz:** node64-geoblock muss im Docker-Netz von node64 hängen (`NODE64_NETWORK` in der `.env`),
   sonst findet node64 den Namen `node64-geoblock` nicht. Prüfen:
   ```bash
   docker network inspect <NODE64_NETWORK> --format '{{range .Containers}}{{.Name}} {{end}}'
   ```
   Die Ausgabe muss `node64` **und** `node64-geoblock` enthalten.

2. **Adresse der Oberfläche in der `.env`:**
   ```
   INJECT_MENU=true
   NODE1_URL=http://node64:8080          # node64-Container und sein interner Oberflächen-Port
   NODE1_HOST=node64.example.com         # Hostname, unter dem du die Oberfläche aufrufst
   ```
   Danach `docker compose up -d`. Im Log steht:
   `reiche die node64-Oberfläche durch (http://node64:8080) und füge den Menüpunkt ein`.

3. **Proxy-Host in node64** (PROXY64 → Proxy-Hosts) für die Oberfläche anlegen bzw. den vorhandenen ändern:

   | Feld | Wert |
   |---|---|
   | Domain | `node64.example.com` (dieselbe wie `NODE1_HOST`) |
   | Schema | `http` |
   | Ziel-Host | **`node64-geoblock`** |
   | Ziel-Port | **`80`** |
   | WebSockets | **an** (die Oberfläche aktualisiert sich live) |
   | Exploits blockieren | aus (so getestet) |
   | SSL-Zertifikat | wie bisher |

   Empfohlen: Zugriffsliste und/oder Ländersperre auf diesen Host, er ist die Verwaltungsoberfläche.

4. **Seite neu laden** (bei Bedarf Strg+F5). In der Seitenleiste stehen jetzt
   - **Ländersperre** unter *PROXY64*
   - **Speedtest** unter *Monitor64*

   Direkt erreichbar sind die Seiten unter `https://node64.example.com/geoblock/` und `…/geoblock/speedtest/`.

> [!TIP]
> **Notzugang behalten:** Läuft node64-geoblock nicht, liefert der Proxy-Host nur noch einen Fehler 502. Die
> Oberfläche bleibt dann direkt über den veröffentlichten Port von node64 erreichbar (z. B. `http://<server>:8010`,
> je nach `ports:` deiner node64-Compose). Wer vorsichtig umstellen will, legt zuerst einen **zweiten** Proxy-Host
> (z. B. `node64-neu.example.com`) mit Ziel `node64-geoblock:80` an, prüft ihn und stellt erst dann den
> eigentlichen Host um.

### Mehrere Nodes

Jede weitere Node bekommt in der `.env` einen eigenen Block, z. B. für eine Node im Heimnetz:

```
NODE2_NAME=Heimnetz
NODE2_URL=http://192.0.2.10:8080      # aus Sicht des Containers erreichbar (LAN, Tunnel …)
NODE2_KEY=…
NODE2_HOST=node64-home.example.com
```

Für `node64-home.example.com` legst du auf der Node, auf der node64-geoblock läuft, ebenfalls einen Proxy-Host mit
Ziel `node64-geoblock:80` an (Einstellungen wie oben). node64-geoblock erkennt am Hostnamen, welche Oberfläche
gemeint ist, und reicht `NODE2_URL` durch – so haben alle Nodes die Menüpunkte, und der Node-Umschalter der
Ländersperre springt zwischen den Oberflächen. Ein unbekannter Hostname landet bei `NODE64_UI_UPSTREAM`
(Standard `NODE1_URL`).

### Ohne Einbindung

Mit `INJECT_MENU=false` reicht der Container die Oberfläche nicht durch. Dann einen **eigenen** Proxy-Host
(z. B. `geoblock.example.com` → `node64-geoblock:80`) anlegen; die Seiten liegen unter `/geoblock/` und
`/geoblock/speedtest/`, `NODE64_UI_URL` setzt den Link zurück zur node64-Oberfläche.

### Fehlersuche

- **502 Bad Gateway:** node64-geoblock läuft nicht oder ist nicht im Netz von node64 (Schritt 1).
  `docker logs node64-geoblock` prüfen.
- **Oberfläche geht, aber kein Menüpunkt:** `INJECT_MENU` nicht `true`, oder der Proxy-Host zeigt noch direkt auf
  node64. Im Browser Seitenquelltext ansehen – am Ende muss `/geoblock/inject.js` stehen.
- **Ländersperre meldet „Node nicht erreichbar“:** `NODE…_URL` ist aus dem Container nicht erreichbar oder der
  `NODE…_KEY` ist falsch.
- **Oberfläche hängt / aktualisiert nicht live:** WebSockets im Proxy-Host einschalten.

## Weitere Speedtest-Messstellen

Auf jedem weiteren Server (z. B. im Heimnetz oder auf einem zweiten VPS) nur den Ordner `speedtest/` verwenden:

```bash
cd speedtest
nano .env                           # Port und Messminute anpassen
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
- Messung **durch ein VPN**: siehe [Messung durch ein VPN](#messung-durch-ein-vpn-speedtest-vpn).
- `SPEEDTEST_STUNDEN=3` misst nur alle drei Stunden – spart Datenvolumen auf VPS mit Traffic-Grenze.
- `SPEEDTEST_SAMMEL` liefert unter `/cgi-bin/alle` die letzten Werte mehrerer Messstellen in einer Antwort
  (praktisch für eine Kachel in einem Dashboard wie Homepage).

### Messung durch ein VPN (`speedtest-vpn/`)

Misst die Leitung **durch einen VPN-Container** (z. B. Gluetun), um die Geschwindigkeit des VPN-Ausgangs zu sehen.
Der Mess-Container hängt mit `network_mode: container:<VPN_CONTAINER>` im Netz des VPN-Containers – dort lassen
sich keine eigenen Ports veröffentlichen. Deshalb liefert ein zweiter, winziger Container
(`node64-speedtest-vpn-web`) die Ergebnisse aus demselben Datenordner auf `SPEEDTEST_PORT` aus (Standard 8098).

```bash
cd speedtest-vpn
nano .env                           # VPN_CONTAINER = Name des VPN-Containers (docker ps)
docker compose up -d && docker logs -f node64-speedtest-vpn
```

In `SPEEDTEST_QUELLEN` dann z. B. `vpn|VPN|http://<IP des Docker-Hosts>:8098` eintragen.

- Wird der VPN-Container neu erstellt, verliert der Mess-Container sein Netz. Er erkennt das (kein Internet),
  beendet sich und wird von Docker neu gestartet – dann hängt er wieder am neuen VPN-Container.
- Das Ergebnis zeigt die Geschwindigkeit des VPN-Ausgangs, begrenzt durch die eigene Leitung.

### Ergebnisse über einen Tunnel ausliefern (`node64-speedtest-tunnel`)

Optionaler Dienst im Haupt-Stack: Er liefert die Speedtest-Ergebnisse **dieses** Servers zusätzlich (nur lesend) auf
einer Tunnel-Adresse aus – z. B. damit ein Dashboard im Heimnetz die Werte des VPS über einen WireGuard-Tunnel
abholt, ohne dass ein Port im Internet offen ist (etwa mit [fbox-to-vps](https://github.com/tbreitha/fbox-to-vps)
oder [cgn64](https://github.com/tbreitha/cgn64)). Er läuft im Host-Netz und wartet, bis das Interface die Adresse hat.

In der `.env` des Haupt-Stacks:

```
COMPOSE_PROFILES=tunnel
SPEEDTEST_TUNNEL_IF=wg0            # Tunnel-Interface auf dem Host
SPEEDTEST_TUNNEL_IP=10.13.37.1     # Adresse des Hosts im Tunnel
SPEEDTEST_TUNNEL_PORT=8099
```

Dann `docker compose up -d`. Abrufbar: `http://10.13.37.1:8099/latest.json` bzw. `/results.json`.
Gegebenenfalls die Firewall für den Port auf dem Tunnel-Interface öffnen
(z. B. `ufw allow in on wg0 to any port 8099 proto tcp`).

## Anmeldung über Pocket ID (`auth-proxy/`)

Optional: [oauth2-proxy](https://oauth2-proxy.github.io/oauth2-proxy/) als **Anmeldung vor beliebigen
node64-Proxy-Hosts** – z. B. für die node64-Oberfläche mit Ländersperre oder für Dienste ohne eigene Anmeldung.
Funktioniert mit [Pocket ID](https://pocket-id.org) (Passkeys) und jedem anderen OIDC-Anbieter. Eine Anmeldung gilt
für alle Hosts unter `COOKIE_DOMAIN`.

```
Browser ──► node64 Proxy-Host (Zugriffsliste „PocketID“) ──► fragt oauth2-proxy:4180 ──► angemeldet? → Dienst
                                                                    └─ nein → Anmeldung bei Pocket ID → auth.example.com/oauth2/callback
```

1. **Client in Pocket ID anlegen** (*Administration → OIDC-Clients → Hinzufügen*):
   Callback-URL `https://auth.example.com/oauth2/callback`, PKCE an. Client-ID und Client-Secret notieren.

2. **Einstellungen und Start:**
   ```bash
   cd auth-proxy
   chmod 600 .env
   sed -i "s|^COOKIE_SECRET=.*|COOKIE_SECRET=$(openssl rand -base64 32 | tr -- '+/' '-_')|" .env
   ```
   In der `.env` `NODE64_NETWORK`, `OIDC_ISSUER_URL`, `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URL` und
   `COOKIE_DOMAIN` eintragen, dann `docker compose up -d && docker logs -f oauth2-proxy`.

3. **Proxy-Host für die Rückleitung** in node64: `auth.example.com` → Schema `http`, Ziel **`oauth2-proxy`**,
   Port **`4180`**, mit SSL-Zertifikat, **ohne** Zugriffsliste.

4. **Zugriffsliste** in node64 (*PROXY64 → Zugriffslisten → Hinzufügen*):

   | Feld | Wert |
   |---|---|
   | Name | `PocketID` |
   | Anmeldung | **Eigene / Forward-Auth** (`custom`) |
   | Adresse | **`http://oauth2-proxy:4180/`** |
   | Callback-Pfad | **`/oauth2/`** |
   | Weitergereichte Kopfzeilen | `X-Auth-Request-User`, `X-Auth-Request-Email`, `X-Auth-Request-Groups`, `X-Auth-Request-Preferred-Username` |
   | Regeln (optional) | `allow` für `192.168.0.0/16`, `10.0.0.0/8`, `172.16.0.0/12`, `fc00::/7` und „eine Bedingung genügt“ (*satisfy any*) – dann fragt das Heimnetz nicht nach der Anmeldung |

5. **Zugriffsliste den Proxy-Hosts zuweisen**, die geschützt werden sollen – z. B. dem Host der node64-Oberfläche.
   Mit der Ländersperre geht das für viele Hosts auf einmal („Zugriffsliste setzen“).

Hinweise:
- Wer mehrere Domains mit getrennten Cookies schützt (z. B. eine zweite Domain), startet eine **zweite Instanz**
  mit anderem Containernamen, eigener `COOKIE_DOMAIN`/`REDIRECT_URL` und eigener Zugriffsliste.
- Pocket ID selbst darf **nicht** hinter dieser Zugriffsliste stehen, ebenso wenig `auth.example.com`.
- Die Regel „Alle Logins“ des Login-Wächters sollte den eigenen Anmelde-Host ausnehmen
  (`LOGIN_AUSNAHMEN=!auth.example.com`), sonst können Anfragen an den Anmelde-Host als Fehlversuche zählen.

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
- Die `.env` liegt dem Repository bei und wird direkt ausgefüllt. Mit eingetragenen Werten enthält sie API-Keys –
  **nie committen oder pushen**. Tipp: `git update-index --skip-worktree .env` – dann zeigt Git Änderungen an der
  Datei nicht mehr an und nimmt sie nicht in Commits auf.
- node64 und PROXY64/Honeypot64/Monitor64 sind Produkte von ipv64.net; dieses Projekt ist davon unabhängig.

## Lizenz

MIT – siehe [LICENSE](LICENSE).
