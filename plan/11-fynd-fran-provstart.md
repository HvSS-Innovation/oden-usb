# 11 – Fynd från provstart 2026-11-26 och instruktionsfilmer

Underlaget är nio filmer och fyra issue-utkast, lokalt i `saker från joel/` (checkas inte in).
Utkasten kan ha fel. **Inget postas eller rättas innan det är verifierat.**

Provet gjordes på `oden-karta-4bcf96a.iso` i QEMU. Aktuell ISO är `8426e40`.
Macen används inte för ISO-bygge: här görs kodläsning, provkörning görs på byggmaskinen.

## Steg 1 – Ordna filmerna

Döp om efter titeln i första bildrutan. Kontrollera med md5 att innehållet är oförändrat.

| Nytt namn | `signal-2026-11-27-…mp4` |
|---|---|
| `1-konceptet` | `09-30-34-488_002` |
| `2-brann-stickan` | `09-30-34-488_003` |
| `3-forsta-start` | `09-30-34-488_004` |
| `4-signal-och-tak` | `09-30-34-488_005` |
| `5-skota-stickan` | `09-30-34-488_006` |
| `6-forsta-stegen-i-oden` | `09-30-34-488` |
| `7-genomfor-analys` | `12-10-29-312` |
| `8-larm-och-granskning` | `12-10-29-312_002` |
| `9-skriv-en-7s-rapport` | `15-32-43-276` |

Konceptet har ingen rubrik i bild och är identifierad på innehållet.

## Steg 2 – Verifiera, sedan issues

Per fynd: läs koden → prova om det går → posta bara det som håller, med det som faktiskt är
verifierat. "Sett i provet, inte återskapat" skrivs ut. UTKAST-rader och lokala sökvägar tas bort.

| # | Fynd | Kodläsning (här) | Prov (byggmaskin) | Repo |
|---|---|---|---|---|
| A | Grön prick "Lyssnar" fast Signal är av (Oden 4.3.0) | Hur statusen sätts i `oden`; vilken version som ligger i ISO:n | Starta utan konto | `NicklasAndersson/oden` |
| B | Fel lösenfras: `Retry? [Y/n]` på engelska, Enter gör inget | Var frågan kommer ifrån i live-boot och hur den läser tangenten | Fel lösenfras, tryck Enter | `HvSS-Innovation/oden-usb` |
| C | Skrivbordsikon ger "Otillförlitlig programstartare" | `78oden-desktop` kopierar utan att sätta `metadata::xfce-exe-checksum`; bekräfta att xfdesktop kräver den | Ny sticka, dubbelklicka ODEN Admin | `HvSS-Innovation/oden-usb` |
| D | Tre dialoger hamnar uppe till vänster vid `oden.scale=2` | Ordningen mellan skalning och dialoger | Kan bara avgöras i prov, helst på riktig högupplöst skärm | `HvSS-Innovation/oden-usb` |

Utan utkast, noteras bara: Firefox visar "Restore Session" efter att stickan dragits ur under gång.

## Steg 3 – Småfixar (bara det som verifierats i steg 2)

- **B:** beskriv i `docs/FELSOKNING.md` och `site/kom-igang.html` att man trycker **Y** för att
  försöka igen. Svensk text i initramfs görs inte nu.
- **C:** i `build/overlay/etc/X11/Xsession.d/78oden-desktop`, efter kopieringen:
  `gio set -t string "$HOME/Desktop/$n" metadata::xfce-exe-checksum "$(sha256sum …)"`.
  Obs: skriptet hoppar över redan erbjudna genvägar, så befintliga stickor får inte fixen
  (nya stickor räcker, stickor uppdateras inte). Klar först när den provats i en byggd ISO.
- **D:** ingen fix förrän felet är återskapat.

## Senare, inte i denna omgång

- **7srapport.com:** provet såg kartbilder hämtas från `tile.opentopomap.org` redan vid
  sidladdning, medan sidfoten säger "Ingen data skickas eller lagras utanför din enhet".
  Verifiera med nätverksfliken innan sidfot eller kod ändras.
- Se filmerna i uppspelning. Ingen har gjort det.
