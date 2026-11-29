# Skrivbordsikonerna ger "Otillförlitlig programstartare" vid första dubbelklicket

## Sammanfattning

Första dubbelklicket på en ODEN-ikon visar XFCE-varningen "Otillförlitlig programstartare". En ny användare möts av en varning om att programmet kan vara osäkert.

## Reproduktion

`karta`-ISO `8426e40` i QEMU (UEFI), efter första start och upplåsning.

1. Dubbelklicka på *ODEN Admin* på skrivbordet.
2. Varningen visas: `Skrivbordsfilen "oden-admin.desktop" är en osäker plats och inte markerad som säker.`

Provat med ODEN Admin. Övriga ikoner kopieras på samma sätt men är inte provade här.

## Orsak

`build/overlay/etc/X11/Xsession.d/78oden-desktop` kopierar genvägarna till `~/Desktop` utan att sätta `metadata::xfce-exe-checksum`. Filen är redan körbar.

## Förslag

`gio` **finns inte på stickan** (`libglib2.0-bin` ingår inte), så `gio set` fungerar inte. `python3-gi` och `gvfs` finns. Detta provades i en körande session, och ODEN Admin startade sedan utan varning:

```sh
python3 -c 'import sys,hashlib; from gi.repository import Gio; p=sys.argv[1]; Gio.File.new_for_path(p).set_attribute_string("metadata::xfce-exe-checksum", hashlib.sha256(open(p,"rb").read()).hexdigest(), Gio.FileQueryInfoFlags.NONE, None)' "$HOME/Desktop/$n"
```

Inte provat: att köra det från `78oden-desktop` under inloggningen (metadata kräver D-Bus och gvfs). Behöver provas i en byggd ISO. Skriptet hoppar över redan erbjudna genvägar, så befintliga stickor får inte rättningen.
