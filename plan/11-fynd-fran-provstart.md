# 11 – Fynd från provstart 2026-11-26 och instruktionsfilmer

Underlaget är nio filmer och fyra issue-utkast, i `saker från joel/`.
Utkasten kan ha fel. **Inget postas eller rättas innan det är verifierat.**

Provet gjordes på `oden-karta-4bcf96a.iso` i QEMU. Aktuell ISO är `8426e40`.
Macen används inte för ISO-bygge: här görs kodläsning, provkörning görs på byggmaskinen.

## Steg 1 – Ordna filmerna (klart)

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

### Resultat steg 2 (2026-11-29)

A–D återskapade i QEMU med `karta` `8426e40`. Postade som [oden#308](https://github.com/NicklasAndersson/oden/issues/308) (A) och oden-usb [#1](https://github.com/HvSS-Innovation/oden-usb/issues/1) (B), [#2](https://github.com/HvSS-Innovation/oden-usb/issues/2) (C), [#3](https://github.com/HvSS-Innovation/oden-usb/issues/3) (D); texterna finns i `11-issues/`.
**Rättelse till C:** `gio` finns inte på stickan. Python med `gi.repository.Gio` fungerade i en
körande session; det ersätter `gio set` i steg 3.

## Steg 3 – Småfixar (bara det som verifierats i steg 2)

- **B:** beskriv i `docs/FELSOKNING.md` och `site/kom-igang.html` att man trycker **Y** för att
  försöka igen. Svensk text i initramfs görs inte nu.
- **C:** i `build/overlay/etc/X11/Xsession.d/78oden-desktop`, efter kopieringen:
  `gio set -t string "$HOME/Desktop/$n" metadata::xfce-exe-checksum "$(sha256sum …)"`.
  Obs: skriptet hoppar över redan erbjudna genvägar, så befintliga stickor får inte fixen
  (nya stickor räcker, stickor uppdateras inte). Klar först när den provats i en byggd ISO.
- **D:** ingen fix förrän felet är återskapat.

**Tillägg D (2026-11-30):** orsaken är xfwm4:s `placement_ratio` (förval 20): fönster som tar minst
så många procent av skärmytan läggs i första lediga hörn i stället för mitt på. Dubbel skala gör
dialogerna fyra gånger större i yta. Rättat med `placement_ratio=50` i
`build/overlay/etc/xdg/xfce4/xfconf/xfce-perchannel-xml/xfwm4.xml`. Provat i lokalt byggd `minimal`
i QEMU (2560 × 1600, `oden.scale=2`): "välj lösenfras", "klart" och "lagringen är låst" centreras.
Inte publicerat; inte provat på fysisk högupplöst skärm.

## Steg 4 – Placera filmerna på webbplatsen (förslag)

Principen: varje film får **en** plats, vid den text där tittaren står när hen behöver den.
Film 1 ligger redan på förstasidan och förblir den enda filmen där.

| Film | Längd | Sida | Plats |
|---|---|---|---|
| `1-konceptet` | 0:34 | `index.html` | "Från observation till lägesbild" (finns redan) |
| `2-brann-stickan` | 1:04 | `ladda-ner.html` | Överst under "Så gör du". `kom-igang.html`, "Skaffa och bränn stickan", länkar dit |
| `3-forsta-start` | 2:02 | `kom-igang.html` | Överst under "Första start", före startmenybilden |
| `4-signal-och-tak` | 1:34 | `kom-igang.html` | Överst under "Koppla Signal"; rubriken blir "Koppla Signal och TAK" |
| `6-forsta-stegen-i-oden` | 0:58 | `kom-igang.html` | Ny rubrik "Arbeta i ODEN" efter "Daglig användning" |
| `8-larm-och-granskning` | 1:05 | `kom-igang.html` | "Arbeta i ODEN", efter film 6 |
| `7-genomfor-analys` | 0:48 | `kom-igang.html` | "Arbeta i ODEN", efter film 8 (först granska, sedan sammanfatta) |
| `5-skota-stickan` | 1:28 | `kom-igang.html` | Överst under "Avsluta och byta stick" (täcker även lås, nödradering och felsökningsrapport) |
| `9-skriv-en-7s-rapport` | 1:39 | `kom-igang.html` | Ny rubrik "Rapportera från mobilen" före "Arbeta i ODEN": annan målgrupp (den som observerar) |

Genomförande:
- Kopiera till `site/film/` med samma namn (identiskt innehåll lagras bara en gång i git).
- Samma `<video class="film" controls preload="metadata" playsinline>` med reservlänk som film 1.
  Rubrik eller bildtext med filmens titel och längd.
- En kort innehållslista överst i `kom-igang.html`, eftersom sidan blir lång.
- Ingen egen filmsida och inga filmer på stickan.

Att avgöra innan publicering (sett i stillbilder, 12 per film, inte i uppspelning):
- **4 och 5** visar varningen "Otillförlitlig programstartare" och ber tittaren godkänna den. Rättas
  fynd C stämmer det inte längre för nya stickor. Publicera ändå (aktuell ISO beter sig så,
  om C bekräftas) och be Joel om ny version när en ISO med rättningen är ute.
- **4** säger att Oden börjar ta emot först efter omstart. `kom-igang.html` säger inget om det:
  verifiera och lägg i så fall till i texten.
- **5** säger att datorn stängs av när stickan dras ur. Det stämmer med `docs/ANVANDARGUIDE.md`
  men saknas på webbplatsen: lägg till under "Avsluta och byta stick".
- **9** visar `7srapport.com` och säger att rapporten stannar i telefonen. Vänta med den tills
  kartanropen (se nedan) är kontrollerade och det är bestämt att sajten får hänvisas till.
- **2** visar filstorlekar från nedladdningssidan (3,8 / 5,7 / 14,2 GB), som åldras vid ny ISO.

### Resultat steg 3 och 4 (2026-11-29)

- **B:** beskrivet i `docs/FELSOKNING.md` och `site/kom-igang.html`.
- **C:** rättat i `78oden-desktop` (python3, bara oförändrade kopior av skel). Provat i lokalt byggd
  ISO i QEMU: ODEN Admin, Skärmskala och Nödradering öppnas utan varning. Publicerad i `136ef22`.
- **Filmer:** 2–8 utlagda enligt tabellen. **9 väntar** på kartanropen och beslut om hänvisningen.
  Länkningen kräver omstart och urdragen sticka stänger av: båda verifierade och tillagda.
- Kvar: ny version av film 4 och 5 från Joel (ISO med rättningen är ute).

## Senare, inte i denna omgång

- **7srapport.com:** provet såg kartbilder hämtas från `tile.opentopomap.org` redan vid
  sidladdning, medan sidfoten säger "Ingen data skickas eller lagras utanför din enhet".
  Verifiera med nätverksfliken innan sidfot eller kod ändras.
- Se filmerna i uppspelning. Ingen har gjort det.
