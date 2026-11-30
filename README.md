# ERPNext Hardware Bridge

Kleiner Dienst für Linux und Windows, der Hardware am Arbeitsplatz (Waage,
später Kamera, Scanner, Kartenterminal, Drucker) dem ERPNext-Desk im Browser
über einen lokalen WebSocket bereitstellt.

```
Browser (ERPNext Desk) ──ws://localhost:8735/ws──▶ Bridge ──RS-232/USB──▶ Waage
Frappe-Server ──https (Reverse Proxy)──▶ Bridge :5000/weight   (Übergang)
```

Konzept und Entscheidungen: [docs/KONZEPT.md](docs/KONZEPT.md).

## Stand

| Phase | Inhalt | Stand |
|---|---|---|
| 0 | Dienst, Konfiguration, Oberfläche, WS-API dual-stack, Origin-/Host-/CSRF-Schutz | fertig |
| 1 | Waage PCE-PB (Live-Gewicht, Lesen, Tara), `/weight` im Flask-Format, Browser-Client | fertig |
| 2 | Kamera (libgphoto2, nur Linux): Fotos und Live-Bild als Binärframes, `/shot`, `/health`, `/reset` im Flask-Format, Simulator mit Testbild | gebaut; libgphoto2-Anbindung gegen die echte Bibliothek ohne Kamera geprüft, Ablauf mit dem Simulator bis in die Photo Station; an keiner echten Kamera getestet |
| 3 | Serieller Scanner | offen |
| 3 | Zahlungsterminal: feste WebSocket-Weiterleitung `ws://127.0.0.1:<port>` → Terminal im LAN | gebaut; gegen ein nachgebautes Terminal mit der echten TIM-Bibliothek aus der Kasse getestet, an keinem echten Terminal |
| 4 | RFID-Reader metratec DeskID UHF v2 (AT-Protokoll): Tags im Feld live, NFC-Adresse auf Dual-Frequenz-Tags (EM4425) schreiben und zurücklesen, Speicherauszug zum Einrichten | gebaut; gegen einen nachgebauten Reader getestet (Unit-Tests und PTY-Simulator), an keinem echten Reader |
| 4 | Druckmodul: Labels roh (ZPL) und PDFs über IPP/IPPS auf Drucker der Station, Standarddrucker für den Schnelldruck im Desk | gebaut; Netzwerkdrucker, Gerätedatei und IPP gegen Attrappen getestet, IPP-Abfrage gegen einen echten CUPS-Server; PDF über eine CUPS-Warteschlange mit Treiber (`system`, `accept: pdf`) gegen echtes CUPS mit PCL-Treiber getestet; Rohdruck über CUPS/Windows-Spooler nur kompiliert, an keinem echten Drucker gedruckt |

## Schnellstart

Fertige Binaries liegen unter **Releases** im GitHub-Repo
(`erpnext-hardware-bridge-<version>-linux-arm64`, `…-windows-amd64.exe` usw.).
Ein neues Release entsteht automatisch mit jedem Tag:

```sh
git tag -a v0.2.0 -m "…" && git push origin v0.2.0
```

Selbst bauen geht auch:

```sh
scripts/build.sh                                   # Binaries nach dist/
sudo scripts/install-linux.sh dist/erpnext-hardware-bridge-<version>-linux-arm64
```

Danach auf **demselben Rechner** `http://localhost:8735/` öffnen und unter
»Konfiguration« einrichten: erlaubte Origins (z.B. `https://erp.holzschuhe.at`),
Waage hinzufügen, Port wählen, speichern, »Testen«. Änderungen wirken sofort,
ohne Neustart (außer beim Port der WS-API).

Linux: Das Skript legt das Programm nach `/opt/erpnext-hardware-bridge/`
(gehört dem Dienstbenutzer, damit Updates aus der Oberfläche gehen).

Windows: Binary nach `C:\Program Files\ERPNextHardwareBridge\` kopieren und
in einer Administrator-Konsole `erpnext-hardware-bridge.exe -service install`
und `-service start` ausführen. Konfiguration liegt unter
`%ProgramData%\ERPNextHardwareBridge\bridge.yaml`.

Ohne Dienst zum Ausprobieren:

```sh
go run ./cmd/bridge -config ./bridge.yaml
```

## Updates

In der Oberfläche unter **Status → Version & Update**: »Auf Updates prüfen«
zeigt die neueste Version, »installieren« lädt sie, prüft die Signatur und
startet den Dienst neu. Die vorige Version bleibt als `….old` neben dem
Programm und lässt sich mit einem Knopf wiederherstellen. Einmal täglich
fragt die Bridge von selbst nach (abschaltbar), installiert aber nie
ungefragt.

Releases sind mit Ed25519 signiert. Der private Schlüssel liegt als
GitHub-Secret `RELEASE_SIGNING_KEY` im Repo, der öffentliche in
`internal/update/pubkey.go`. Ohne das Secret schlägt der Release-Lauf fehl.
Einzelheiten in [docs/KONZEPT.md](docs/KONZEPT.md), Abschnitt 18.

## Konfiguration

`bridge.yaml` wird von der Oberfläche geschrieben (atomar, vorherige Fassung
als `.bak`). Von Hand geht auch, Kommentare überleben das nächste Speichern
aus der Oberfläche aber nicht.

```yaml
station: parcel-station-1
listen_port: 8735                 # bindet immer 127.0.0.1 und ::1
allowed_origins:
  - https://erp.holzschuhe.at
devices:
  - id: waage
    kind: scale
    driver: pce_pb
    port: /dev/waage              # oder COM5, oder:
    # port: {match: {vid: "067b", pid: "2303", serial: "…"}}
    baud: 9600
    poll_ms: 250                  # Takt, solange jemand zusieht; sonst alle 5 s
    stable_samples: 4             # so viele Werte innerhalb der Toleranz = stabil
    stable_tolerance_kg: 0.005
  - id: labeldrucker
    kind: printer
    driver: raw_tcp               # Netzwerkdrucker; oder raw_file / system
    address: 192.168.1.60:9100
    # port: /dev/usb/lp0          # raw_file: Gerätedatei
    # queue: Zebra_ZD421          # system: Drucker des Betriebssystems, roh
                                  #   (Linux/macOS: accept: pdf druckt PDF durch den Treiber)
  - id: bon
    kind: printer
    driver: raw_tcp               # Bondrucker im Netz
    address: 192.168.1.70:9100
    accept: escpos                # Rohdaten sind ESC/POS (Vorgabe: zpl)
  - id: buero
    kind: printer
    driver: ipp                   # IPP/IPPS-Drucker oder CUPS-Server
    uri: ipps://drucker.lan/ipp/print
    insecure_tls: true            # selbstsigniertes Zertifikat des Druckers
    accept: pdf                   # nur PDF (leer = was der Drucker meldet)
    default: true                 # Standarddrucker dieses Arbeitsplatzes
    # media: iso_a4_210x297mm     # optional
    # print_scaling: fit          # optional
    # sides: two-sided-long-edge  # optional, doppelseitig (nur PDF)
  - id: terminal
    kind: terminal
    driver: ws_forward            # Zahlungsterminal (Worldline, SIXml)
    address: 192.168.1.50:80      # Terminal im LAN, spricht nur ws://
    local_port: 8736              # Kasse: Terminal-IP 127.0.0.1, Port 8736
http_compat:
  enabled: true
  listen: ":5000"                 # IPv4 und IPv6
  basic_auth: {user: …, password: …}   # leer = Reverse Proxy authentifiziert
  legacy_upstream: http://127.0.0.1:5001  # alles außer /weight, z.B. Flask für /shot
```

## Kamera an der Photo Station (Raspberry Pi)

Die Bridge spricht die Kamera selbst über libgphoto2 an (zur Laufzeit geladen,
kein cgo; Paket `libgphoto2-6` bzw. `libgphoto2-6t64`). Die Flask-App muss
dafür **aus** sein: eine Kamera kann nur ein Programm gleichzeitig öffnen.

1. Flask stoppen und deaktivieren.
2. Bridge installieren (`linux-arm64` für 64-Bit-Raspberry-Pi-OS, `linux-arm`
   für 32 Bit), udev-Regel aus `deploy/udev/` übernehmen (Zeile mit
   `ID_GPHOTO2`), damit der Dienstbenutzer die Kamera öffnen darf.
3. In der Oberfläche „+ Kamera“ (Treiber `gphoto2`), speichern, »Testen«:
   zeigt Modell, Akku, die Bildqualitäten der Kamera und ein Live-Bild.
   Bildqualität auf eine JPEG-Stufe stellen (z.B. „Small Fine JPEG“).
4. `allowed_origins` muss die ERPNext-Adresse enthalten. Chromium fragt beim
   ersten Zugriff der Seite auf `localhost` einmal nach („Geräte im lokalen
   Netzwerk“) – zulassen.
5. Soll der alte Serverweg (`capture_item_photo_server`) als Ausweg bleiben:
   `http_compat` mit `listen: ":5000"` aktivieren; die Bridge beantwortet
   `/shot`, `/health` und `/reset` dann selbst.

## Lagerlift Kardex (Megamat, C3000)

Kardex-Remstar-Lift mit C3000-Steuerung über die HOST-CGI-Schnittstelle
(HTTP auf Port 81 der Steuerung, Handbuch „HOST CGI Interface“ 1.14.2). Das
Desk fordert einen Träger an und bekommt die Antwort, sobald er in der
Bedienöffnung steht:

```js
const r = await hw.fetchTray(21);   // {tray: 21, arrived: true, ms: 8400}
```

Voraussetzungen am Lift: Parameter 400.1 „UDP for Host“ = OFF (Werkseinstellung)
und der Lift im Host-Menü. Die Steuerung verträgt nur einen Host gleichzeitig.

```yaml
- id: megamat
  kind: lift
  driver: kardex_c3000    # oder simulator (nachgebaute C3000, 24 Träger)
  address: 192.168.1.100  # Port 81, wenn weggelassen
  host_id: 1              # Bedienöffnung (HI)
  drive_timeout_s: 120
```

In der Oberfläche zeigt »Testen« Maschinentyp, Trägerzahl, den Träger in
der Öffnung und unter „Rohwerte der Steuerung“ die gelesenen Werte; „Träger
holen“ fährt einen Träger zum Ausprobieren an.

Logs (Tab „Log“ bzw. `bridge.log` neben der Konfiguration): Auf Stufe `info`
stehen Verbinden/Abbrechen, jede Anforderung, Annahme oder Ablehnung von
DriveTray mit Code, jede Änderung der Öffnung während der Fahrt, Ankunft mit
Dauer, Fehlschläge mit dem letzten Stand, Host-Menü und Meldungen am Lift.
Für die Inbetriebnahme `log_level: debug`: dann steht zusätzlich jede
CGI-Anfrage samt Antwort der Steuerung im Log.

## Stream Deck (Photo Station)

Elgato Stream Deck MK.2 oder Original V2 (15 Tasten), bisher nur unter Linux
(hidraw, ohne libusb/cgo). Die Belegung steht fest in `bridge.yaml`; die
Bridge zeichnet die Tasten (Farbe + Beschriftung) und meldet jeden Druck als
`streamdeck.key` mit der Aktion an die Seiten, die `streamdeck` abonniert
haben. Hört keine Seite zu, sind die Tasten grau.

1. udev-Regel aus `deploy/udev/` übernehmen (Zeile mit `0fd9`), Stream Deck
   neu einstecken.
2. In der Oberfläche „+ Stream Deck“, Vorlage „Photo Station“ wählen oder
   Tasten selbst belegen, speichern.
3. »Testen« zeigt am Gerät kurz die Tastennummern und in der Oberfläche eine
   Vorschau; ein Klick auf eine Taste der Vorschau löst sie aus.

```yaml
- id: streamdeck
  kind: streamdeck
  driver: elgato          # oder simulator (ohne Gerät, Tasten nur in der Vorschau)
  brightness: 70
  keys:
    - {key: 0, label: "Auslösen", action: photo.shoot, color: "#2e7d32"}
    - {key: 1, label: "Speichern", action: photo.save, color: "#1565c0"}
```

Aktionen, die die Photo Station kennt: `photo.shoot`, `photo.save`,
`photo.retake`, `photo.focus` (wie Leertaste, Enter, Esc, F).

## Umstieg von der Flask-App (Linux-Box)

1. In `app.py` die letzte Zeile auf `app.run(host="127.0.0.1", port=5001)`
   ändern und Flask neu starten. Die Kamera läuft dort unverändert weiter.
2. Bridge installieren, `http_compat` aktivieren mit `listen: ":5000"` und
   `legacy_upstream: http://127.0.0.1:5001`. Der Reverse Proxy bleibt, wie er ist.
3. Prüfen: `curl -u … https://cameraserver.holzschuhe.at/weight` liefert
   dasselbe JSON wie vorher, `/health` kommt weiter von Flask.

Die Flask-Route `/weight` wird danach nie mehr aufgerufen; Flask öffnet die
Waage nur bei diesem Aufruf, es gibt also keinen Portkonflikt.

**Live-Gewicht braucht die Bridge an dem PC, an dem der Browser läuft.**
Hängt die Waage an einer eigenen Linux-Box und die Parcel Station läuft auf
einem anderen PC, liefert die Box weiter `/weight` für den Server, aber der
Browser erreicht sie nicht über `localhost`. Für das Live-Gewicht die Waage
an den Parcel-Station-PC hängen und dort die Bridge installieren.

## WebSocket-Protokoll (Kurzfassung)

```jsonc
→ {"id":1,"type":"req","method":"hello","params":{"client":"parcel_station","protocol":1}}
← {"id":1,"type":"res","ok":true,"result":{"version":"…","station":"…","devices":[…]}}
→ {"id":2,"type":"req","method":"scale.subscribe"}            // ohne device: erste Waage
← {"type":"event","event":"scale.weight","device":"waage","data":{"kg":1.56,"raw":"+  1.56kg","stable":true,"unit":"kg","ts":"…"}}
← {"type":"event","event":"device.state","device":"waage","data":{"kind":"scale","state":"offline","message":"…"}}
```

Methoden: `hello`, `devices.list`, `bridge.info`, `scale.subscribe`,
`scale.unsubscribe`, `scale.read`, `scale.tare`, `printer.print`,
`printer.test`, `rfid.subscribe`, `rfid.unsubscribe`, `rfid.inventory`,
`rfid.read`, `rfid.read_tid`, `rfid.write_uri`, `streamdeck.subscribe`,
`streamdeck.unsubscribe`, `streamdeck.press` (Event `streamdeck.key`). Fehlercodes: `device_missing`, `scale_offline`, `timeout`,
`bad_response`, `busy`, `unauthorized`, `protocol_mismatch`,
`unknown_method`, `unsupported_format`, `print_failed`, `too_large`,
`bad_request`, `unexpected`, `rfid_offline`, `no_tag`, `multiple_tags`,
`no_tid`, `tag_changed`, `write_failed`, `read_failed`, `verify_failed`,
`reader_error`, `wrong_reader`, `streamdeck_offline`.

### RFID

```
→ {"id":4,"type":"req","method":"rfid.subscribe"}
← {"type":"event","event":"rfid.tags","device":"rfid","data":{"tags":[{"epc":"3034…","tid":"E280…","rssi":-51}],"ts":"…"}}
→ {"id":5,"type":"req","method":"rfid.write_uri","params":{"uri":"https://holzschuhe.at/u/{tid}","offset":0}}
← {"id":5,"type":"res","ok":true,"result":{"tid":"E280…","uri":"https://holzschuhe.at/u/E280…","bytes":52,"verified":true,"read_only":true,…}}
```

`rfid.tags` kommt nur bei Änderungen (Tag aufgelegt/weggenommen).
`read_tid` verlangt genau einen Tag und liefert seine volle TID (12 Byte, bei
Bedarf nachgelesen), ohne zu schreiben.
`write_uri` verlangt genau einen Tag mit lesbarer TID, ersetzt `{tid}`,
schreibt einen NFC-Type-5-Inhalt (Capability Container + URI-Record) ab
`offset` in den UHF-Nutzerspeicher und liest zur Kontrolle zurück.
`read_only` (Vorgabe true) kennzeichnet den Tag für Handys als
schreibgeschützt; eine Hardware-Sperre ist das nicht. `expect_tid` bricht ab,
wenn ein anderer Tag aufliegt. `rfid.read` (auch »Testen« in der Oberfläche)
liefert die Tags und bei genau einem die ersten 64 Byte Nutzerspeicher samt
gefundener Adresse und deren Offset.

### Drucken

```
→ {"id":3,"type":"req","method":"printer.print","params":{"device":"labeldrucker","format":"zpl","title":"SHIPMENT-00150","data":"<base64>"}}
← {"id":3,"type":"res","ok":true,"result":{"device":"labeldrucker","bytes":22759,"title":"SHIPMENT-00150"}}
```

Die Bridge reicht die Daten unverändert an den Drucker weiter; sie rendert
nichts und wandelt nichts um. Der Drucker muss das Format selbst verstehen:
ZPL die Rohdrucker, PDF ein IPP-Drucker, der `application/pdf` meldet. Was
ein Drucker nicht annimmt, lehnt die Bridge mit `unsupported_format` ab.
Jeder Drucker nennt in der Geräteliste seine `formats`.

Ohne `device` nimmt die Bridge den Standarddrucker des Arbeitsplatzes für
dieses Format (`default: true`), sonst den ersten passenden – so druckt der
Schnelldruck im Desk ein PDF, ohne einen Drucker zu kennen:

```
→ {"id":4,"type":"req","method":"printer.print","params":{"format":"pdf","title":"SAL-ORD-2026-01224","data":"<base64>"}}
```

Hintergrund in [docs/KONZEPT.md](docs/KONZEPT.md), Abschnitte 16 und 17.

Hinweis zu Chrome: Der Zugriff einer https-Seite auf `localhost` braucht die
Freigabe »Geräte im lokalen Netzwerk« (einmalige Abfrage des Browsers oder
Richtlinie `LocalNetworkAccessAllowedForUrls`). Ohne sie meldet das Desk
»keine Bridge«.

Im Browser nicht selbst implementieren, sondern [client/hwbridge.js](client/hwbridge.js)
verwenden (wird in die Apps kopiert).

## Sicherheit

- WS-API, Oberfläche und JSON-API binden nur Loopback (127.0.0.1 und ::1).
- WebSocket nur von `allowed_origins`, exakt verglichen.
- Host-Header muss `localhost`/`127.0.0.1`/`[::1]` sein (Schutz vor DNS-Rebinding).
- Schreibende API-Aufrufe brauchen das CSRF-Token der Oberfläche und
  `Sec-Fetch-Site: same-origin`.
- `bridge.yaml` wird mit Rechten 0600 geschrieben (enthält Passwörter).
- Einziger Listener im Netz ist die HTTP-Kompat-Route; sie kennt nur
  `/weight` und die Weiterleitung an den Legacy-Upstream.

## Entwicklung

```sh
go test ./...
python3 testdata/fake_pce_scale.py /tmp/waage     # simulierte Waage an einem PTY
python3 testdata/fake_deskid_uhf.py /tmp/rfid      # simulierter RFID-Reader an einem PTY
go run ./cmd/bridge -config ./bridge.yaml -log-file -
```

Unterstützte Ziele: Linux amd64/arm64/armv7 und Windows amd64, alle ohne cgo.
macOS wird nicht gebaut (die Port-Erkennung der Seriell-Bibliothek braucht
dort cgo).
