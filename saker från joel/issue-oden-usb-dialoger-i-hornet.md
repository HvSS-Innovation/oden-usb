# Issue-utkast → HvSS-Innovation/oden-usb

**Status: UTKAST 2026-11-27, inte inskickad.** Låg prioritet, kosmetiskt.

---

**Titel:** Tre zenity-dialoger öppnas i övre vänstra hörnet i stället för mitt på skärmen

## Sammanfattning

Dialogerna "ODEN: välj lösenfras", "ODEN: klart" och "ODEN: lagringen är
låst" hamnar med sitt övre vänstra hörn i skärmens övre vänstra hörn och
täcker skrivbordsikonerna. Dialogerna däremellan ("ODEN: upprepa
lösenfrasen", "ODEN: skapa krypterad lagring") hamnar mitt på skärmen.

## Reproduktion

`oden-karta-4bcf96a.iso` i QEMU (UEFI), 2560 × 1600, startad med
`oden.scale=2`, 2026-11-26.

I en första start i enkel skala (samma upplösning, utan parametern) hamnade
"ODEN: välj lösenfras" mitt på skärmen. Felet är alltså bara sett i dubbel
skala. Jag har inte provat på en riktig högupplöst skärm.

## Gissning

De tre dialogerna är de som visas först i en session, eller efter en lång
paus. Fönsterhanteraren kan ha placerat dem innan skalningen var klar. Jag
har inte undersökt det.
