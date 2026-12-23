# Kalender – kolonner og brug

Tabel: **Kalender** (beregnet, `CALENDARAUTO()`). Se koden i [Kalender.dax](Kalender.dax).

## Kolonner

| Kolonne | Type | Eksempel | Synlig | Sorteres efter | Bruges til |
|---|---|---|---|---|---|
| Dato | Dato | 31-12-2026 | Ja | – | **Alle tidsfunktioner** (datokolonnen i datotabellen) |
| DatoKey | Heltal | 20261231 | Skjult | – | Nøgle til Dim_Dato_guld (1:1) |
| År | Heltal | 2026 | Ja | – | Akse/filter |
| Kvartalsnr | Heltal | 4 | Skjult | – | Sortering af Kvartal |
| Kvartal | Tekst | K4 | Ja | Kvartalsnr | Akse/filter |
| ÅrKvartal | Tekst | 2026-K4 | Ja | (sorterer korrekt som tekst) | Akse |
| Månednr | Heltal | 12 | Skjult | – | Sortering af Måned |
| Måned | Tekst | december | Ja | Månednr | Akse |
| Måned kort | Tekst | dec | Ja | Månednr | Akse (smal) |
| ÅrMånedNr | Heltal | 202612 | Skjult | – | Sortering af ÅrMåned |
| ÅrMåned | Tekst | 2026-12 | Ja | ÅrMånedNr | Månedsakse på tværs af år |
| Månedsstart | Dato | dec 2026 | Ja | – | Månedsakse som rigtig dato |
| Uge | Heltal | 53 | Ja | – | ISO-ugenummer |
| Ugedagsnr | Heltal | 4 | Skjult | – | Sortering af Ugedag |
| Ugedag | Tekst | torsdag | Ja | Ugedagsnr | Akse/filter |
| ErWeekend | Tekst | Nej | Ja | – | Filter |

## Relation og filterretning

```
Kalender ──1:1 (begge retninger)── Dim_Dato_guld ──1:* ── Fakta_Sagspost / Sagsplan / Finanspost /
   [DatoKey]                          [DatoKey]            Finansbudget / Debitorpost / Kreditorpost
```

- Alle faktatabeller er allerede koblet til `Dim_Dato_guld[DatoKey]`; Kalender hænger på den, så de eksisterende relationer er uændrede.
- **Brug felter fra `Kalender` i visuals og i tidsfunktioner.** `Dim_Dato_guld` kan skjules, når alle rapporter bruger Kalender.

## Husk

- Kalenderen er markeret som **datotabel** på `Kalender[Dato]` (kræves af DATESYTD, SAMEPERIODLASTYEAR m.fl.).
- `CALENDARAUTO()` ser kun rigtige datokolonner. Heltals-datoer som `Bogføringsdato` tæller ikke med. Hvis `Dim_Dato_guld[ÅrMåned]` en dag forsvinder, skal kalenderen skiftes til `CALENDAR(DATE(2023,1,1), DATE(2026,12,31))`.
- Ugenumre er ISO (uge 53 findes i 2026).
