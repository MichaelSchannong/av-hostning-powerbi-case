# Rapportside: Indkomst og balance (år → kvartal → måned)

Modellen er klar (hierarki + målinger). **Selve siden bygges i Power BI Desktop**, fordi Power BI Modeling MCP kun kan ændre
modellen, ikke rapportsider eller visuals. Det tager få minutter.

## Det modellen allerede har

| Del | Navn | Hvor |
|---|---|---|
| Hierarki | **Kalender[Tid]** = År > Kvartal > Måned | Kalender |
| Indkomst | Omsætning (finans), Omkostninger (finans), Total indkomst | Fakta_Finanspost_guld › mappe *Regnskab* |
| Balance | Aktiver, Passiver ekskl. periodens resultat, Periodens resultat (ikke afsluttet), Passiver i alt, Balancekontrol | samme mappe |

## Byg siden (anbefalet layout)

**1. Matrix (hovedvisual, kan bores ned)**
1. Indsæt visual → **Matrix**.
2. **Rækker:** træk hierarkiet `Kalender › Tid` ind (År, Kvartal, Måned i den rækkefølge).
3. **Værdier:** `Omsætning (finans)`, `Total indkomst`, `Aktiver`, `Passiver i alt`, `Balancekontrol`.
4. Slå **Trin** (Row headers → +/− ikoner) til, så man kan folde ud år → kvartal → måned.
5. Eller brug drill-pilene øverst på visualet: **↓** (gå ned et niveau), **⇊** (udvid til næste niveau), **↑** (op).

**2. Søjlediagram – indkomst pr. periode**
- Akse: `Kalender › Tid` (samme hierarki). Værdier: `Omsætning (finans)` og `Total indkomst`.
- Drill-ned: tænd **Drill-tilstand** (pilen øverst) og klik på en søjle for at gå fra år til kvartaler til måneder.

**3. Linjediagram – balance ultimo**
- Akse: `Kalender › Tid`. Værdier: `Aktiver` og `Passiver i alt` (to linjer, der skal ligge oven på hinanden).
- Tilføj `Balancekontrol` som kort/tabel: skal vise 0.

**4. Slicer til år (valgfrit)**
- Indsæt **Slicer** med `Kalender[År]` (stil: Fliser eller Dropdown) for at filtrere hele siden.

## Husk ved læsning af tallene

- **Indkomst er bevægelse i perioden; balance er saldo ultimo perioden.** Derfor ændrer Aktiver sig ikke på samme måde som indkomst.
- **Fortegn:** omsætning, indkomst, aktiver og passiver er vist positive. Negativ *Total indkomst* = underskud i perioden.
- **Fremtidige måneder** (okt–dec 2026) har ingen indkomst, men balancen viser seneste saldo (bogføringen stopper 30-09-2026). Vil man skjule dem: filtrér visualet på `Kalender[Dato]` ≤ seneste bogføringsdato, eller brug `[Sidste bogføringsdato]` i en betingelse.
- **Balancen går kun op, fordi `Periodens resultat (ikke afsluttet)` er med.** Ved afsluttede år er den 0.
- **Total indkomst** er resultat (omsætning minus omkostninger). Hvis du mente alene omsætning, så brug `Omsætning (finans)`.

## Kontroltal (ultimo året)

| År | Omsætning | Total indkomst | Aktiver | Passiver i alt | Balancekontrol |
|---|---|---|---|---|---|
| 2023 | 24.448.500 | 2.758.710 | 15.738.761 | 15.738.761 | 0 |
| 2024 | 28.433.950 | 3.671.951 | 17.573.762 | 17.573.762 | 0 |
| 2025 | 25.970.650 | 1.353.068 | 16.937.964 | 16.937.964 | 0 |
| 2026* | 26.125.550 | 3.596.666 | 22.582.146 | 22.582.146 | 0 |

\* Bogføring til og med 30-09-2026.

2026 pr. kvartal (Total indkomst): K1 262.489 · K2 3.154.588 · K3 179.589 · K4 tom.
