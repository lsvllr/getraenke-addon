# Getränke-Tracker

Strichliste für den Getränke-Kühlschrank. Erreichbar über den Cloudflare-Tunnel
(z. B. `https://getraenke.vollrath.app`), intern unter `http://<hostname>:8000`.

## Optionen

| Option | Bedeutung |
|---|---|
| `admin_password` | Passwort für den Admin-Bereich, solange dort keines gesetzt wurde. Leer = Standard `admin` (unsicher!). |
| `secret_key` | Schlüssel für Login-Cookies. Leer = wird einmal erzeugt und in `.secret_key` gespeichert. |
| `kiosk_token` | Geheimer Teil der Kindle-Adresse `https://…/kiosk/<kiosk_token>` (mind. 16 Zeichen). Leer = Kiosk aus. |

Der Kindle meldet sich alle 2 Minuten mit `GET /kiosk/<kiosk_token>/ping` (Lebenszeichen).
Wer eingecheckt ist, holt er für seine Kopfzeile von `GET /kiosk/<kiosk_token>/eingecheckt.js`.
USB-Sperre, Kiosk an/aus und die Sperre (`hinweis=1` = gesperrt) holt er etwa jede Minute von `GET /kiosk/<kiosk_token>/steuerung`
und meldet dabei seinen Zustand (`?usb=frei|gesperrt|pin_testen&kiosk=0|1&alarm=<Nummer>&entsperrt=<Nummer>&akku_bis=<Unix-Zeit>`).
Eine neue `entsperrt`-Nummer (PIN am Kindle) entsperrt, eine neue `alarm`-Nummer sperrt; sind beide neu, gilt der Alarm.
Den Eigentums-Hinweis zeigt nur die Kindle-App, die Webseite bleibt normal. Den fertigen Text dafür liefert `GET /kiosk/<kiosk_token>/eigentum` (text/plain, höchstens 6 Zeilen, leer ohne Eintrag).
Nach dem Entsperren ohne Kabel läuft der Kindle auf Akku, bis das Kabel wieder steckt; `akku_bis` setzt er dabei selbst und verlängert es während der Nutzung.
Bis `akku_bis` (höchstens 13 Stunden voraus, leer = kein Akkubetrieb) gibt es keine Ausfallmeldung und keine Sperre durch Ausfall, danach zählt die Ausfallzeit ab diesem Ende.
Schalter, Alarm-Empfänger und Eigentums-Text: Admin → Büro → Reader.

## Daten

Datenbank (`getraenke.db`) und `.secret_key` liegen in
`/addon_configs/<hash>_getraenke` (per Samba-Freigabe `addon_configs`
erreichbar) und sind Teil der Home-Assistant-Backups. Das Add-on wird für
Backups kurz gestoppt (`backup: cold`), damit die SQLite-Datei konsistent ist.

Kein Port wird nach außen veröffentlicht; die echte Client-IP kommt aus dem
Header `cf-connecting-ip` (Cloudflare), Login-Cookies nur über HTTPS.
