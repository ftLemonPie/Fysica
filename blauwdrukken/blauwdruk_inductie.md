# Blauwdruk hoofdstuk Elektromagnetische inductie (5de jaar)

Opgesteld 21/12/26. Status: **voorstel**, nog niets geschreven.
Plaats in de cursus: 2 uur `Cursus_DDO_5.tex` H6 (na de lorentzkracht), 1 uur `Cursus_5de_1uur.tex` H7. De `\part{Inductiespanning}` in beide cursusbestanden wordt voorgesteld als `\part{Elektromagnetische inductie}`.
Volgt de stijlgids (`Ximera_cursus_stijl.md` §0, §1, §2). Zie ook `blauwdruk_lorentzkracht.md` voor notatie en de preamble-uitbreidingen.

---

## 1. Leerplan

| | 2 uur (LPD 7 F, SMD 11.01.12) | 1 uur (LPD 8 F, geen SMD) |
|---|---|---|
| Doel | elektromagnetische inductie **analyseren en kwantificeren**: wet van Faraday en Lenz, opwekken van wisselspanning | fenomenen of toepassingen van elektromagnetische inductie **verklaren** |
| Wenk (= leerstof) | polariteit van de inductiespanning en zin van de inductiestroom bepalen in conceptuele oefeningen (Lenz); Faraday via conceptuele oefeningen; generator als systeem (principieel); generatoren leveren het grootste deel van de elektrische energie, zonnecellen niet; detectielus, pick-up gitaar, fietscomputer, opladen van batterijen, wervelstromen (inductiekookplaat, magnetische rem) | relatieve beweging magneet en spoel wekt een spanning op; spanning hangt af van de snelheid en de grootte van het veld; microfoon, pick-up, detectielus, fietscomputer, opladen van batterijen; generatoren leveren het grootste deel van de energie (generator **niet** als systeem) |
| Extra (leerplan) | principiële werking van de transformator | geen |

Gevolg:
- 2 uur: flux is nodig om Faraday te formuleren, dus leerstof. Rekenwerk met Faraday blijft eenvoudig (gemiddelde inductiespanning, $\frac{\Delta\Phi}{\Delta t}$); het leerplan legt de nadruk op conceptuele oefeningen.
- 1 uur: geen flux, geen formule van Faraday en geen wet van Lenz: dat valt buiten het leerplan. Hier is het hele hoofdstuk kwalitatief en zijn de **toepassingen zelf de leerstof** (ze staan in het doel). De afspraak "toepassingen zijn Extra voor 1 uur" geldt hier dus niet.
- Buiten het leerplan, dus Extra (2 uur): ogenblikkelijke inductiespanning als afgeleide (5de jaar kent nog geen afgeleiden), $U(t) = N\cdot B\cdot A\cdot\omega\cdot\sin(\omega t)$, verklaring van de bewegingsspanning met de lorentzkracht op de elektronen, transformator (leerplan-Extra), zelfinductie, effectieve waarde van de netspanning.

## 2. Notatie (voorstel)

- Magnetische flux $\Phi = B\cdot A\cdot\cos\alpha$, met $\alpha$ de hoek tussen $\vec{B}$ en de normaal op het oppervlak. Eenheid weber: $1\,\mathrm{Wb} = 1\,\mathrm{T\cdot m^2}$.
- Inductiespanning $U_i$, inductiestroom $I_i$, geïnduceerd magnetisch veld $\vec{B}_i$ (beslist 21/12/26, zoals Interactie).
- Wet van Faraday (gemiddelde inductiespanning): $|U_i| = N\cdot\frac{|\Delta\Phi|}{\Delta t}$. Het minteken ($U_i = -N\cdot\frac{\Delta\Phi}{\Delta t}$) als remark bij de wet van Lenz.
- Spoel en rechterhandregel zoals in H4 (`magnetisme_spoel`): vingers volgens de stroom, duim naar de noordpool.
- Spanning in V, "spanning" en nooit "spanningsverschil" (stijlgids §3).

## 3. Bestanden

Voorvoegsel `inductie_` (theorie) en `inductieoef_` (oefeningen). Figuren: eigen TikZ; foto's in `xmPictures/pic5/elektromagnetisme/`.

| Bestand | 2 uur | 1 uur | Inhoud |
|---|---|---|---|
| `inductie_inleiding.tex` | ja | | probleemstelling + "kennen en kunnen" (2 uur) |
| `inductie_inleiding_1uur.tex` | | ja | idem voor 1 uur |
| `inductie_verschijnsel.tex` | ja | ja | proeven met magneet en spoel, inductiespanning en -stroom, waarvan hangt ze af |
| `inductie_flux.tex` | ja | | magnetische flux, drie manieren om de flux te veranderen |
| `inductie_faraday.tex` | ja | | wet van Faraday, bewegingsspanning, $\Phi(t)$ en $U(t)$ |
| `inductie_lenz.tex` | ja | | wet van Lenz, stappenplan, energiebehoud |
| `inductie_wisselspanning.tex` | ja | | draaiende winding, generator, centrales + Extra transformator |
| `inductie_toepassingen.tex` | ja | ja | microfoon, pick-up, detectielus, fietscomputer, draadloos laden, centrales |
| `inductie_wervelstromen.tex` | ja | | wervelstromen: inductiekookplaat, magnetische rem |
| `inductie_samenvatting.tex` | ja | | |
| `inductie_samenvatting_1uur.tex` | | ja | |
| `inductieoef_inleiding.tex` | ja | ja | |
| `inductieoef_vragen.tex` | ja | ja | conceptueel: wanneer is er inductie, waarvan hangt ze af, toepassingen |
| `inductieoef_lenz.tex` | ja | | zin van de inductiestroom bepalen |
| `inductieoef_basis.tex` | ja | | flux en gemiddelde inductiespanning |
| `inductieoef_gevorderd.tex` | ja | | grafieken, bewegingsspanning, generator, combinaties met H4 |

### 3.1 `inductie_inleiding.tex` (chapterstyle, `\label{hoofdstuk:inductie}`)
- Probleemstelling: een fietscomputer telt omwentelingen zonder batterij in de sensor, een slagboom weet dat er een auto staat, een centrale levert spanning zonder batterij. Historisch: Oersted (H4) maakte met een stroom een magnetisch veld, Faraday (1831) zocht het omgekeerde.
- Figuur: foto van een generator of windturbine (Commons, vrije licentie).
- "Wat je na dit hoofdstuk moet kennen en kunnen" (2 uur):
  - aan de hand van proeven uitleggen wanneer er een inductiespanning ontstaat;
  - de magnetische flux door een oppervlak berekenen en aangeven hoe je die kan veranderen;
  - de gemiddelde inductiespanning berekenen met de wet van Faraday;
  - met de wet van Lenz de zin van de inductiestroom en de polariteit van de inductiespanning bepalen;
  - uitleggen hoe een draaiende winding in een magnetisch veld een wisselspanning opwekt en hoe een generator werkt;
  - toepassingen van elektromagnetische inductie verklaren (microfoon, pick-up, detectielus, fietscomputer, draadloos laden, wervelstromen);
  - uitleggen dat het grootste deel van de elektrische energie door generatoren wordt opgewekt, en dat zonnecellen niet zo werken.

### 3.2 `inductie_inleiding_1uur.tex`
Zelfde probleemstelling. Lijst: met een proef uitleggen dat een bewegende magneet bij een spoel een spanning opwekt; uitleggen wat magnetische flux is en dat een veranderende flux een spanning opwekt; aangeven waarvan die spanning afhangt (snelheid, sterkte van de magneet, aantal windingen); toepassingen verklaren (microfoon, pick-up, detectielus, fietscomputer, draadloos laden); uitleggen dat generatoren het grootste deel van de elektrische energie opwekken.

### 3.3 `inductie_verschijnsel.tex` (gedeeld)
1. `\section{De proeven van Faraday}\label{sec:proef-inductie}`: magneet in en uit een spoel met een gevoelige ampèremeter (galvanometer): beweging = stroom, stilstand = geen stroom, andere zin bij terugtrekken of andere pool. Ook: spoel bewegen in plaats van magneet (relatieve beweging). Tweede proef: elektromagneet aan- en uitschakelen naast een tweede spoel.
   - Figuren (TikZ): vier standen magneet en spoel (`\staafmagneet`, spoel zoals in `magnetisme_spoel`, meter `to[rmeter, t=A]`). Eigen opbouw, niet de figuur van Interactie.
   - `definition` Elektromagnetische inductie, inductiespanning, inductiestroom (enkel stroom als de kring gesloten is).
   - `proposition` Voorwaarde: de **flux** door de spoel moet **veranderen**.
2. `\section{Magnetische flux (kwalitatief)}\label{sec:flux-kwalitatief}` (gedeeld, beslist 21/12/26: ook 1 uur krijgt uitleg over flux om de inductiespanning te snappen): `definition` flux = hoeveel magnetisch veld er door een oppervlak gaat, zonder formule. Hangt af van de sterkte van het veld, de grootte van het oppervlak en de stand van het oppervlak tegenover de veldlijnen (veldlijnenbeeld als hulpmiddel). Drie manieren om de flux te veranderen, gekoppeld aan de proeven.
   - Figuur (TikZ): winding in een homogeen veld in drie standen (loodrecht, schuin, evenwijdig).
   - Conceptvraag: in welke stand gaat er geen flux door de winding?
   - Conceptvraag: in welke situaties wijst de meter uit? (`selectAll`)
3. `\section{Waarvan hangt de inductiespanning af?}\label{sec:grootte-inductie}`: sneller bewegen, sterkere magneet, meer windingen = grotere spanning (wenk 1 uur). `proposition` met de drie factoren.
   - Conceptvraag: wat gebeurt er met de uitwijking als je de magneet twee keer zo snel beweegt?
   - Video: proef met magneet en spoel (`onlineOnly` + `\mylink`, template 6).

### 3.4 `inductie_flux.tex` (enkel 2 uur)
1. `\section{Magnetische flux berekenen}\label{sec:flux}`: bouwt verder op de kwalitatieve uitleg in `inductie_verschijnsel` (`\verwijs` naar `sec:flux-kwalitatief`). `definition` $\Phi = B\cdot A\cdot\cos\alpha$ `\label{eq:flux}`, weber. Interpretatie: hoeveel veld "door" het oppervlak gaat (veldlijnenbeeld als hulpmiddel, met een remark over de grenzen van dat beeld).
   - Figuur (TikZ): rechthoekige winding in een homogeen veld in drie standen ($\alpha = 0^\circ$, tussenstand, $90^\circ$), met de normaal.
   - Voorbeeld: flux door een winding van een spoel (eigen cijfers, Python).
   - Conceptvraag: bij welke stand is de flux nul?
2. `\section{De flux veranderen}`: `proposition` drie manieren: $B$ verandert, $A$ verandert, $\alpha$ verandert. Koppeling met de proeven uit `inductie_verschijnsel` (`\verwijs`).

### 3.5 `inductie_faraday.tex` (enkel 2 uur)
1. `\section{De wet van Faraday}\label{sec:faraday}`: `proposition` $|U_i| = N\cdot\frac{|\Delta\Phi|}{\Delta t}$ `\label{eq:faraday}` (gemiddelde inductiespanning over $\Delta t$).
   - Voorbeeld met Denkstap: een spoel die je in een tijd $\Delta t$ uit het veld van een elektromagneet trekt (eigen cijfers).
   - `remark` Extra: ogenblikkelijke inductiespanning als afgeleide van de flux (afgeleiden zien jullie later in wiskunde).
2. `\section{Grafieken van flux en inductiespanning}`: bij een stuksgewijs lineaire $\Phi(t)$ is $U_i$ evenredig met de helling: stijgend, constant, dalend. Figuur (TikZ/pgfplots): $\Phi(t)$ en $U(t)$ onder elkaar. Conceptvraag: wanneer is de spanning het grootst?
3. `\section{Bewegingsspanning}`: geleider die over twee rails schuift in een homogeen veld: oppervlak groeit, $\Delta\Phi = B\cdot\ell\cdot v\cdot\Delta t$, dus $U_i = B\cdot\ell\cdot v$ (gevolg van Faraday, geen nieuwe wet).
   - Figuur (TikZ): rails met schuivende staaf, veld in het blad (`\veldraster`, zie blauwdruk lorentzkracht §6).
   - `remark` Extra: dezelfde spanning verklaard met de lorentzkracht op de elektronen in de staaf (`\verwijs` naar `eq:F_L_lading`). Boodschap: hetzelfde fenomeen kan je met een ander stuk fysica verklaren, en beide verklaringen geven hetzelfde resultaat.
   - Beslist 21/12/26: bewegingsspanning = uitgewerkt voorbeeld bij Faraday (leerstof 2 uur), verklaring met de lorentzkracht = Extra.

### 3.6 `inductie_lenz.tex` (enkel 2 uur)
Beslist 22/12/26: Lenz voorlopig enkel voor 2 uur, ook niet als Extra in 1 uur.
1. `\section{De wet van Lenz}\label{sec:lenz}`: `proposition` De natuur werkt de verandering tegen: de inductiestroom heeft een zin zodat zijn magnetisch veld $\vec{B}_i$ de verandering van de flux tegenwerkt.
   - Werkwijze "omgekeerd redeneren van gevolg naar oorzaak" (beslist 21/12/26, geen officiële naam, zo uitleggen): je vertrekt van wat er moet gebeuren (de verandering tegenwerken) en zoekt de stroom die dat veroorzaakt. Genummerd stappenplan in een `proposition`:
     1. Stijgt of daalt de flux door de kring?
     2. Hoe moet $\vec{B}_i$ staan om die verandering tegen te werken? Flux stijgt: $\vec{B}_i$ tegengesteld aan $\vec{B}$. Flux daalt: $\vec{B}_i$ in dezelfde zin als $\vec{B}$.
     3. Met de rechterhandregel voor een winding of spoel (`\verwijs` naar `magnetisme_spoel`): hoe moet de stroom lopen om dat $\vec{B}_i$ te maken? Is de kring gesloten, dan is dat de zin van $I_i$.
     4. Daaruit volgt de polariteit van $U_i$: de spoel werkt als bron, de stroom loopt erin van $-$ naar $+$.
   - Elk voorbeeld en elke oplossing in dit bestand en in `inductieoef_lenz` volgt die vier stappen.
   - Figuren (TikZ): de vier standen uit `inductie_verschijnsel`, nu met de polen van de geïnduceerde spoel ("de spoel stoot een naderende noordpool af").
   - `remark` Waarom tegenwerken? Energiebehoud: anders zou je energie uit het niets krijgen.
   - `remark` Het minteken in de wet van Faraday.
   - Voorbeelden: ring bij een elektromagneet die je aanschakelt (sprong), magneet die traag door een koperen buis valt (beide eigen TikZ-schets of video).
   - Conceptvragen: zin van de inductiestroom bij een naderende zuidpool; bij het openen van een schakelaar.

### 3.7 `inductie_wisselspanning.tex` (enkel 2 uur)
1. `\section{Een draaiende winding in een magnetisch veld}\label{sec:wisselspanning}`: de hoek $\alpha$ verandert, dus de flux verandert periodiek. De spanning wisselt van teken: wisselspanning, sinusvormig (kwalitatief, met de grafieken $\Phi(t)$ en $U(t)$ onder elkaar). Periode en frequentie, netfrequentie $50\,\mathrm{Hz}$.
   - Figuren (TikZ): winding in vier standen + grafieken (Python-berekende sinus, `plot[smooth]`).
   - `remark` Extra: $U(t) = N\cdot B\cdot A\cdot\omega\cdot\sin(\omega t)$.
   - Conceptvraag: in welke stand is de spanning maximaal (flux nul, verandering het grootst)?
2. `\section{De generator}\label{sec:generator}`: generator als systeem, principieel (wenk 2 uur): rotor, stator, sleepringen. Fietsdynamo en alternator als voorbeelden. Verwijzing naar de elektromotor (`\verwijs` naar `sec:elektromotor`): zelfde bouw, omgekeerde energieomzetting.
3. `\section{Elektriciteitscentrales}`: generatoren leveren het grootste deel van de elektrische energie (stoom-, gas-, kern-, wind- en waterkrachtcentrales); zonnecellen werken anders (geen inductie).
4. `remark` Extra: de transformator (leerplan-Extra): twee spoelen op een ijzeren kern, $\frac{U_s}{U_p} = \frac{N_s}{N_p}$, hoogspanningsnet. Werkt enkel met wisselspanning.

### 3.8 `inductie_toepassingen.tex` (gedeeld, leerstof voor 1 en 2 uur)
Elke toepassing een `example`, uitgelegd met "het magnetisch veld door een spoel verandert, dus ontstaat er een spanning" (geen flux of Lenz nodig, zodat het bestand voor 1 uur werkt). Voor 2 uur mag een korte zin met `\verwijs` naar Faraday staan, zonder formule.
- Dynamische microfoon (omgekeerde luidspreker, `\verwijs` naar `sec:luidspreker`).
- Pick-up van een elektrische gitaar.
- Detectielus voor wagens (slagboom, verkeerslichten).
- Fietscomputer (magneet op een spaak, spanningspuls per omwenteling).
- Draadloos laden (elektrische tandenborstel, smartphone): opladen van batterijen.
- `\section{Elektriciteitscentrales}` voor 1 uur: kort, zonder de generator als systeem. **Overlap met 3.7 §3**: voorstel: dit stuk staat enkel hier en `inductie_wisselspanning` verwijst ernaar met `\verwijs`.
- Figuren: per toepassing een eenvoudige TikZ-schets of een Commons-foto.

### 3.9 `inductie_wervelstromen.tex` (enkel 2 uur)
- `\section{Wervelstromen}`: in een metalen plaat ontstaan bij een veranderend veld rondlopende stromen. Met Lenz: ze remmen de beweging af of warmen de plaat op.
- `example`'s: inductiekookplaat, magnetische rem (trein, autocar, rollercoaster), demping van een balans.
- `remark` Ongewenste wervelstromen: daarom bestaat een transformatorkern uit dunne platen (Extra, alleen als de transformator behandeld is).

### 3.10 Samenvatting (`inductie_samenvatting.tex` en `_1uur`)
2 uur, `\samenbox`-blokken: Inductieverschijnsel, Magnetische flux (`eq:flux`), Wet van Faraday (`eq:faraday`, bewegingsspanning), Wet van Lenz (stappenplan), Wisselspanning en generator, Toepassingen en wervelstromen.
1 uur: Inductieverschijnsel, Flux (kwalitatief), Waarvan hangt de spanning af, Toepassingen, Centrales.

### 3.11 Oefeningen
- `inductieoef_inleiding.tex` (gedeeld, algemene aankondiging).
- `inductieoef_vragen.tex` (gedeeld, enkel stof uit `verschijnsel` en `toepassingen`): wanneer wijst de meter uit (situaties met magneet, spoel, schakelaar), wat maakt de spanning groter, verklaar een toepassing (meerkeuze en `selectAll`). Van makkelijk naar moeilijk.
- `inductieoef_lenz.tex` (2 uur): zin van de inductiestroom bepalen in tekeningen (naderende/verwijderende pool, schakelaar open/dicht, ring bij elektromagneet, draaiende winding), polariteit van de spanning.
- `inductieoef_basis.tex` (2 uur): flux berekenen (gevarieerde hoeken en eenheden: cm², mT), gemiddelde inductiespanning bij een gegeven $\Delta\Phi$ of $\Delta B$, aantal windingen of tijd terugrekenen.
- `inductieoef_gevorderd.tex` (2 uur): $U(t)$ tekenen bij een gegeven $\Phi(t)$, bewegingsspanning met rails (+ zin met Lenz), spoel uit het veld van een spoel uit H4 (combinatie met `eq:B_spoel`), fietscomputer (snelheid uit de tijd tussen pulsen en de wieldiameter), generator conceptueel. Op het einde gemengde oefeningen.
- Antwoorden eerst met Python nakijken; tolerantie 2,5 %.

## 4. `_1uur`-analyse

| Bestand | 1 uur |
|---|---|
| inleiding | eigen `_inleiding_1uur` |
| verschijnsel, toepassingen | hergebruiken (gedeeld) |
| flux (berekenen), faraday, lenz, wisselspanning, wervelstromen | weglaten (buiten leerplan 1 uur); flux kwalitatief staat wel in het gedeelde `verschijnsel` |
| samenvatting | eigen `_samenvatting_1uur` |
| oef inleiding, vragen | hergebruiken |
| oef lenz, basis, gevorderd | weglaten |

## 5. Blok voor de cursusbestanden (pas invoegen als de bestanden bestaan)

`Cursus_DDO_5.tex`, `\part{Inductiespanning}` hernoemen naar `\part{Elektromagnetische inductie}`:
```latex
%ELEKTROMAGNETISCHE INDUCTIE (flux, Faraday, Lenz, wisselspanning, toepassingen)
%figuren: TikZ in de bestanden zelf, foto's in pic5/elektromagnetisme/
\chapterstyle
\activity{inductie_inleiding.tex}
\sectionstyle
\activity{inductie_verschijnsel.tex} %proeven, inductiespanning, waarvan hangt ze af
\activity{inductie_flux.tex} %Phi = B A cos, weber
\activity{inductie_faraday.tex} %|U| = N dPhi/dt, grafieken, bewegingsspanning
\activity{inductie_lenz.tex} %zin inductiestroom, stappenplan
\activity{inductie_wisselspanning.tex} %draaiende winding, generator, Extra: transformator
\activity{inductie_toepassingen.tex} %microfoon, pick-up, detectielus, fietscomputer, laden, centrales
\activity{inductie_wervelstromen.tex} %kookplaat, magnetische rem
\activity{inductie_samenvatting.tex}
\chapterstyle
\activity{inductieoef_inleiding.tex}
\sectionstyle
\activity{inductieoef_vragen.tex}
\activity{inductieoef_lenz.tex}
\activity{inductieoef_basis.tex}
\activity{inductieoef_gevorderd.tex}
```
`Cursus_5de_1uur.tex`: `inductie_inleiding_1uur`, `inductie_verschijnsel`, `inductie_toepassingen`, `inductie_samenvatting_1uur`, `inductieoef_inleiding`, `inductieoef_vragen`.

## 6. Bronnen (enkel inspiratie, niets overnemen)
- Interactie T2 H4 *Elektromagnetische inductie* (p. 146-161): 4.1 flux, 4.2 inductie (gemiddelde en ogenblikkelijke spanning, Lenz, Faraday), 4.3 toepassingen (magnetische remming, generator, fietsdynamo, alternator, centrale, fietscomputer, detectielus, transformator, ontsteking), 4.4 oefeningen.
- KU Leuven *Blik op fysica*, module magnetische flux.
- Serway H31 *Faraday's Law* (niveau en conceptvragen, dieper dan nodig).

## 7. Open punten voor Daan
Beslist 21/12/26: bewegingsspanning als voorbeeld bij Faraday (2 uur), verklaring met de lorentzkracht als Extra.
Beslist 21/12/26: 1 uur krijgt flux kwalitatief (in het gedeelde `inductie_verschijnsel`), geen formule van flux of Faraday. Lenz uitleggen met de werkwijze van gevolg naar oorzaak (zie 3.6).
3. Volgorde 2 uur: Lenz vóór Faraday (Interactie) of na Faraday (voorstel: eerst flux en grootte, dan zin). **Voorlopig 22/12/26 (niet door Daan beslist):** geschreven als eerst Faraday, dan Lenz. Nog te bevestigen.

## 8. Stand
22/12/26: alle bestanden uit §3 geschreven en in `Cursus_DDO_5.tex` en `Cursus_5de_1uur.tex` opgenomen. Enkel TikZ, geen foto's of video's (de video in `inductie_verschijnsel` uit §3.3 staat er nog niet in). Nog door Daan na te lezen en te builden.
