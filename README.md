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

- Linux-Server (Ubuntu 24.04 oder Debian 12), 2 CPU, 4 GB RAM, 20 GB Platte; root-Zugang.
- Zwei DNS-Namen, die auf den Server zeigen (A/AAAA), z. B. `api.ihre-firma.de` (API) und `consign.ihre-firma.de`
  (Portal). Den API-Namen bekommen die Tablets per QR-Code; er sollte sich später nicht mehr ändern.
- Ports 80 und 443 aus dem Internet erreichbar (Let's Encrypt holt die Zertifikate automatisch).
- Eine ConSign-Lizenz aus dem LizenzShop **https://shop.consign.digital** (zum Ausprobieren gibt es dort eine
  Demo-Lizenz: 30 Tage, 3 Geräte). Ohne Lizenz läuft ConSign im Testmodus mit höchstens 2 Tablets.

## 2. Setup-Dateien holen

```bash
VERSION=v4.1.0          # neueste Version: https://github.com/consign-digital/consign/releases
mkdir -p /opt/consign && cd /opt/consign
curl -fsSL "https://github.com/consign-digital/consign/releases/download/$VERSION/consign-setup-$VERSION.tar.gz" | tar -xz
sudo ./scripts/server-setup.sh          # Docker, Datenordner /srv/consign, Firewall
```

## 3. Einrichten

```bash
cd /opt/consign
cp .env.example .env && nano .env                    # API_DOMAIN, PORTAL_DOMAIN, ACME_EMAIL
cp secrets/api.env.example secrets/api.env
cp secrets/portal.env.example secrets/portal.env
chmod 600 secrets/*.env
```

Schlüssel erzeugen und eintragen:

```bash
sed -i "s|^JwtSettings__SecretKey=.*|JwtSettings__SecretKey=$(openssl rand -base64 48 | tr -d '\n')|" secrets/api.env
sed -i "s|^Orders__EncryptionKey=.*|Orders__EncryptionKey=$(openssl rand -base64 32 | tr -d '\n')|" secrets/api.env
sed -i "s|^WebApiConfiguration__token=.*|WebApiConfiguration__token=$(./scripts/new-service-token.sh 365)|" secrets/portal.env
# Portal: Schlüssel GENAU 32 Zeichen, IV GENAU 16 Zeichen
sed -i "s|^EncryptionSettings__Key=.*|EncryptionSettings__Key=$(openssl rand -hex 16)|" secrets/portal.env
sed -i "s|^EncryptionSettings__IV=.*|EncryptionSettings__IV=$(openssl rand -hex 8)|" secrets/portal.env
```

Das Portal-Token gilt 365 Tage: Ablaufdatum in den Kalender und rechtzeitig mit `./scripts/new-service-token.sh`
erneuern.

Von Hand in `secrets/api.env` (Zeilen ohne `#`), nur für den ersten Start:

```bash
Database__Bootstrap__AdminUsername=admin
Database__Bootstrap__AdminEmail=<Ihre Adresse>
Database__Bootstrap__CompanyName=<Ihre Firma>
Database__Bootstrap__AdminPassword=<mindestens 12 Zeichen>
```

Optional in `secrets/portal.env`: `SystemMailerSettings__*` für Mails des Portals (Passwort vergessen).

**Sichern Sie `.env` und `secrets/` verschlüsselt außerhalb des Servers.** Geht `JwtSettings__SecretKey` verloren,
müssen alle Tablets neu eingerichtet werden.

## 4. Starten

```bash
./scripts/update.sh $VERSION
sed -i '/^Database__Bootstrap__/d' secrets/api.env && docker compose up -d api
curl -fsS https://<API_DOMAIN>/health          # erwartet: Healthy
```

Dann im Browser `https://<PORTAL_DOMAIN>` öffnen und mit dem Admin aus Abschnitt 3 anmelden.

## 5. Lizenz aktivieren

1. Portal → **Lizenz**: die **Installations-ID** ablesen (`CS-XXXX-XXXX-XXXX-XXXX`).
2. Im LizenzShop unter **Meine Lizenzen** bei Ihrer Lizenz Installations-ID und API-Domain eintragen.
3. Portal → **Lizenz** → **Jetzt abrufen**. Danach holt die API die Lizenz täglich selbst; die Datei gilt jeweils
   45 Tage, die Laufzeit steht darin.

Eine Kopie der Installation (gleiche Datenbank auf einem zweiten Server) sperrt den Abruf. Testinstallationen und
Kopien setzen deshalb `LICENSE_CHECKIN_URL=off` in `.env`. Nach einer Rücksicherung oder einem Umzug: siehe
[BETRIEB.md](BETRIEB.md), Abschnitt 3.

## 6. Firmen, Texte und Tablets

1. **Firmen und Benutzer** anlegen. Jede Firma braucht **veröffentlichte Texte** (Datenschutz/Einwilligung), sonst
   lehnt die API Aufträge ab.
2. **Tablet-App installieren:** `ConSign-<version>.apk` aus dem Release auf das Tablet laden und installieren
   („Installation aus unbekannten Quellen“ für den Browser erlauben). Spätere Versionen meldet die App selbst.
3. **Tablet einrichten:** Portal → **Geräte** → **Tablet einrichten** → QR-Code mit der App scannen. Jedes eingerichtete
   Tablet zählt gegen die Lizenz.

## 7. Ihre Software anbinden

Portal → **API-Keys** (Rolle PortalAdmin) → Key mit den nötigen Berechtigungen anlegen (wird nur einmal angezeigt).
Ihre Software legt dann über `https://<API_DOMAIN>/v1` Aufträge an, fragt den Status ab, holt das unterschriebene PDF
und kann Aufträge abbrechen. Die Beschreibung der Schnittstelle (OpenAPI) liefert die API ohne Anmeldung unter
`https://<API_DOMAIN>/openapi/v1.json`; Rückmeldungen gibt es per Abfrage oder Webhook (im Portal am API-Key).

## 8. Update

```bash
cd /opt/consign
VERSION=v4.2.0
curl -fsSL "https://github.com/consign-digital/consign/releases/download/$VERSION/consign-setup-$VERSION.tar.gz" | tar -xz
./scripts/update.sh $VERSION
```

Das Archiv überschreibt nur Programmdateien (Compose, Caddy, Skripte, Vorlagen); `.env` und `secrets/*.env` bleiben
unverändert. `update.sh` sichert vorher die Datenbank, startet zuerst die API und rollt auf die bisherige Version
zurück, wenn sie nicht hochkommt. Lesen Sie vor jedem Update die Release-Notes.
