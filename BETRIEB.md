# ConSign betreiben: Überwachung, Sicherung, Rücksicherung

Für Betreiber, die ConSign selbst hosten (Docker, Installation nach [README.md](README.md)). Pfade und Befehle gelten
für die Standard-Installation: Programm unter `/opt/consign`, Daten unter `/srv/consign`. Alle `docker compose`-Befehle
laufen in `/opt/consign`.

| Was | Wo | Gesichert durch |
|---|---|---|
| Datenbank (Firmen, Benutzer, Tablets, Texte, Nachweise, Lizenz) | `/srv/consign/data/consign.db` | Backup-Dienst, automatisch |
| Sicherungen | `/srv/consign/backups/*.db.gz` | Sie: Kopie auf ein anderes System |
| Konfiguration und Secrets | `/opt/consign/.env`, `/opt/consign/secrets/*.env` | Sie, verschlüsselt |
| Schlüssel für Portal-Anmeldungen | `/srv/consign/keys/` | Sie |

---

## 1. Überwachen

### Endpunkte

| Adresse | Antwort | Bedeutung |
|---|---|---|
| `https://API_DOMAIN/health/live` | 200, `{"status":"Alive",…}` | Der API-Prozess läuft. Sagt nichts über die Datenbank. |
| `https://API_DOMAIN/health/ready` | 200 oder 503, JSON mit Status je Check | Die API kann arbeiten: Datenbank erreichbar. Ohne Details. |
| `https://API_DOMAIN/health` | 200 `Healthy`, 200 `Degraded` oder 503 `Unhealthy` (Text) | Alle Checks: Datenbank, Konfiguration und PDF-Erzeugung, Speicher |
| `/health/details` | JSON mit Messwerten und Fehlermeldungen | **Nur auf dem Server**, von außen 404 (siehe unten) |
| `https://PORTAL_DOMAIN/health/live` | 200 | Der Portal-Prozess läuft |

Achtung: `Degraded` kommt mit **200**. Ein Monitor, der nur den Statuscode prüft, sieht das nicht. Prüfen Sie bei
`/health` zusätzlich, dass der Text genau `Healthy` ist (bei Uptime Kuma: Typ „HTTP(s) – Keyword“).

### Empfohlene Überwachung

| Monitor | Intervall | Alarm, wenn |
|---|---|---|
| `https://API_DOMAIN/health`, Keyword `Healthy` | 1 min | 3-mal hintereinander nicht `Healthy` |
| `https://PORTAL_DOMAIN/health/live` | 1 min | 3-mal hintereinander kein 200 |
| TLS-Zertifikat beider Domains | täglich | weniger als 14 Tage gültig (Caddy erneuert sonst selbst) |
| Alter der neuesten Sicherung (Abschnitt 2) | stündlich | älter als 7 Stunden |
| Freier Platz unter `/srv/consign` | 15 min | unter 15 % |

Die Container haben eigene Docker-Healthchecks; `docker compose ps` zeigt `healthy`. Abgestürzte Container startet Docker
selbst neu (`restart: unless-stopped`).

### Meldungen und was zu tun ist

Die Ursache steht in `/health/details`:

```bash
docker compose exec api curl -s localhost:8080/health/details
```

| Check | Meldung | Was tun |
|---|---|---|
| `sqlite_connection` | `SQLite-Verbindung fehlgeschlagen` (Unhealthy) | Platz frei? (`df -h /srv/consign`). Rechte: `ls -ln /srv/consign/data` muss UID 1654 zeigen. `docker compose logs --tail 200 api`. Wenn die Datei beschädigt ist: Rücksicherung (Abschnitt 3). |
| `custom_check` | `JWT SecretKey nicht konfiguriert` (Degraded) | `JwtSettings__SecretKey` in `secrets/api.env` fehlt. **Den bisherigen Wert** eintragen (ein neuer Wert meldet alle Tablets ab), `docker compose up -d api`. |
| `custom_check` | `BlinkBinaries Verzeichnis nicht gefunden` / `BlinkTemp …` (Degraded) | Das Image ist unvollständig: Image neu ziehen (`./scripts/update.sh <aktueller Tag>`). Ohne Blink entstehen keine PDFs, Unterschriften schlagen fehl. |
| `pdf_memory` | `PDF-Warteschlange ausgelastet` (Degraded) | Kurzzeitig normal bei vielen gleichzeitigen Unterschriften. Hält es an: `docker compose logs api`, notfalls `docker compose restart api` (offene Aufträge bleiben erhalten). |
| `pdf_memory` | `Hoher Speicherverbrauch` ab 1 GB (Degraded), `Kritischer Speicherverbrauch` ab 2 GB (Unhealthy) | Verlauf beobachten. Steigt der Wert ohne Last weiter: `docker compose restart api` und uns die Logs schicken. |

Logs: `docker compose logs -f api portal`. Sie enthalten keine Kundendaten; Benutzernamen nur als Kürzel `u-…`, IP-Adressen
gekürzt. Logs dürfen deshalb an den Support gehen. Format (API und Portal, Konsole und Dateien): **ConSign-Logformat v1**, eine JSON-Zeile pro Eintrag mit den Feldern
`v`, `time` (UTC), `level`, `service` (api/portal), `category`, `eventId`, `message`, `template`, `props` und `exception`,
z. B. für Loki, Graylog oder `jq`: `docker compose logs --no-log-prefix api | jq -r 'select(.level=="Error") | .message'`.
`Logging__Format=text` stellt auf lesbaren Text um. Die API schreibt ihre Logs zusätzlich in Tagesdateien
`/srv/consign/data/logs/consign-api-JJJJMMTT.log` (7 Tage, `Diagnostics__LogDirectory=off` schaltet sie ab).

### Diagnose-Export für den Support

Im Portal unter **Diagnose** (nur PortalAdmin) gibt es ein ZIP mit Versionen, Einstellungen der API, Lizenzstatus,
Health-Details, Anzahl der Tablets und App-Versionen sowie den Log-Dateien der letzten 7 Tage. Passwörter, Schlüssel,
Benutzer, E-Mail-Adressen und Zugangsdaten in Connection-Strings stehen darin nur als „gesetzt“ bzw. `***`, Kundendaten
gar nicht. Schicken Sie dieses ZIP bei einer Support-Anfrage mit; prüfen Sie es vorher kurz.

---

## 2. Sicherung

### Was automatisch passiert

- Der Dienst `backup` sichert die Datenbank **alle 6 Stunden** im laufenden Betrieb (SQLite-Online-Backup, konsistent),
  prüft jede Sicherung mit `PRAGMA integrity_check` und legt sie komprimiert ab:
  `/srv/consign/backups/consign-JJJJMMTT-hhmmss.db.gz`. Aufbewahrung **14 Tage**.
- `update.sh` sichert vor jedem Update zusätzlich: `pre-update-<alter Tag>-<Zeit>.db.gz`.
- Einstellbar in `/opt/consign/.env`: `BACKUP_INTERVAL_SECONDS` (Standard 21600), `BACKUP_RETENTION_DAYS` (Standard 14).

Sofort sichern, z. B. vor Wartungsarbeiten:

```bash
docker compose run --rm backup once
```

**Nie** `consign.db` im laufenden Betrieb kopieren (`cp`, `rsync`, Snapshot ohne Stopp). Kopieren Sie nur die fertigen
`.db.gz`-Dateien.

### Was Sie selbst tun müssen

1. **Sicherungen außer Haus**: `/srv/consign/backups/` mindestens täglich auf ein anderes System kopieren (z. B. `restic`
   oder `rsync` per Cron auf einen Speicher bei einem anderen Anbieter). Fällt der Server aus, sind lokale Sicherungen
   mit weg.
2. **Konfiguration sichern**, einmal und nach jeder Änderung, **verschlüsselt** (enthält Klartext-Secrets):
   `/opt/consign/.env`, `/opt/consign/secrets/`, `/srv/consign/keys/`.
   Besonders wichtig ist `JwtSettings__SecretKey` aus `secrets/api.env`: Mit einem anderen Wert sind nach einer
   Wiederherstellung **alle Tablets abgemeldet** und müssen neu eingerichtet werden.
3. **Sicherung überwachen**: Die neueste Datei darf nicht älter als ein Intervall plus Puffer sein. Beispiel für Cron
   (stündlich, meldet per Mail, wenn `mail` eingerichtet ist):

   ```bash
   # /etc/cron.hourly/consign-backup-check
   #!/bin/sh
   newest=$(find /srv/consign/backups -maxdepth 1 -name 'consign-*.db.gz' -mmin -420 | head -1)
   [ -n "$newest" ] || echo "ConSign: keine Sicherung in den letzten 7 Stunden" | mail -s "ConSign Backup" admin@ihre-firma.example
   ```

   Ursachen bei fehlenden Sicherungen: `docker compose logs --tail 50 backup` (Meldungen `sqlite-backup: FEHLER …`).

---

## 3. Rücksicherung

Eine Rücksicherung setzt die Datenbank auf den Stand der Sicherung zurück. **Alles danach ist weg**:

- Tablets, die danach eingerichtet wurden, sind unbekannt und müssen neu eingerichtet werden (Portal → Geräte →
  „Tablet einrichten“).
- Aufträge, Nachweis-Datensätze, API-Keys, Benutzer und Textänderungen nach dem Zeitpunkt der Sicherung fehlen.
  Unterschriebene PDFs, die Ihre Software schon abgeholt hat, liegen bei Ihnen und sind nicht betroffen; ihre
  Prüfung im Portal (`/pruefung`, öffentlich `/pruefen`) meldet sie aber als unbekannt.
- **Lizenz:** Der tägliche Lizenzabruf beim LizenzShop erkennt eine zurückgesetzte Datenbank als Kopie und wird
  gesperrt. Melden Sie jede Rücksicherung **vorher oder sofort danach** dem Lizenzgeber, damit er den Abruf freigibt.
  Bis dahin gilt die Lizenzdatei aus der Sicherung bis zu ihrem Ablauf (Dateien aus dem Abruf gelten 45 Tage).

### 3.1 Probe-Rücksicherung (ohne Unterbrechung)

Einmal im Quartal und nach jeder Änderung am Backup prüfen, dass sich eine Sicherung wirklich lesen lässt. Der Betrieb
läuft dabei weiter:

```bash
ls -lt /srv/consign/backups/ | head            # neueste Sicherung wählen
docker compose run --rm --no-deps --entrypoint sh -e NAME=consign-20261130-060000.db.gz backup -c '
  gunzip -c "/backups/$NAME" > /tmp/probe.db &&
  sqlite3 /tmp/probe.db "PRAGMA integrity_check;" &&
  sqlite3 /tmp/probe.db "SELECT COUNT(*) AS firmen FROM Tbl_Companies; SELECT COUNT(*) AS tablets FROM Tbl_Devices; SELECT MAX(CreatedUtc) AS letzter_auftrag FROM Tbl_Orders;"'
```

Erwartet: `ok`, plausible Zahlen und ein Zeitpunkt kurz vor der Sicherung. Die Probedatei liegt nur im temporären
Container und verschwindet danach.

### 3.2 Datenbank zurücksetzen (Server läuft)

Für den Fall, dass die Datenbank beschädigt ist oder versehentlich Daten gelöscht wurden:

```bash
cd /opt/consign
ls -lt /srv/consign/backups/ | head
./scripts/restore.sh consign-20261130-060000.db.gz
```

Das Skript fragt nach, stoppt Portal, API und Backup-Dienst, legt die bisherige Datenbank nach
`/srv/consign/data/restore-<Zeit>/`, spielt die Sicherung ein, prüft sie und startet alles wieder. Schlägt die Prüfung
fehl, legt es die alte Datei zurück und bricht ab. Unterbrechung: etwa eine Minute.

Danach:

```bash
docker compose ps                                  # api und portal: healthy
curl -fsS https://API_DOMAIN/health                # Healthy
```

Dann Lizenzgeber informieren (siehe oben), im Portal anmelden, Geräteliste ansehen und fehlende Tablets neu einrichten.
Den Ordner `restore-<Zeit>/` erst löschen, wenn alles läuft.

### 3.3 Server verloren (Neuaufbau)

1. Neuen Server nach [README.md](README.md) vorbereiten, aber **ohne Start**: `CONSIGN_START=n ./scripts/server-setup.sh`.
   Die Einrichtung im Portal (`/setup`, Setup-Code) entfällt; Firma und Benutzer kommen mit der Sicherung zurück.
2. Gesicherte Konfiguration zurückkopieren: `/opt/consign/.env`, `/opt/consign/secrets/`, `/srv/consign/keys/`.
   **Keine neuen Secrets erzeugen**, insbesondere nicht `JwtSettings__SecretKey` und `Orders__EncryptionKey`.
3. Neueste Sicherung von außer Haus nach `/srv/consign/backups/` kopieren.
4. Images ziehen: `docker compose pull`. Dann `./scripts/restore.sh <datei>` (startet API, Portal und Backup) und
   danach `docker compose up -d` für den Rest (Caddy).
5. DNS von `API_DOMAIN` und `PORTAL_DOMAIN` auf die neue IP setzen; Caddy holt die Zertifikate, sobald DNS stimmt.
6. Prüfen wie in 3.2, Lizenzgeber informieren. Tablets brauchen keine Änderung, solange Domain und JWT-Secret gleich
   geblieben sind.
