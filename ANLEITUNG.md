# Anleitung für Einsteiger

> **Wichtig:** **node64** (mit PROXY64, Honeypot64 und Monitor64) ist ein Projekt von **Dennis Schröder** /
> **[ipv64.net](https://ipv64.net)** – alle Rechte und der Dank für die eigentliche Arbeit gehören ihm.
> node64-geoblock ist nur eine **inoffizielle Erweiterung** dafür: Sie nutzt die node64-API und ergänzt die
> Oberfläche um ein paar Menüpunkte, steht aber in keiner Verbindung zu ipv64.net. Fragen und Fehler zu diesem
> Zusatz bitte hier melden, nicht bei ipv64.net.

Diese Anleitung führt Schritt für Schritt durch die Einrichtung – ohne Vorwissen. Einfach von oben nach unten
abarbeiten. Alles in `grauen Kästen` wird kopiert und im Terminal des Servers eingefügt (Rechtsklick → Einfügen
oder Strg+Umschalt+V).

**Du brauchst:**
- einen Server, auf dem **node64** schon läuft (in Docker),
- eine SSH-Verbindung zu diesem Server (als `root` oder mit `sudo`),
- etwa 20 Minuten.

---

## Teil 1 – Ländersperre und Speedtest einrichten

### Schritt 1: Dateien holen

```bash
cd /opt
git clone https://github.com/tbreitha/node64-geoblock.git
cd node64-geoblock
chmod 600 .env
```

✅ Es gibt jetzt den Ordner `/opt/node64-geoblock` mit einer Datei `.env` – das ist deine Einstellungsdatei.
(Sie beginnt mit einem Punkt und ist deshalb bei `ls` unsichtbar – `ls -a` zeigt sie.)

> Kein `git` installiert? `apt install git` (Debian/Ubuntu), dann Schritt 1 wiederholen.

### Schritt 2: Drei Dinge über dein node64 herausfinden

**a) Name des node64-Containers:**

```bash
docker ps --format '{{.Names}}  {{.Image}}' | grep -i node64
```

Die Zeile mit `ipv64net/node64` ist es. Der Name steht vorne, meistens einfach `node64`. **Aufschreiben.**

**b) Docker-Netz von node64** (statt `node64` den Namen aus a) einsetzen):

```bash
docker inspect node64 --format '{{range $netz, $x := .NetworkSettings.Networks}}{{$netz}}{{"\n"}}{{end}}'
```

Ausgabe z. B. `node64_default`. **Aufschreiben.**

> Steht dort `host`, läuft node64 im Host-Netz. Dann ist diese Anleitung nicht passend – siehe README.

**c) Datenordner von node64:**

```bash
docker inspect node64 --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}' | grep ' /data$'
```

Ausgabe z. B. `/docker/node64 -> /data`. Der Teil **vor** dem Pfeil ist es. **Aufschreiben.**

### Schritt 3: API-Key in node64 erzeugen

1. node64-Oberfläche im Browser öffnen und anmelden.
2. **Einstellungen → API** → neuen Key erzeugen.
3. Key kopieren (er wird nur einmal angezeigt!).

### Schritt 4: Einstellungsdatei ausfüllen

```bash
nano .env
```

Nur diese Zeilen ändern (Rest bleibt, wie er ist):

| Zeile | Was eintragen | Beispiel |
|---|---|---|
| `NODE64_NETWORK=` | Netz aus Schritt 2b | `NODE64_NETWORK=node64_default` |
| `NODE1_NAME=` | ein Name nach Wahl | `NODE1_NAME=Mein Server` |
| `NODE1_URL=` | `http://` + Containername aus 2a + `:8080` | `NODE1_URL=http://node64:8080` |
| `NODE1_KEY=` | API-Key aus Schritt 3 | `NODE1_KEY=abc123…` |
| `NODE1_HOST=` | Adresse, unter der du node64 im Browser öffnest (ohne `https://`) | `NODE1_HOST=node64.meinedomain.de` |
| `NODE64_DATA=` | Ordner aus Schritt 2c | `NODE64_DATA=/docker/node64` |
| `LOGIN_AUSNAHMEN=` | leer lassen, falls du keine eigene Anmeldeseite (Pocket ID) hast | `LOGIN_AUSNAHMEN=` |

Speichern: **Strg+O**, **Enter**, dann beenden mit **Strg+X**.

### Schritt 5: Starten

```bash
docker compose up -d
docker logs node64-geoblock 2>&1 | grep node64-geoblock
```

✅ Richtig, wenn diese Zeilen erscheinen:

```
node64-geoblock: Node 1 "Mein Server" -> http://node64:8080
node64-geoblock: reiche die node64-Oberfläche durch (http://node64:8080) und füge den Menüpunkt ein
node64-geoblock: bereit unter /geoblock/
```

❌ Fehler `network … not found` → Netzname aus Schritt 2b falsch abgeschrieben. `.env` korrigieren, Schritt 5 wiederholen.

### Schritt 6: In node64 umstellen (das Menü erscheint)

Bisher zeigt der Proxy-Host deiner node64-Oberfläche direkt auf node64. Jetzt soll er auf den neuen Container zeigen.

> **Zur Sicherheit vorher:** Notiere dir, wie der Proxy-Host gerade eingestellt ist (Ziel-Host und Port).
> Falls etwas schiefgeht, stellst du einfach diese Werte wieder ein.

1. In node64: **PROXY64 → Proxy-Hosts** → den Host deiner Oberfläche (z. B. `node64.meinedomain.de`) bearbeiten.
2. Ändern:
   - **Ziel-Host:** `node64-geoblock`
   - **Ziel-Port:** `80`
   - **Schema:** `http`
   - **WebSockets:** einschalten
3. Speichern.
4. Seite neu laden (**Strg+F5**).

✅ In der linken Leiste stehen jetzt **Ländersperre** (unter PROXY64) und **Speedtest** (unter Monitor64).

❌ Fehler **502**: Der Container läuft nicht oder hängt im falschen Netz → Schritt 5 prüfen.
   Bis dahin Proxy-Host auf die notierten alten Werte zurückstellen.

### Schritt 7: Ländersperre benutzen

1. **Ländersperre** im Menü öffnen → **Laden** klicken.
2. Oben wählen: **Nur Länder zulassen** (z. B. Deutschland) oder **Länder sperren**.
3. Länder auswählen, in der Tabelle die gewünschten Hosts anhaken.
4. **Auf markierte anwenden** → bestätigen.

✅ Im Protokoll unten steht für jeden Host, was geändert wurde.

---

## Teil 2 – Login-Wächter einschalten (empfohlen)

Er sperrt automatisch IP-Adressen, die mehrfach falsche Passwörter eingeben (z. B. bei Immich, Jellyfin, Vaultwarden).

1. In node64: **PROXY64 → Log** → **„Zugriffs-Log als Datei“** einschalten.
2. In node64: **Honeypot64 → Einstellungen → Log-Sensor**:
   - Datei: `/data/logs/proxy64-logins.log`
   - Format: **nginx**
   - Speichern.
3. Prüfen:
   ```bash
   docker logs node64-loginwatch
   ```
   ✅ Es steht dort `5 Regeln, Sperre ab 5 Fehlversuchen in 10 min`.

Test: Bei einem deiner Dienste 5× ein falsches Passwort eingeben (am besten übers Handy ohne WLAN) – im Log
erscheint `SPERRE angefordert`, und die IP taucht in node64 unter den Sperren auf.

> Achtung: Das sperrt dann auch dich selbst (von dieser IP). Im Heimnetz (WLAN) passiert das nicht –
> private Adressen sperrt node64 nie.

---

## Teil 3 – Speedtest an einem zweiten Ort (optional)

Damit z. B. auch deine Leitung zu Hause gemessen wird. Auf dem **anderen** Rechner (mit Docker):

```bash
cd /opt
git clone https://github.com/tbreitha/node64-geoblock.git
cd node64-geoblock/speedtest
docker compose up -d
```

Dann auf dem **ersten** Server (wo die Ländersperre läuft) in der `.env` die Zeile `SPEEDTEST_QUELLEN=` ändern.
Statt `192.0.2.50` die IP des zweiten Rechners einsetzen:

```
SPEEDTEST_QUELLEN=lokal|Server|http://node64-speedtest:8080;heim|Zuhause|http://192.0.2.50:8099
```

Und neu starten:

```bash
cd /opt/node64-geoblock && docker compose up -d
```

✅ Auf der Speedtest-Seite gibt es jetzt zwei Kacheln. Mit **Jetzt messen** sofort testen.

❌ Kachel bleibt leer: Der erste Server kommt nicht an Port 8099 des zweiten heran (Firewall / Router).

---

## Teil 4 – Anmeldung mit Pocket ID (optional, für Fortgeschrittene)

Siehe [README → Anmeldung über Pocket ID](README.md#anmeldung-über-pocket-id-auth-proxy).

---

## Hilfe, etwas geht nicht

| Problem | Lösung |
|---|---|
| node64-Oberfläche zeigt 502 | Proxy-Host auf die alten Werte zurückstellen (Schritt 6), dann `docker logs node64-geoblock` ansehen |
| „Node nicht erreichbar“ in der Ländersperre | `NODE1_URL` oder `NODE1_KEY` in der `.env` falsch |
| Kein Menüpunkt | Strg+F5; Proxy-Host zeigt noch nicht auf `node64-geoblock` (Schritt 6) |
| Container startet immer neu | Wurde er mit Portainer „neu erstellt“? Dann `docker compose up -d --force-recreate` im Ordner ausführen |
| Etwas in der `.env` geändert | Immer danach: `docker compose up -d` |

**Alles wieder entfernen:** Proxy-Host in node64 auf die alten Werte zurückstellen, dann

```bash
cd /opt/node64-geoblock && docker compose down
```
