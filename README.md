# ConSign – Installation beim Betreiber

ConSign besteht aus drei Teilen, die Sie in jedem Release unter
**https://github.com/consign-digital/consign/releases** finden:

| Teil | Wo | Wofür |
|---|---|---|
| **API** | Image `ghcr.io/consign-digital/api:<version>` | Tablets, Portal und Ihre Software (Betreiber-API `/v1`); erzeugt die PDFs; enthält auch die Sicherung |
| **Portal** | Image `ghcr.io/consign-digital/portal:<version>` | Verwaltung im Browser: Firmen, Benutzer, Texte, Tablets, Lizenz, API-Keys |
| **Tablet-App** | `ConSign-<version>.apk` im Release | Android-Tablets ab 7 Zoll, Hochformat |
| Setup-Dateien | `consign-setup-<version>.tar.gz` im Release | Compose, Caddy, Skripte, Vorlagen, diese Anleitung |

Die Images sind öffentlich, eine Anmeldung bei ghcr.io ist nicht nötig. Betrieb, Überwachung und Sicherung:
[BETRIEB.md](BETRIEB.md).

---

## 1. Voraussetzungen

- Linux-Server (Ubuntu 24.04+ oder Debian 12+), 2 CPU, 4 GB RAM, 20 GB Platte; root-Zugang. Ein eigener Server ist
  am einfachsten; läuft dort schon ein Webserver (Caddy, nginx …), geht es auch – siehe Abschnitt 2.2.
- Zwei DNS-Namen, die auf den Server zeigen (A/AAAA), z. B. `api.ihre-firma.de` (API) und `consign.ihre-firma.de`
  (Portal). Den API-Namen bekommen die Tablets per QR-Code; er sollte sich später nicht mehr ändern.
- Ports 80 und 443 aus dem Internet erreichbar (Let's Encrypt holt die Zertifikate automatisch; bei einem vorhandenen
  Webserver kümmert der sich darum).
- Eine ConSign-Lizenz aus dem LizenzShop **https://shop.consign.digital** (zum Ausprobieren gibt es dort eine
  Demo-Lizenz: 30 Tage, 3 Geräte). **Ohne Lizenz ist ConSign nicht nutzbar.**

## 2. Installieren

```bash
VERSION=v5.0.1          # aktuelle Version; alle Versionen: https://github.com/consign-digital/consign/releases
mkdir -p /opt/consign && cd /opt/consign
curl -fsSL "https://github.com/consign-digital/consign/releases/download/$VERSION/consign-setup-$VERSION.tar.gz" | tar -xz
sudo ./scripts/server-setup.sh --check  # nur prüfen, ändert nichts
sudo ./scripts/server-setup.sh          # prüfen, nachfragen, einrichten, starten
```

Der Installer prüft zuerst Betriebssystem, Ausstattung, Docker, die Ports 80/443, Firewall, DNS und ob ConSign schon
installiert ist, zeigt das Ergebnis und fragt nur nach, wo nötig. Dann:

1. installiert er Docker (falls nötig),
2. legt die Datenordner unter `/srv/consign` und `.env` mit Ihren Domains an,
3. erzeugt alle Schlüssel in `secrets/api.env` und `secrets/portal.env` (vorhandene Werte bleiben unangetastet),
4. richtet bei einem vorhandenen Webserver die Weiterleitung ein (Abschnitt 2.2),
5. startet ConSign, prüft `/health` und zeigt die Einrichtungsadresse und den **Setup-Code** an:

```
ConSign läuft.
    Jetzt einrichten:  https://consign.ihre-firma.de/setup
    Setup-Code:        ABCD-EFGH-JKMN
```

- **Firewall:** Ist `ufw` aktiv, ergänzt der Installer nur 80/443. Ist sie aus, fragt er, ob er sie einschalten soll
  (Standard: nein); dann gibt er alle Ports frei, auf denen gerade Dienste lauschen (z. B. auch einen Mailserver).
- An einer **bestehenden** ConSign-Installation ändert er nichts (Updates: Abschnitt 6).
- **Ohne Rückfragen** (z. B. per Ansible):
  `API_DOMAIN=… PORTAL_DOMAIN=… ACME_EMAIL=… ./scripts/server-setup.sh --yes` (`CONSIGN_START=n` richtet nur ein,
  ohne zu starten). Soll auch der erste Administrator ohne Portal entstehen, zusätzlich `CONSIGN_ADMIN_USER=…
  CONSIGN_ADMIN_EMAIL=… CONSIGN_ADMIN_COMPANY=… CONSIGN_ADMIN_PASSWORD=…`; der Installer entfernt die Werte nach dem
  Start wieder aus `secrets/api.env`.

**Sichern Sie danach `.env` und `secrets/` verschlüsselt außerhalb des Servers.** Geht `JwtSettings__SecretKey`
verloren, müssen alle Tablets neu eingerichtet werden.

**Portal-Token:** Das Portal ruft die API mit einem eigenen Token auf (`WebApiConfiguration__token` in
`secrets/portal.env`), das 365 Tage gilt. Läuft es ab, kann sich niemand mehr am Portal anmelden; Tablets und Ihre
Software arbeiten weiter. `update.sh` erneuert es bei jedem Update automatisch, wenn es in weniger als 60 Tagen abläuft,
und das Portal warnt Administratoren 30 Tage vorher. Ohne Update von Hand erneuern:
`./scripts/new-service-token.sh`, Ausgabe als `WebApiConfiguration__token` in `secrets/portal.env` eintragen, dann
`docker compose up -d portal`.

### 2.1 Im Portal einrichten

Öffnen Sie `https://<PORTAL_DOMAIN>/setup` (die Anmeldeseite leitet dorthin weiter, solange niemand eingerichtet ist),
geben Sie den Setup-Code ein und legen Sie **Ihre Firma** und den **ersten Administrator** an (Benutzername, E-Mail,
Passwort mit mindestens 12 Zeichen). Danach melden Sie sich an; die Startseite zeigt die Liste **Einrichtung
abschließen** mit den nächsten Schritten (Lizenz, Mailserver, Konto für den Support, API-Key – Abschnitte 3 und 4).
Sie verschwindet, sobald alles erledigt ist.

**Zwei Rollen beim Betreiber:** Der erste Administrator ist **PortalAdmin** – die Technik: Lizenz, Mailserver, API-Keys,
Diagnose und die Konten des Betreibers. Firmen, Tablets, Texte und Vorgänge sieht er nicht. Dafür legt er unter
**Benutzer** ein Konto mit der Rolle **SuperAdmin** an (Ihr Support); wer beides macht, hat zwei Konten. Der SuperAdmin
sieht beim Anmelden seine eigenen Schritte (erste Kundenfirma, erstes Tablet).

- Der Setup-Code gilt nur, bis der erste Administrator angelegt ist; danach gibt es `/setup` nicht mehr. Erneut
  anzeigen: `cat /srv/consign/data/consign.setup-code`.
- Nach 10 falschen Codes ist die Einrichtung 15 Minuten gesperrt.
- Richten Sie das Portal gleich nach der Installation ein: Bis dahin kann jeder mit dem Code die Installation
  übernehmen – geben Sie ihn nicht weiter.

### 2.2 Server mit vorhandenem Webserver

Sind die Ports 80/443 schon belegt, startet ConSign **keinen** eigenen Caddy; API und Portal lauschen nur lokal
(`127.0.0.1`, ab Port 8086, in `docker-compose.override.yml`), und Ihr Webserver leitet die beiden Domains weiter.

| Webserver | Was der Installer tut |
|---|---|
| **Caddy** (`/etc/caddy/Caddyfile`) | hängt zwei Site-Blöcke an, sichert die Datei vorher (`Caddyfile.bak-consign-…`), prüft mit `caddy validate` und lädt neu. Bei einem Fehler stellt er die Sicherung zurück. Zertifikate holt Caddy selbst. |
| **nginx** | legt `/etc/nginx/sites-available/consign` an (mit WebSockets fürs Portal), prüft mit `nginx -t` und lädt neu; bei einem Fehler entfernt er die Datei wieder. Ist `certbot` installiert, holt er auf Wunsch die Zertifikate (`certbot --nginx`). |
| andere (Apache, Traefik …) | zeigt Ports und eine Vorlage; die Weiterleitung tragen Sie selbst ein (TLS, WebSockets fürs Portal, `/health/details` nicht öffentlich). |

Gibt es schon einen Block für eine der Domains, ändert er nichts und weist darauf hin. `update.sh` berücksichtigt die
Override-Datei automatisch.

### 2.3 Von Hand (ohne Installer)

`.env` aus `.env.example` und `secrets/*.env` aus den Vorlagen anlegen (`chmod 600`), Schlüssel eintragen
(`openssl rand -base64 48` für `JwtSettings__SecretKey`, `openssl rand -base64 32` für `Orders__EncryptionKey`,
`openssl rand -hex 16` / `-hex 8` für `EncryptionSettings__Key` / `__IV`, `./scripts/new-service-token.sh 365` für
`WebApiConfiguration__token`), dann `./scripts/update.sh $VERSION` und weiter wie in Abschnitt 2.1 (Setup-Code in
`/srv/consign/data/consign.setup-code`).

## 3. Lizenz aktivieren

Ohne Lizenz ist ConSign nicht nutzbar: Es lassen sich keine Tablets einrichten und keine Aufträge anlegen.

1. Portal → **Lizenz** → **Lizenz im LizenzShop aktivieren**. Der Link öffnet den Shop mit Ihrer Installations-ID
   (`CS-XXXX-XXXX-XXXX-XXXX`, auch per **Kopieren** neben der ID) und der API-Domain.
2. Im LizenzShop anmelden oder registrieren, dann eine Lizenz bestellen oder die kostenlose Demo-Lizenz anfordern
   (30 Tage, 3 Geräte) bzw. bei einer vorhandenen Lizenz **Installation eintragen**.
3. Portal → **Lizenz** → **Jetzt abrufen**. Danach holt die API die Lizenz täglich selbst; die Datei gilt jeweils
   45 Tage, die Laufzeit steht darin.

Eine Kopie der Installation (gleiche Datenbank auf einem zweiten Server) sperrt den Abruf. Testinstallationen und
Kopien setzen deshalb `LICENSE_CHECKIN_URL=off` in `.env`. Nach einer Rücksicherung oder einem Umzug: siehe
[BETRIEB.md](BETRIEB.md), Abschnitt 3.

## 4. Mailversand, Firmen, Texte und Tablets

1. **Mailversand einrichten:** Portal → **System** → **System-Mailserver** → SMTP-Server, Absender und Zugang
   eintragen. Das Portal verschickt darüber „Passwort vergessen“ und die Einrichtungs-Mails für Tablets. Ohne
   Mailserver funktioniert alles andere; die Einrichtung geben Sie dann per Link, QR-Code oder Kurzcode weiter
   (Schritt 4).
2. **Firmen und Benutzer** anlegen (als SuperAdmin; meist übergibt Ihre Software die Firmen per API). Die Firmendaten
   Ihrer Lizenz übernimmt **Firmen** → **Aus Lizenz übernehmen**.
   Jede Firma braucht **veröffentlichte Texte** (Datenschutz/Einwilligung), sonst lehnt die API Aufträge ab; neue
   Firmen bekommen die Texte der Betreiber-Firma als Entwurf (`TEXT_TEMPLATE_COMPANY_ID` in `.env`).
3. **Tablet-App installieren:** `ConSign-<version>.apk` aus dem Release auf das Tablet laden und installieren
   („Installation aus unbekannten Quellen“ für den Browser erlauben). Spätere Versionen meldet die App selbst.
4. **Tablet einrichten:** Portal → **Geräte** → Firma wählen → **Tablet einrichten** → Bezeichnung (optional) und
   Gültigkeit (1–30 Tage) → **Einrichtungscode erstellen**. Die Gerätenummer für Aufträge steht sofort fest. Den
   Einmal-Code geben Sie dem Kunden auf **einem** dieser Wege; ein Portal-Zugang ist dafür nicht nötig:
   - **E-Mail** direkt aus dem Dialog (Link, Kurzcode, Server-Adresse, QR-Code als Bild im Anhang),
   - **Link** – auf dem Tablet antippen, die App richtet sich ein,
   - **QR-Code** – in der App unter **QR-Code scannen**,
   - ohne Kamera: **Server-Adresse und Kurzcode** in der App eingeben.

   Danach benennt der Kunde das Tablet in der App, fertig. Bis dahin steht das Gerät im Portal auf „Wartet auf
   Einrichtung“; ein abgelaufener Code lässt sich dort neu ausstellen. Beim **Tablet-Tausch** stellt das QR-Symbol am
   Gerät einen neuen Code aus: Das neue Tablet übernimmt die Gerätenummer, ein offener älterer Code wird ungültig.
   Jedes eingerichtete Tablet zählt gegen die Lizenz.

**Echtheit prüfen:** Jedes unterschriebene PDF trägt den Hinweis „Echtheit prüfen: https://<PORTAL_DOMAIN>/pruefen“.
Dort kann jeder ohne Anmeldung ein PDF hochladen und erfährt nur, ob es echt ist (mit Zeitpunkt und Firma); angemeldet
gibt es die ausführliche Prüfung unter **PDF prüfen**.

## 5. Ihre Software anbinden

Portal → **API-Keys** (Rolle PortalAdmin) → Key mit den nötigen Berechtigungen anlegen (wird nur einmal angezeigt).
Ihre Software legt dann über `https://<API_DOMAIN>/v1` Aufträge an, fragt den Status ab, holt das unterschriebene PDF
und kann Aufträge abbrechen. Die Beschreibung der Schnittstelle (OpenAPI) liefert die API ohne Anmeldung unter
`https://<API_DOMAIN>/openapi/v1.json`; Rückmeldungen gibt es per Abfrage oder Webhook (im Portal am API-Key).

## 6. Update

```bash
cd /opt/consign
VERSION=v5.0.1          # gewünschte Version, siehe https://github.com/consign-digital/consign/releases
curl -fsSL "https://github.com/consign-digital/consign/releases/download/$VERSION/consign-setup-$VERSION.tar.gz" | tar -xz
./scripts/update.sh $VERSION
```

Das Archiv überschreibt nur Programmdateien (Compose, Caddy, Skripte, Vorlagen); `.env` und `secrets/*.env` bleiben
unverändert. `update.sh` sichert vorher die Datenbank, startet zuerst die API und rollt auf die bisherige Version
zurück, wenn sie nicht hochkommt. Läuft das Portal-Token in weniger als 60 Tagen ab, erneuert es das Token gleich mit. Lesen Sie vor jedem Update die Release-Notes.

**Tablets** aktualisieren sich danach selbst: Die App fragt Ihren Server nach seiner Version und bietet genau diese
Version an („Update verfügbar – Jetzt aktualisieren“). Eine neuere App als Ihr Server bekommen die Tablets nie; solange
Sie den Server nicht aktualisieren, bleiben sie auf ihrem Stand.
