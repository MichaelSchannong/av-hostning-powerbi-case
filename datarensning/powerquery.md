# Power Query (M) pr. tabel

`<repo>` erstatter den lokale mappesti.

## Dim_Afdeling_guld

```powerquery
let
  Kilde = Excel.Workbook(File.Contents("<repo>\AV_Hostning_guld.xlsx"), null, true),
  #"Navigation 1" = Kilde{[Item = "Dim_Afdeling_guld", Kind = "Sheet"]}[Data],
  #"Hævede overskrifter" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Ændret kolonnetype" = Table.TransformColumnTypes(#"Hævede overskrifter", {{"AfdelingKode", type text}, {"Afdeling", type text}}, "da")
in
  #"Ændret kolonnetype"
```

## Dim_Dato_guld

```powerquery
let
  Kilde = Excel.Workbook(File.Contents("<repo>\AV_Hostning_guld.xlsx"), null, true),
  #"Navigation 1" = Kilde{[Item = "Dim_Dato_guld", Kind = "Sheet"]}[Data],
  #"Hævede overskrifter" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Ændret kolonnetype" = Table.TransformColumnTypes(#"Hævede overskrifter", {{"DatoKey", Int64.Type}, {"Dato", Int64.Type}, {"År", Int64.Type}, {"Kvartal", type text}, {"ÅrKvartal", type text}, {"Månednr", Int64.Type}, {"Måned", type text}, {"ÅrMåned", type date}, {"Uge", Int64.Type}, {"Ugedag", type text}, {"ErWeekend", type text}, {"FørSkæringsdato", type text}}, "da"),
  #"Fjernede kolonner" = Table.RemoveColumns(#"Ændret kolonnetype", {"Ugedag", "FørSkæringsdato"}, MissingField.Ignore)
in
  #"Fjernede kolonner"
```

## Dim_Forretningsomraade_guld

```powerquery
let
  Kilde = Excel.Workbook(File.Contents("<repo>\AV_Hostning_guld.xlsx"), null, true),
  #"Navigation 1" = Kilde{[Item = "Dim_Forretningsomraade_guld", Kind = "Sheet"]}[Data],
  #"Hævede overskrifter" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Ændret kolonnetype" = Table.TransformColumnTypes(#"Hævede overskrifter", {{"ForretningsomraadeKode", type text}, {"Forretningsområde", type text}}, "da")
in
  #"Ændret kolonnetype"
```

## Dim_Konto_guld

```powerquery
let
  Kilde = Excel.Workbook(File.Contents("<repo>\AV_Hostning_guld.xlsx"), null, true),
  #"Navigation 1" = Kilde{[Item = "Dim_Konto_guld", Kind = "Sheet"]}[Data],
  #"Hævede overskrifter" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Ændret kolonnetype" = Table.TransformColumnTypes(#"Hævede overskrifter", {{"KontoNr", type text}, {"Kontonavn", type text}, {"Regnskab", type text}, {"Kontotype", type text}, {"Kontogruppe", type text}, {"Rapportlinje", type text}, {"ErProjektbidragKonto", type text}, {"Sortering", Int64.Type}}, "da"),
  #"Fjernede kolonner" = Table.RemoveColumns(#"Ændret kolonnetype", {"Kontonavn", "Kontotype", "ErProjektbidragKonto"}, MissingField.Ignore)
in
  #"Fjernede kolonner"
```

## Dim_Kreditor_guld

```powerquery
let
  Kilde = Excel.Workbook(File.Contents("<repo>\AV_Hostning_guld.xlsx"), null, true),
  #"Navigation 1" = Kilde{[Item = "Dim_Kreditor_guld", Kind = "Sheet"]}[Data],
  #"Hævede overskrifter" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Ændret kolonnetype" = Table.TransformColumnTypes(#"Hævede overskrifter", {{"KreditorNr", type text}, {"Kreditornavn", type text}, {"By", type text}, {"Land", type text}, {"CVR", Int64.Type}, {"Kreditorgruppe", type text}, {"Betalingsbetingelse", type text}, {"Leverandørtype", type text}}, "da"),
  #"Fjernede kolonner" = Table.RemoveColumns(#"Ændret kolonnetype", {"Land", "CVR", "Kreditorgruppe", "Betalingsbetingelse", "Leverandørtype"}, MissingField.Ignore)
in
  #"Fjernede kolonner"
```

## Dim_Kunde_guld

```powerquery
let
  Kilde = Excel.Workbook(File.Contents("<repo>\AV_Hostning_guld.xlsx"), null, true),
  #"Navigation 1" = Kilde{[Item = "Dim_Kunde_guld", Kind = "Sheet"]}[Data],
  #"Hævede overskrifter" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Ændret kolonnetype" = Table.TransformColumnTypes(#"Hævede overskrifter", {{"KundeNr", type text}, {"Kundenavn", type text}, {"Adresse", type text}, {"Postnr", Int64.Type}, {"By", type text}, {"Land", type text}, {"CVR", Int64.Type}, {"Debitorgruppe", type text}, {"Betalingsbetingelse", type text}, {"Kreditmaksimum", Int64.Type}, {"Kundetype", type text}}, "da"),
  #"Fjernede kolonner" = Table.RemoveColumns(#"Ændret kolonnetype", {"Adresse", "Postnr", "Land", "CVR", "Debitorgruppe", "Betalingsbetingelse", "Kreditmaksimum", "Kundetype"}, MissingField.Ignore)
in
  #"Fjernede kolonner"
```

## Dim_Plantype_guld

```powerquery
let
  Kilde = Excel.Workbook(File.Contents("<repo>\AV_Hostning_guld.xlsx"), null, true),
  #"Navigation 1" = Kilde{[Item = "Dim_Plantype_guld", Kind = "Sheet"]}[Data],
  #"Hævede overskrifter" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Ændret kolonnetype" = Table.TransformColumnTypes(#"Hævede overskrifter", {{"Plantype", type text}, {"Navn", type text}, {"Beskrivelse", type text}, {"Sortering", Int64.Type}}, "da")
in
  #"Ændret kolonnetype"
```

## Dim_Ressource_guld

```powerquery
let
  Kilde = Excel.Workbook(File.Contents("<repo>\AV_Hostning_guld.xlsx"), null, true),
  #"Navigation 1" = Kilde{[Item = "Dim_Ressource_guld", Kind = "Sheet"]}[Data],
  #"Hævede overskrifter" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Ændret kolonnetype" = Table.TransformColumnTypes(#"Hævede overskrifter", {{"RessourceNr", type text}, {"Navn", type text}, {"Ressourcegruppe", type text}, {"Afdeling", type text}, {"MedarbejderNr", type text}, {"Stilling", type text}, {"Ansættelsesdato", Int64.Type}, {"Fratrædelsesdato", Int64.Type}, {"Status", type text}, {"Kostpris_stamdata", Int64.Type}, {"Timepris_stamdata", Int64.Type}, {"ErRigtigMedarbejder", type text}}, "da"),
  #"Fjernede kolonner" = Table.RemoveColumns(#"Ændret kolonnetype", {"Ressourcegruppe", "MedarbejderNr", "Kostpris_stamdata"}, MissingField.Ignore)
in
  #"Fjernede kolonner"
```

## Dim_Sag_guld

```powerquery
let
  Kilde = Excel.Workbook(File.Contents("<repo>\AV_Hostning_guld.xlsx"), null, true),
  #"Navigation 1" = Kilde{[Item = "Dim_Sag_guld", Kind = "Sheet"]}[Data],
  #"Hævede overskrifter" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Ændret kolonnetype" = Table.TransformColumnTypes(#"Hævede overskrifter", {{"SagNr", type text}, {"Beskrivelse", type text}, {"KundeNr", type text}, {"Kundenavn", type text}, {"ProjektlederNr", type text}, {"Projektleder", type text}, {"Status", type text}, {"Oprettelsesdato", Int64.Type}, {"Startdato", Int64.Type}, {"Slutdato", Int64.Type}, {"Startår", Int64.Type}, {"AfdelingKode", type text}, {"ForretningsomraadeKode", type text}, {"IGA_metode", type text}, {"Kontraktsum", Int64.Type}, {"Oprindeligt_kostbudget", Int64.Type}, {"DQ_StartEfterSlut", type text}, {"DQ_ManglerProjektleder", type text}, {"DQ_KundenavnAfviger", type text}, {"DQ_IngenPoster", type text}}, "da"),
  #"Fjernede kolonner" = Table.RemoveColumns(#"Ændret kolonnetype", {"Oprettelsesdato", "Startår", "AfdelingKode", "ForretningsomraadeKode", "IGA_metode", "Kontraktsum", "Oprindeligt_kostbudget"}, MissingField.Ignore)
in
  #"Fjernede kolonner"
```

## Dim_Sagsopgave_guld

```powerquery
let
  Kilde = Excel.Workbook(File.Contents("<repo>\AV_Hostning_guld.xlsx"), null, true),
  #"Navigation 1" = Kilde{[Item = "Dim_Sagsopgave_guld", Kind = "Sheet"]}[Data],
  #"Hævede overskrifter" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Ændret kolonnetype" = Table.TransformColumnTypes(#"Hævede overskrifter", {{"SagsopgaveKey", type text}, {"SagNr", type text}, {"Opgavenr", Int64.Type}, {"Opgave", type text}, {"Opgavetype", type text}}, "da")
in
  #"Ændret kolonnetype"
```

## Fakta_Debitorpost_guld

```powerquery
let
  Kilde = Excel.Workbook(File.Contents("<repo>\AV_Hostning_guld.xlsx"), null, true),
  #"Navigation 1" = Kilde{[Item = "Fakta_Debitorpost_guld", Kind = "Sheet"]}[Data],
  #"Hævede overskrifter" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Ændret kolonnetype" = Table.TransformColumnTypes(#"Hævede overskrifter", {{"Løbenr", Int64.Type}, {"DatoKey", Int64.Type}, {"Bogføringsdato", Int64.Type}, {"ForfaldsDatoKey", Int64.Type}, {"Forfaldsdato", Int64.Type}, {"KundeNr", type text}, {"Bilagstype", type text}, {"Bilagsnr", type text}, {"Beskrivelse", type text}, {"Beløb_inkl_moms", type number}, {"Oprindeligt_beløb", type number}, {"Restbeløb", Int64.Type}, {"Åben", type text}, {"Lukket_den", Int64.Type}, {"Dage_til_betaling", Int64.Type}, {"Dage_over_forfald", Int64.Type}, {"DQ_ÅbenMenRestNul", type text}, {"DQ_LukketMenRest", type text}}, "da"),
  #"Fjernede kolonner" = Table.RemoveColumns(#"Ændret kolonnetype", {"Bogføringsdato", "Beløb_inkl_moms", "Oprindeligt_beløb", "Lukket_den", "Dage_over_forfald"}, MissingField.Ignore)
in
  #"Fjernede kolonner"
```

## Fakta_Finansbudget_guld

```powerquery
let
  Kilde = Excel.Workbook(File.Contents("<repo>\AV_Hostning_guld.xlsx"), null, true),
  #"Navigation 1" = Kilde{[Item = "Fakta_Finansbudget_guld", Kind = "Sheet"]}[Data],
  #"Hævede overskrifter" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Ændret kolonnetype" = Table.TransformColumnTypes(#"Hævede overskrifter", {{"Løbenr", Int64.Type}, {"Budgetnavn", type text}, {"DatoKey", Int64.Type}, {"Dato", Int64.Type}, {"KontoNr", type text}, {"AfdelingKode", type text}, {"ForretningsomraadeKode", type text}, {"Beskrivelse", type text}, {"Beløb", Int64.Type}}, "da"),
  #"Fjernede kolonner" = Table.RemoveColumns(#"Ændret kolonnetype", {"Budgetnavn"}, MissingField.Ignore)
in
  #"Fjernede kolonner"
```

## Fakta_Finanspost_guld

```powerquery
let
  Kilde = Excel.Workbook(File.Contents("<repo>\AV_Hostning_guld.xlsx"), null, true),
  #"Navigation 1" = Kilde{[Item = "Fakta_Finanspost_guld", Kind = "Sheet"]}[Data],
  #"Hævede overskrifter" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Ændret kolonnetype" = Table.TransformColumnTypes(#"Hævede overskrifter", {{"Løbenr", Int64.Type}, {"DatoKey", Int64.Type}, {"Bogføringsdato", Int64.Type}, {"ErUltimopost", type text}, {"KontoNr", type text}, {"AfdelingKode", type text}, {"ForretningsomraadeKode", type text}, {"SagNr", type text}, {"Bilagstype", type text}, {"Bilagsnr", type text}, {"Beskrivelse", type text}, {"Kildetype", type text}, {"Kildenr", type text}, {"Kildespor", type text}, {"Beløb", type number}, {"Debetbeløb", type number}, {"Kreditbeløb", type number}, {"Momsbeløb", type number}, {"DQ_ResultatpostUdenAfdeling", type text}, {"DQ_DebetKreditAfviger", type text}}, "da"),
  #"Fjernede kolonner" = Table.RemoveColumns(#"Ændret kolonnetype", {"Bogføringsdato", "Bogføringsdato_original", "Kildetype", "Kildenr", "Kildespor", "Debetbeløb", "Kreditbeløb", "Momsbeløb"}, MissingField.Ignore)
in
  #"Fjernede kolonner"
```

## Fakta_Kreditorpost_guld

```powerquery
let
  Kilde = Excel.Workbook(File.Contents("<repo>\AV_Hostning_guld.xlsx"), null, true),
  #"Navigation 1" = Kilde{[Item = "Fakta_Kreditorpost_guld", Kind = "Sheet"]}[Data],
  #"Hævede overskrifter" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Ændret kolonnetype" = Table.TransformColumnTypes(#"Hævede overskrifter", {{"Løbenr", Int64.Type}, {"DatoKey", Int64.Type}, {"Bogføringsdato", Int64.Type}, {"ForfaldsDatoKey", Int64.Type}, {"Forfaldsdato", Int64.Type}, {"KreditorNr", type text}, {"Bilagstype", type text}, {"Bilagsnr", type text}, {"Beskrivelse", type text}, {"Beløb_inkl_moms", type number}, {"Oprindeligt_beløb", type number}, {"Restbeløb", Int64.Type}, {"Åben", type text}, {"Lukket_den", Int64.Type}, {"Dage_til_betaling", Int64.Type}, {"Dage_over_forfald", Int64.Type}, {"DQ_ÅbenMenRestNul", type text}, {"DQ_LukketMenRest", type text}}, "da")
in
  #"Ændret kolonnetype"
```

## Fakta_Sagsplan_guld

```powerquery
let
  Kilde = Excel.Workbook(File.Contents("<repo>\AV_Hostning_guld.xlsx"), null, true),
  #"Navigation 1" = Kilde{[Item = "Fakta_Sagsplan_guld", Kind = "Sheet"]}[Data],
  #"Hævede overskrifter" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Ændret kolonnetype" = Table.TransformColumnTypes(#"Hævede overskrifter", {{"SagNr", type text}, {"SagsopgaveKey", type text}, {"Linjenr", Int64.Type}, {"DatoKey", Int64.Type}, {"Planlægningsdato", Int64.Type}, {"KundeNr", type text}, {"Plantype", type text}, {"Dokumentnr", type text}, {"Linjetype", type text}, {"ErSenesteRE", type text}, {"RessourceNr", type text}, {"KontoNr", type text}, {"Beskrivelse", type text}, {"Antal", Int64.Type}, {"Kostbeløb", Int64.Type}, {"Forventet_omsætning", Int64.Type}, {"DQ_REPåAfsluttetSag", type text}}, "da"),
  #"Fjernede kolonner" = Table.RemoveColumns(#"Ændret kolonnetype", {"Linjenr", "Planlægningsdato", "Dokumentnr", "Linjetype"}, MissingField.Ignore)
in
  #"Fjernede kolonner"
```

## Fakta_Sagspost_guld

```powerquery
let
  Kilde = Excel.Workbook(File.Contents("<repo>\AV_Hostning_guld.xlsx"), null, true),
  #"Navigation 1" = Kilde{[Item = "Fakta_Sagspost_guld", Kind = "Sheet"]}[Data],
  #"Hævede overskrifter" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Ændret kolonnetype" = Table.TransformColumnTypes(#"Hævede overskrifter", {{"Løbenr", Int64.Type}, {"DatoKey", Int64.Type}, {"Bogføringsdato", Int64.Type}, {"SagNr", type text}, {"SagsopgaveKey", type text}, {"KundeNr", type text}, {"RessourceNr", type text}, {"KontoNr", type text}, {"AfdelingKode", type text}, {"ForretningsomraadeKode", type text}, {"Posttype", type text}, {"Type", type text}, {"Bilagsnr", type text}, {"Arbejdstype", type text}, {"Beskrivelse", type text}, {"Timer", type number}, {"Kostbeløb", Int64.Type}, {"Salgsbeløb", Int64.Type}, {"Timeværdi_salgspris", type number}, {"Projektbidrag", Int64.Type}, {"DQ_EfterFratrædelse", type text}, {"DQ_TimerNulEllerNegativ", type text}, {"DQ_UkendtMedarbejder", type text}, {"DQ_KostprisAfviger", type text}}, "da"),
  #"Fjernede kolonner" = Table.RemoveColumns(#"Ændret kolonnetype", {"Bogføringsdato", "Posttype", "Projektbidrag"}, MissingField.Ignore)
in
  #"Fjernede kolonner"
```
