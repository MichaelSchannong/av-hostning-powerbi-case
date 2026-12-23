# Power BI-filerne

| Fil / mappe | Indhold |
|---|---|
| `AvHostning.pbip` | Løsningen som Power BI-projekt, så ændringer kan følges i Git. |
| `AvHostning.SemanticModel/` | Model, relationer, Power Query og DAX i TMDL. |
| `AvHostning.Report/` | Sider og visuals i JSON. |
| `AvHostning-tema.json` | Rapportens farvetema. |

## Åbn den

1. Installér Power BI Desktop.
2. Åbn `AvHostning.pbip`.
3. Ret stien til datafilen under **Transformér data → Indstillinger for datakilde** og vælg
   [`data/AV_Hostning_guld.xlsx`](../data/). Stien i filerne peger på forfatterens egen computer. Tryk derefter **Opdater**; repoet indeholder ikke en datacache.

Tre visuals bruger custom visual'et **HTML Content**.
