# Webbgränssnittet visar "Lyssnar" med grön prick när Signal är avstängt

## Sammanfattning

Utan kopplat Signal-konto visar sidhuvudet en grön prick och "Lyssnar", medan loggen säger "Signal är avstängt". Statusen säger att Oden lyssnar på något som inte kan tas emot via Signal.

## Reproduktion

Oden 4.3.0 på ODEN-stickan (`karta`-ISO `8426e40`) i QEMU, utan nätverk och utan Signal-konto.

1. Starta och öppna <http://127.0.0.1:8080>.
2. Sidhuvudet visar grön prick och "Lyssnar".
3. Loggen har raderna `Reload: Signal disabled` och `Signal är avstängt – kör utan signal-cli …`.

## Orsak

`oden/templates/web/dashboard.html` har texten "Lyssnar" hårdkodad, utan villkor på `signal_enabled`. `oden/templates/web/js/dashboard/config.js` sätter också "Lyssnar" fyra sekunder efter omstart av signal-cli, utan att kontrollera läget. Läst i `main` (cfc6b4a, samma som v4.3.0).

## Förslag

Låt statusen spegla Signal-läget, till exempel "Utan Signal" i gult när `signal_enabled` är falskt.

Inte provat: vad som visas med ett länkat konto, eller när signal-cli tappar anslutningen.
