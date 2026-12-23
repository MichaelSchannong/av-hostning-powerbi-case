# Opgaven i Power BI

## Udgangspunkt

Et udtræk fra Business Central med finansposter, sagsposter, budget, sagsplan, debitor- og kreditorposter pr.
30. september 2026. Opgaven blev givet i forbindelse med en jobsamtale og er siden bygget videre til en komplet løsning.

## Underspørgsmål

| | Spørgsmål |
|---|---|
| 1 | **Data:** Hvordan renses udtrækket, så alle poster bevares, og fejl bliver synlige? |
| 2 | **Model:** Hvordan bindes tabellerne sammen med entydige filterveje og én kalender? |
| 3 | **Pålidelighed:** Hvordan dokumenteres det, at tallene stemmer med regnskabet? |
| 4 | **Økonomi:** Hvordan er resultat og balance, og hvordan ligger de mod budget? |
| 5 | **Forretning:** Hvilke afdelinger, projekter og kunder skaber og mister bidrag? |
| 6 | **Ressourcer:** Hvordan bruges timerne, og hvem arbejder over norm? |
| 7 | **Likviditet:** Hvordan ser pengestrøm, debitorer og kreditorer ud, og hvor ender 2026? |

## Hvad vi har lavet

1. **Renset data** til et guldlag med 6 faktatabeller og 10 dimensioner ([datarensning](../datarensning/README.md)).
2. **Bygget et stjerneskema** med over 30 relationer, én kalender og inaktive relationer, der aktiveres med `USERELATIONSHIP`.
3. **Skrevet forretningsreglerne i DAX** ([notebook](../dax/DAX_gennemgang.ipynb)).
4. **Kontrolleret tallene** med afstemning mod finans, balancekontrol, to pengestrømsmetoder og genberegning fra rådata.
5. **Bygget 15 rapportsider** og skrevet [casen](../case/AV_Hostning_Case.pdf) med konklusion og anbefalinger.

## Rapportsiderne

### 1. Historien
![Historien](../billeder/01-historien.jpg)

### 2. Total opgørelse
![Total opgørelse](../billeder/02-total-opgoerelse.jpg)

### 3. Budget mod faktisk
![Budget mod faktisk](../billeder/03-budget-mod-faktisk.jpg)

### 4. Forecast 2026
![Forecast](../billeder/04-forecast.jpg)

### 5. Pengestrøm
![Pengestrøm](../billeder/05-pengestroem.jpg)

### 6. Debitorer
![Debitorer](../billeder/06-debitorer.jpg)

### 7. Kreditorer
![Kreditorer](../billeder/07-kreditorer.jpg)

### 8. Projektportefølje
![Projektportefølje](../billeder/08-projektportefoelje.jpg)

### 9. Projekt
![Projekt](../billeder/09-projekt.jpg)

### 10. Projektledere
![Projektledere](../billeder/10-projektledere.jpg)

### 11. Kunder
![Kunder](../billeder/11-kunder.jpg)

### 12. Afdelinger
![Afdelinger](../billeder/12-afdelinger.jpg)

### 13. Timer
![Timer](../billeder/13-timer.jpg)

### 14. Ressourceudnyttelse
![Ressourceudnyttelse](../billeder/14-udnyttelse.jpg)

### 15. Datakvalitet
![Datakvalitet](../billeder/15-datakvalitet.jpg)
