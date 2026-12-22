# Stijlgids Cursus DDO 5 (Ximera)

Dit document vat alles samen wat is afgesproken over de structuur, lay-out en syntax
van de Ximera-cursus fysica (Cursus DDO 5). Het staat in de git-repo (`Fysica/`)
en is de **enige bron van waarheid** voor de afspraken: Claude leest het rechtstreeks
uit de gekoppelde map. Nieuwe afspraken worden hier toegevoegd (en gecommit), niet
enkel in het geheugen van een chat.

---

## 0. Visie en vaste hoofdstukopbouw

**Doel.** Alle hoofdstukken van Cursus DDO 5 hebben dezelfde opbouw. De structuur is geïnspireerd op Serway (*Physics for Scientists and Engineers*): een inleiding, genummerde figuren, theorie met duidelijke begrippen, conceptvragen en voorbeelden, een samenvatting en oefeningen. De inhoud volgt het leerplan NatS (LPD). We gaan zo diep en ver mogelijk binnen het leerplan. Alles wat verder gaat dan het leerplan krijgt het label **Extra** en staat in een uitklapbare omgeving.

**Bronnen.** Interactie bepaalt het niveau en de inhoud. Serway levert de structuur en de meerwaarde. Serway-tekst wordt nooit overgenomen: we herschrijven alles naar eigen voorbeelden op middelbaar niveau.

### Vaste opbouw per hoofdstuk
1. **Inleiding** (`_inleiding.tex`): een korte probleemstelling of onderzoeksvraag, en de lijst **"Wat je na dit hoofdstuk moet kennen en kunnen"**, afgeleid uit het leerplan.
2. **Per theoriesectie:**
   - een genummerde figuur met bijschrift (`\label{fig:...}`), waar de tekst naar verwijst;
   - korte theorie, met begrippen in een `definition`, eigenschappen in een `proposition` en wetten en formules in een `proposition`;
   - aan het eind van de sectie minstens één korte **conceptvraag** (`question` met één juist antwoord) die de kern van de sectie toetst.
3. **Voorbeelden**: altijd het stramien Gegevens, Gevraagd, Oplossing. Optioneel een `remark` met titel "Denkstap": een conceptuele aanpak zonder formule, zoals het stramien van Serway (begrijpen, aanpak kiezen, uitwerken, controleren).
4. **Extra's**: alles buiten het leerplan krijgt "Extra:" in de titel en een `expandable=true`-omgeving. Voorbeeld: `\begin{remark}[expandable=true,title={Extra: potentiaal van een puntlading}]`.
5. **Samenvatting** (`_samenvatting.tex`): blokken met `\samenbox` voor de definities, de wetten en formules (met verwijzing naar de vergelijkingen via `\ref`) en de concepten.
6. **Oefeningen** (`_oefeningen`): reeks 1 (basis) en reeks 2 (moeilijker), van makkelijk naar moeilijk, met de bijbehorende `_1uur`-analyse.

### Kwaliteitscheck per hoofdstuk
- Elk LPD-doel van het hoofdstuk is aantoonbaar behandeld. Noteer per doel in welke sectie het staat.
- Elke sectie heeft een figuur (waar zinvol) en een conceptvraag.
- Geen em-dash, geen `\"`-accenten in titels, geen wiskunde in remarktitels.
- Alle `\ref`-verwijzingen werken (bij bouwen in VS Code controleren).

## 1. Architectuur

- **`Cursus_DDO_5.tex`** (`\documentclass[nonewpage]{xourse}`) is het hoofdbestand.
  Het bevat zelf geen inhoud, maar rijgt alle losse ximera-bestanden aaneen via
  `\activity{bestand.tex}`.
- **Elk los bestand** (inleiding, theorie, samenvatting, oefeningen) is een apart
  bestand met `\documentclass{ximera}`.
- Structuur binnen een `\part{...}` (= één hoofdstuk):
  1. `\chapterstyle` + `\activity{..._inleiding.tex}` — theorie-inleiding, telt als hoofdstuk.
  2. `\sectionstyle` + een reeks `\activity{...}` — losse leerstof-onderdelen (geen chapterbreak).
     Lange onderwerpen worden bewust in **2 aparte bestanden** gesplitst voor modulariteit.
  3. Nog steeds `\sectionstyle` — een `..._samenvatting.tex`.
  4. `\chapterstyle` + `\activity{..._oefeningen_inleiding.tex}` — inleiding op de oefeningen.
  5. `\sectionstyle` + oefeningen-onderdelen, **opgesplitst per type/moeilijkheidsgraad**
     (bv. `vragen`, `basis`, `1lijn`, `driehoek`), telkens **van makkelijk naar moeilijk**.

### Twee tracks: volledig en 1 uur

- Naast de volledige cursus (`Cursus_DDO_5.tex`) bestaat een lichtere variant
  (`Cursus_5de_1uur.tex`) voor de 1-uursklassen, met bestanden met suffix `_1` / `_1uur`.
- Uitgecommentarieerde stukken in die bestanden zijn **bewuste leerplanreducties**, geen fouten.
- Elk nieuw hoofdstuk krijgt een expliciete **`_1uur`-analyse**: per bestand
  hergebruiken, inkorten of weglaten.

### 6 BCTE (dubbele finaliteit)

- Cursusbestand `6de/Cursus_6BCTE.tex`. Moet een bestaand document aangepast worden voor 6 BCTE, dan komt er een **nieuwe versie met suffix `_6BCTE`** in `6de/` (in plaats van `_1` / `_1uur`). Het origineel blijft ongewijzigd (Daan, 22/12/26). Ook de labels krijgen de suffix `_6BCTE`.
- Elk hoofdstuk staat in een eigen `\part`, zoals in de 5de (Daan, 22/12/26).
- Wat ongewijzigd bruikbaar is, wordt gedeeld (bv. appendix via `../5de/`).
- Niveau: concrete contexten uit labo, ziekenhuis en industrie, korte zinnen, weinig formules. Kernfysica: massadefect en bindingsenergie bespreken, **geen berekeningen** (leerplan LPD 4 F). Grafiek bindingsenergie per nucleon en kernongevallen zijn Extra. De werking van de kerncentrale (onderdelen, regelkring, noodstop) is **leerstof**, ook al staat ze in het leerplan als Extra (Daan, 22/12/26).

### Bestandsnaamgeving

`<onderwerp>_<subonderdeel>.tex` voor theorie, `<onderwerp>oef_<type>.tex` voor
oefeningen (let op: **geen underscore** tussen onderwerp en `oef`).
Bestanden van de **appendix** krijgen het voorvoegsel `appendix_`, zodat ze samen staan in de map: `appendix_<onderwerp>_<subonderdeel>.tex` (bv. `appendix_vectoren_som.tex`, `appendix_energie_arbeid.tex`). Verwijs ernaar met die volledige naam in `\verwijs`.
Voorbeeld hoofdstuk "elektrisch veld":
```
elektrischveld_inleiding.tex
elektrischveld_puntlading.tex
elektrischveld_veldlijnen.tex
elektrischveld_materie_in_veld.tex
elektrischveld_samenvatting.tex
elektrischveldoef_inleiding.tex
elektrischveldoef_vragen.tex
elektrischveldoef_basis.tex
elektrischveldoef_1lijn.tex
elektrischveldoef_driehoek.tex
```

### `xmPreamble.tex`

Gedeelde preamble met o.a.:
- `siunitx` met Franse/Belgische locale (komma als decimaalteken)
- **TikZ-stijlen en macro's** (ladingen, vectoren, veldlijnen — zie ook §4):
  - Ladingen: `\poslading{naam}{coord}` / `\neglading{naam}{coord}` (definiëren meteen de node en tekenen de lading; optioneel ander label via `\poslading[label]{naam}{coord}`). Zijn de punten al gedefinieerd via `tkz-euclide` (`\tkzDefPoint`), gebruik dan rechtstreeks `\node[poslading] at (punt) {$+$};`.
  - Vectoren: `\drawvector[stijl]{startlabel}{doellabel}{lengte in cm}{label}` (standaardstijl `vector`) tekent een vector met een **eigen, vaste lengte** in de richting van het doelpunt. Optelling (parallellogrammethode, met stippellijn-hulplijnen): `\addvectors[stijl]{oorsprong}{eindpunt1}{eindpunt2}{label}`.
  - Stijlnaamgeving per grootheid: de volle-kleur-stijl heet naar de grootheid zelf (`positie`, `snelheid`, `kracht`, `versnelling`, `Evector`, `Mvector`), de bijhorende `...component`-variant heeft een lichtere vulling/tekstopacity voor deelvectoren (`snelheidcomponent`, `krachtcomponent`, `versnellingcomponent`, `Evectorcomponent`, `Mvectorcomponent`). Een resultante die zich moet onderscheiden van haar componenten krijgt de stijl `resulterendekracht` (zelfde kleurfamilie, iets donkerder/dikker) i.p.v. een willekeurige andere kleur.
  - Veldlijnen: `Eveldlijn` / `Mveldlijn` — via `decorations.markings` staat de pijl in het **midden** van de lijn, niet op het uiteinde.
  - `\R` is niet langer nodig om ladingcirkels te tekenen (dat zit vast in de `poslading`/`neglading`-stijl, `minimum size=6mm`), maar kan nog gebruikt worden voor verticale label-offsets boven een lading.
  - Bij een `tikzpicture[scale=X]` met X ≠ 1: voeg `transform shape` toe aan de opties, anders schalen de ladingsnodes niet mee met de rest van de figuur.
  - Magnetisme: `stroom` (stijl voor de stroomzin langs een draad), `\stroomuit{naam}{coord}` / `\stroomin{naam}{coord}` (draad loodrecht op het blad, stroom uit/in het blad, als node), `\staafmagneet[lengte]{naam}{midden}{hoek}` (N rood, Z grijs; maakt de punten `naam`, `naam-N`, `naam-Z`) en `\kompasnaald[lengte]{midden}{hoek}` (rode punt = N). `Mveldlijn` heeft geen `fill`, zodat ook kromme veldlijnen (`plot[smooth]`) niet worden opgevuld.
  - Veldlijnen met de gecentreerde pijl (`Eveldlijn`, `Mveldlijn`) geven bij sommige `scale`-waarden een *Dimension too large*-fout: teken zulke figuren liever op ware grootte (zonder `scale`). Dezelfde fout kan komen van een veldlijn met een formule en `plot[smooth, domain=...]`: laat daar `smooth` weg en neem `samples=100` (22/12/26, `lorentzkracht_lading.tex`). Exacte veldlijnpatronen (staafmagneet, spoel, ...) worden in Python berekend en als `plot[smooth] coordinates {...}` in de figuur gezet.
- **Tabellen**: `tabular` met `\toprule`, `\midrule` en `\bottomrule` (geen verticale lijnen). In html komt de opmaak uit `global.css` en niet uit LaTeX: de eerste rij wordt altijd de hoofding, een rij uit één `\multicolumn` een tussentitel. Een tabel met figuren in de eerste rij (figuren naast elkaar) krijgt geen lijnen. Kleuren of lijnen aanpassen doe je enkel in `global.css`, niet per tabel.
- `\samenbox{titel}{tekst}`, `\nl`, `\mylink`
- `tkz-euclide` voor driehoeken/hoeken (`\tkzDefPoint`, `\tkzDrawPolygon`, `\tkzFillAngle`, ...)

---

## 2. Documenttypes: verplichte structuur per type

### a) Hoofdstuk-inleiding (`_inleiding.tex`, chapterstyle)
```latex
\documentclass{ximera}
\title{...}
\author{Daan Lipkens}
\begin{document}
\begin{abstract} ... \end{abstract}
\maketitle
\label{hoofdstuk:...}
\section*{Inleiding}   % ONGENUMMERD
... lopende tekst, preview van het hoofdstuk ...
\end{document}
```

### b) Theorie-onderdeel (`_onderwerp.tex`, sectionstyle)
- `\section{}` / `\subsection{}` voor structuur.
- `definition` / `theorem` / `proposition` / `remark` met `[foldable=true,title={...}]`
  of `[expandable=true]` — **altijd voluit `=true`, nooit de kale vlag**.
- `\nl` direct na de opening van zo'n omgeving (nodig voor correcte newline).
- `example[foldable=true,title={...}]` voor uitgewerkte voorbeelden/toepassingen.
- Eigenschappen (bv. "loodrecht op de equipotentiaaloppervlakken") staan in een `proposition`, niet in een `remark`.
- Stellingen en wetten gebruik je als `proposition`, niet als `theorem`.
- Nergens een em-dash (—) in lopende tekst, ook niet in `remark`- of `example`-omgevingen. Gebruik een komma, dubbele punt of haakjes.
- Quisvragen: `\begin{question}` **rechtstreeks** in de tekst (zie §3, geen `onlineOnly`).

### c) Samenvatting (`_samenvatting.tex`)
```latex
\begin{abstract} ... \end{abstract}

\begin{onlineOnly}%voor bladindeling
    \maketitle
\end{onlineOnly}

\newgeometry{left=3cm,bottom=0.1cm}
\pagestyle{empty}

\begin{conclusion}[title={Samenvatting}]\nl

\samenbox{Titel blok 1}{ ... }
\samenbox{Titel blok 2}{ ... }

\end{conclusion}

\restoregeometry
\pagestyle{plain}
```
**Let op:** `\maketitle` staat in `onlineOnly` (i.v.m. bladindeling bij afdrukken),
`\nl` na `\begin{conclusion}[...]`, en de marge is `left=3cm,bottom=0.1cm`
(**niet** een symmetrische `margin=...`).

### d) Oefeningen-inleiding (`oef_inleiding.tex`, chapterstyle)
Kort: titel, abstract, `\maketitle`, één inleidende zin over wat volgt. Geen `\section*{Inleiding}` nodig hier (dit is puur een korte aankondiging, geen theorie).

### e) Oefeningen-onderdelen (`oef_<type>.tex`, sectionstyle)
- Enkelvoudige oefening → alles in `\begin{exercise}...\end{exercise}`.
- Meerdelige oefening → gedeelde context/gegevens bovenaan in `exercise`,
  elke deelvraag in een eigen `\begin{question}...\end{question}` met eigen
  hint(s), antwoordveld en `solution`.
- Oplossingen volgen het vaste stramien: `\underline{Gegevens:}` (align-blok),
  `\underline{Gevraagd:}`, `\underline{Oplossing:}` met `align*`-berekening.
- **Oefeningen binnen één bestand staan van makkelijk naar moeilijk.**

---

## 3. Syntax-regels (harde eisen)

| Regel | Voorbeeld |
|---|---|
| Eenheden altijd romein, met dunne spatie | `4{,}0 \cdot 10^{6} \, \mathrm{N/C}` |
| Decimalen met komma in wiskundemodus | `2{,}0 \cdot 10^{-6}` |
| `foldable=true` / `expandable=true` voluit | nooit kale `[foldable]` |
| `\section*{Inleiding}` ongenummerd | enkel in hoofdstuk-inleidingen |
| **`onlineOnly` NOOIT rond quizinhoud** | geen `multipleChoice`/`wordChoice`/`hint`/`solution` in `onlineOnly` — dat moet zowel online als in de PDF zichtbaar zijn |
| `onlineOnly` wél voor: | video's, en `\maketitle` in samenvattingen (bladindeling) |
| Meerdelige oefening | gedeelde gegevens in `exercise`, elke deelvraag een eigen `question` |

### Keuzevragen: welke omgeving?
- **Alle juiste antwoorden moeten aangeduid worden**: `selectAll` (dit is meestal het geval). Enkel correct als alle correcte antwoorden zijn aangeduid.
- **1 juist antwoord is genoeg** (ook bij meerdere `[correct]`-opties): `wordChoice` of `multipleChoice`. Beide werken hetzelfde qua nakijken; de keuze hangt van de lay-out af.
  - `wordChoice`: dropdown-menu, inline in een zin.
  - `multipleChoice`: alle opties onder elkaar, als apart antwoord.

### Hints: filosofie
- Een hint is een duw in de rug voor een **tussenstap** in een **lastig, meerstappen-probleem**,
  voor wie vastzit — **geen** rechtstreekse vermelding van de te gebruiken formule
  (dus niet: *"Gebruik $F=QE$."*).
- **Eenvoudige, éántraps-oefeningen hebben vaak helemaal geen hint nodig.**
- Bij hints wél toegestaan/gewenst: een conceptuele vraag die het denkproces op gang
  brengt (*"Wat gebeurt er met de richting van de kracht als je het teken van de lading omdraait?"*),
  of een aanwijzing over **welke tussenstap** nog ontbreekt (*"Je hebt nog $r_{23}$ nodig. Hoe vind je die in deze driehoek?"*).
- Bij een meerdelige oefening blijft de vraagtekst zelf kort; procedurele instructies
  zoals *"maak eerst een tekening van ..."* horen in een `\hint`, niet in de hoofdvraag.

### Eenheden in opgaven en oplossingen
- De opgave mag "vriendelijke" eenheden met voorvoegsel gebruiken (`$+1{,}5\,\mathrm{\mu C}$`,
  `$3{,}0\,\mathrm{dm}$`); in het `\underline{Gegevens:}`-blok wordt omgezet naar SI (C, m).
- **Varieer de voorvoegsels** over opeenvolgende oefeningen (mC, µC, nC, cm, dm, ...),
  niet steeds dezelfde eenheid of notatie.
- Altijd `\,` vóór `\mathrm`, ook bij voorvoegsels: `4{,}0\,\mathrm{dm}`, niet `4{,}0\mathrm{dm}`.
- Eenheden **in elke tussenstap** meenemen, niet enkel bij het eindantwoord:
  `\sqrt{(0{,}899\,\mathrm{N})^2 + (0{,}899\,\mathrm{N})^2}`.

### Afronding, antwoordvelden en tolerantie
- Antwoorden altijd op het **juiste aantal beduidende cijfers** (afgeleid uit de gegevens), ook in het antwoordveld: `3{,}3 \, \mathrm{m/s^2}`, niet `3{,}27 \, \mathrm{m/s^2}`. In de `\answer{}` schrijf je de decimale punt (`3.3`).
- De **tolerantie** van een `\answer` is **2,5 % van het antwoord** (afgerond op een beduidend cijfer), zodat ook wie met afgeronde tussenwaarden werkt en dezelfde juiste methode gebruikt, het juiste antwoord krijgt. Voorbeeld: `tolerance=0.08` bij `3.3`.

### Eindantwoorden in oplossingen
- Elk eindantwoord in een oplossing staat in een `\boxed{}`.
- Eindantwoorden zijn in **standaardvorm**: juist aantal beduidende cijfers, wetenschappelijke schrijfwijze (`\cdot 10^{n}`) en S.I.-eenheden, bv. `\boxed{3{,}5\cdot 10^{1} \, \mathrm{N}}`. Enkel waar we bewust van S.I. afwijken, wijken we ook hier af.
- In het antwoordveld van de digitale check (`\answer{}`) staat het antwoord **niet** in wetenschappelijke notatie, maar als gewone decimale waarde met het juiste aantal beduidende cijfers, bv. `\answer{35}` voor `3{,}5\cdot 10^{1}`.
- Dit geldt voor alle documenten (oefeningen, theorie, samenvattingen).
- Eindantwoorden in S.I.-eenheden: zet cm, g of andere afgeleide eenheden om naar m, kg, N, s (bv. `\boxed{1{,}5\cdot 10^{-1} \, \mathrm{m}}`, niet `15 cm`). Het antwoordveld krijgt dan `0.15` met eenheid m.

### Stelsels van vergelijkingen oplossen
- Oplossingen lossen een stelsel op via **substitutie**, niet door vergelijkingen op te tellen. Leerlingen gebruiken vooral substitutie, dus die aanpak volgen we ook in de uitwerkingen.

### Leesbaarheid van uitwerkingen
- Schrijf voor leerlingen: korte zinnen, een consistente stijl binnen één uitwerking (onpersoonlijk, gebiedende wijs of "we", niet door elkaar) en de naam van de methode waar je ze gebruikt (bv. substitutie).
- Zet voor elke stap in een uitwerking kort de reden: waarom gebruik je deze vergelijking of wet?
- Controleer elke tekst op spelling en taal, en laat geen symbolen zonder uitleg staan.

### Notatie (elektriciteit)
- De coulombconstante noteren we overal als `k`, nooit als `k_e`.
- Potentiële elektrische energie: in de tekst `E_{\text{pot}}`; een opmerking vermeldt dat ook `E_{p,e}` en `E_{\text{pot},e}` gebruikt worden.
- **Potentiaal in J/C, spanning in V** (1 en 2 uur), om het verschil tussen een potentiaal in één punt en een spanning tussen twee punten te tonen. Ook in antwoordvelden en tussenstappen.
- Spreek van **spanning** of **potentiaalverschil**, nooit van "spanningsverschil".
- Arbeid van een constante kracht zoals in de tweede graad: `W = +F \cdot \Delta x` (zelfde zin) of `W = -F \cdot \Delta x` (tegengestelde zin), met `F` en `\Delta x` als groottes.
- Ampèremeter en voltmeter in circuitikz zonder pijl: `to[rmeter, t=A]` en `to[rmeter, t=V]` (niet `ammeter`/`voltmeter`, die tekenen een pijl).
- In een berekening met vermenigvuldigingen schrijf je de eenheid N/C als breuk: `500 \, \frac{\mathrm{N}}{\mathrm{C}} \cdot 0{,}15 \, \mathrm{m}` (duidelijker dan `\mathrm{N/C} \cdot`). In de gegevens en in een noemer blijft `\mathrm{N/C}`.
- Kinetische energie noteren we als `E_{\text{kin}} = \frac{m \cdot v^2}{2}`.
- Schrappen in een breuk met `\cancel{...}` (package `cancel`, zit in de preamble; online via MathJax).

### Gedeelde bestanden 1 uur en 2 uur
- Houd 1 uur en 2 uur zo veel mogelijk gelijk: wat voor beide geldt, staat in één gedeeld bestand (zonder suffix). Wat enkel voor 2 uur geldt, komt in een **apart bestand** dat enkel in `Cursus_DDO_5.tex` staat (bv. `potentiaal_spanningspijl_kinetische_energie.tex`, `potentiaaloef_energie_kinetisch.tex`), in plaats van een `_1uur`-kopie van het hele bestand.
- De appendix `appendix_exponentieel_*` (exponentiële functies en logaritmen) staat in `5de/` en wordt gedeeld door alle cursussen van de 5de en de 6de. Zet er dus geen `\verwijs` in naar hoofdstukken die niet in elke cursus staan. Verwijs ernaar vanuit de vervalwet, de decibelschaal enzovoort (22/12/26).
- Geen wiskunde (`$...$`) in de `title={...}` van een theorieblok: dan verschijnt "title=" in de pdf (22/12/26).
- Leerstof die niet in het leerplan staat maar wel nuttig is als herhaling uit de tweede graad (bv. meten van spanning, spanningsbronnen), gaat naar de **appendix**, voor 1 en 2 uur.
- 1 uur, hoofdstuk potentiaal (LPD 4 F): enkel arbeid en potentiële energie, geen kinetische energie en geen spanningspijl.

### Extra en oefeningen
- Het label **Extra** gebruiken we enkel in de theorie. Oefeningen krijgen geen Extra-label.
- Een volledig onderdeel dat voor 1 uur Extra is maar gedeeld wordt met 2 uur, staat toch in de 1-uurscursus (met `%Extra voor 1 uur` achter de `\activity`) en krijgt bovenaan een `remark` met titel "Extra voor 1 uur fysica" (22/12/26, bv. `radioactiviteit_eigenschappen`, `dosis_grootheden`).
- Verschilt de inhoud van een hoofdstuk tussen 1 uur en 2 uur, dan krijgt de 1uur-cursus een eigen inleiding (`..._inleiding_1uur.tex`) die enkel aankondigt wat er ook in staat.

### Notatie (magnetisme)
- De magnetische kracht heet **lorentzkracht**, $F_L$ (vector $\vec{F}_L$). De internationale betekenis (som van elektrische en magnetische kracht) is Extra.
- Zin van de lorentzkracht met de **pistoolregel** (rechterhand): duim = kracht, wijsvinger = stroomzin of snelheid van een positieve lading, middenvinger = magnetisch veld. Negatieve lading: zin omkeren.
- Inductie: $U_i$, $I_i$ en $\vec{B}_i$ (geïnduceerd). Wet van Lenz altijd uitleggen door van gevolg naar oorzaak te redeneren ("de natuur werkt de verandering tegen"): (1) stijgt of daalt de flux, (2) hoe moet $\vec{B}_i$ staan om dat tegen te werken, (3) rechterhandregel geeft de zin van $I_i$ als de kring gesloten is, (4) daaruit de polariteit van $U_i$.

### Notatie (mechanica)
| Grootheid | Notatie | Vector |
|---|---|---|
| Dynamische / statische wrijving | `F_{w,d}`, `F_{w,s}` (evt. `F_{w,d,A}`, `F_{w,s,\max}`) — nooit `f` | `\vec{\mathbf{F}}_{w,d}` |
| Normaalkracht | `F_N` — nooit `N` | `\vec{\mathbf{F}}_{N}` |
| Trek-/spankracht | `F_t` — nooit `T` | `\vec{\mathbf{F}}_{t}` |

### Notatie (kernfysica)
- Nucliden en deeltjes in kernreacties met het pakket `mhchem` (in de preamble): `$\ce{^{235}_{92}U}$`, `$\ce{^{1}_{0}n}$`, `$\ce{^{0}_{-1}e}$`, `$\ce{^{4}_{2}He}$`. Online werkt dat via de MathJax-extensie mhchem. De algemene vorm schrijf je zonder `\ce`: `${}^{A}_{Z}\mathrm{X}$`. In lopende tekst ook X-A (U-235, C-14).
- Antideeltjes met een streep (`\bar{\mathrm{p}}`, `\bar{\mathrm{u}}`), behalve als het ladingsteken het verschil toont (`\mathrm{e}^+`).
- Massa's van nucliden in u en energieën in MeV (bewuste afwijking van SI), ook in eindantwoorden. In kernfysica geldt de regel van de beduidende cijfers niet: reken met de gegeven decimalen.
- Gegevens van nucliden (atoommassa, halveringstijd, verval) komen uit de tabel met nucliden `appendix_gegevens_nucliden.tex` (AME2020, IUPAC, NUBASE2020, ICRP-107; gegenereerd met `gen_nuclidetabel.py`, enkel de tabel zodat ze als één pdf te downloaden is). De tabel bevat bewust geen dochterkern: leerlingen bepalen die zelf (Daan, 22/12/26). Theorie en oefeningen gebruiken exact die waarden (atoommassa's op 6 decimalen, $m_p = 1{,}007276\,\mathrm{u}$, $m_n = 1{,}008665\,\mathrm{u}$, $m_e = 0{,}000549\,\mathrm{u}$). Een nieuwe nuclide in een oefening voeg je eerst aan die tabel toe.
- Begrippen: massadeficit (vermeld dat ook "massadefect" gebruikt wordt) en specifieke bindingsenergie (SBE). Het leerplan spreekt van specifieke rustenergie: een remark legt het verband.

### Typografie en commentaar
- **Geen komma voor "en"**, behalve aan het einde van een bijzin (bv. "als ze dezelfde zin hebben, en ..."). Ook niet in een opsomming ("A, B en C").
- **Geen puntkomma (;)** en **geen gedachtestreepje (– of —)**. Maak er twee zinnen van of gebruik een dubbele punt. Ook niet aan het einde van items in een lijst.
- Bijzinnen staan tussen **komma's**, niet tussen haakjes. Haakjes gebruik je enkel voor een korte verduidelijking, bv. `(RP)` of `(met behoud van teken)`.
- In lopende tekst **geen em-dash (—) en geen curly quotes** ("" ''); enkel gewone
  koppeltekens/apostrofs of LaTeX-constructies. (In decoratieve `%———`-scheidingslijnen
  tussen oefeningen mag het wel.)
- Datumcommentaar numeriek: `%verbeterd 9/9/26` of `%nagekeken 9/9/26`, geen voluit
  geschreven maandnamen.

### Kruisverwijzingen en voettekst
- **Verwijzingen naar een ander bestand** (een andere `\activity`) gebeuren met `\verwijs[tekst voor html]{label}{bestandsnaam zonder .tex}`, nooit met `\ref`/`\eqref`. Online wordt elke activity apart gecompileerd, waardoor `\ref` naar een label in een ander bestand `??` geeft. `\verwijs` geeft in de PDF een gewone `\ref` en online een link naar de pagina van het andere bestand. Voorbeeld: `zie~\verwijs[Permanente magneten]{sec:permanente-magneten}{magnetisme_permanente_magneten}`. Kies de tekst zo dat de zin online ook klopt (bv. `figuur~\verwijs[in Het magnetisch veld en veldlijnen]{fig:...}{magnetisme_veld}`).
- `\ref` en `\eqref` blijven gewoon voor verwijzingen binnen hetzelfde bestand. Online werkt enkel het **eerste** label van een `align`: zet elke formule waarnaar je verwijst in een eigen `equation` (22/12/26).
- **Naar een heel hoofdstuk of onderdeel (activity) verwijzen**: zet een `\label{...}` direct na `\maketitle` (`hoofdstuk:...` bij een hoofdstuk, `ond:<bestandsnaam>` bij een onderdeel, `app:...` bij een onderdeel van de appendix) en verwijs met `\verwijs`. De preamble zorgt dat zo'n label het nummer van het hoofdstuk (bv. 17) of het onderdeel (bv. 17.2) krijgt. Een label bij een `\section` binnen een activity geeft enkel het nummer op de webpagina (bv. 1.1) en is in de pdf dubbelzinnig: gebruik dat niet voor verwijzingen naar een ander bestand.
- **Nummering (PDF)**: per sectie, `<hoofdstuk>.<sectie>.<nr>` (Voorbeeld 2.5.1, Figuur 2.5.2, Oefening 3.3.1, deelvraag in een oefening 3.3.1.a; een losse vraag blijft Vraag 2.1.1); elke oefening/losse vraag krijgt links een blauwe lijn (een breekbare tcolorbox met enkel een linkerrand, stijl `xmvraagbalk` in de preamble; geen changebar, want die respecteert de paginagrenzen niet); pagina's `<hoofdstuk>.<pagina>` (p. 3.4), elk hoofdstuk op een nieuwe pagina. Online begint elke pagina opnieuw bij 1, zodat het laatste cijfer in de pdf het nummer op de webpagina is. Geregeld in `xmPreamble.tex` (blok *Nummering per sectie*), enkel voor de xourse-pdf. Nummers dus **nooit hard in de tekst** zetten: altijd `\ref`/`\verwijs`.
- Verwijzen naar een hoofdstuk dat nog niet bestaat: gewone tekst (bv. "in het hoofdstuk over deeltjesfysica"), geen label.
- Belangrijke `\section`-koppen krijgen een label, bv.
  `\section{Tribo-elektrisch effect}\label{sec:tribo-elektrisch-effect}`, zodat de
  hoofdstuk-inleiding ernaar kan verwijzen met `\ref{}`.
- Een stuk zonder eigen `\section` erft de voettekst van de vorige sectie: elk logisch
  inhoudsblok heeft dus een eigen `\section` nodig om de voettekst correct te resetten.

---

## 4. Afbeeldingen

- Pad per hoofdstuk: `pic5/elektriciteit/<onderwerp>/` (bv. `pic5/elektriciteit/veld/`).
- **Figuren uit de bronnen (Interactie, Serway) of van het internet** mogen gebruikt worden, mits de bron duidelijk vermeld staat in het bijschrift, bv. `\caption{... Bron: Interactie, T1 H3, p.~43.}`. Bij internetbeelden controleer je de licentie en vermeld je die ook.
- **Foto's van het internet**: enkel van Wikimedia Commons met een vrije licentie (CC BY, CC BY-SA, CC0 of publiek domein). Bestand in `xmPictures/pic5/<thema>/` met een Nederlandse naam; boven de figuur een commentaarregel `% bron: <url van de Commons-pagina>`; direct onder `\includegraphics` de macro `\fotobron{<auteur>}{<licentie>}{<url>}` (niet in het bijschrift, dat blijft inhoudelijk); en een regel in `5de/bibliografie_52.tex`, sectie *Bronnen van afbeeldingen*. Sjabloon: README, template 5. Geen scans uit Interactie of Serway (publieke repo en website) en geen foto's waarop een bekende persoon herkenbaar is.
- **Voorkeur**: een eigen TikZ-herwerking van de figuur, met de stijlen uit de preamble. Dat is op het gebied van auteursrecht de veiligste optie.
- **Werkwijze bij een nieuwe foto**: de bestandsnaam staat in `pic5/<onderwerp>/` (zie §4). Boven de `\includegraphics` komt een commentaarregel met de bron-URL (`% bron: https://commons.wikimedia.org/wiki/File:...`). In het bijschrift staan de auteur en de licentie, bv. `Bron: Jan Ainali, Wikimedia Commons, CC BY 3.0.`
- **Elke figuur krijgt een verwijzing in de lopende tekst** (`figuur~\ref{fig:...}` of `\verwijs`), ook een foto die enkel illustreert. Plaats de figuur na de tekst die ze uitlegt; in een `example`/`remark` komen grote figuren na de uitleg, zodat het kader over een paginagrens kan breken.
- Een bronvermelding maakt een figuur niet automatisch toegelaten voor publicatie. Bij twijfel over het gebruik van een figuur in de gepubliceerde cursus, overleg je eerst.
- Voorkeur: **originele TikZ-tekeningen**, rechtstreeks in de `.tex`-bestanden,
  met de stijlen en macro's uit `xmPreamble.tex` (`\poslading`/`\neglading`,
  `\drawvector`, `\addvectors`, `kracht`/`krachtcomponent`/`resulterendekracht`,
  `Evector`/`Evectorcomponent`/`Eveldlijn`, `Mvector`/`Mvectorcomponent`/`Mveldlijn`, ...).
  Dit vermijdt zowel auteursrechtproblemen als het beheer van losse beeldbestanden.
- Nooit lokale `\tikzset{charge+/...}`, `force/...`-definities in losse figuren:
  altijd de gedeelde preamble-stijlen gebruiken.

### TikZ-regels
- Ladingen eerst plaatsen (`\poslading`/`\neglading`), pas daarna `\drawvector` of
  `\draw[kracht]` die eraan verankeren (de macro's maken de node aan).
- `\drawvector`: positieve lengte = naar het doel (aantrekking), negatieve lengte =
  ervan weg (afstoting). Vaste hoek via een hulppunt, bv. `(q1)+(60:1)`. Startanker mag
  een randpunt zijn (`Q1.west`).
- `\addvectors` gebruikt de **eindpunten** van de getekende vectoren, niet hun startlabels.
- Schaalconventie: coördinaten = **10× de echte afstand in meter**, zodat de
  ladingcirkels proportioneel kloppen.
- Bij `scale=X` (X ≠ 1) altijd `transform shape` toevoegen.
- Labels naast een lading (Q1, Q2, ...) op **2,5 mm / 6 pt** afstand, bv.
  `\tkzLabelPoint[below left=2.5mm](A){$Q_{1}$}`.

### Krachtendiagrammen in oplossingen
- Lichamen als **puntmassa** (een punt) met label ernaast (bv. $m_1$), zodat vectoren
  niet achter blokken verdwijnen.
- Krachten ontbinden in componenten waar dat helpt (bv. helling).
- **Assen** (positie-assen `x`/`y`) zijn lang genoeg om niet op een korte vector te lijken, en worden **lichter gedrukt** (`draw=black!50, text=black!50`) zodat ze niet concurreren met de krachtvectoren. Dit geldt voor elke as, ook als er maar één as getekend is.
- **Genummerde vergelijkingen** in een oplossing krijgen een label via `\tag{blok 1}` (of `\tag{...}` naar keuze) binnen de `align*`-omgeving, zodat ernaar verwezen kan worden in de uitwerking.
- Gekozen assen (x/y met positieve zin) naast de tekening, met de vermelding
  *"Schets (niet op schaal)"*.
- Geen vectoren die enkel uit een pijlpunt bestaan: liever niet op schaal, met een
  leesbare minimumlengte.
- Een pijl die een **grootheid** voorstelt (bv. de snelheid van een uitgezonden deeltje) is altijd een vector: de stijl van die grootheid uit de preamble (`snelheid`, `kracht`, ...) en een label met vectorpijl ($\vec{v}$, $\vec{F}$). Daan, 22/12/26.
- Een golflijn (foton, gammastraling) is geen vector. Schematische pijlen (reactie- of processtap, stroomschema, bundel, verschuiving op een kaart) blijven dunne zwarte of gekleurde pijlen zonder vectorlabel.
- Staan meerdere deelfiguren naast elkaar, zet dan een lichte stippellijn (`dashed, black!40`) ertussen, zodat een pijl niet naar de volgende deelfiguur lijkt te wijzen.

### Oefeningen op basis van veldlijnfiguren
- **Rekenoefeningen** op een veldlijnentekening: enkel met een **homogeen veld**.
- Zuiver **conceptuele** vragen (redeneren, geen rekenwerk) mogen ook andere
  veldlijnbeelden gebruiken (puntlading, dipool).

### Uitzondering
- Enkel wanneer een tekening echt te complex is voor TikZ, een `\includegraphics`
  placeholder met een `% TIP:`-commentaar naar een vergelijkbare (niet over te nemen) bronfiguur.

---

## 5. Bronnenbeleid

- **Hoofdbron**: *Interactie* (oud handboek, niet meer verkocht) — leidt de opbouw en
  voorbeeldtypes van elk hoofdstuk.
- **Aanvullend/inspiratie**: Serway, *Physics for Scientists and Engineers*, 7th ed.,
  voor niveau, "Quick Quiz"-stijl en extra oefeningen, maar dieper dan het leerplan vereist.
- **Algemene bron**: KU Leuven, *Blik op fysica* (cursus voorkennis),
  <https://set.kuleuven.be/voorkennis/blik-op-fysica/cursus/cursus> en de pagina's waarnaar
  die linkt. Voor alle thema's te raadplegen: vakinhoud controleren, uitleg en opbouw,
  ideeën voor oefeningen. De site blokkeert automatisch ophalen (robots.txt): Daan bewaart
  de relevante pagina's als pdf in `~/Ximera/Bronnen/KU Leuven Blik op fysica/`.
- Alle bronnen: **nooit letterlijk overnemen** (tekst of cijfer-configuraties). Figuren zie §4.
  Altijd herschrijven/herwerken naar eigen voorbeelden op middelbare-schoolniveau.
- **Uitzondering: examenvragen** (Daan, 22/12/26). Vragen uit het toelatingsexamen (arts, tandarts, dierenarts) en uit de 2de ronde van de fysica-olympiade worden wel **letterlijk** overgenomen, met hun figuren.
  - Eén apart bestand per hoofdstuk, na de laatste oefenreeks: `<onderwerp>oef_toelatingsexamen.tex` en `<onderwerp>oef_olympiade.tex`. Figuren in `xmPictures/pic5/toelatingsexamen/` (naam `te<jaar><arts|tand|dier|jul|aug>_<vraag>.png`).
  - Bovenaan het bestand `\toelatingsexamenintro`, bovenaan elke vraag `\toelatingsexamen{arts 2024}{4}` (examen en jaar, vraagnummer fysica). Beide macro's staan in de preamble en bevatten de verplichte bronregel en de zin over de verantwoordelijkheid: niet inkorten.
  - De opgave houdt de notatie en de leestekens van het examen, ook als die afwijken van deze stijlgids. De oplossing is eigen werk in de huisstijl. Het juiste antwoord is het officiële antwoord.
  - Voorwaarden van de overheid: enkel voor pedagogisch gebruik als voorbereiding op het toelatingsexamen, bij elk hergebruik de exacte bronregel en de vermelding dat de verantwoordelijkheid bij de auteur ligt. Voor de olympiade (VONW): overname in leer- of handboeken mag met bronvermelding.
  - Originele bundels, de vragen per thema (ook voor het 6de) en de antwoorden: `~/Ximera/Bronnen/Examenoefeningen/`. Enkel vragen gebruiken die in een originele bundel staan, nooit uit het geheugen reconstrueren.
- **Leerplanbeperking** (NatS, oktober 2024, LPD 2/3 F): elektrische krachtwerking en
  elektrisch veld blijven beperkt tot ladingen **in lijn** of **onder een rechte hoek
  (stelling van Pythagoras)**. Willekeurige (scalene) driehoeken met cosinusregel op
  een niet-rechte hoek horen niet tot de basisleerstof — enkel gelijkzijdige driehoek/vierkant
  als verdieping voor sterkere leerlingen, duidelijk gelabeld als extra.
- Ook de potentiaal van een puntlading ($V = kQ/r$) is **"Extra"** (verdieping),
  duidelijk zo gelabeld.
- Magnetisme (LPD 5/6 F): de oorzaak van magnetisme in materie (baanbeweging en spin van elektronen) en het gedrag van ferromagnetische stoffen, uitgelegd met elementaire magneetjes, zijn **gewone leerstof** (afspraak 22/12/26). Weissgebieden, curietemperatuur en para- en diamagnetisme zijn **Extra**. De term "magnetische influentie" staat één keer (in de definitie); elders spreken we van magnetisering.
- Altijd eerst het leerplan checken vóór er inhoud wordt toegevoegd.
- Bronmateriaal (scans Interactie, Serway, leerplan) staat in een aparte map
  **naast** de repo (`~/Ximera/Bronnen/`, per hoofdstuk), **nooit in de repo**
  (auteursrecht: die gaat naar GitHub).

---

## 6. Werkwijze die goed werkt

1. Eerst **bestaande bestanden nalezen en herschrijven** naar de conventies hierboven,
   pas daarna **nieuwe bestanden** toevoegen.
2. **Alle numerieke antwoorden vooraf verifiëren** (bv. met Python) vóór ze in een
   `.tex`-bestand komen.
3. Nieuwe TikZ-figuren **compileren en visueel controleren** (pdflatex + pdftoppm)
   vóór ze in het definitieve bestand komen.
4. Oefeningen binnen eenzelfde bestand **aantoonbaar oplopend** in moeilijkheidsgraad;
   bij twijfel een korte rationale geven voor de volgorde.
5. Testcompilaties (TikZ-controles) gebeuren in een aparte scratchmap, niet in de
   cursusmap. De echte PDF/HTML-builds gebeuren via de VS Code-taken (PDF/HTML/Bake).
6. Claude bewerkt de `.tex`-bestanden rechtstreeks in de map; Daan bekijkt de
   wijzigingen als diff in VS Code (Source Control) en commit zelf.
   **Commit vóór een sessie**, zodat de diff nadien enkel Claudes wijzigingen toont.
7. **Stand van zaken bijhouden**: telkens een hoofdstuk (of een `_1uur`-versie) geschreven,
   aangepast of nagekeken is, meteen bijwerken:
   - `5de/inleiding_stand_51.tex` (1 uur) en/of `5de/inleiding_stand_52.tex` (2 uur),
     voor de leerlingen (+ datumcommentaar aanpassen);
   - de TODO en de tabel "Stand van zaken" in `README.md`.
8. **Blauwdruk vóór een nieuw hoofdstuk**: eerst een structuurontwerp in `Fysica/blauwdrukken/blauwdruk_<onderwerp>.md`, pas daarna `.tex`-bestanden. Een blauwdruk bevat:
   - het leerplan **naast elkaar voor 1 uur en 2 uur** (LPD, wenken = leerstof, "Extra:" = Extra) en wat daaruit volgt;
   - notatie en keuzes, de lijst "Wat je na dit hoofdstuk moet kennen en kunnen";
   - de bestanden (tabel met kolommen 2 uur / 1 uur) en per bestand de secties, theorieblokken, figuren, conceptvragen, voorbeelden en Extra's;
   - samenvatting en oefenreeksen, de `_1uur`-analyse, het `\activity`-blok voor beide cursusbestanden, nodige TikZ-uitbreidingen, bronnen (pagina's) en open punten.

---

## 7. Tips om tokens te besparen

- **Eén chat per hoofdstuk of per bestand(groep)**, niet één lange doorlopende chat.
  Noem in de chat welke bestanden en welk bronhoofdstuk relevant zijn; Claude leest
  dan enkel die uit de map.
- **Tekst/oefeningen** en **TikZ-figuren** in aparte chats: figuren vragen veel
  compileer-heen-en-weer.
- **Feedback bundelen** in één bericht in plaats van per bestand een correctierondje.
- **Atomaire taken**: één of enkele bestanden per keer, niet "maak het hele hoofdstuk".
- **Nieuwe afspraken in dit bestand vastleggen** (vraag: *"zet dit in de stijlgids"*).
  Het geheugen is een hulpmiddel; deze stijlgids in de repo is de robuuste referentie.

## 8. Titelblad en QR-codes (enkel PDF)

- Het titelblad van elke cursus-PDF komt uit `xmPreamble.tex` (sectie *Titelblad en QR-codes*): SUI-logo rechtsboven (`xmPictures/Logo_SUI.jpg`), `\title`, titelfoto met bronregel, naam/klas, auteur, schooljaar en versiedatum. Daarna de inhoudstafel.
- Per cursus enkel in het cursusbestand (vóór `\begin{document}`): `\schooljaar{...}`, `\titelfoto{...}`, `\titelfotobron{auteur}{licentie}{url}`, `\titelbijschrift{...}` (2 à 3 zinnen: wat is de foto en wat is de link met de leerstof van dat jaar, volgens het leerplan), `\cursuswebsite{...}` en optioneel `\ondertitel{...}`. Geen `\titelfoto` = geen foto.
- `\title` niet inkorten: het is ook de cursusnaam op de website.
- Met `\cursuswebsite` krijgt elke hoofdstuk-activity (`\chapterstyle`, behalve de cursusinleiding `inleiding_...` en de inleiding van een oefenreeks `...oef_inleiding`) en elke sectie-activity met `oef` in de bestandsnaam een QR-code naar haar webpagina (website + bestandsnaam). De QR-code staat in de rechtermarge naast de titel en neemt geen plaats in. Nieuwe oefenbestanden dus altijd met `oef` in de naam.
- Online verandert er niets (de website zelf kan niet aangepast worden).
