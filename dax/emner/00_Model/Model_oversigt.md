# Model-oversigt – AvHostning

Semantisk model i Power BI Desktop (`AvHostning`, import-tilstand, kultur da-DK, kompatibilitetsniveau 1606).
Kilde: Excel-filen `AV_Hostning_guld.xlsx` i projektmappen. Tabelsuffikset `_guld` = gold-lag.

## Tabeller

| Type | Tabel | Rækker | Rolle |
|---|---|---|---|
| Kalender | **Kalender** | 1.461 | Beregnet (CALENDARAUTO), markeret datotabel. Se 01_Kalender |
| Dimension | Dim_Dato_guld | 1.461 | Original datodimension. `DatoKey` ÅÅÅÅMMDD. Hænger 1:1 på Kalender |
| Dimension | Dim_Konto_guld | 56 | Kontoplan: Regnskab (Resultatopgørelse/Balance), Kontotype, Kontogruppe, Rapportlinje |
| Dimension | Dim_Afdeling_guld | 4 | AfdelingKode, Afdeling |
| Dimension | Dim_Forretningsomraade_guld | 4 | ForretningsomraadeKode, Forretningsområde |
| Dimension | Dim_Kunde_guld | 23 | Kunder |
| Dimension | Dim_Kreditor_guld | 27 | Leverandører |
| Dimension | Dim_Ressource_guld | 22 | Medarbejdere/ressourcer |
| Dimension | Dim_Sag_guld | 101 | Sager (projekter) |
| Dimension | Dim_Sagsopgave_guld | 600 | Opgaver pr. sag |
| Dimension | Dim_Plantype_guld | 4 | BUDGET / TILBUD / KONTRAKT / RE |
| Fakta | Fakta_Sagspost_guld | 5.036 | Sagsposter: Salg, Kost, Timer, Projektbidrag |
| Fakta | Fakta_Sagsplan_guld | 581 | Sagsplanlinjer (budget/tilbud/kontrakt/restestimat pr. sag) |
| Fakta | Fakta_Finanspost_guld | 13.973 | Finansposter (inkl. 99 ultimoposter) |
| Fakta | Fakta_Finansbudget_guld | 1.776 | Finansbudget pr. konto/måned |
| Fakta | Fakta_Debitorpost_guld | 2.299 | Debitorposter |
| Fakta | Fakta_Kreditorpost_guld | 2.380 | Kreditorposter |
| Log | DQ_Log_guld | – | Datakvalitetslog. **Kan ikke ses af DAX** (se åbne punkter) |
| System | DateTableTemplate_…, LocalDateTable_… | – | Skjulte auto-dato-tabeller (Power BI) |

## Relationer (36)

Alle er mange-til-en i én retning, medmindre andet står.

| Fra (fakta) | Til (dimension) | Via | Aktiv |
|---|---|---|---|
| Alle 6 faktatabeller | Dim_Dato_guld | DatoKey | Ja |
| Kalender | Dim_Dato_guld | DatoKey (1:1, begge retninger) | Ja |
| Sagspost, Sagsplan | Dim_Konto_guld | KontoNr | Ja |
| **Finanspost, Finansbudget** | **Dim_Konto_guld** | KontoNr (**ny**, tekst) | Ja |
| Sagspost, Sagsplan, Debitorpost | Dim_Kunde_guld | KundeNr | Ja |
| Dim_Sag_guld | Dim_Kunde_guld | KundeNr | Ja |
| Kreditorpost | Dim_Kreditor_guld | KreditorNr | Ja |
| Sagspost, Sagsplan | Dim_Ressource_guld | RessourceNr | Ja |
| Finanspost | Dim_Sag_guld | SagNr | Ja |
| Dim_Sagsopgave_guld | Dim_Sag_guld | SagNr | Ja |
| Sagspost, Sagsplan | Dim_Sag_guld | SagNr | **Nej** |
| Sagspost, Sagsplan | Dim_Sagsopgave_guld | SagsopgaveKey | **Nej** |
| **Sagspost, Finanspost, Finansbudget** | **Dim_Afdeling_guld** | AfdelingKode (**ny**) | Ja |
| **Sagspost, Finanspost, Finansbudget** | **Dim_Forretningsomraade_guld** | ForretningsomraadeKode (**ny**) | Ja |
| **Sagsplan** | **Dim_Plantype_guld** | Plantype (**ny**) | Ja |
| Sagspost, Finansbudget, Debitorpost, Kreditorpost | Fakta_Finanspost_guld | Løbenr (1:1, begge retninger) | **Nej** |
| Dim_Dato_guld[ÅrMåned] | LocalDateTable (auto) | Date | Ja |

Inaktive relationer er sandsynligvis inaktive for at undgå flertydige filterstier (kunde via sag og direkte). Brug `USERELATIONSHIP` i målinger, hvis de skal bruges.

## Datafælder (skal man kende)

1. **Ultimoposter:** `Fakta_Finanspost[ErUltimopost] = "Ja"` (99 stk.) nulstiller resultatkonti ved hvert årsskifte 2023-2025. Fraregnes i alle budgetmålinger.
2. **Fortegn i finans:** `Beløb` = debet minus kredit. Omsætning er negativ i data. Budgetmålingerne vender fortegnet.
3. **Budget:** findes kun for Resultatopgørelse-konti, flad fordelt pr. måned, ét år ad gangen (BUDGET2023…2026). 2026 er et helt år; bogføringen stopper 30-09-2026.
4. **Datoer som heltal:** `Bogføringsdato`, `Oprettelsesdato`, `Startdato`, `Ansættelsesdato` m.fl. er Excel-serienumre. `DatoKey` (ÅÅÅÅMMDD) er den brugbare nøgle.
5. **Sagspost:** `Posttype` er "Salg" eller "Forbrug"; `Type` er "Ressource" eller "Finanskonto". Salg findes kun på Posttype Salg, timer kun på ressourceposter.
6. **Skat** (rapportlinje 5) har bogføring men intet budget.

## Ændringslog

| Dato | Ændring |
|---|---|
| 20-11-2026 | Power BI Modeling MCP installeret og forbundet til Power BI Desktop |
| 20-11-2026 | `Dim_Afdeling_guld`, `Dim_Forretningsomraade_guld`: overskrifter løftet i Power Query, kolonner omdøbt (var Column1/Column2) |
| 20-11-2026 | `KontoNr` i Fakta_Finanspost og Fakta_Finansbudget ændret fra heltal til tekst (matcher Dim_Konto) |
| 20-11-2026 | 9 nye relationer (Konto, Plantype, Afdeling, Forretningsområde) |
| 20-11-2026 | 11 målinger oprettet: Salg, Kost, Timer, Resultat (02_Salg_Kost_Timer) |
| 20-11-2026 | 8 målinger oprettet: Budget (03_Budget) |
| 20-11-2026 | Tabellen **Kalender** oprettet (CALENDARAUTO), markeret datotabel, koblet 1:1 til Dim_Dato_guld |

Ændringer ligger i den åbne model og er først permanente, når `.pbix`-filen gemmes i Power BI Desktop.

## Åbne punkter (ikke rettet)

- **DQ_Log_guld:** DAX-motoren ser kun 18 tabeller; denne mangler. Kolonnerne hedder stadig Column1-6. Årsag ikke undersøgt.
- **Dim_Sag er ikke koblet til Afdeling/Forretningsområde** (ville give flertydige stier).
- **Standardsummering** står på Sum for år/dato/nøgle-kolonner (fx `Dim_Dato_guld[År]`, `Uge`) og Count på `ForfaldsDatoKey`.
- **Tekstflag** (`ErWeekend`, `ErRigtigMedarbejder`, `Åben` m.fl.) er tekst i stedet for sand/falsk.
- **ForfaldsDatoKey** i Debitor- og Kreditorpost har ingen relation til datotabellen.
- **Modelopdatering på modelniveau** fejlede én gang med en intern "Basisversion"-fejl. Opdatering pr. tabel/partition virker.
- **To datodimensioner:** `Dim_Dato_guld` og `Kalender` findes begge. Overvej at skjule `Dim_Dato_guld` i rapportvisningen.
