# Tre dialoger öppnas uppe till vänster vid dubbel skala

Låg prioritet, kosmetiskt.

## Sammanfattning

"ODEN: välj lösenfras", "ODEN: klart" och "ODEN: lagringen är låst" öppnas i skärmens övre vänstra hörn och täcker skrivbordsikoner. "ODEN: upprepa lösenfrasen" och "ODEN: skapa krypterad lagring" hamnar mitt på skärmen.

## Reproduktion

`karta`-ISO `8426e40` i QEMU (UEFI), 2560 × 1600, med `oden.scale=2` på kärnraden. Alla tre återskapade.

Inte provat: riktig högupplöst skärm. Enkel skala är inte jämförd i detta prov.

## Möjlig orsak (inte undersökt)

De tre är den första dialogen i en session eller visas efter en lång paus. Fönsterhanteraren kan ha placerat dem innan skalningen var klar.
