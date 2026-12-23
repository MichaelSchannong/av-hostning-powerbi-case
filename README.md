# AV Hostning – Power BI-case

Fra rå Business Central-data til et beslutningsgrundlag for økonomi, projekter, timer, likviditet og forecast.
Udarbejdet af **Michael Schannong**.

> **Data er fiktive.** AV Hostning er en opdigtet virksomhed. Datasættet er lavet med AI efter tabelstrukturen i
> Microsoft Dynamics 365 Business Central, og alle navne er opfundet.

![Forsiden i rapporten](billeder/01-historien.jpg)

## Problemstilling

> Hvordan omdannes rå og ufuldkomne Business Central-data til en pålidelig Power BI-løsning, og hvad viser løsningen
> om, hvor AV Hostning tjener og taber penge, og hvor ledelsen skal handle?

Udtrækket har fejl, som man ser dem i virkeligheden: årsafslutninger nulstiller resultatkonti, datoer står i flere
formater, nøgler mangler, og over halvdelen af budgetlinjerne har ingen afdeling.

## Hovedresultater (1.1.2023 – 30.9.2026)

| | |
|---|---|
| Omsætning | 105,0 mio. kr. |
| Resultat før skat | 14,6 mio. kr. (10,3 mio. over budget) |
| Soliditet | 71,4 % |
| Projekter | 47 af 82 afsluttede projekter under pres mod budget |
| Udnyttelse | 39 % |

Udlejningen bærer overskuddet. Projektforretningen dækker ikke sine egne lønninger.

## Visualiseringer

15 rapportsider bygget med kort (KPI), slicere, tabeller, søjle-, bjælke-, linje- og kombinationsdiagrammer samt
tre HTML-visuals (custom visual *HTML Content*) til den dynamiske fortælling. Siderne er vist i
[opgaven/](opgaven/README.md).

## DAX

258 målinger i tabellen `_Measures`, ordnet i mapper: projekter, økonomi (budget, DuPont, forecast, pengestrøm,
regnskab), debitorer og kreditorer, datakvalitet og HTML. Dertil beregnede tabeller og kolonner.

- [DAX-notebook med al koden](dax/DAX_gennemgang.ipynb)
- [Basismålinger forklaret emne for emne](dax/emner/README.md)

## Indhold

| Mappe | Indhold |
|---|---|
| [data/](data/) | Datafilen (Excel, rensede data) |
| [datarensning/](datarensning/) | Regler, notebook med kontroller og Power Query |
| [powerbi/](powerbi/) | Power BI-projekt (PBIP/TMDL) og tema |
| [opgaven/](opgaven/) | Hvad opgaven gik ud på, og hvad der er lavet |
| [dax/](dax/) | DAX-koderne |
| [case/](case/) | [Den færdige case som PDF](case/AV_Hostning_Case.pdf) |
| [billeder/](billeder/) | Skærmbilleder af alle rapportsider |

## Værktøjer

Excel · Power Query · Power BI Desktop · DAX · Python/Jupyter (kontrol og dokumentation).
AI (Claude) er brugt til at lave datasættet og som hjælp til teksten.
