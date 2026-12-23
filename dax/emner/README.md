# DAX – AV Hostning (Power BI)

Samlet overblik over alle DAX-udregninger i semantisk model **AvHostning** (Power BI Desktop).
Én fil pr. emne, så det er nemt at finde og vedligeholde. Start her.

> **Kilde til sandhed:** Målingerne ligger i selve Power BI-modellen. Denne mappe er dokumentation + kopi af koden,
> så den kan læses, versionsstyres og genskabes. Ændrer du en måling i Power BI, så opdater den tilsvarende fil her.

## Mappestruktur

```
DAX/
├── README.md                      ← du er her: indeks, konventioner, status
├── 00_Model/
│   └── Model_oversigt.md          ← tabeller, relationer, datafælder, ændringslog
├── 01_Kalender/
│   ├── Kalender.dax               ← beregnet tabel (CALENDARAUTO)
│   └── Kalender_kolonner.md       ← kolonner, sortering, relation
├── 02_Salg_Kost_Timer/
│   ├── Salg.dax
│   ├── Kost.dax
│   ├── Timer.dax
│   └── Resultat.dax               ← projektbidrag og dækningsgrad
├── 03_Budget/
│   └── Budget.dax                 ← faktisk vs. budget (finansposter)
├── 04_Tidsintelligens/
│   └── Tidsintelligens.dax        ← YTD, sidste år m.m. (skabeloner, TESTET, ikke i modellen endnu)
├── 05_Regnskab/
│   ├── Regnskab.dax               ← indkomst + balance (år > kvartal > måned)
│   └── Rapportside_Regnskab.md    ← guide til rapportsiden i Power BI Desktop
└── 99_Diagnostik/
    └── Diagnostik.dax             ← kontrolforespørgsler (rækker, forældreløse, DQ)
```

Nummerprefix = rækkefølge: **model → kalender → basismålinger → afledte målinger → tid → diagnostik**.
Nye emner får næste ledige nummer (fx `05_Debitor_Kreditor/`). `99_` er altid diagnostik.

## Indeks over alle målinger

Status: **I model** = oprettet i Power BI. **Skabelon** = testet DAX, ikke oprettet.

| Måling | Tabel | Visningsmappe | Fil | Format | Bygger på | Status |
|---|---|---|---|---|---|---|
| Salg | Fakta_Sagspost_guld | Salg | [Salg.dax](02_Salg_Kost_Timer/Salg.dax) | `#,0` | kolonne Salgsbeløb | I model |
| Kost | Fakta_Sagspost_guld | Kost | [Kost.dax](02_Salg_Kost_Timer/Kost.dax) | `#,0` | kolonne Kostbeløb | I model |
| Kost ressourcer | Fakta_Sagspost_guld | Kost | [Kost.dax](02_Salg_Kost_Timer/Kost.dax) | `#,0` | Kost | I model |
| Kost finanskonto | Fakta_Sagspost_guld | Kost | [Kost.dax](02_Salg_Kost_Timer/Kost.dax) | `#,0` | Kost | I model |
| Antal timer | Fakta_Sagspost_guld | Timer | [Timer.dax](02_Salg_Kost_Timer/Timer.dax) | `#,0.0` | kolonne Timer | I model |
| Timer normal | Fakta_Sagspost_guld | Timer | [Timer.dax](02_Salg_Kost_Timer/Timer.dax) | `#,0.0` | Antal timer | I model |
| Timer overtid | Fakta_Sagspost_guld | Timer | [Timer.dax](02_Salg_Kost_Timer/Timer.dax) | `#,0.0` | Antal timer | I model |
| Timeværdi til salgspris | Fakta_Sagspost_guld | Timer | [Timer.dax](02_Salg_Kost_Timer/Timer.dax) | `#,0` | kolonne Timeværdi_salgspris | I model |
| Kost pr. time | Fakta_Sagspost_guld | Timer | [Timer.dax](02_Salg_Kost_Timer/Timer.dax) | `#,0.00` | Kost ressourcer, Antal timer | I model |
| Projektbidrag i alt | Fakta_Sagspost_guld | Resultat | [Resultat.dax](02_Salg_Kost_Timer/Resultat.dax) | `#,0` | Salg, Kost | I model |
| Dækningsgrad | Fakta_Sagspost_guld | Resultat | [Resultat.dax](02_Salg_Kost_Timer/Resultat.dax) | `0.0%` | Projektbidrag i alt, Salg | I model |
| Faktisk resultat | Fakta_Finanspost_guld | Budget | [Budget.dax](03_Budget/Budget.dax) | `#,0` | kolonne Beløb | I model |
| Budget resultat | Fakta_Finanspost_guld | Budget | [Budget.dax](03_Budget/Budget.dax) | `#,0` | Fakta_Finansbudget_guld[Beløb] | I model |
| Budgetafvigelse | Fakta_Finanspost_guld | Budget | [Budget.dax](03_Budget/Budget.dax) | `#,0` | Faktisk resultat, Budget resultat | I model |
| Budgetafvigelse % | Fakta_Finanspost_guld | Budget | [Budget.dax](03_Budget/Budget.dax) | `0.0%` | Budgetafvigelse, Budget resultat | I model |
| Sidste bogføringsdato | Fakta_Finanspost_guld | Budget | [Budget.dax](03_Budget/Budget.dax) | `0` | kolonne DatoKey | I model |
| Budget til dato | Fakta_Finanspost_guld | Budget | [Budget.dax](03_Budget/Budget.dax) | `#,0` | Budget resultat, Sidste bogføringsdato | I model |
| Afvigelse til dato | Fakta_Finanspost_guld | Budget | [Budget.dax](03_Budget/Budget.dax) | `#,0` | Faktisk resultat, Budget til dato | I model |
| Afvigelse til dato % | Fakta_Finanspost_guld | Budget | [Budget.dax](03_Budget/Budget.dax) | `0.0%` | Afvigelse til dato, Budget til dato | I model |
| Omsætning (finans) | Fakta_Finanspost_guld | Regnskab | [Regnskab.dax](05_Regnskab/Regnskab.dax) | `#,0` | kolonne Beløb, Dim_Konto | I model |
| Omkostninger (finans) | Fakta_Finanspost_guld | Regnskab | [Regnskab.dax](05_Regnskab/Regnskab.dax) | `#,0` | kolonne Beløb, Dim_Konto | I model |
| Total indkomst | Fakta_Finanspost_guld | Regnskab | [Regnskab.dax](05_Regnskab/Regnskab.dax) | `#,0` | Faktisk resultat | I model |
| Aktiver | Fakta_Finanspost_guld | Regnskab | [Regnskab.dax](05_Regnskab/Regnskab.dax) | `#,0` | kolonne Beløb, Kalender | I model |
| Passiver ekskl. periodens resultat | Fakta_Finanspost_guld | Regnskab | [Regnskab.dax](05_Regnskab/Regnskab.dax) | `#,0` | kolonne Beløb, Kalender | I model |
| Periodens resultat (ikke afsluttet) | Fakta_Finanspost_guld | Regnskab | [Regnskab.dax](05_Regnskab/Regnskab.dax) | `#,0` | kolonne Beløb, Kalender | I model |
| Passiver i alt | Fakta_Finanspost_guld | Regnskab | [Regnskab.dax](05_Regnskab/Regnskab.dax) | `#,0` | de to ovenfor | I model |
| Balancekontrol | Fakta_Finanspost_guld | Regnskab | [Regnskab.dax](05_Regnskab/Regnskab.dax) | `#,0` | Aktiver, Passiver i alt | I model |
| Salg YTD, Salg sidste år m.fl. | (Fakta_Sagspost_guld) | Tid | [Tidsintelligens.dax](04_Tidsintelligens/Tidsintelligens.dax) | | Kalender | Skabelon |

Beregnet tabel: **Kalender** → [Kalender.dax](01_Kalender/Kalender.dax) (I model). Hierarki **Kalender[Tid]** = År > Kvartal > Måned (I model).

## Navnekonventioner

- **Målingsnavn:** dansk, mellemrum tilladt, ingen forkortelser (`Antal timer`, ikke `AntTim`).
- **Navnekonflikt:** en måling må ikke hedde det samme som en kolonne i samme tabel. Derfor `Antal timer` (kolonnen hedder `Timer`) og `Projektbidrag i alt` (kolonnen hedder `Projektbidrag`).
- **Visningsmappe** = emnet (Salg / Kost / Timer / Resultat / Budget / Tid).
- **Fortegn i Budget-målingerne:** vendt (`-SUM`), så omsætning/overskud er **positivt** og omkostning **negativt**. Positiv afvigelse = bedre end budget. Finansposterne selv er debet minus kredit.
- **Hver måling har en beskrivelse** i modellen. Kopieres ind i `.dax`-filens header.
- **Dato:** brug altid `Kalender[Dato]` i tidsfunktioner, aldrig `Dim_Dato_guld`.

## Datafælder man skal kende (kort – detaljer i 00_Model)

1. **Ultimoposter** (`ErUltimopost = "Ja"`) i Fakta_Finanspost nulstiller resultatkonti ved årsafslutning. Skal altid fraregnes ved sammenligning med budget.
2. **Budgettet er flad fordelt** pr. måned og findes kun for resultatkonti.
3. **2026-budgettet er et helt år**, bogføringen stopper 30-09-2026 → brug `Budget til dato` for 2026.
4. **Datoer i fakta er heltal.** `DatoKey` (ÅÅÅÅMMDD) er den rigtige nøgle. `Bogføringsdato` m.fl. er Excel-serienumre.
5. **`DQ_Log_guld`** kan ikke ses af DAX-motoren (ukendt årsag, ikke undersøgt).

## Sådan arbejder du videre

- **Ny måling:** læg den i den passende emnemappe, tilføj header (se skabelon nederst), tilføj en række i indekset ovenfor, og opret den i Power BI.
- **Ny emnemappe:** næste ledige nummer, egen `.dax`, og tilføj til mappestrukturen og indekset.
- **Test:** kør de relevante forespørgsler i `99_Diagnostik/Diagnostik.dax` (rækkeantal og afstemning).

### Skabelon til ny måling

```dax
// ============================================================
// Måling   : <navn>
// Tabel    : <hjemtabel>
// Mappe    : <visningsmappe>
// Format   : <formatstreng>
// Bygger på: <kolonner / andre målinger>
// Beskrivelse: <hvad den viser, fortegn, forbehold>
// ============================================================
<navn> =
    <udtryk>
```
