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
  am einfachsten; läuft dort schon ein Webserver (Caddy, nginx …), geht es auch – siehe Abschnitt 2.1.
- Zwei DNS-Namen, die auf den Server zeigen (A/AAAA), z. B. `api.ihre-firma.de` (API) und `consign.ihre-firma.de`
  (Portal). Den API-Namen bekommen die Tablets per QR-Code; er sollte sich später nicht mehr ändern.
- Ports 80 und 443 aus dem Internet erreichbar (Let's Encrypt holt die Zertifikate automatisch; bei einem vorhandenen
  Webserver kümmert der sich darum).
- Eine ConSign-Lizenz aus dem LizenzShop **https://shop.consign.digital** (zum Ausprobieren gibt es dort eine
  Demo-Lizenz: 30 Tage, 3 Geräte). **Ohne Lizenz ist ConSign nicht nutzbar.**

## 2. Installieren

```bash
VERSION=v4.1.1          # neueste Version: https://github.com/consign-digital/consign/releases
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
4. fragt den ersten Administrator ab (Benutzername, E-Mail, Firma, Passwort – verdeckt),
5. richtet bei einem vorhandenen Webserver die Weiterleitung ein (Abschnitt 2.1),
6. startet ConSign, prüft `/health` und entfernt die Zugangsdaten des ersten Admins wieder aus `secrets/api.env`.

Am Ende zeigt er die Adresse des Portals; melden Sie sich dort mit dem Admin an und machen Sie mit Abschnitt 3 weiter.

- **Firewall:** Ist `ufw` aktiv, ergänzt der Installer nur 80/443. Ist sie aus, fragt er, ob er sie einschalten soll
  (Standard: nein); dann gibt er alle Ports frei, auf denen gerade Dienste lauschen (z. B. auch einen Mailserver).
- An einer **bestehenden** ConSign-Installation ändert er nichts (Updates: Abschnitt 6).
- **Ohne Rückfragen** (z. B. per Ansible):
  `API_DOMAIN=… PORTAL_DOMAIN=… ACME_EMAIL=… CONSIGN_ADMIN_EMAIL=… CONSIGN_ADMIN_COMPANY=… CONSIGN_ADMIN_PASSWORD=… ./scripts/server-setup.sh --yes`
  (`CONSIGN_START=n` richtet nur ein, ohne zu starten).

**Sichern Sie danach `.env` und `secrets/` verschlüsselt außerhalb des Servers.** Geht `JwtSettings__SecretKey`
verloren, müssen alle Tablets neu eingerichtet werden. Das Portal-Token gilt 365 Tage: Ablaufdatum in den Kalender und
rechtzeitig mit `./scripts/new-service-token.sh` erneuern (Ausgabe als `WebApiConfiguration__token` in
`secrets/portal.env`, dann `docker compose up -d portal`). Optional in `secrets/portal.env`: `SystemMailerSettings__*`
für Mails des Portals (Passwort vergessen).

### 2.1 Server mit vorhandenem Webserver

Sind die Ports 80/443 schon belegt, startet ConSign **keinen** eigenen Caddy; API und Portal lauschen nur lokal
(`127.0.0.1`, ab Port 8086, in `docker-compose.override.yml`), und Ihr Webserver leitet die beiden Domains weiter.

| Webserver | Was der Installer tut |
|---|---|
| **Caddy** (`/etc/caddy/Caddyfile`) | hängt zwei Site-Blöcke an, sichert die Datei vorher (`Caddyfile.bak-consign-…`), prüft mit `caddy validate` und lädt neu. Bei einem Fehler stellt er die Sicherung zurück. Zertifikate holt Caddy selbst. |
| **nginx** | legt `/etc/nginx/sites-available/consign` an (mit WebSockets fürs Portal), prüft mit `nginx -t` und lädt neu; bei einem Fehler entfernt er die Datei wieder. Ist `certbot` installiert, holt er auf Wunsch die Zertifikate (`certbot --nginx`). |
| andere (Apache, Traefik …) | zeigt Ports und eine Vorlage; die Weiterleitung tragen Sie selbst ein (TLS, WebSockets fürs Portal, `/health/details` nicht öffentlich). |

Gibt es schon einen Block für eine der Domains, ändert er nichts und weist darauf hin. `update.sh` berücksichtigt die
Override-Datei automatisch.

### 2.2 Von Hand (ohne Installer)

`.env` aus `.env.example` und `secrets/*.env` aus den Vorlagen anlegen (`chmod 600`), Schlüssel eintragen
(`openssl rand -base64 48` für `JwtSettings__SecretKey`, `openssl rand -base64 32` für `Orders__EncryptionKey`,
`openssl rand -hex 16` / `-hex 8` für `EncryptionSettings__Key` / `__IV`, `./scripts/new-service-token.sh 365` für
`WebApiConfiguration__token`), den ersten Admin als `Database__Bootstrap__AdminUsername`, `…AdminEmail`,
`…CompanyName`, `…AdminPassword` in `secrets/api.env`, dann `./scripts/update.sh $VERSION` und die
`Database__Bootstrap__`-Zeilen wieder entfernen (`docker compose up -d api`).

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

## 4. Firmen, Texte und Tablets

1. **Firmen und Benutzer** anlegen. Jede Firma braucht **veröffentlichte Texte** (Datenschutz/Einwilligung), sonst
   lehnt die API Aufträge ab.
2. **Tablet-App installieren:** `ConSign-<version>.apk` aus dem Release auf das Tablet laden und installieren
   („Installation aus unbekannten Quellen“ für den Browser erlauben). Spätere Versionen meldet die App selbst.
3. **Tablet einrichten:** Portal → **Geräte** → **Tablet einrichten** → QR-Code mit der App scannen. Jedes eingerichtete
   Tablet zählt gegen die Lizenz.

## 5. Ihre Software anbinden

Portal → **API-Keys** (Rolle PortalAdmin) → Key mit den nötigen Berechtigungen anlegen (wird nur einmal angezeigt).
Ihre Software legt dann über `https://<API_DOMAIN>/v1` Aufträge an, fragt den Status ab, holt das unterschriebene PDF
und kann Aufträge abbrechen. Die Beschreibung der Schnittstelle (OpenAPI) liefert die API ohne Anmeldung unter
`https://<API_DOMAIN>/openapi/v1.json`; Rückmeldungen gibt es per Abfrage oder Webhook (im Portal am API-Key).

## 6. Update

```bash
cd /opt/consign
VERSION=v4.2.0
curl -fsSL "https://github.com/consign-digital/consign/releases/download/$VERSION/consign-setup-$VERSION.tar.gz" | tar -xz
./scripts/update.sh $VERSION
```

Das Archiv überschreibt nur Programmdateien (Compose, Caddy, Skripte, Vorlagen); `.env` und `secrets/*.env` bleiben
unverändert. `update.sh` sichert vorher die Datenbank, startet zuerst die API und rollt auf die bisherige Version
zurück, wenn sie nicht hochkommt. Lesen Sie vor jedem Update die Release-Notes.

**Tablets** aktualisieren sich danach selbst: Die App fragt Ihren Server nach seiner Version und bietet genau diese
Version an („Update verfügbar – Jetzt aktualisieren“). Eine neuere App als Ihr Server bekommen die Tablets nie; solange
Sie den Server nicht aktualisieren, bleiben sie auf ihrem Stand.
