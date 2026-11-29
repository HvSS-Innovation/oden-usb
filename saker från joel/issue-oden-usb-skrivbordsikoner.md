# Issue-utkast → HvSS-Innovation/oden-usb

**Status: UTKAST 2026-11-27, inte inskickad.**

Bild att bifoga:
`C:\0-dropbox\Dropbox\1oels dokument\Antigravity\claude-video-editing\oden-usb-kom-igang\assets\skarm\24-otillforlitlig-programstartare.webp`

---

**Titel:** Skrivbordsikonerna ger "Otillförlitlig programstartare" vid första dubbelklicket

## Sammanfattning

Första gången man dubbelklickar på en ODEN-ikon på skrivbordet visar XFCE
varningen "Otillförlitlig programstartare" med valen *Starta i alla fall*,
*Makera som Säker och starta* och *Avbryt*. En ny användare som ska öppna
ODEN Wifi möter alltså en varning om att programmet kan vara osäkert.
Sajten och användarguiden nämner den inte.

## Reproduktion

`oden-karta-4bcf96a.iso`, körd som USB-sticka i QEMU (UEFI), 2026-11-26.

1. Starta, välj lösenfras, låt lagringen skapas, starta om och lås upp.
2. Dubbelklicka på *ODEN Admin* eller *Nödradering*.
3. Varningen visas: `Skrivbordsfilen "oden-admin.desktop" är en osäker plats
   och inte markerad som säker.`

Väljer man *Makera som Säker och starta* kommer varningen inte tillbaka för
den ikonen. Provat med ODEN Admin och Nödradering. De andra ikonerna är inte
provade men kopieras på samma sätt.

## Trolig orsak

`build/overlay/etc/X11/Xsession.d/78oden-desktop` kopierar genvägarna från
`/etc/skel/Desktop` till `~/Desktop` men märker dem inte som betrodda.
xfdesktop kräver att filen är körbar och att `metadata::xfce-exe-checksum`
stämmer med filens SHA-256.

## Förslag

Sätt märkningen i samma skript, efter kopieringen. Inte provat:

```sh
chmod +x "$HOME/Desktop/$n"
gio set -t string "$HOME/Desktop/$n" metadata::xfce-exe-checksum \
  "$(sha256sum "$HOME/Desktop/$n" | cut -d' ' -f1)"
```

`gio` behöver en D-Bus-session. Skriptet körs som `78`, efter dbus, så det
bör finnas en. Går det inte att lösa i bygget bör varningen åtminstone stå
på sidan Kom igång.
