# BattleKart-Gutscheine Sina & Michael

## Inhalt
- `sina/index.html` – liebevolle Seite (Blau/Weiß, Herz)
- `michael/index.html` – freche Seite (Schwarz/Gelb, Blitz)
- `termin.ics` – Kalendertermin 13.03.2027 (ganztägig, Erinnerung am Vorabend 18 Uhr)
- `index.html` – leere Startseite, verrät nichts

## Veröffentlichen (GitHub Pages)
1. Neues öffentliches Repo anlegen, z. B. `bk`.
2. Alle Dateien hochladen (Struktur beibehalten).
3. Settings → Pages → Source: „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
4. Nach 1–2 Minuten erreichbar:
   - `https://<user>.github.io/bk/sina/`
   - `https://<user>.github.io/bk/michael/`

## NFC-Tag beschreiben (NFC Tools)
Write → Add a record → URL/URI → Link der jeweiligen Seite → Write.
Tag nicht sperren, dann bleibt der Link änderbar.

## Uhrzeit nachtragen
- In beiden `index.html`: `TARGET` auf z. B. `2027-03-13T15:00:00+01:00` setzen.
- In `termin.ics` die beiden DATE-Zeilen ersetzen durch z. B.
  `DTSTART;TZID=Europe/Berlin:20270313T150000`
  `DTEND;TZID=Europe/Berlin:20270313T170000`
  und `TRIGGER:-PT6H` auf `TRIGGER:-P1D` ändern (Erinnerung einen Tag vorher).
