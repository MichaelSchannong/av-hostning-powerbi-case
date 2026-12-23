# Sådan er data renset

## Lagdeling

| Lag | Indhold |
|---|---|
| Bronze | Business Central-udtræk i Excel, uændret (indgår ikke i repoet) |
| Sølv | Rensning, fortegn, datoer, tomme nøgler og fejlmarkering |
| Guld | [6 faktatabeller og 10 dimensioner](../data/) |
| Model | Stjerneskema i Power BI med DAX ovenpå |

## Fire principper

1. **Fejl markeres, de slettes ikke.** `DQ_`-kolonner (Ja/Nej) flagger fejlen, så den kan rettes i kildesystemet.
2. **Ingen poster forsvinder.** Tomme nøgler får værdien `INGEN`, og dimensionen får en `INGEN`-række.
3. **Ét fortegn pr. tabeltype.** I sagsposter er salg og kost positive. Finans og budget beholder BC-fortegn.
4. **Årsafslutninger markeres.** `C31-12-ÅÅÅÅ` konverteres til en dato, og ultimoposterne flages.

## Filer

- [Rensning_og_kontrol.ipynb](Rensning_og_kontrol.ipynb): efterprøver reglerne og afstemningerne på guldlaget.
- [powerquery.md](powerquery.md): de trin, Power BI udfører ved indlæsning.

> Notebooken arbejder på det **færdige guldlag**. Selve omformningen fra råudtræk til guldlag ligger ikke som script
> i repoet.

## Kør notebooken selv

```powershell
pip install pandas openpyxl jupyter
jupyter notebook datarensning/Rensning_og_kontrol.ipynb
```
