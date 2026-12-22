# Blauwdruk thema kernfysica (5de jaar): drie hoofdstukken

Opgesteld 21/12/26. Status: **voorstel**. Uitgewerkt: zie §7.
Plaats in de cursus (na lorentzkracht en inductie):

| Hoofdstuk | 2 uur `Cursus_DDO_5.tex` | 1 uur `Cursus_5de_1uur.tex` |
|---|---|---|
| H-A Elementaire deeltjes en de atoomkern | H7 | H8 |
| H-B Radioactiviteit | H8 | H9 |
| H-C Ioniserende straling en de mens (dosis) | H9 | H10 |

De vier bestaande lege `\part`'s (Deeltjesfysica, De atoomkern, Radioactiviteit, Dosis) worden drie: deeltjesfysica en atoomkern samen in één hoofdstuk, zoals Daan vroeg.
Nummers nooit hard in de tekst (stijlgids §3). Volgt de stijlgids §0 (vaste opbouw), §1 (naamgeving), §2 (documenttypes).

---

## 1. Leerplan (NatS oktober 2024, 2 uur = III-NatS-d, 1 uur = III-NatS'-d)

| Inhoud | 2 uur | 1 uur |
|---|---|---|
| Elementaire deeltjes, quarks, interacties, antimaterie | **niet als doel**. Wenk LPD 8: verval "desgewenst tot op het niveau van de quarks en de zwakke wisselwerking". LPD 24 F (moderne fysica): "het kleine (kwantumfysica en het standaardmodel)" | **niet in het leerplan** |
| Bouw kern, notatie, isotopen | 2de graad (atoommodel), herhaling | idem |
| Residuele sterke interactie houdt kern samen | wenk LPD 8 | wenk LPD 10 |
| $E = m\cdot c^2$ | wenk LPD 8: equivalentie **berekenen** | wenk LPD 9: **toelichten** |
| Massadeficit, bindingsenergie | LPD 8 (expliciet: "massadefect, bindingsenergie") | **niet**; massadefect bij verval = Extra |
| Specifieke rustenergie (per kerndeeltje), grafiek met minimum bij Fe-56 | wenk LPD 9 | wenk LPD 9 |
| Fusie en splijting: daling rustenergie **berekenen** | wenk LPD 9 ("je kan berekenen") | wenk LPD 9: "aan de hand van **een voorbeeld** laten vaststellen" |
| Kerncentrale, veiligheid, kettingreactie, ongevallen, afval | wenk LPD 9 | wenk LPD 9 |
| CO2-arme elektriciteit, fusiereactor, elementen uit sterren | wenk | **Extra** |
| Spontaan verval, nuclidekaart, stabiliteitsvallei, α, β, γ | LPD 8 + wenken (isotopentabel, verval op niveau kerndeeltjes, geëxciteerde kern) | wenk LPD 10 |
| Ionisatie- en doordringingsvermogen vergelijken | wenk LPD 8 | **Extra** |
| Ekin van het α-deeltje via energiebehoud | Extra | / |
| Vervalwet, halveringstijd, activiteit (Bq) | LPD 10 F (muntstukkenproef, trendlijn, raaklijn) | **niet vermeld** (enkel "samenhang: exponentiële functies") |
| C-14-datering | Extra | / |
| Effecten op organismen (ionisatie, lichamelijke en genetische schade) | wenk LPD 11 | wenk LPD 10 |
| Natuurlijke en kunstmatige radioactiviteit, jaarlijkse blootstelling | wenk LPD 11 | wenk LPD 10 |
| Dosisequivalent (Sv), afhankelijk van soort straling **en** weefsel, blootstellingsduur, afstand/afscherming/tijd | wenk LPD 11, doel noemt "**met inbegrip van de effectieve dosis**" | **Extra** |
| Bestraling tegenover besmetting | Extra | Extra |
| Toepassingen (PET, SPECT, tracers, radiotherapie, sterilisatie, diktemeting, lasnaden) | Extra | Extra |

### Gevolgen
- **Deeltjesfysica** is voor 2 uur verdedigbaar als leerstof (steun voor LPD 8 en LPD 24), op basisniveau. Voor 1 uur staat het nergens: zie open punt 1.
- **Terminologie.** Daan (en Interactie, KU Leuven) gebruiken **massadeficit** en **specifieke bindingsenergie (SBE)**. Het leerplan spreekt van **massadefect** en **specifieke rustenergie**. Voorstel: in de tekst massadeficit en SBE, met een `remark` die zegt dat ook "massadefect" gebruikt wordt, en een `remark` "Specifieke bindingsenergie of specifieke rustenergie?": de grafiek van de specifieke rustenergie is het spiegelbeeld (minimum bij Fe-56), de SBE-grafiek heeft een maximum bij Fe-56. Beide zeggen hetzelfde: kernen evolueren naar de sterkst gebonden toestand.
- **1 uur rekent minder**: $E = m\cdot c^2$ toelichten, SBE-grafiek lezen, één uitgewerkt voorbeeld van fusie en splijting. Massadeficit en bindingsenergie berekenen = Extra voor 1 uur.
- **H-C voor 1 uur**: de effecten en de blootstelling zijn leerstof, de dosisgrootheden zijn Extra.

## 2. Notatie en keuzes (voorstel)
- Nuclide: met het pakket `mhchem` (beslist 21/12/26, in de preamble): `$\ce{^{235}_{92}U}$`, `$\ce{^{0}_{-1}e}$`, `$\ce{^{4}_{2}He}$` (online via de MathJax-extensie mhchem). De algemene vorm ${}^{A}_{Z}\mathrm{X}$ zonder `\ce`. Ook X-A (bv. U-235, C-14). $A$ massagetal, $Z$ atoomnummer (protonengetal), $N = A - Z$ neutronengetal. Ook voor deeltjes: $^{1}_{1}\mathrm{p}$, $^{1}_{0}\mathrm{n}$, $^{0}_{-1}\mathrm{e}$, $^{4}_{2}\mathrm{He}$.
- Antideeltjes: streep erboven ($\bar{\mathrm{p}}$, $\bar{\mathrm{u}}$, $\bar{\nu}_e$), behalve als de lading het verschil al toont: $\mathrm{e}^{+}$ (positron), $\mathrm{e}^{-}$.
- Atoommassa-eenheid $\mathrm{u}$, energie in $\mathrm{MeV}$, **beslist 21/12/26: in u en MeV en zonder de regel van de beduidende cijfers**. Bewuste afwijking van SI (stijlgids: "enkel waar we bewust van SI afwijken"): massa's van nucliden in u, energieën in MeV, met $1\,\mathrm{u} \leftrightarrow 931{,}5\,\mathrm{MeV}$ en $1\,\mathrm{eV} = 1{,}60\cdot 10^{-19}\,\mathrm{J}$. 
- Rustenergie $E_0 = m\cdot c^2$, bindingsenergie $E_b$, specifieke bindingsenergie $\mathrm{SBE} = E_b/A$, massadeficit $\Delta m$.
- Nieuwe gegevens (u, $c$, massa's p, n, e in u, 1 eV) in `appendix_gegevens_constanten.tex` toevoegen zodra H-A klaar is.
- Figuren: eigen TikZ, foto's in `xmPictures/pic5/kernfysica/`.

## 3. H-A Elementaire deeltjes en de atoomkern (voorvoegsel `atoomkern_`, oefeningen `atoomkernoef_`)

| Bestand | 2 uur | 1 uur | Inhoud |
|---|---|---|---|
| `atoomkern_inleiding.tex` | ja | | probleemstelling + "kennen en kunnen" |
| `atoomkern_inleiding_1uur.tex` | | ja | idem, enkel wat in 1 uur staat |
| `atoomkern_deeltjes.tex` | ja | |  fermionen (quarks, leptonen), bosonen, vier fundamentele interacties, hadronen (baryonen, mesonen), quarksong |
| `atoomkern_antimaterie.tex` | ja | | antideeltje, notatie, annihilatie, paarcreatie, PET als voorbeeld |
| `atoomkern_deeltjes_1uur.tex` | | ja | verkort (beslist 21/12/26): u, d, e, p = uud, n = udd, vier interacties, antideeltje, notatie, annihilatie |
| `atoomkern_bouw.tex` | ja | ja | bouw van de kern, $^{A}_{Z}\mathrm{X}$ en X-A, isotopen, grootte kern tegenover atoom, sterke interactie tegenover coulombafstoting |
| `atoomkern_bindingsenergie.tex` | ja | ja | $E = m\cdot c^2$, u en MeV, massadeficit, bindingsenergie en SBE als begrip |
| `atoomkern_bindingsenergie_berekenen.tex` | ja | | massadeficit, bindingsenergie en SBE berekenen uit de atoommassa |
| `atoomkern_fusie_splijting.tex` | ja | ja, één voorbeeld | SBE(A)-grafiek, exo- en endo-energetisch, Q-waarde berekenen bij splijting en fusie, kettingreactie |
| `atoomkern_kernenergie.tex` | ja | ja | invalshoek energie: kettingreactie, kerncentrale (regelstaven, moderator, koeling), veiligheid, ongevallen kort, afval kort |
| `atoomkern_kernenergie_toekomst.tex` | ja | | CO2, fusiereactor, zon, elementen uit sterren (voor 1 uur Extra in het leerplan, dus weggelaten) |
| `atoomkern_samenvatting.tex` / `_1uur` | ja | ja | |
| `atoomkernoef_inleiding.tex` | ja | ja | |
| `atoomkernoef_vragen.tex` | ja | ja | conceptueel: deeltjes indelen, quarkinhoud en lading, notatie, SBE-grafiek lezen |
| `atoomkernoef_basis.tex` | ja | ja (enkel notatie, $E=m\cdot c^2$, grafiek) | eenstaps: samenstelling kern, rustenergie, massadeficit |
| `atoomkernoef_gevorderd.tex` | ja | | bindingsenergie en SBE, energie bij splijting en fusie, per kg brandstof, vergelijking met steenkool |

### 3.1 `atoomkern_inleiding.tex` (chapterstyle, `\label{hoofdstuk:atoomkern}`)
Probleemstelling: de zon zet elke seconde miljoenen ton massa om in energie. Hoe kan massa verdwijnen? En waaruit bestaat materie eigenlijk? Lijst "kennen en kunnen" uit §1. Figuur: foto zon (Commons, NASA = publiek domein) of later toevoegen.

### 3.2 `atoomkern_deeltjes.tex`
1. `\section{Op zoek naar de kleinste bouwstenen}\label{sec:bouwstenen}`: van atoom over kern naar quarks (figuur TikZ: inzoomen atoom, kern, nucleon, quarks). Quarksong als instap (video `onlineOnly` + `\mylink` in `pdfOnly`).
2. `\section{Fermionen: de materiedeeltjes}\label{sec:fermionen}`: quarks (u, d + 4 zwaardere) en leptonen (e, $\nu_e$ + zwaardere), drie generaties, gewone materie = u, d, e. Tabel van het standaardmodel (tabular als figuur).
3. `\section{Bosonen en de fundamentele interacties}\label{sec:interacties}`: vier interacties (sterk, elektromagnetisch, zwak, gravitatie): werkt op, bereik, relatieve sterkte, krachtdrager. Higgsboson kort (Brout en Englert, wenk LPD 24).
4. `\section{Hadronen: deeltjes uit quarks}\label{sec:hadronen}`: baryonen (3 quarks: p = uud, n = udd), mesonen (quark + antiquark). Lading uit quarkladingen (voorbeeld). Extra: kleurlading en waarom vrije quarks niet bestaan.
5. Conceptvragen per sectie.

### 3.3 `atoomkern_antimaterie.tex`
1. `\section{Antideeltjes}\label{sec:antideeltjes}`: zelfde massa, tegengestelde lading; positron (Dirac voorspelde, Anderson vond het in kosmische straling); notatie.
2. `\section{Annihilatie en paarcreatie}\label{sec:annihilatie}`: deeltje + antideeltje verdwijnen, energie als fotonen (TikZ-figuur); omgekeerd: foton met genoeg energie maakt een paar. Kwalitatief, met vooruitblik op $E = m\cdot c^2$. Toepassing PET-scan (verwijzing naar H-C).
3. Extra: waarom is er meer materie dan antimaterie?

### 3.4 `atoomkern_bouw.tex`
Bouw (nucleonen), notatie $^{A}_{Z}\mathrm{X}$ en X-A, isotopen, grootteorde kern ($10^{-15}\,\mathrm{m}$) tegenover atoom ($10^{-10}\,\mathrm{m}$), waarom de kern niet uit elkaar vliegt: coulombafstoting tussen protonen (verwijzing naar H1 elektrische krachtwerking, voorbeeld: $F$ tussen twee protonen op $2\cdot 10^{-15}\,\mathrm{m}$) tegenover residuele sterke interactie (kort bereik). Figuur: kern met p en n (TikZ, `\poslading` voor protonen).

### 3.5 `atoomkern_bindingsenergie.tex`
$E_0 = m\cdot c^2$ (rustenergie), u en MeV (931,5 MeV per u), massadeficit $\Delta m = Z\cdot m_p + N\cdot m_n - m_{\text{kern}}$ (opmerking: met atoommassa's en $m_{\mathrm{H}}$ zitten de elektronen er automatisch in), bindingsenergie $E_b = \Delta m\cdot c^2$, SBE. Voorbeelden: He-4 en Fe-56 (eigen cijfers, met Python nagekeken). Remark massadefect/massadeficit.

### 3.6 `atoomkern_fusie_splijting.tex`
SBE(A)-grafiek (TikZ, data uit een massatabel in Python, maximum bij Fe-56/Ni-62), uitleg: naar hogere SBE = energie vrij (exo-energetisch), naar lagere SBE = energie nodig (endo-energetisch). Splijting U-235 + n (één reactievoorbeeld), fusie D + T. Energie berekenen via massaverschil (en ter controle via SBE). Kettingreactie (TikZ). Remark: specifieke rustenergie (leerplan).

### 3.7 `atoomkern_kernenergie.tex`
Kerncentrale (Doel, Tihange), regelsystemen, ongevallen (Tsjernobyl, Fukushima), hoog- en laagradioactief afval, berging; fusiereactor (ITER), zon; elementen ontstaan in sterren, supernova's, kilonova's. 1 uur: CO2, fusiereactor en sterren als Extra.

## 4. H-B Radioactiviteit (voorvoegsel `radioactiviteit_`)
| Bestand | 2 uur | 1 uur | Inhoud |
|---|---|---|---|
| `radioactiviteit_inleiding(_1uur)` | ja | ja | |
| `radioactiviteit_verval.tex` | ja | ja | stabiliteit, nuclidekaart, stabiliteitsvallei, isotopentabel |
| `radioactiviteit_straling.tex` | ja | ja | α, β⁻, β⁺, γ: vervalvergelijkingen, op niveau kerndeeltjes en quarks (zwakke interactie, link met H-A) |
| `radioactiviteit_eigenschappen.tex` | ja | Extra | ionisatie- en doordringingsvermogen; Extra: $E_{\text{kin}}$ α-deeltje |
| `radioactiviteit_vervalwet.tex` | ja | voorlopig: halveringstijd kwalitatief (21/12/26) | halveringstijd, muntstukkenproef, $N(t) = N_0\cdot (1/2)^{t/T_{1/2}}$, activiteit (Bq), raaklijn; Extra: C-14 |
| samenvatting, `radioactiviteitoef_*` | | | vragen, basis, vervalwet (2 uur) |

## 5. H-C Ioniserende straling en de mens (voorvoegsel `dosis_`)
| Bestand | 2 uur | 1 uur | Inhoud |
|---|---|---|---|
| `dosis_kernenergie.tex` | ja | ja | invalshoek straling en de mens: ongevallen (Tsjernobyl, Fukushima) en hun dosis, afval en afscherming, verwijzing naar `atoomkern_kernenergie` |
| `dosis_effecten.tex` | ja | ja | ionisatie in cellen, lichamelijke en genetische schade, natuurlijke en kunstmatige bronnen, jaarlijkse blootstelling in België |
| `dosis_grootheden.tex` | ja | Extra | kern = dosisequivalent in Sv (leerplan); geabsorbeerde dosis en effectieve dosis enkel om op te bouwen en uit te leggen (beslist 21/12/26) |
| `dosis_bescherming.tex` | ja | ja | afstand, afscherming, tijd; Extra: bestraling tegenover besmetting |
| `dosis_toepassingen.tex` | Extra | Extra | PET, SPECT, tracers, radiotherapie, sterilisatie, diktemeting |
| samenvatting, `dosisoef_*` | | | |

Inhoud van `dosis_grootheden.tex` (21/12/26: alle drie aan bod, maar de rekenoefeningen draaien om het dosisequivalent in Sv. D is de opstap, E wordt uitgelegd met een eenvoudig voorbeeld):
- (a) geabsorbeerde dosis $D = E/m$ in gray (Gy),
- (b) equivalente dosis $H = w_R\cdot D$ in sievert (Sv), stralingsweegfactor ($w_R$ = 1 voor γ en β, 20 voor α),
- (c) effectieve dosis $E = \sum w_T\cdot H_T$ in Sv, weefselweegfactoren (eenvoudig: één of twee organen),
- dosistempo (mSv per jaar), richtwaarden (gemiddelde jaarlijkse dosis, limieten FANC).

## 6. `_1uur`-analyse (samengevat)
| Bestand | 1 uur |
|---|---|
| inleidingen, samenvattingen | eigen `_1uur` |
| `atoomkern_deeltjes`, `atoomkern_antimaterie` | vervangen door `atoomkern_deeltjes_1uur` (verkort) |
| `atoomkern_bouw`, `atoomkern_kernenergie` | hergebruiken (in kernenergie: CO2, fusiereactor, sterren als Extra) |
| `atoomkern_bindingsenergie` | hergebruiken, berekening massadeficit en bindingsenergie in een Extra, of eigen `_1uur`-versie |
| `atoomkern_fusie_splijting` | hergebruiken (grafiek + één voorbeeld); berekeningen in oefeningen enkel 2 uur |
| `radioactiviteit_eigenschappen` | Extra |
| `radioactiviteit_vervalwet` | voorlopig halveringstijd kwalitatief |
| `dosis_grootheden` | Extra |
| oefeningen `gevorderd` | weglaten |

## 7. Stand uitwerking
- 21/12/26: blauwdruk; `atoomkern_inleiding.tex`, `atoomkern_deeltjes.tex` (met quarksong), `atoomkern_antimaterie.tex` geschreven (2 uur). `atoomkern_inleiding_1uur.tex` en `atoomkern_deeltjes_1uur.tex` geschreven (1 uur, nog uitgecommentarieerd in `Cursus_5de_1uur.tex`). Niets nagekeken.
- 22/12/26: `atoomkern_bouw`, `atoomkern_bindingsenergie`, `atoomkern_bindingsenergie_berekenen` (2 uur), `atoomkern_fusie_splijting`, `atoomkern_kernenergie`, `atoomkern_kernenergie_toekomst` (2 uur) geschreven, 5 TikZ-figuren getest. Niets nagekeken. 
- 22/12/26: H-A afgewerkt: `atoomkern_samenvatting(_1uur)`, `atoomkernoef_inleiding`, `_vragen` (9), `_basis` (6), `_gevorderd` (7, enkel 2 uur). Nieuw: `appendix_gegevens_nucliden.tex` (nuclidekaart + tabel, AME2020/NUBASE2020/ICRP-107), alle massa's in H-A daarmee gelijkgezet. Niets nagekeken.
- 22/12/26: H-B geschreven: `radioactiviteit_inleiding(_1uur)`, `_verval`, `_straling`, `_eigenschappen`, `_vervalwet` (2 uur) en `_vervalwet_1uur` (halveringstijd kwalitatief), `_samenvatting(_1uur)`, `radioactiviteitoef_inleiding`, `_vragen` (8), `_basis` (8), `_gevorderd` (7, enkel 2 uur; heette in §4 `_vervalwet`). 5 TikZ-figuren getest. Open: `_eigenschappen` is Extra voor 1 uur en staat nu wel in de (uitgecommentarieerde) 1-uurslijst; vraag 7 van `_vragen` (doordringend vermogen) steunt erop. Niets nagekeken.
- 22/12/26: H-C geschreven: `dosis_inleiding(_1uur)`, `_effecten`, `_grootheden` (Extra 1 uur), `_bescherming` (Extra: kwadratenwet, bestraling/besmetting), `_kernenergie`, `_toepassingen` (volledig Extra), `_samenvatting(_1uur)`, `dosisoef_inleiding`, `_vragen` (8), `_basis` (6, enkel 2 uur). Volgorde gewijzigd tegenover §5: effecten, grootheden, bescherming, kernenergie, toepassingen (de grootheden en bescherming zijn nodig om de ongevallen te bespreken). Cijfers bevolkingsdosis (tabel in `dosis_effecten`) uit het FANC-rapport 2025 (cijfers 2021, Bronnen/websites/FANC). Open: `dosis_bescherming` verwijst naar `fig:afscherming` in `radioactiviteit_eigenschappen` (Extra voor 1 uur). Niets nagekeken.

- 22/12/26: op vraag van Daan (kaart minder bruikbaar dan die van Interactie, tabel moet als één document te downloaden zijn): `appendix_gegevens_nucliden` is nu enkel een tabel met 184 nucliden per element (met % in de natuur, zonder dochter: leerlingen bepalen die zelf), 3 pagina's, de overzichtskaart verhuisd naar `radioactiviteit_verval`.

## 8. Beslissingen (21/12/26)
- 22/12/26: `radioactiviteit_eigenschappen` en `dosis_grootheden` staan in de 1-uurscursus als Extra (remark bovenaan). H-C-volgorde effecten, grootheden, bescherming, kernenergie, toepassingen goedgekeurd.
1. Deeltjesfysica in 1 uur: verkorte versie (`atoomkern_deeltjes_1uur.tex`).
2. H-C: het dosisequivalent in Sv is wat het leerplan vraagt. Geabsorbeerde dosis en effectieve dosis enkel om op te bouwen en uit te leggen.
3. Vervalwet in 1 uur: voorlopig enkel halveringstijd kwalitatief.
4. Eenheden in kernfysica: u en MeV, zonder de regel van de beduidende cijfers.
5. Kernenergie in H-A en in H-C, elk met een andere invalshoek (energie tegenover straling en de mens).
6. Quarksong: https://www.youtube.com/watch?v=U0kXkWXSXRA (niet van Daan).
7. Kernnotatie met het pakket `mhchem` (`\ce{...}`).
