# Issue-utkast → NicklasAndersson/oden

**Status: UTKAST 2026-11-27, inte inskickad.**

Bild att bifoga:
`C:\0-dropbox\Dropbox\1oels dokument\Antigravity\claude-video-editing\oden-usb-kom-igang\assets\skarm\17a-oden-signal-flik.webp`

---

**Titel:** Webbgränssnittet visar "Lyssnar" med grön prick när Signal är avstängt

## Sammanfattning

Utan kopplat Signal-konto visar sidhuvudet en grön prick och "Lyssnar".
Samtidigt står det på fliken Signal: "Oden körs utan Signal. Koppla ett
konto under Signal → Konton." Statusen säger alltså att Oden lyssnar när
inget kan tas emot.

## Reproduktion

Oden 4.3.0 på ODEN-stickan (`oden-karta-4bcf96a.iso`), 2026-11-26, direkt
efter första start och utan något Signal-konto.

1. Öppna <http://127.0.0.1:8080>.
2. Sidhuvudet visar grön prick och "Lyssnar".
3. Fliken Signal visar "Oden körs utan Signal", och loggen har raden
   `Reload: Signal disabled`.

## Konsekvens

En operatör som ser grön prick drar slutsatsen att mottagningen fungerar.
Dokumentation och instruktionsfilm kan inte använda pricken som kvitto på
att länkningen lyckades.

## Förslag

Låt statusen spegla Signal-läget, till exempel "Utan Signal" i gult när
inget konto är kopplat, och "Lyssnar" först när signal-cli är anslutet.
Jag har inte läst hur statusen sätts i koden, och jag har inte sett vad den
visar när ett konto väl är länkat.
