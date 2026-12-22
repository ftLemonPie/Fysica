# Blauwdruk hoofdstuk De lorentzkracht (5de jaar)

Opgesteld 21/12/26. Status: **voorstel**, nog niets geschreven.
Plaats in de cursus: 2 uur `Cursus_DDO_5.tex` H5 (na H4 het magnetisch veld), 1 uur `Cursus_5de_1uur.tex` H6 (na H5 het magnetisch veld).
Volgt de stijlgids (`Ximera_cursus_stijl.md` §0 vaste opbouw, §1 bestandsnaamgeving, §2 documenttypes). Nummers van hoofdstukken nooit hard in de tekst.

---

## 1. Leerplan

| | 2 uur (LPD 6 F, SMD 11.01.11) | 1 uur (LPD 7 F, SMD 11.03.08) |
|---|---|---|
| Doel | magnetische kracht op een bewegende lading en op een stroomvoerende rechte geleider analyseren **en kwantificeren** | idem, maar de wenk zegt: zin en grootte **kwalitatief** onderzoeken |
| Wenk (= leerstof) | proef, zin en grootte; motoren draaien door deze kracht; luidspreker; kracht op geleider = kracht op de bewegende ladingen erin; vrije ladingen: cyclotron, massaspectrometer, Hall-sensor; schermwerking aardmagnetisch veld, noorderlicht | proef; motoren draaien door deze kracht (**niet** de motor als systeem); luidspreker; kracht op geleider = kracht op de ladingen; schermwerking aarde, noorderlicht |
| Extra (leerplan) | gelijkstroommotor als systeem; totale elektromagnetische kracht $q(\vec{E}+\vec{v}\times\vec{B})$ = internationale betekenis van "lorentzkracht" | geen |

Gevolg:
- Wat in een **wenk** staat, is gewone leerstof; wat onder **Extra** staat, krijgt "Extra:" + `expandable=true`.
- Toepassingen met vrije ladingen (massaspectrometer, cyclotron, Hall-sensor) zijn leerstof voor 2 uur en komen **niet** in 1 uur (staan niet in dat leerplan).
- Buiten het leerplan, dus Extra (2 uur): straal van de cirkelbaan $r = \frac{m\cdot v}{|q|\cdot B}$ (eenparige cirkelbeweging is leerstof van het 6de jaar), snelheidsfilter, formule van de hallspanning, afleiding $F = |q|\cdot v \cdot B$ uit $F = B\cdot I\cdot \ell$, oude definitie van de ampère.
- Aansluiting H4: `magnetisme_veld.tex` belooft in de remark "Waar komt de eenheid tesla vandaan?" dat de definitie van de tesla in dit hoofdstuk komt. `magnetisme_elektromagneet_toepassingen.tex` (voorbeeld Elektromotor en generator) verwijst ook vooruit.

## 2. Notatie en keuzes (voorstel)

- Kracht: $F_L$, vector $\vec{F}_L$ (zoals $\vec{F}_{AB}$ in H1 en $\vec{B}$ in H4).
- Grootte op een geleider: $F_L = B \cdot I \cdot \ell \cdot \sin\alpha$, op een lading: $F_L = |q| \cdot v \cdot B \cdot \sin\alpha$, met $\alpha$ de hoek tussen $\vec{B}$ en de stroomzin (of $\vec{v}$). $\ell$ zoals in H4 (`\ell`).
- Naam (beslist 21/12/26): "lorentzkracht" voor de magnetische kracht (zoals Interactie en de `\part{Lorentzkracht}` in de cursus). In de definitie: "de magnetische kracht, in Vlaanderen meestal lorentzkracht genoemd". Een Extra-remark geeft de internationale betekenis (som van elektrische en magnetische kracht).
- Zin: **pistoolregel** (beslist 21/12/26) met de rechterhand: duim geeft $\vec{F}_L$, wijsvinger volgens de stroomzin $I$ (of $\vec{v}$ van een positieve lading), middenvinger volgens $\vec{B}$. Voor een negatieve lading keert de zin om. Een remark wijst op het verschil met de rechterhandregel van H4 (die geeft het veld, deze geeft de kracht).
- Eenheid: $1\,\mathrm{T} = 1\,\mathrm{N/(A\cdot m)}$.

## 3. Bestanden

Voorvoegsel `lorentzkracht_` (theorie) en `lorentzkrachtoef_` (oefeningen). Figuren: eigen TikZ; foto's in `xmPictures/pic5/elektromagnetisme/`.

| Bestand | 2 uur | 1 uur | Inhoud |
|---|---|---|---|
| `lorentzkracht_inleiding.tex` | ja | | probleemstelling + "kennen en kunnen" (2 uur) |
| `lorentzkracht_inleiding_1uur.tex` | | ja | idem, enkel wat in 1 uur staat |
| `lorentzkracht_geleider.tex` | ja | ja | kracht op een stroomvoerende rechte geleider, definitie tesla, luidspreker |
| `lorentzkracht_lading.tex` | ja | ja | kracht op een bewegende lading, geen arbeid, noorderlicht en schermwerking |
| `lorentzkracht_winding.tex` | ja | ja | krachten op een stroomvoerende winding: waarom een motor draait |
| `lorentzkracht_evenwijdige_geleiders.tex` | ja | | kracht tussen twee evenwijdige stroomvoerende geleiders |
| `lorentzkracht_toepassingen.tex` | ja | | massaspectrometer, cyclotron, Hall-sensor + Extra's |
| `lorentzkracht_samenvatting.tex` | ja | | |
| `lorentzkracht_samenvatting_1uur.tex` | | ja | zonder evenwijdige geleiders en toepassingen |
| `lorentzkrachtoef_inleiding.tex` | ja | ja | |
| `lorentzkrachtoef_vragen.tex` | ja | ja | conceptueel: zin bepalen |
| `lorentzkrachtoef_basis.tex` | ja | ja | eenstaps, enkel loodrecht ($\alpha = 90^\circ$) of evenwijdig |
| `lorentzkrachtoef_gevorderd.tex` | ja | | hoeken, combinaties met H4, evenwijdige geleiders, toepassingen |

### 3.1 `lorentzkracht_inleiding.tex` (chapterstyle, `\label{hoofdstuk:lorentzkracht}`)
- `\section*{Inleiding}`: probleemstelling. Voorstel: hoe draait de motor van een elektrische step of fiets, en waarom zie je het noorderlicht enkel dicht bij de polen? Brug met H4: een stroom maakt een magnetisch veld (Oersted), nu het omgekeerde: een magnetisch veld oefent een kracht uit op een stroom. Elk onderdeel aangekondigd met `\verwijs` naar `ond:<bestand>`.
- Figuur: foto noorderlicht (Wikimedia Commons, vrije licentie, `\fotobron` + bibliografie_52).
- "Wat je na dit hoofdstuk moet kennen en kunnen" (2 uur):
  - met een proef aantonen dat een magnetisch veld een kracht uitoefent op een stroomvoerende geleider;
  - de richting en de zin van de lorentzkracht bepalen met de pistoolregel, op een geleider en op een positieve of negatieve lading;
  - de grootte van de lorentzkracht berekenen op een stroomvoerende rechte geleider en op een bewegende lading;
  - de tesla uitdrukken in N, A en m;
  - uitleggen dat de kracht op een geleider het gevolg is van de krachten op de bewegende ladingen erin;
  - uitleggen dat de lorentzkracht de grootte van de snelheid niet verandert, enkel de richting;
  - uitleggen waarom een stroomvoerende winding in een magnetisch veld draait en hoe een luidspreker werkt;
  - de schermwerking van het aardmagnetisch veld en het noorderlicht verklaren;
  - de kracht tussen twee evenwijdige stroomvoerende geleiders bepalen;
  - de werking van een massaspectrometer, een cyclotron en een Hall-sensor beschrijven.

### 3.2 `lorentzkracht_inleiding_1uur.tex`
Zelfde probleemstelling. Lijst: proef, richting en zin (pistoolregel), grootte bij loodrechte stand en van welke factoren ze afhangt, kracht op geleider = kracht op ladingen, motor draait, luidspreker, noorderlicht en schermwerking.

### 3.3 `lorentzkracht_geleider.tex` (gedeeld, `\label{ond:lorentzkracht_geleider}`)
1. `\section{Een proef: de stroomschommel}\label{sec:proef-lorentzkracht}`: een draadschommel tussen de benen van een U-magneet. Stroom aan: de schommel zwaait uit; stroom of magneet omkeren: andere zin.
   - Figuur (TikZ): U-magneet (stijl zoals `fig:homogeen_magnetisch_veld` in `magnetisme_veld`), draadstuk met `stroom`, $\vec{F}_L$ met stijl `kracht`.
   - `proposition` Besluit uit de proef.
2. `\section{Richting en zin}\label{sec:zin-lorentzkracht}`: `proposition` richting ($\vec{F}_L$ loodrecht op het vlak van draad en $\vec{B}$), `proposition` Pistoolregel.
   - Figuur (TikZ): rechterhand schematisch of drie loodrechte pijlen $I$, $\vec{B}$, $\vec{F}_L$ in perspectief. Een hand tekenen is moeilijk in TikZ: drie pijlen + kleine foto/tekening van de hand is een optie (`% TIP:`-placeholder als uitzondering).
   - Figuur (TikZ): bovenaanzicht met veld in/uit het blad (raster van ⊙/⊗), draad met stroom, kracht.
   - `remark` Verschil met de rechterhandregel van H4 (`\verwijs` naar `sec:...` in `magnetisme_rechte_geleider`).
   - Conceptvraag (`question`, `wordChoice`): zin van de kracht in een gegeven tekening.
3. `\section{Grootte van de lorentzkracht}\label{sec:grootte-lorentzkracht-geleider}`:
   - `proposition` $F_L = B\cdot I\cdot \ell\cdot \sin\alpha$ met `\label{eq:F_L_geleider}`; grensgevallen loodrecht (maximaal) en evenwijdig (nul).
   - `definition` De tesla: $1\,\mathrm{T} = 1\,\mathrm{N/(A\cdot m)}$ (sluit de belofte uit `magnetisme_veld` af).
   - Figuur (TikZ): draad onder hoek $\alpha$ met de veldlijnen.
   - Voorbeeld (Gegevens, Gevraagd, Oplossing + Denkstap): eigen situatie, bv. een stuk bovenleiding van een tram in het aardmagnetisch veld, of een draadstuk in een U-magneet. Cijfers eigen kiezen en met Python nakijken.
   - Conceptvraag: wat gebeurt er met $F_L$ als je de stroom verdubbelt en de draad evenwijdig met het veld draait?
4. `\section{Toepassing: de luidspreker}\label{sec:luidspreker}` (wenk, dus leerstof voor beide): spoel aan het membraan in het veld van een permanente magneet, wisselstroom laat het membraan trillen. Figuur: doorsnede luidspreker (TikZ). `\verwijs` naar het voorbeeld Luidspreker in `magnetisme_elektromagneet_toepassingen`.

### 3.4 `lorentzkracht_lading.tex` (gedeeld)
1. `\section{Van stroom naar bewegende ladingen}\label{sec:kracht-op-lading}`: een stroom is een stroom van ladingen, dus werkt de kracht op elke lading (wenk). Ook vrije ladingen (elektronenbundel in een buis, deeltjes uit de ruimte).
   - `remark` Extra: afleiding van $F_L = |q|\cdot v\cdot B$ uit $F_L = B\cdot I\cdot \ell$ (met $I = \Delta Q/\Delta t$ en $v = \ell/\Delta t$, zonder ladingsdichtheid).
2. `\section{Richting, zin en grootte}`: `proposition` $F_L = |q|\cdot v\cdot B\cdot \sin\alpha$ `\label{eq:F_L_lading}`, zin met de pistoolregel ($\vec{v}$ in plaats van $I$), negatieve lading: omgekeerd.
   - Figuur (TikZ): proton en elektron met dezelfde $\vec{v}$ in een veld in het blad, tegengestelde krachten (`\poslading`/`\neglading`, `snelheid`, `kracht`).
   - Voorbeeld: een proton of elektron in een gegeven veld (eigen cijfers). Vergelijk met de zwaartekracht op het deeltje (verwaarloosbaar).
   - Conceptvraag: welk deeltje ondervindt geen kracht (neutron, of $\vec{v}$ evenwijdig met $\vec{B}$)?
3. `\section{De lorentzkracht verricht geen arbeid}`: $\vec{F}_L$ staat altijd loodrecht op $\vec{v}$, dus $W = 0$ en $E_{\text{kin}}$ blijft gelijk (`\verwijs` naar `appendix_energie_arbeid`). Het deeltje beschrijft een cirkelboog (kwalitatief).
   - Figuur (TikZ): cirkelbaan in een veld uit het blad, $\vec{v}$ en $\vec{F}_L$ in drie punten.
   - `remark` Extra: straal van de cirkelbaan $r = \frac{m\cdot v}{|q|\cdot B}$.
   - Conceptvraag: sporen in een bellenvat (tekening, eigen TikZ): welk spoor is van een positief deeltje?
4. `\section{Het aardmagnetisch veld als schild}\label{sec:noorderlicht}` (wenk, leerstof voor beide): geladen deeltjes uit de zonnewind worden afgebogen, spiraal langs de veldlijnen naar de polen, noorderlicht. `\verwijs` naar `sec:aardmagnetisme` in `magnetisme_veld`.
   - Figuur: TikZ-schets aarde met veldlijnen en spiraalbaan, of foto Commons.
   - Extra-remark: Van Allengordels (optioneel).

### 3.5 `lorentzkracht_winding.tex` (gedeeld)
1. `\section{Krachten op een stroomvoerende winding}\label{sec:winding-in-veld}`: rechthoekige winding in een homogeen veld: krachten op de twee zijden loodrecht op $\vec{B}$ zijn tegengesteld en vormen een koppel, de winding draait tot haar vlak loodrecht op $\vec{B}$ staat.
   - Figuren (TikZ): ruimtelijke winding met krachten; bovenaanzicht in drie standen.
   - `proposition` Een stroomvoerende winding draait in een magnetisch veld (kwalitatief, geen moment berekenen).
   - Conceptvraag: in welke stand is er geen draaiend effect meer?
2. `\section{De elektromotor}\label{sec:elektromotor}`: daarom draait een elektromotor (wenk). 2 uur en 1 uur: enkel het principe.
   - `remark` Extra: de gelijkstroommotor als systeem (collector en borstels keren de stroom elke halve draai om). Leerplan 2 uur: Extra. Leerplan 1 uur: niet nodig. Eén gedeelde Extra-remark is dus goed voor beide.
   - `remark` Extra: de draaispoelmeter (optioneel).

### 3.6 `lorentzkracht_evenwijdige_geleiders.tex` (enkel 2 uur)
- `\section{Kracht tussen twee evenwijdige stroomvoerende geleiders}`: draad 1 maakt een veld $B_1 = \frac{\mu_0\cdot I_1}{2\pi\cdot r}$ (`\verwijs` naar `eq:B_rechte_geleider`), draad 2 ondervindt $F_L = B_1\cdot I_2\cdot \ell$. Zin: zelfde stroomzin trekt aan, tegengestelde stroomzin stoot af. Derde wet van Newton: even grote krachten.
- Figuur (TikZ): twee draden in doorsnede (`\stroomuit`/`\stroomin`), veldlijnen van draad 1, kracht op draad 2. Sluit aan bij het voorbeeld Twee evenwijdige draden in `magnetisme_rechte_geleider`.
- Voorbeeld: twee kabels van een laadpaal of startkabels (eigen cijfers).
- `remark` Extra: de oude definitie van de ampère (tot 2019) en de huidige (via de elementaire lading).
- Beslist 21/12/26: leerstof voor 2 uur, niet in 1 uur.

### 3.7 `lorentzkracht_toepassingen.tex` (enkel 2 uur)
- `\section{Toepassingen met vrije ladingen}`: aparte `example`-omgevingen (gelijkaardige samen): massaspectrometer (kwalitatief: zwaardere ionen, grotere boog), cyclotron (kwalitatief: D's, veld buigt af, spanning versnelt), Hall-sensor (ladingen hopen op aan één kant, spanning evenredig met $B$; in smartphones als kompas, in fietscomputers en snelheidsmeters).
- Extra's: snelheidsfilter (koppeling met H2: $F_e = F_L$, dus $v = E/B$), formule van de hallspanning, totale lorentzkracht $q\cdot(\vec{E} + \vec{v}\times\vec{B})$ (internationale betekenis).
- Figuren: eigen TikZ-schetsen per toepassing (bovenaanzicht met veld in het blad).

### 3.8 Samenvatting (`lorentzkracht_samenvatting.tex` en `_1uur`)
Stramien stijlgids §2c. `\samenbox`-blokken:
1. Lorentzkracht op een geleider: richting, pistoolregel, $F_L = B\cdot I\cdot \ell\cdot\sin\alpha$, tesla (`\verwijs` naar `eq:F_L_geleider`).
2. Lorentzkracht op een bewegende lading: $F_L = |q|\cdot v\cdot B\cdot\sin\alpha$, negatieve lading omgekeerd, geen arbeid, cirkelboog.
3. Winding en motor, luidspreker.
4. Noorderlicht en schermwerking.
5. (2 uur) Evenwijdige geleiders en toepassingen met vrije ladingen.

### 3.9 Oefeningen
- `lorentzkrachtoef_inleiding.tex`: korte aankondiging (gedeeld, zonder te verwijzen naar wat enkel in 2 uur staat).
- `lorentzkrachtoef_vragen.tex` (gedeeld): zin van $\vec{F}_L$ bepalen in tekeningen met ⊙/⊗ (geleider, proton, elektron), zin van $\vec{v}$ of $\vec{B}$ terugzoeken, welke deeltjes worden niet afgebogen, wat verandert er als je $I$, $B$ of $\alpha$ wijzigt (`wordChoice`/`selectAll`). Van makkelijk naar moeilijk.
- `lorentzkrachtoef_basis.tex` (gedeeld): eenstapsberekeningen bij loodrechte stand: $F_L$ op een geleider, op een lading, $B$ of $I$ terugrekenen. Gevarieerde voorvoegsels (mT, µT, cm, mA, km/h).
- `lorentzkrachtoef_gevorderd.tex` (2 uur): hoeken $\alpha \neq 90^\circ$, kracht op een draad in een spoel (veld uit `eq:B_spoel`), evenwijdige geleiders (aantrekken of afstoten + grootte), kracht op een deeltje vergeleken met zijn gewicht, krachten op een winding tekenen, conceptuele vragen over massaspectrometer en Hall-sensor. Op het einde gemengde oefeningen.
- 1 uur: `vragen` + `basis`. Geen `gevorderd` (afhankelijk van de beslissing over `magnetismeoef_gevorderd` in 1 uur).

## 4. `_1uur`-analyse

| Bestand | 1 uur |
|---|---|
| inleiding | eigen `_inleiding_1uur` |
| geleider, lading, winding | hergebruiken (gedeeld); Extra's zijn ook voor 1 uur Extra |
| evenwijdige geleiders, toepassingen | weglaten (niet in leerplan 1 uur) |
| samenvatting | eigen `_samenvatting_1uur` |
| oef inleiding, vragen, basis | hergebruiken |
| oef gevorderd | weglaten |

Let op: de afspraak "toepassingen zijn Extra voor 1 uur" (referentie-afspraken §2) kwam uit H4, waar het leerplan ze als Extra vermeldt. Hier staan luidspreker, motor en noorderlicht in een **wenk** van het 1-uursleerplan: dus gewone leerstof.

## 5. Blok voor de cursusbestanden (pas invoegen als de bestanden bestaan)

`Cursus_DDO_5.tex`, onder `\part{Lorentzkracht}`:
```latex
%LORENTZKRACHT (kracht op een geleider en op een bewegende lading)
%figuren: TikZ in de bestanden zelf, foto's in pic5/elektromagnetisme/
\chapterstyle
\activity{lorentzkracht_inleiding.tex}
\sectionstyle
\activity{lorentzkracht_geleider.tex} %proef, pistoolregel, F = B I l sin, tesla, luidspreker
\activity{lorentzkracht_lading.tex} %F = |q| v B sin, geen arbeid, noorderlicht
\activity{lorentzkracht_winding.tex} %winding draait, motor, Extra: gelijkstroommotor
\activity{lorentzkracht_evenwijdige_geleiders.tex}
\activity{lorentzkracht_toepassingen.tex} %massaspectrometer, cyclotron, Hall-sensor
\activity{lorentzkracht_samenvatting.tex}
\chapterstyle
\activity{lorentzkrachtoef_inleiding.tex}
\sectionstyle
\activity{lorentzkrachtoef_vragen.tex}
\activity{lorentzkrachtoef_basis.tex}
\activity{lorentzkrachtoef_gevorderd.tex}
```
`Cursus_5de_1uur.tex`, onder `\part{Lorentzkracht}`: zelfde zonder `evenwijdige_geleiders`, `toepassingen` en `oef_gevorderd`, met `lorentzkracht_inleiding_1uur.tex` en `lorentzkracht_samenvatting_1uur.tex`.

## 6. TikZ: nodig in de preamble (in een aparte TikZ-chat)
- Een stijl voor een magnetisch veld loodrecht op het blad (⊙ en ⊗ in de kleur van `Mveldlijn`, kleiner dan `stroomuit`/`stroomin`) en een macro voor een raster ervan, bv. `\veldraster{uit|in}{x1,y1}{x2,y2}{stap}`. Nu bestaan enkel de stroomsymbolen.
- De U-magneet uit `magnetisme_veld` als macro (`\umagneet`), want ze komt in bijna elke figuur terug.
- Daarna alle figuren testen in een scratchmap.

## 7. Bronnen (enkel inspiratie, niets overnemen)
- Interactie T2 H3 *De elektromagnetische krachtwerking* (p. 132-145): 3.1 geleider, 3.2 lading, 3.3 toepassingen (Van Allengordels, Hall, snelheidsfilter, luidspreker), 3.4 winding (draaispoelmeter, gelijkstroommotor), 3.5 evenwijdige geleiders, 3.6 oefeningen.
- KU Leuven *Blik op fysica*, module 14 *De elektromagnetische krachtwerking* (Laplacekracht, Lorentzkracht, oefeningen in drie niveaus).
- Serway H29 (magnetic force) staat in de map van H4, H30 in de map van H5.

## 8. Open punten voor Daan
Beslist 21/12/26: naam "lorentzkracht", pistoolregel, evenwijdige geleiders = leerstof 2 uur.
1. 1 uur: rekenen enkel bij loodrechte stand (voorstel) of volledig kwalitatief zoals de wenk. **Voorlopig 22/12/26 (niet door Daan beslist):** geschreven met rekenen enkel bij loodrechte stand. Nog te bevestigen.

## 9. Stand
22/12/26: alle bestanden uit §3 geschreven en in `Cursus_DDO_5.tex` en `Cursus_5de_1uur.tex` opgenomen. Nog door Daan na te lezen en te builden.
