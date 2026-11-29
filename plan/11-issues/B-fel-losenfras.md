# Fel lösenfras vid start: frågan är på engelska och Enter gör inget

## Sammanfattning

Efter fel lösenfras visar startskärmen `There was an error decrypting /dev/sda3 ... Retry? [Y/n]` och en snurrande ring. `[Y/n]` brukar betyda att Enter väljer Y, men Enter gör ingenting. Det ser ut som att datorn har hängt sig.

## Reproduktion

`karta`-ISO `8426e40` i QEMU (UEFI), med skapad krypterad lagring.

1. Starta och skriv fel lösenfras.
2. Tryck Enter två gånger: frågan står kvar efter cirka 40 sekunders väntan.
3. Tryck Y: lösenfrasfältet kommer tillbaka.
4. Skriv fel igen och tryck N: systemet startar utan lagring och visar "ODEN: lagringen är låst".

## Orsak

`open_luks_device` i live-boot (`/usr/lib/live/boot/9990-misc-helpers.sh`) väntar med `plymouth watch-keystroke --keys="YNyn"`. Enter finns inte med bland tangenterna.

## Förslag

- Nu: beskriv i `docs/FELSOKNING.md` och `site/kom-igang.html` att man trycker **Y** för att försöka igen.
- Senare: svensk text och Enter som Y. Det kräver en ändring eller hook i initramfs.
