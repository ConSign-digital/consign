# ConSign betreiben: Überwachung, Sicherung, Rücksicherung, Schlüsselwechsel

Für Betreiber, die ConSign selbst hosten (Docker, Installation nach [README.md](README.md)). Pfade und Befehle gelten
für die Standard-Installation: Programm unter `/opt/consign`, Daten unter `/srv/consign`. Alle `docker compose`-Befehle
laufen in `/opt/consign`.

| Was | Wo | Gesichert durch |
|---|---|---|
| Datenbank (Firmen, Benutzer, Tablets, Texte, Nachweise, Lizenz) | `/srv/consign/data/consign.db` | Backup-Dienst, automatisch |
| Sicherungen | `/srv/consign/backups/*.db.gz` | Sie: Kopie auf ein anderes System |
| Konfiguration und Secrets | `/opt/consign/.env`, `/opt/consign/secrets/*.env` | Sie, verschlüsselt |
| Schlüssel für Portal-Anmeldungen (Data Protection) | `/srv/consign/keys/` | Sie |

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

### PDF-Siegel

Ist unter **System → PDF-Siegel** ein Zertifikat hinterlegt, versiegelt die API jedes unterschriebene PDF (PAdES,
optional mit Zeitstempel). Die Seite zeigt den Zustand, das Ablaufdatum (Warnung 30 Tage vorher) und die letzte Meldung.

- Ein **abgelaufenes oder fehlerhaftes Zertifikat** blockiert keine Unterschrift: Die PDFs entstehen dann ohne Siegel,
  die Seite zeigt „Nicht versiegelt: …“. Neues Zertifikat rechtzeitig hochladen.
- **Zeitstempeldienst:** Die API braucht ausgehenden Zugriff auf seine Adresse (meist Port 80 oder 443). Ist er nicht
  erreichbar, wird ohne Zeitstempel versiegelt („Versiegelt ohne Zeitstempel: …“). Wartezeit je Anfrage
  `Seal__TimestampTimeoutSeconds` (Standard 10, 2–60).
- Zertifikat und Passwort liegen verschlüsselt mit `Orders__EncryptionKey` in der Datenbank. Nach einem Wechsel dieses
  Schlüssels (4.4) das Zertifikat neu hochladen.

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
   Wiederherstellung **alle Tablets abgemeldet** und müssen neu eingerichtet werden. Ein geplanter Wechsel geht ohne
   Neueinrichtung (Abschnitt 4.5), ein verlorener Wert nicht.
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

---

## 4. Schlüssel und Passwörter wechseln

Wechseln Sie einen Wert, sobald er jemandem bekannt geworden sein könnte: Er stand in einer Mail, einem Ticket, einem
Chat oder einem Repository, ein Mitarbeiter mit Zugriff auf den Server ist ausgeschieden, oder eine unverschlüsselte
Kopie von `secrets/` ist aufgetaucht. Bei einer normalen Rücksicherung (Abschnitt 3.3) übernehmen Sie die gesicherten
Werte dagegen unverändert.

Allgemein gilt:

- Die Werte stehen in `/opt/consign/secrets/*.env`. Die Dateien gehören root: Befehle als root ausführen (`sudo -i`).
- Wirksam werden Änderungen erst mit `docker compose up -d <dienst>`; `restart` liest die Datei nicht neu ein.
- Danach die Konfiguration wieder **verschlüsselt** sichern (Abschnitt 2), die alte Sicherung löschen.
- Was in einem Git-Repository stand, ist mit dem Löschen der Zeile nicht weg: Es bleibt im Verlauf und in jeder Kopie.
  Wechseln Sie den Wert trotzdem.

### 4.1 Übersicht

| Wert | Wo | Folgen eines Wechsels | Unterbrechung |
|---|---|---|---|
| `WebApiConfiguration__token` (Portal-Token) | `secrets/portal.env` | Kürzel im Portal-Log (`u-…`) ändern sich | Sekunden (Portal-Neustart) |
| `EncryptionSettings__Key` / `__IV` | `secrets/portal.env` | Passwort des System-Mailservers neu eintragen | Mailversand bis dahin |
| `Orders__EncryptionKey` | `secrets/api.env` | offene Aufträge verloren, **Webhook-Geheimnisse neu erzeugen**, **Siegel-Zertifikat neu hochladen** | bis die Software das neue Geheimnis hat; PDFs bis zum Upload ohne Siegel |
| `JwtSettings__SecretKey` | `secrets/api.env` | Portal-Token neu; Tablets holen sich selbst ein neues Token (Übergang mit `JwtSettings__PreviousSecretKey`); ohne eigenen `Orders__EncryptionKey` wie dort | keine für Tablets, die in der Übergangszeit online sind |
| Data-Protection-Schlüssel („Schlüssel für Portal-Anmeldungen“) | `/srv/consign/keys/portal/` | alle Portal-Benutzer abgemeldet | Neuanmeldung |
| API-Keys (`csk_…`) | Portal → API-Keys | Ihre Software braucht den neuen Key | bis der Key dort eingetragen ist |
| `EmailSettings__Password` (Mailversand der API, falls genutzt) | `secrets/api.env` | keine | Sekunden (API-Neustart) |
| `Database__Bootstrap__AdminPassword` | `secrets/api.env` | gehört nach der Erstinstallation nicht mehr hinein | keine |
| Portal-Passwörter | „Passwort vergessen“ (Benutzer selbst) | keine | keine |
| SMTP-Passwort des System-Mailservers | beim Mail-Anbieter, dann Portal | keine | Mailversand bis zum Eintrag |

Für einen Verdacht auf einen kompromittierten Server reicht das nicht: dann neu aufbauen (Abschnitt 3.3) und **alle**
Werte wechseln, wie in 4.2 bis 4.6 beschrieben.

### 4.2 Portal-Token

```bash
cd /opt/consign
TOKEN=$(./scripts/new-service-token.sh 365) && [ -n "$TOKEN" ] &&
  sed -i "s|^WebApiConfiguration__token=.*|WebApiConfiguration__token=$TOKEN|" secrets/portal.env
docker compose up -d portal
```

Das alte Token bleibt bis zu seinem Ablaufdatum gültig, die API führt keine Sperrliste. Wer es kennt, kann so lange
wie das Portal auf die API zugreifen. Ist es in falsche Hände geraten, wechseln Sie deshalb zusätzlich das JWT-Secret
(4.5). Ablaufdatum des neuen Tokens notieren. Die Kürzel der Benutzer im Portal-Log werden aus dem Token gebildet;
Einträge vor und nach dem Wechsel lassen sich darüber nicht mehr zuordnen.

### 4.3 Schlüssel für gespeicherte Mail-Passwörter (`EncryptionSettings__Key` / `__IV`)

Damit verschlüsselt das Portal nur das SMTP-Passwort des System-Mailservers. Ein Umschlüsseln ist nicht nötig, Sie
tragen das Passwort einfach neu ein:

```bash
cd /opt/consign
sed -i "s|^EncryptionSettings__Key=.*|EncryptionSettings__Key=$(openssl rand -hex 16)|" secrets/portal.env
sed -i "s|^EncryptionSettings__IV=.*|EncryptionSettings__IV=$(openssl rand -hex 8)|" secrets/portal.env
docker compose up -d portal
```

Dann im Portal unter **System → System-Mailserver** das SMTP-Passwort neu eintragen und speichern, erst danach die
Testmail senden. Mit leerem Passwortfeld scheitert der Test am gespeicherten Passwort, das sich nicht mehr lesen lässt.
Bis zum Eintrag verschickt das Portal keine Mails, weder zur Passwort-Rücksetzung noch Einrichtungslinks für Tablets.
Es schreibt dann einen Fehler ins Log. Ist das SMTP-Passwort selbst bekannt geworden, ändern Sie es vorher beim
Mail-Anbieter.

### 4.4 Schlüssel für Auftragsdaten und Webhooks (`Orders__EncryptionKey`)

Schützt Kundendaten und PDF **offener** Aufträge, höchstens `Orders__RetentionMinutes` lang (Standard 5 Minuten), und
die gespeicherten **Webhook-Geheimnisse**. Unterschriebene PDFs, die Ihre Software schon abgeholt hat, und die
Nachweis-Datensätze sind nicht betroffen.

```bash
cd /opt/consign
grep -q '^Orders__EncryptionKey=' secrets/api.env || echo 'Orders__EncryptionKey=' >> secrets/api.env
sed -i "s|^Orders__EncryptionKey=.*|Orders__EncryptionKey=$(openssl rand -base64 32 | tr -d '\n')|" secrets/api.env
docker compose up -d api
```

Danach:

1. Aufträge, die gerade offen waren, lassen sich nicht mehr lesen; Ihre Software muss sie neu anlegen. Deshalb zu einer
   ruhigen Zeit wechseln.
2. **Webhooks:** Für jeden API-Key mit Webhook im Portal unter **API-Keys** beim Webhook **„Neues Geheimnis“** wählen
   und das Geheimnis in Ihrer Software eintragen. Bis dahin werden keine Webhooks zugestellt. Wird so ein API-Key
   stattdessen **„erneuert“**, bekommt der neue Key gleich ein neues Webhook-Geheimnis; das Portal zeigt es einmalig
   zusammen mit dem neuen Key an. Beides in Ihrer Software eintragen.

Fehlte der Eintrag bisher, war der Schlüssel aus dem JWT-Secret abgeleitet. Tragen Sie dann einen eigenen Wert ein, am
besten zusammen mit dem Wechsel des JWT-Secrets (4.5): Beides auf einmal kostet nur eine Unterbrechung.

### 4.5 JWT-Secret (`JwtSettings__SecretKey`)

Mit diesem Secret signiert die API die Tokens der Tablets und des Portals. Der Wechsel läuft in zwei Schritten: Das
bisherige Secret bleibt als `JwtSettings__PreviousSecretKey` eine Zeit lang gültig, aber **nur für Tablets**. Die
Tablets holen sich in dieser Zeit von selbst ein neues Token. Die Tablets müssen dafür nicht neu eingerichtet werden.

Das gilt auch, wenn das bisherige Secret bekannt geworden ist. Mit ihm lässt sich kein Tablet-Token fälschen, denn die
API nimmt nur das Token an, das sie für das Gerät gespeichert hat. Ein Portal-Token mit dem bisherigen Secret weist sie
ab dem Wechsel zurück.

**Schritt 1: neues Secret, bisheriges als Übergang**

```bash
cd /opt/consign
if grep -q '^JwtSettings__PreviousSecretKey=' secrets/api.env; then
  echo "Ein Wechsel läuft schon: erst Schritt 2 abschließen."
else
  OLD=$(grep '^JwtSettings__SecretKey=' secrets/api.env | tail -n1 | cut -d= -f2-) && [ -n "$OLD" ] &&
    echo "JwtSettings__PreviousSecretKey=$OLD" >> secrets/api.env &&
    sed -i "s|^JwtSettings__SecretKey=.*|JwtSettings__SecretKey=$(openssl rand -base64 48 | tr -d '\n')|" secrets/api.env
fi
# Fehlt Orders__EncryptionKey noch, jetzt eintragen (4.4), sonst wechselt er unbemerkt mit
docker compose up -d api
TOKEN=$(./scripts/new-service-token.sh 365) && [ -n "$TOKEN" ] &&
  sed -i "s|^WebApiConfiguration__token=.*|WebApiConfiguration__token=$TOKEN|" secrets/portal.env
docker compose up -d portal
```

Danach meldet `curl -fsS https://API_DOMAIN/health` `Healthy`, und die Anmeldung im Portal funktioniert.

**Schritt 2: warten, dann das bisherige Secret entfernen**

Jedes Tablet holt sich beim Start der App und danach alle 4 Stunden ein neues Token, sofern es eingeschaltet und
online ist. Wie viele aktive Tablets noch warten, zeigt der Check `jwt_rotation`:

```bash
docker compose exec api curl -s localhost:8080/health/details | grep -o '"devices_on_previous_key":[0-9]*'
```

Steht dort `0`, haben alle aktiven Tablets ein neues Token. Spätestens nach etwa zwei Wochen entfernen Sie das bisherige
Secret, auch wenn einzelne Tablets fehlen:

```bash
cd /opt/consign
sed -i '/^JwtSettings__PreviousSecretKey=/d' secrets/api.env
docker compose up -d api
```

Ein Tablet, das in der ganzen Zeit nicht online war, meldet danach „Die Sitzung des Geräts ist abgelaufen oder
ungültig“ und muss neu eingerichtet werden:
- Im Portal unter **Geräte** in der Zeile des Tablets das QR-Symbol **„Tablet tauschen“** wählen. Damit bleibt es
  dasselbe Gerät und belegt keinen zweiten Lizenzplatz. Die Schaltfläche „Tablet einrichten“ unten würde ein neues
  Gerät anlegen; das alte belegt dann seinen Platz weiter, bis Sie es deaktivieren.
- Auf dem Tablet unter der Meldung **„Gerät neu einrichten“** tippen und bestätigen. Die App löscht Gerätedaten,
  Zugangsschlüssel und Server-Adresse und wechselt zur Ersteinrichtung.
- Dort den Code scannen oder den Link aus der Mail öffnen, wie bei der Ersteinrichtung.

Außerdem:

- Ohne eigenen `Orders__EncryptionKey` gilt zusätzlich alles aus 4.4: offene Aufträge sind verloren, und die
  Webhook-Geheimnisse müssen neu erzeugt werden.
- Die Kürzel im API-Log (`u-…`) werden ab dem Wechsel mit dem neuen Secret gebildet. Einträge vor und nach dem Wechsel
  lassen sich darüber nicht mehr zuordnen.
- API-Keys und Portal-Passwörter hängen nicht am JWT-Secret und bleiben gültig.

**Laufzeit der Tablet-Tokens:** Ein Token gilt `JwtSettings__ExpiryInDays` Tage (Standard 365). Die App fragt bei jeder
Synchronisation nach einem neuen Token und bekommt eines, sobald ihres älter als `JwtSettings__RenewAfterDays` Tage ist
(Standard 7, höchstens die halbe Laufzeit). Neu eingerichtet werden muss ein Tablet erst, wenn es so lange nicht
synchronisiert hat, dass sein Token abgelaufen ist, also bei den Standardwerten nach rund einem Jahr. Deaktivierte
Tablets und Tablets gekündigter Firmen bekommen kein neues Token.

### 4.6 Data-Protection-Schlüssel, API-Keys, Passwörter

- **Data-Protection-Schlüssel** (`/srv/consign/keys/portal/`): schützen die Anmelde-Cookies des Portals. Zum Wechseln:

  ```bash
  cd /opt/consign
  docker compose stop portal
  find /srv/consign/keys/portal -mindepth 1 -delete
  docker compose up -d portal
  ```

  Alle Portal-Benutzer müssen sich neu anmelden. Den Ordner selbst nicht löschen (er gehört dem Benutzer des
  Containers), und nur `portal/`: Ein LizenzShop auf demselben Server hat seine Schlüssel in `keys/lizenzshop/` und
  verlöre damit seine gespeicherten Zugangsdaten.
- **API-Keys:** Im Portal unter **API-Keys** einen neuen Key mit denselben Rechten und für dieselbe Firma anlegen, in
  Ihrer Software eintragen, dann den alten **sperren**. Ein gesperrter Key gilt ab der nächsten Anfrage nicht mehr.
  „Erneuern“ erledigt beides in einem Schritt und behält den Webhook, sperrt den alten Key aber sofort, ohne Übergang.
- **Mailversand der API** (`EmailSettings__Password`): erst beim Mail-Anbieter ändern, dann in `secrets/api.env`
  eintragen und `docker compose up -d api`.
- **Bootstrap-Passwort:** Steht `Database__Bootstrap__AdminPassword` noch in `secrets/api.env`, die `Database__Bootstrap__*`-Zeilen
  entfernen, `docker compose up -d api` und das Passwort des ersten Admins per „Passwort vergessen“ ändern.
- **Portal-Passwörter:** Der Benutzer setzt sein Passwort selbst zurück („Passwort vergessen“ auf der Anmeldeseite,
  braucht den System-Mailserver). Admins können Passwörter fremder Benutzer nicht setzen und Benutzer nicht sperren;
  eine Sperrfunktion gibt es nicht. Bei ausgeschiedenen Mitarbeitern:
  1. Im Benutzer-Dialog eine E-Mail-Adresse eintragen, die Sie selbst lesen und die **kein anderes Konto** verwendet
     (z. B. `admin+ausgeschieden-name@ihre-firma.example`). Sonst trifft die Rücksetzung womöglich ein anderes Konto.
  2. Für diesen Benutzer „Passwort vergessen“ auslösen und ein zufälliges Passwort setzen.
  3. Eine bestehende Anmeldung bleibt davon bis zu 8 Stunden gültig. Um sie sofort zu beenden, zusätzlich die
     Data-Protection-Schlüssel wechseln (oben); das meldet alle Benutzer ab.

Für den LizenzShop siehe [LIZENZSHOP.md](LIZENZSHOP.md), Abschnitt 8.7 (Signierschlüssel), Zahlungs- und Mail-Zugänge
unter Admin › Einstellungen.
