# Issue-utkast → HvSS-Innovation/oden-usb

**Status: UTKAST 2026-11-27, inte inskickad.**

Bild att bifoga:
`C:\0-dropbox\Dropbox\1oels dokument\Antigravity\claude-video-editing\oden-usb-kom-igang\assets\skarm\16a-fel-losenfras-retry.webp`

---

**Titel:** Fel lösenfras vid start: frågan är på engelska och Enter fungerar inte

## Sammanfattning

Skriver man fel lösenfras i startskärmen visas

```text
There was an error decrypting /dev/sda3 ... Retry? [Y/n]
```

`[Y/n]` brukar betyda att Enter väljer Y. Här händer ingenting vid Enter.
Bara tangenterna Y och N tas emot, utan Enter efteråt. Den som trycker Enter
ser en snurrande ring och inget mer, och det ser ut som om datorn har hängt
sig.

## Reproduktion

`oden-karta-4bcf96a.iso` i QEMU (UEFI), 2026-11-26, med färdig krypterad
lagring.

1. Starta och skriv en felaktig lösenfras.
2. Frågan ovan visas. Tryck Enter: inget händer, hur länge man än väntar.
3. Tryck Y: lösenfrasfältet kommer tillbaka.
4. Tryck i stället N: systemet startar utan lagring, och skrivbordsdialogen
   "ODEN: lagringen är låst" visas.

## Konsekvens

Sajtens felsökning beskriver bara skrivbordsdialogen, som man når först
efter N. Den vanliga vägen, att försöka igen direkt, finns inte beskriven,
och den som gör det mest naturliga (Enter) fastnar.

## Förslag

- Kortast: skriv i Kom igång och i felsökningstabellen att man trycker Y
  för att försöka igen.
- Bättre: byt texten till svenska och låt Enter betyda Y. Frågan kommer ur
  live-boot, så det kräver en ändring eller en hook i initramfs. Jag har
  inte läst var i live-boot den ligger.
