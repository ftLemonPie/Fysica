# Blauwdruk kernfysica 6 BCTE (Biotechnologische en Chemische Technieken, dubbele finaliteit)

Opgesteld 22/12/26. Status: **uitgeschreven, niet nagekeken**. Cursusbestand: `6de/Cursus_6BCTE.tex`.
Vertrekpunt: de kernfysica van de 5de (`atoomkern_*`, `radioactiviteit_*`, `dosis_*`, zie `blauwdruk_kernfysica.md`).

## 1. Leerplan naast elkaar

BCTE: leerplan november 2025, LPD 4 F (fusie en splijting voor energievoorziening) en LPD 5 F (veiligheidsaspecten). 1 uur en 2 uur: zie `blauwdruk_kernfysica.md` §1.

| Inhoud | 2 uur | 1 uur | 6 BCTE |
|---|---|---|---|
| Quarks, antimaterie | leerstof (basis) | verkort | weggelaten |
| $E = m \cdot c^2$ | berekenen | toelichten | toelichten |
| Massadefect, bindingsenergie | berekenen | weinig of Extra | bespreken, **uitdrukkelijk geen berekeningen** |
| Grafiek bindingsenergie per nucleon | leerstof | leerstof | **Extra** |
| Fusie en splijting, zon en kerncentrale | leerstof, berekenen | leerstof, een voorbeeld | leerstof, zonder berekening |
| Gecentraliseerde productie, nauwelijks CO2, uraniumerts, afval, uitdagingen fusie | deels | Extra | leerstof |
| Werking kerncentrale met veiligheids- en regelsystemen | leerstof | leerstof | leerstof (Extra in het leerplan, beslist door Daan 22/12/26) |
| Kernongevallen | leerstof | leerstof | **Extra** |
| Verval, soorten straling, stabiliteitsband | leerstof | leerstof | leerstof (natuurlijke straling) |
| Ioniserend en doordringend vermogen | leerstof | Extra | **leerstof** |
| Halveringstijd | vervalwet met formule | kwalitatief | leerstof met halveren, formule Extra (beslist 22/12/26) |
| Effect op weefsels **en materialen** (broos) | weefsels | weefsels | weefsels en materialen |
| Geabsorbeerde dosis, veiligheidsnormen | dosisequivalent, effectieve dosis | Extra | leerstof, zonder weegfactoren |
| Bestraling tegenover besmetting | Extra | Extra | **leerstof** |
| Diagnose, radiotherapie, voeding doorstralen | Extra | Extra | **leerstof** |

## 2. Delen, vereenvoudigen of weglaten

Alles staat in `6de/` met suffix `_6BCTE`, ook de labels. De originelen in `5de/` zijn niet gewijzigd. Bijna geen kernfysicabestand van de 5de kan ongewijzigd gedeeld worden: ze verwijzen naar bestanden die niet in de BCTE-cursus staan (dat geeft `??`) of bevatten berekeningen.

| 5de | 6 BCTE |
|---|---|
| `atoomkern_deeltjes`, `_antimaterie`, `_bindingsenergie_berekenen`, `atoomkernoef_gevorderd` | weggelaten |
| `atoomkern_bouw`, `_bindingsenergie`, `_fusie_splijting`, `_kernenergie`, `_kernenergie_toekomst` | vereenvoudigde versie |
| `radioactiviteit_verval`, `_straling`, `_vervalwet` | vereenvoudigde versie |
| `radioactiviteit_eigenschappen` | eigen versie, leerstof |
| `dosis_effecten`, `_grootheden`, `_kernenergie` | vereenvoudigde versie |
| `dosis_bescherming`, `_toepassingen` | eigen versie, leerstof, met labo en industrie |
| `appendix_standaardvorm_*`, `appendix_exponentieel_*`, `appendix_gegevens_nucliden` | **gedeeld** via `../5de/` |
| `6de/inleiding_hoe_fysica_te_studeren_6` | **gedeeld** |

`appendix_gegevens_constanten` staat er niet in: het verwijst naar elektriciteit en magnetisme van de 5de.

## 3. Inhoud

**H1 Kernsplijting en kernfusie (LPD 4 F).** Bouw en isotopen, sterke kernkracht, massa en energie, splijting, fusie, kettingreactie, energieomzettingen in een centrale, onderdelen van een centrale, regelkring en noodstop (aansluiting bij de lessen over regelkringen), voor- en nadelen, België, ITER. Extra: grafiek bindingsenergie per nucleon. Oefeningen: 9 vragen, 6 basis.

**H2 Radioactiviteit (LPD 5 F).** Stabiel en instabiel, nuclidekaart, tabel opzoeken, alfa, bèta en gamma, vervalreacties aanvullen, ioniserend en doordringend vermogen, halveringstijd en activiteit. Extra: bèta-plus, formule. Oefeningen: 6 vragen, 7 basis.

**H3 Straling en veiligheid (LPD 5 F).** Effect op cellen en materialen, bronnen, gray en sievert, dosistempo, limieten (ook 6 mSv voor leerlingen van 16 tot 18 jaar), bestraling en besmetting, tijd, afstand en afscherming, toepassingen, veiligheid splijting en fusie, afval. Extra: Tsjernobyl en Fukushima. Oefeningen: 8 vragen, 5 basis.

Contexten: fosfor-32 in een biotechnologisch labo, afval bewaren, steriliseren, niveaumeting in een tank, diktemeting, dosimeter.

**Herhaling (eigen `\part` na H3).** `herhaling_kernfysicaoef_inleiding`, `_gemengd` (10, leerstof door elkaar) en `_geintegreerd` (5 situaties: tritium, jodium-131 in melk, technetium-99m van reactor tot patiënt, niveaumeting met cesium-137, noodstop en afval). Zelfde opbouw als `herhaling_elektriciteitoef_*` in de 5de, zonder berekeningen met massadefect.

## 4. Open punten voor Daan
1. **Beslist (Daan, 22/12/26):** halveringstijd en activiteit blijven leerstof, ook al staan ze niet letterlijk in het BCTE-leerplan. Afval, tracers en normen kunnen er niet zonder.
2. **Beslist (Daan, 22/12/26):** ook de eenvoudige formule dosis = dosistempo · tijd blijft leerstof.
3. Het antineutrino is weggelaten uit de vervalreacties, met een opmerking.
4. Strontium-94 en rubidium-96 komen voor in kernreacties. Sr-94 staat in de tabel met nucliden, Rb-96 (oefening 4 van `atoomkernoef_basis_6BCTE`) nog niet.
5. Titelfoto: JET, dezelfde als in de 5de. Past bij kernfusie.
6. Golven: plaats voorzien in `Cursus_6BCTE.tex` (uitgecommentarieerd), schrijft Daan later.
