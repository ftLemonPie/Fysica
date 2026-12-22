# Veel voorkomende errors
- na herstart: in terminal: "podman machine start" dan op extra klikken voor start server
- in ximera.4ht staat html code, in ximera.cls regels rond pdf

# Stijlafspraken
Alle afspraken over structuur, syntax, hints, eenheden, notatie, TikZ en werkwijze staan in
**[`Ximera_cursus_stijl.md`](Ximera_cursus_stijl.md)**. Dat is de enige bron van waarheid:
nieuwe afspraken komen daar, niet hier. De templates hieronder volgen die stijlgids.

Kort de belangrijkste:
- Eenheden romein met dunne spatie (`4{,}0\,\mathrm{N/C}`), decimale komma `2{,}0`.
- `foldable=true` / `expandable=true` voluit; `\nl` na de opening van theorieblokken.
- Nooit `onlineOnly` rond quizinhoud (multipleChoice, wordChoice, hint, solution).
- Hints: duw voor een tussenstap bij een meerstappenprobleem, nooit de formule verklappen.
- Geen em-dash of curly quotes in lopende tekst.
- Datumcommentaar bovenaan: `%verbeterd D/M/JJ` of `%nagekeken D/M/JJ`.
- Oefeningen in een bestand van makkelijk naar moeilijk.
- Verwijzen naar iets in **een ander bestand**: altijd `\verwijs`, nooit `\ref` (zie template 7).
- Foto's van internet: bron met `\fotobron` onder de foto **en** in `bibliografie_52.tex` (zie template 5).

# Templates
Hier is je "Ximera Fysica Toolkit". Je kan deze blokken code gewoon kopiëren, plakken en invullen!

### 1. Vraagstuk met numeriek antwoord en stappenplan

Dit is de gouden standaard voor je oefeningen. Het bevat een invulvak voor wetenschappelijke notatie, hints en de gestructureerde oplossing (Gegevens, Gevraagd, Oplossing).

-->latex
%———————————————————————————————————————
% OEFENING: [Korte beschrijving voor jezelf]
\begin{exercise}
    [Typ hier de opgave van het vraagstuk. Gebruik de juiste eenheden en wiskundige notatie, bv. $Q_1 = +2{,}0 \cdot 10^{-6} \, \mathrm{C}$.]
    
    % Invulvak (pas de tolerance aan indien nodig)
    \[ F_{\text{res}} = \answer[tolerance=0.05,onlineshowanswerbutton]{1.23} \cdot 10^{\answer{-4}} \, \mathrm{N} \]
    
    % Optioneel: Inline keuzemenu
    De kracht wijst naar: \wordChoice{
        \choice{links}
        \choice[correct]{rechts}
    }

    % Hints: enkel bij meerstappenproblemen, een duw voor een tussenstap
    % (nooit de formule verklappen; eenstapsoefeningen hebben vaak geen hint nodig)
    \begin{hint}
        [Welke tussenstap ontbreekt nog? bv. "Je hebt nog $r_{23}$ nodig: hoe vind je die?"]
    \end{hint}

    % Oplossing
    \begin{solution}\nl
        \underline{Gegevens:} % omgezet naar SI-eenheden
        \begin{align*}
            & [Symbool] = [Waarde] \, \mathrm{[Eenheid]} & & [Symbool] = [Waarde] \, \mathrm{[Eenheid]}\\
            & [Symbool] = [Waarde] \, \mathrm{[Eenheid]} & & 
        \end{align*}

        \underline{Gevraagd:} $[Symbool]$ \\

        \underline{Oplossing:}\\
        [Typ hier de uitwerking; eenheden in elke tussenstap meenemen]
        \begin{align*}
            [Formule] &= [Invullen] \\
            &= [Uitkomst] \, \mathrm{[Eenheid]}
        \end{align*}
        
        Conclusie: [Schrijf hier een korte eindzin].
    \end{solution}
\end{exercise}
%———————————————————————————————————————



### 2. Conceptuele vraag (Meerkeuze)

Ideaal voor theorievragen of kleine quizjes tussendoor.

-->Latex
%———————————————————————————————————————
% VRAAG: [Korte beschrijving]
\begin{question}
    [Typ hier je vraag. Bijvoorbeeld: Wat gebeurt er als we de afstand verdubbelen?]
    
    \begin{multipleChoice}
        \choice{Dit is een fout antwoord.}
        \choice[correct]{Dit is het juiste antwoord.}
        \choice{Dit is nog een fout antwoord.}
    \end{multipleChoice}

    \begin{hint}
        Geef een tip over de theorie (bv. evenredigheden).
    \end{hint}

    \begin{solution}\nl
        [Geef hier de verklaring waarom het juiste antwoord klopt.]
    \end{solution}
\end{question}
%———————————————————————————————————————



### 3. Uitgewerkt Voorbeeld in de theorie

Voor theoriestukken waar je een toepassing of rekenvoorbeeld wilt meegeven dat leerlingen kunnen uitklappen.

-->latex
%------------------------------------------------
% VOORBEELD: [Titel]
\begin{example}[foldable=true,title={Voorbeeld: [Titel van het voorbeeld]}]\nl
    [Typ hier de inleiding of de opgave van het voorbeeld.]
    
    \begin{solution}\nl
        [Werk hier het voorbeeld stap voor stap uit. Je kan hier ook afbeeldingen of TikZ in plaatsen.]
    \end{solution}
\end{example}
%------------------------------------------------



### 4. Theorieblokken (Definities, Wetten, Opmerkingen)

Gebruik deze omgevingen om belangrijke theorie te accentueren. Ximera geeft ze automatisch een mooie opmaak in de online versie en in de PDF.

-->latex
% Definitie (met of zonder extra titel)
\begin{definition}[title={Optionele titel}]\nl
    [Typ hier de definitie. Zet sleutelwoorden in \textbf{vet}.]
\end{definition}

% Stelling of Wet
\begin{theorem}[title={Wet van [Naam]}]\nl
    [Typ hier de stelling of de wet.]
    \begin{equation}
        [Formule]
    \end{equation}
\end{theorem}

% Opmerking (met of zonder uitklap-optie)
\begin{remark}[expandable=true,title={Let op!}]\nl
    [Plaats hier een belangrijke tip, valkuil of extra context.]
\end{remark}



### 5. Afbeeldingen invoegen

Voorkeur: een eigen TikZ-tekening (geen bron nodig). Een foto van het internet mag enkel als ze een vrije licentie heeft (Wikimedia Commons: CC BY, CC BY-SA, CC0 of publiek domein). Geen scans uit handboeken (Interactie, Serway): de cursus is publiek.

**a) Eigen figuur of TikZ**

-->latex
%---------------------------
% AFBEELDING: [Beschrijving]
\begin{figure}[ht!]
    \captionsetup{width=0.85\textwidth}
    \begin{center}
        \includegraphics[width=0.6\textwidth]{pic5/[thema]/[naam].png}  % of een tikzpicture
    \end{center}
    \caption{[Inhoudelijk bijschrift: wat zie je en waarom is het belangrijk?]}
    \label{fig:[korte_naam]}
\end{figure}
%---------------------------

**b) Foto van Wikimedia Commons**

Stappen:
1. Zoek de foto op commons.wikimedia.org en controleer op de bestandspagina de **licentie** en de **auteur**.
2. Download ze (liefst niet groter dan 1280 px breed) naar `xmPictures/pic5/[thema]/` met een korte Nederlandse naam.
3. Gebruik het sjabloon hieronder. Het bijschrift blijft inhoudelijk; de bron staat in `\fotobron`, direct onder de afbeelding. Dat werkt in de PDF en online (de bron wordt een link).
4. Zet de foto ook in `5de/bibliografie_52.tex`, sectie *Bronnen van afbeeldingen*, onder het juiste hoofdstuk.

-->latex
%---------------------------
% AFBEELDING: [Beschrijving]
% bron: https://commons.wikimedia.org/wiki/File:[Bestandsnaam.jpg]
\begin{figure}[ht!]
    \captionsetup{width=0.85\textwidth}
    \begin{center}
        \includegraphics[width=0.6\textwidth]{pic5/[thema]/[naam].jpg}
        \fotobron{[Auteur]}{[Licentie, bv. CC BY-SA 4.0 of publiek domein]}{https://commons.wikimedia.org/wiki/File:[Bestandsnaam.jpg]}
    \end{center}
    \caption{[Inhoudelijk bijschrift, zonder bron.]}
    \label{fig:[korte_naam]}
\end{figure}
%---------------------------

Een foto van een andere site dan Commons: geef de naam van de site als optie, bv. `\fotobron[NASA]{[Auteur]}{publiek domein}{[url]}`.

Regel in de bibliografie (`5de/bibliografie_52.tex`):

-->latex
\item Figuur~\verwijs[[Korte beschrijving]]{fig:[korte_naam]}{[bestand_zonder_tex]}: [Auteur], [Licentie], Wikimedia Commons, \url{https://commons.wikimedia.org/wiki/File:[Bestandsnaam.jpg]}

Staat de figuur in een `example` of `remark` (geen `figure`-omgeving mogelijk), gebruik dan `\begin{center} ... \captionof{figure}{...}\label{...} \end{center}` met `\fotobron` direct onder `\includegraphics`.



### 6. Video's integreren

Omdat YouTube-video's online mooi kunnen afspelen, maar in een geprinte PDF gewoon verdwijnen, gebruiken we deze combinatie om beide weergaven perfect te maken.

-->latex
%---------------------------
% VIDEO: [Beschrijving]
\begin{onlineOnly}
    \youtube{[YouTube-ID, bv. dQw4w9WgXcQ]}
\end{onlineOnly}
\pdfOnly{
    \begin{center}
        \mylink{https://youtu.be/[YouTube-ID]}{Link naar de video over [onderwerp].}
    \end{center}
}
%---------------------------


### 7. Verwijzingen naar figuren, vergelijkingen en secties

Online wordt elk bestand (`\activity`) apart gecompileerd. Een `\ref` naar een label in een **ander bestand** geeft daar `??`. Gebruik daarom:

| Waar staat het label? | Gebruik | PDF | Online |
|---|---|---|---|
| in hetzelfde bestand | `\ref{label}` (of `\eqref`) | nummer | nummer met link |
| in een ander bestand | `\verwijs[tekst]{label}{bestand}` | nummer | `tekst` als link naar dat bestand |
| in een hoofdstuk dat nog niet bestaat | gewone tekst | | |

-->latex
% label zetten (bij een figuur, vergelijking of belangrijke sectie)
\section{Permanente magneten}\label{sec:permanente-magneten}
\label{fig:[korte_naam]}        % in de figure, na \caption
\begin{equation}\label{eq:[korte_naam]} ... \end{equation}

% verwijzen binnen hetzelfde bestand
zie figuur~\ref{fig:[korte_naam]}

% verwijzen naar een ander bestand (bestandsnaam zonder .tex)
zie~\verwijs[Permanente magneten]{sec:permanente-magneten}{magnetisme_permanente_magneten}
figuur~\verwijs[in Het magnetisch veld en veldlijnen]{fig:veldlijnen_staafmagneet}{magnetisme_veld}

Kies de tekst tussen `[ ]` zo dat de zin online ook klopt: online verschijnt die tekst in plaats van het nummer.



# TODO
Na elke afgewerkte of nagekeken stap: deze TODO **en** de stand van zaken voor de leerlingen
bijwerken (`5de/inleiding_stand_51.tex` voor 1 uur, `5de/inleiding_stand_52.tex` voor 2 uur).

## Stand van zaken 5de jaar (16/11/26)
| Hoofdstuk | 2 uur (`Cursus_DDO_5.tex`) | 1 uur (`Cursus_5de_1uur.tex`) |
|---|---|---|
| H1 elektrische krachtwerking | geschreven, nagekeken | geschreven, nagekeken |
| H2 elektrisch veld | geschreven, nagekeken | geschreven, nagekeken |
| H3 potentiaal | geschreven, gedeelde bestanden aangepast aan de verbeteringen van 1 uur (16/11/26), rest nog niet nagekeken | aangepast (16/11/26) na verbeteringen: geen kinetische energie, geen spanningspijl; nog na te lezen |
| H4 gemengde schakelingen | n.v.t. | geschreven, aangepast na verbeteringen (16/11/26), nog na te lezen |
| H4/H5 het magnetisch veld (`magnetisme_*`) | geschreven, nog niet nagekeken; vergeleken met Interactie (21/12/26); nieuw (enkel 2 uur): `magnetisme_spoel_windingen.tex` | zelfde bestanden, behalve `magnetisme_elektromagneet_1uur` (toepassingen Extra), nog niet nagekeken |
| Kernfysica H7-H9 (2 uur), H8-H10 (1 uur) (`atoomkern_*`, `radioactiviteit_*`, `dosis_*`) | blauwdruk (21/12/26); H7 theorie geschreven (21-22/12/26): `atoomkern_inleiding`, `_deeltjes`, `_antimaterie`, `_bouw`, `_bindingsenergie`, `_bindingsenergie_berekenen`, `_fusie_splijting`, `_kernenergie`, `_kernenergie_toekomst`, samenvatting en oefeningen; H8 radioactiviteit volledig geschreven (22/12/26); niet nagekeken | H8 theorie geschreven: `atoomkern_inleiding_1uur`, `atoomkern_deeltjes_1uur` (verkort) + gedeelde `_bouw`, `_bindingsenergie`, `_fusie_splijting`, `_kernenergie`; niet nagekeken, nog uitgecommentarieerd in `Cursus_5de_1uur.tex`; H9 radioactiviteit (`_inleiding_1uur`, `_vervalwet_1uur`, `_samenvatting_1uur` + gedeelde bestanden) idem |
| H5 lorentzkracht (`lorentzkracht_*`), H6 elektromagnetische inductie (`inductie_*`) | geschreven volgens de blauwdrukken (22/12/26), in `Cursus_DDO_5.tex`; niet nagekeken, nog niet gebuild | H6 en H7: geschreven (22/12/26), aparte `_inleiding_1uur` en `_samenvatting_1uur`, zonder evenwijdige geleiders, lorentz-toepassingen, flux berekenen, Faraday, Lenz, wisselspanning en wervelstromen; in `Cursus_5de_1uur.tex`; niet nagekeken |
| Appendix vectorrekenen, standaardvorm, arbeid en energie, meten van spanning en spanningsbronnen, natuurconstanten | geschreven | geschreven |

## Stand van zaken 6 BCTE (22/12/26)
Cursusbestand `6de/Cursus_6BCTE.tex`, blauwdruk `blauwdrukken/blauwdruk_kernfysica_6BCTE.md`, stand voor de leerlingen `6de/inleiding_stand_6BCTE.tex`.

| Hoofdstuk | Stand |
|---|---|
| H1 kernsplijting en kernfusie (`atoomkern*_6BCTE`) | geschreven, pdf getest, niet nagekeken |
| H2 radioactiviteit (`radioactiviteit*_6BCTE`) | geschreven, pdf getest, niet nagekeken |
| H3 straling en veiligheid (`dosis*_6BCTE`) | geschreven, pdf getest, niet nagekeken |
| Herhaling kernfysica (`herhaling_kernfysicaoef_*_6BCTE`) | geschreven (10 gemengde, 5 geïntegreerde oefeningen), pdf getest, niet nagekeken |
| Golven | gezien in het 1ste semester, nog te schrijven (Daan) |
| Appendix standaardvorm, exponentiële functies en logaritmen, tabel met nucliden | gedeeld met de 5de (`../5de/`) |

## te doen volgende keer

- [ ] 6 BCTE kernfysica (22/12/26): H1 tot en met H3 nalezen, html builden, open punten in §4 van de blauwdruk beslissen
- [ ] Appendix exponentiële functies en logaritmen (`5de/appendix_exponentieel_*`, 22/12/26, 4 bestanden, 2 TikZ-figuren), gedeeld door alle cursussen van de 5de en de 6de: nalezen en html builden
- [ ] 6 BCTE: herhaling kernfysica (`6de/herhaling_kernfysicaoef_*_6BCTE`, 22/12/26, 1 TikZ-figuur) nalezen en html builden
- [ ] 6 BCTE: golven schrijven (plaats voorzien in `Cursus_6BCTE.tex`)

- [x] style md aanpassen
- [ ] H3 potentiaal (2 uur): theorie en oefeningen nalezen, extra oefeningen maken
- [x] H3 potentiaal (1 uur): aanpassen (`_1uur`-analyse, verbeteringen 16/11/26)
- [ ] H3 potentiaal (1 uur): verbeteringen van 16/11/26 nalezen (o.a. `\cancel` online controleren)
- [ ] H3 potentiaal (2 uur): nieuwe bestanden `potentiaal_spanningspijl_kinetische_energie.tex` en `potentiaaloef_energie_kinetisch.tex` nalezen
- [x] H4 gemengde schakelingen (1 uur) nakijken (verbeteringen 16/11/26)
- [ ] H4 gemengde schakelingen (1 uur): verbeteringen nalezen; komma- en puntkommaregels nakijken in H1, H2 en magnetisme
- [ ] H4 vermogen, Joule-effect en veiligheid (1 uur, geschreven 14/11/26: `schakelingen_vermogen.tex`, `schakelingenoef_vermogen.tex`) nakijken
- [ ] Rechterhandregels (1 en 2 uur, 22/12/26): handtekeningen in TikZ toegevoegd in `magnetisme_rechte_geleider`, `magnetisme_spoel` en `lorentzkracht_geleider` (vervangt daar de assentekening); nalezen in pdf en html
- [ ] Magnetisch veld (2 uur H4, 1 uur H5) nalezen: theorie, figuren, oefeningen; beslissen of 1 uur `magnetismeoef_gevorderd` volledig houdt
- [ ] extra quiskes in H2, extra oefeningen H1
- [x] Blauwdrukken lorentzkracht (2 uur H5, 1 uur H6) en elektromagnetische inductie (2 uur H6, 1 uur H7) opgesteld (21/12/26): `blauwdrukken/blauwdruk_lorentzkracht.md`, `blauwdrukken/blauwdruk_inductie.md`
- [x] Blauwdrukken lorentzkracht en inductie: open punten beslist (21-22/12/26); voorlopig, nog te bevestigen: 1 uur rekent enkel bij loodrechte stand, 2 uur eerst Faraday dan Lenz
- [x] Preamble: stijlen `velduit`/`veldin` en macro `\veldraster` toegevoegd (22/12/26)
- [ ] Preamble: macro U-magneet (TikZ-chat)
- [x] Lorentzkracht en inductie schrijven volgens de blauwdrukken (22/12/26, 13 + 16 bestanden, enkel TikZ)
- [x] Pdf-fout *Dimension too large* in `lorentzkracht_lading.tex` (figuur noorderlicht, 1 en 2 uur) hersteld (22/12/26)
- [ ] Lorentzkracht en inductie (1 en 2 uur) nalezen en builden; nog toe te voegen: video proef magneet en spoel, eventueel foto's
- [ ] `lorentzkracht_geleider` (gedeeld): `\verwijs` naar `magnetisme_elektromagneet_toepassingen` wijst in 1 uur naar het 2-uursbestand (label bestaat ook in `_1uur`)
- [ ] Magnetisch veld (2 uur): nieuw bestand `magnetisme_spoel_windingen.tex` (21/12/26, aantal windingen uit draadlengte, benadering + uitgerolde cilinder, 3 TikZ-figuren) nalezen; beslissen of de nauwkeurige afleiding Extra moet worden
- [ ] Magnetisch veld (1 en 2 uur): nieuw bestand `magnetisme_materie.tex` (22/12/26, na `magnetisme_elektromagneet`) nalezen: oorzaak (baanbeweging en spin) en ferromagnetisme als leerstof, Weissgebieden (verhuisd uit `permanente_magneten`) en para-/diamagnetisme (verhuisd uit de toepassingen) als Extra, 2 TikZ-figuren, blok in de samenvatting
- [x] Magnetisme (1 en 2 uur, 22/12/26): "magnetische influentie" overal vervangen door magnetisering (door een extern veld); de term staat nog één keer, tussen haakjes in de definitie in `magnetisme_permanente_magneten.tex`
- [ ] Magnetisch veld: ontbrekende conceptvragen per sectie en extra oefeningen uit de vergelijking met Interactie (21/12/26) toevoegen
- [x] H1: 1 uur en 2 uur vergeleken voor opladen en aantrekken van neutrale voorwerpen (20/11/26): influentie bij een geleider toegevoegd (eigen TikZ-figuur) in beide `aantrekken_ongeladen_deeltjes`-bestanden, vraag over drie geleiders verhuisd van `oef_vragen` naar `opladen_inductie` (enkel 2 uur), inductie als Extra aangeduid, eigenschap over contact tussen identieke geleiders toegevoegd, opgave herhaling 1 uur aangevuld
- [ ] H1 (20/11/26): aanpassingen nalezen en de nieuwe TikZ-figuur in pdf en html bekijken
- [x] Blauwdruk kernfysica (3 hoofdstukken, 1 en 2 uur) opgesteld (21/12/26): `blauwdrukken/blauwdruk_kernfysica.md`
- [x] Blauwdruk kernfysica: open punten beslist (21/12/26, zie §8 van de blauwdruk); kernnotatie met `mhchem` in de preamble en de stijlgids
- [ ] `mhchem` (`\ce{...}`): pdf en html eenmaal controleren na de volgende build
- [ ] Kernfysica H7 (2 uur): `atoomkern_inleiding`, `atoomkern_deeltjes`, `atoomkern_antimaterie` (21/12/26, 2 TikZ-figuren) en 1 uur `atoomkern_inleiding_1uur`, `atoomkern_deeltjes_1uur` nalezen
- [ ] Kernfysica H7/H8 theorie (22/12/26): `atoomkern_bouw`, `_bindingsenergie`, `_bindingsenergie_berekenen`, `_fusie_splijting`, `_kernenergie`, `_kernenergie_toekomst` nalezen (5 TikZ-figuren, o.a. SBE-grafiek)
- [x] Kernfysica H7/H8: samenvatting (+ `_1uur`) en oefeningen (`atoomkernoef_inleiding`, `_vragen`, `_basis`, `_gevorderd` enkel 2 uur) geschreven (22/12/26), nog na te lezen
- [ ] Appendix `appendix_gegevens_nucliden.tex` herschreven (22/12/26): enkel een tabel met 184 nucliden per element (Z, A, massa, % in de natuur, halveringstijd, verval; bewust geen dochter), 3 pagina's, zodat de pdf van dat onderdeel één downloadbaar document is; nalezen en in de echte build controleren of elk tabelblok op één pagina past. De overzichtsnuclidekaart staat nu in `radioactiviteit_verval` (html van die grote TikZ-figuur controleren)
- [ ] Kernfysica H8 (2 uur) / H9 (1 uur) radioactiviteit (22/12/26): `radioactiviteit_*` en `radioactiviteitoef_*` (theorie, samenvatting, oefeningen, 5 TikZ-figuren) nalezen; figuur soorten straling aangepast op vraag van Daan (stippellijnen tussen deelfiguren, snelheidsvector $\vec{v}$ in stijl `snelheid`, ook in `6de/radioactiviteit_straling_6BCTE.tex`, 22/12/26)
- [ ] Kernfysica H9 (2 uur) / H10 (1 uur) ioniserende straling en de mens (22/12/26): `dosis_*` en `dosisoef_*` nalezen
- [ ] Kernfysica 1 uur: hoofdstukken H8-H10 activeren in `Cursus_5de_1uur.tex` na nalezen; dan eerst de `\verwijs` naar `sec:annihilatie` in `atoomkern_bindingsenergie.tex` oplossen (staat in `atoomkern_antimaterie`, enkel 2 uur, geeft `??` in de pdf van 1 uur)



## Errors
- [ ] \mylink: doet nog niet wat het zou moeten doen. QR met onderschrift in pdf en een klikbare hyperlink online. --> beter oplossing zoeken
    - [x] \mylink geeft in html geen klikbare link
    - [x] onderschrift QRcode lukt niet goed
    - [ ] verbeteren
    - [ ] zelfde met \youtube in pdf
- [x] Html-build: *TeX capacity exceeded [input stack size]* met `\CT@row@color` bij elke TikZ-node met `align=...` (22/12/26, 5de en 6BCTE). Fout in tex4ht met TeX Live 2026, opgevangen in `.ximera_local/ximera.4ht` (zoek "Lokale correctie"). Terugzetten als je `.ximera_local` ooit vervangt.
- [x] Html: `\ref`/`\eqref` naar een figuur, tabel of formule op dezelfde pagina gaf `??` (22/12/26). Ximera bouwde html maar één ronde. Opgevangen in `.ximera_local/luaxake/luaxake-transform-html.lua` (zoek "Lokale correctie"): een tweede ronde als er verwijzingen ontbreken. Terugzetten als je `.ximera_local` ooit vervangt.
- [x] Html: tabellen hadden geen lijnen of hoofding (22/12/26). Opmaak voor alle tabellen staat nu achteraan in `global.css`; geen html-herbouw nodig, wel opnieuw publiceren
- [x] Html: figuren met `\tikz` in de tekst en schema's met `circuitikz` werden rechts afgesneden (22/12/26). Opgevangen in `.ximera_local/pgfsys-dvisvgm4ht.def` (zoek "Lokale correctie"); de 13 betrokken bestanden worden bij de volgende html-build opnieuw gemaakt. Terugzetten als je `.ximera_local` ooit vervangt.
- [ ] \choiceTrue enzo werkt niet: https://tex.stackexchange.com/questions/76416/how-to-type-multiple-choice-questions-with-more-than-one-correct-choice
- [ ] \SI{}{} werkt in pdf, maar in HTML heeft het x als vermenigvuldiging


## toekomst
- [ ] AI prompts voor oefenignen
    - [x] elektrische krachtwerking (_1 en _2)
    - [x] elektrisch veld (_1 en _2)
    - [x] potentiaal (_1 en _2)
    - [x] gemengde schakelingen (_1, enkel 1 uur)
- [ ] Herhalignsoefeningen per H en per deel
    - [x] H1-H3 elektriciteit, 2 uur (herhaling_elektriciteitoef_*, geschreven 19/11/26, niet nagekeken)
    - [x] H1-H4 elektriciteit, 1 uur (herhaling_elektriciteitoef_*_1uur, geschreven 19/11/26, niet nagekeken)
    - [x] H4-H6 magnetisme, lorentzkracht, inductie, 2 uur (herhaling_magnetismeoef_*: 16 gemengde, 7 geïntegreerde oefeningen, geschreven 22/12/26, niet nagekeken)
    - [x] H5-H7 magnetisme, lorentzkracht, inductie, 1 uur (herhaling_magnetismeoef_*_1uur: 13 gemengde, 5 geïntegreerde, lorentzkracht enkel loodrecht, inductie kwalitatief, niet nagekeken)
    - [x] H7-H9 kernfysica, 2 uur (herhaling_kernfysicaoef_*: 17 gemengde, 5 geïntegreerde oefeningen, geschreven 22/12/26, mock-test zonder fouten, niet nagekeken)
    - [x] H8-H10 kernfysica, 1 uur (herhaling_kernfysicaoef_*_1uur: 12 gemengde, 4 geïntegreerde, zonder deeltjesfysica, bindingsenergie berekenen, vervalwet en dosisgrootheden; uitgecommentarieerd zoals de rest van kernfysica 1 uur, niet nagekeken)
- [x] oefeningen toelatingsproeven (22/12/26): 117 letterlijke vragen (2015-2026) in 9 bestanden `<onderwerp>oef_toelatingsexamen.tex`
    - [ ] nalezen en builden, figuren in pdf en html bekijken
    - [ ] 1 uur: beslissen of `potentiaaloef_`, `lorentzkrachtoef_` en `inductieoef_toelatingsexamen` (nu uitgecommentarieerd) erin komen
    - [ ] 6de jaar: vragen staan klaar in `~/Ximera/Bronnen/Examenoefeningen/Toelatingsexamen/`, nog geen cursusbestanden
- [ ] oefeningen 2de ronde fysica-olympiade: bundels volgen van Daan in `~/Ximera/Bronnen/Examenoefeningen/Fysica-olympiade 2de ronde/`, daarna `<onderwerp>oef_olympiade.tex`
- [ ] Appendix nummering herstarten romeins.
- [ ] verwijzingen nakijken.
- [ ] ref laat label zien in html
- [ ] download pdf zonder antwoorden --> ?
- [ ] beter manier afbeelding in title
- [ ] hoe afval bestandjes kuisen? (map op pc komt vol te zitten)
- [ ] logo aanpassen site
- [ ] kleuren voor vectoren vast leggen? of zo laten --> zo laten. Te veel werk, te veel kans om eens te vergissen en leerlingen moeten ook altijd 
vectoren benoemen.
- [ ] in hoe_fysica_te_studeren_5 en 6 staat nog een fact omgeving
- [ ] Appendix
    -[ ] nummering anders