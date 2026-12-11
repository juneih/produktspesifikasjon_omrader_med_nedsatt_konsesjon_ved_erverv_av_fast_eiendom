---
title: "Områder med nedsatt konsesjon"
updated: "2026-12-11"
organization: "Landbruksdirektoratet"
logo: "https://register.geonorge.no/data/organizations/981544315_Landbruksdirektoratet_liten.png"
---

# Produktspesifikasjon: Områder med nedsatt konsesjon

*Områder med nedsatt konsesjonsgrense er fastsatt med forskrift (nullgrenseforskrift). Dette er lokale regler som medfører at det er boplikt på eiendom som det etter konsesjonsloven i utgangspunktet ikke er boplikt på. Boplikten oppfylles ved at eier eller andre er registrerer seg som bosatt på eiendommen i Folkeregisteret. Formålet med slike forskrifter er å hindre at eiendommer som bør brukes til helårsbolig blir brukt til fritidsformål. Kommuner med nullgrenseforskrift har bestemt at reglene om konsesjonsfrihet uten boplikt helt eller delvis ikke gjelder.

Et område med nedsatt konsesjon kan gjelde en hel kommune, eller deler av denne, slik som angitt i datasettet.

En forskrift om nedsatt konsesjonsgrense kan innenfor bopliktområdet gjelde følgende eiendommer:

- bebygd eiendom som er eller har vært i bruk som helårsbolig
- eiendom med bebyggelse som ikke er tatt i bruk som helårsbolig herunder eiendom under oppføring regulert til boligformål
- ubebygd tomt regulert til boligformål

Kommunens forskrift kan fastsettes for ett eller flere av alternativene.

Nullgrenseforskriften kan også sette slektskapsunntaket ut av kraft. Det betyr at nær slekt heller ikke kan overta konsesjonsfritt uten krav om boplikt.

Forskriftene gjelder ikke der man har en bebygd eiendom som er større enn 100 dekar eller har mer enn 35 dekar fulldyrka eller overflatedyrka jord.

Datasettet er en del av tjenester for digitalisering av konsesjonsavklaringer og automatiserte tjenester knyttet til dette.*

**Nøkkelord:** Bopliktsområde, Bopliktsområdegrense, bopliktsomrade, forskriftsreferanse, ikrafttredelse, opphevelse, kommunenavn, kommunenummer, gjelderKunDelAvKommunen, harUsikkerAvgrensning, gjelderForBruktSomHelarsbolig, gjelderForBoligIkkeTattIBruk, gjelderForUbebygdBoligtomt, harUnntakFraSlektskapsunntak, andreLokaleAvgrensninger

**Emnekategorier:** 

**Geografisk utstrekning**:

- **Vest**: 2.0
- **Øst**: 33.0
- **Sør**: 57.0
- **Nord**: 72.0

## Om spesifikasjonen
Denne produktspesifikasjonen beskriver datasettet_ Områder med nesatt konsesjon ved erverv vav fast eiendom_, og hvordan det skal forstås av brukere som skal lese, produsere eller utveksle data.

## Historikk

Første versjon.

## Endringslogg

| Versjon | Dato | Endring |
|---------|------|---------|
| 0.1 | 11. desember 2026 | Første utkast for innspill fra parter |

> **Denne versjonen av produktspesifikasjonen:** <br>
> **Opprettet dato:** 11.12.2026<br>
> **Endret dato:** 11.12.2026<br>
> **Språk:** nor<br>
> **Kontaktinformasjon:** Landbruksdirektoratet, [vibeke.godal@landbruksdirektoratet.no](mailto:vibeke.godal@landbruksdirektoratet.no)

## Om produktet Områder med nedsatt konsesjon


> **Romlig representasjonstype:** Vektor<br>
> **Unik identifikator:** <https://data.geonorge.no/sosi/plan/bopliktomrader><br>
> **Kontaktinformasjon:** Landbruksdirektoratet, [vibeke.godal@landbruksdirektoratet.no](mailto:vibeke.godal@landbruksdirektoratet.no)
>
> **Romlig oppløsning:**
>
> **Ekvivalent målestokk**: 5000
>
> **Begrensninger:**
>
> **Juridiske begrensninger**:
>
> - **Tilgangsbegrensninger**: Åpne data
> - **Bruksbegrensninger**: Lisens
> - **Lisens**: No conditions apply to access and use
> - **Lisenslenke**: <http://inspire.ec.europa.eu/metadata-codelist/ConditionsApplyingToAccessAndUse/noConditionsApply>

### Formål

Områder med nedsatt konsesjon er hjemlet i konsesjonsloven (https://lovdata.no/dokument/NL/lov/2003-11-28-98) og er fastsatt ved kommunale forskrifter (https://www.landbruksdirektoratet.no/nb/eiendom/konsesjon-paa-eiendom/kommuner-med-nedsatt-konsesjonsgrense-nullgrense). 

Formålet med datasettet er å ha en nasjonal oversikt og tilgang til områder med nedsatt konsesjonsgrense.

### Bruksområde

Områder med nedsatt konsesjon er en del av de egenskaper knyttet til en eiendom som avgjør om denne kan omsettes konsesjonsfritt ved oppfyllelse av vilkår og innsendelse av egenerklæringsskjema, eller om det må søkes konsesjon. Datasettet kan brukes i innsynsløsninger for å informere om status for en eiendom, ved saksbehandling hos kommuner og Kartverket og ved automatiserte skjemaer for egenerklæring / konsesjonssøknad.

## Omfang
Produktspesifikasjonen beskriver _Områder med nedsatt konsesjon ved erverv av fast eiendom_ og er et homogent produkt. På grunn av ulike tekniske årsaker beskrives imidlertid 3 ulike datamodeller som egne omfang under kapitelet "Datainnhold og struktur"
### Hele datasettet

**Nivå**: dataset

**Nivåbeskrivelse**: Gjelder hele datasettet. Hvis omfang ikke er oppgitt under en overskrift, gjelder teksten for hele datasettet og alle leveranser

### V1/collections/bopliktomraade

**Nivå**: dataset

**Nivåbeskrivelse**: Datamodell for GeoJSON levert gjennom API

### Bopliktområder - multiflate

**Nivå**: dataset

**Nivåbeskrivelse**: Datamodell som benyttes hvis en kan levere data med sammensatte flategeometrier (Multisurface)

### Bopliktområder  - enkeltflate

**Nivå**: dataset

**Nivåbeskrivelse**: Datamodell som benyttes hvis en ikke kan levere data med enkeltstående  flategeometrier (Surface)

## Datainnhold og struktur



### Datamodell - V1/collections/bopliktomraade



<a href="v1-collections-bopliktomraade/v1-collections-bopliktomraade_feature_catalogue.png" title="Klikk for stor visning"><img src="v1-collections-bopliktomraade/v1-collections-bopliktomraade_feature_catalogue.png" alt="Datamodell V1/collections/bopliktomraade" style="max-width: 100%; height: auto;" /></a>



➡️ [Se full datamodell for omfang "V1/collections/bopliktomraade" (diagram per pakke og objektkatalog)](v1-collections-bopliktomraade/objektkatalog.html)

### Datamodell - Bopliktområder - multiflate



<a href="bopliktomrader-multiflate/bopliktomrader-multiflate_feature_catalogue.png" title="Klikk for stor visning"><img src="bopliktomrader-multiflate/bopliktomrader-multiflate_feature_catalogue.png" alt="Datamodell Bopliktområder - multiflate" style="max-width: 100%; height: auto;" /></a>



➡️ [Se full datamodell for omfang "Bopliktområder - multiflate" (diagram per pakke og objektkatalog)](bopliktomrader-multiflate/objektkatalog.html)

### Datamodell - Bopliktområder  - enkeltflate



<a href="bopliktomrader-enkeltflate/bopliktomrader-enkeltflate_feature_catalogue.png" title="Klikk for stor visning"><img src="bopliktomrader-enkeltflate/bopliktomrader-enkeltflate_feature_catalogue.png" alt="Datamodell Bopliktområder  - enkeltflate" style="max-width: 100%; height: auto;" /></a>



➡️ [Se full datamodell for omfang "Bopliktområder  - enkeltflate" (diagram per pakke og objektkatalog)](bopliktomrader-enkeltflate/objektkatalog.html)

## Koordinatsystem

Data blir etablert i lokale UTM soner og lagret sentralt i  

EUREF89 / UTM sone 33 (EPSG:25833)

OGC API-et oppgir hvilke koordinatsystemer dataene kan leveres i.   



## Høydereferanse

Datasettet er i 2 dimensjoner og har ingen høydereferanse.


## Fullstendighet

Datasettet skal til enhver tid være oppdatert i henhold til vedtak etter Konsesjonsloven (Nullgrenseforskrift). 

## Stedfestingsnøyaktighet

Denne varierer og følger både eiendomsgrenser og kommunegrenser i tillegg til digtaliserte grenser basert på kommunale vedtak. Egenskapen "harUsikkerAvgrensning" angir om bopliktområdets geometriske avgrensning er usikker og må vurderes manuelt i tråd med forskriften. 


## Logisk konsistens

Datasettet har heleid geometri
**Nivå**: dataset

**Kvalitetsmål**: SOSI produktspesifikasjon: Bopliktsområder

- **Beskrivende resultat**: Dataene er ikke vurdert iht produktspesifikasjonen

## Datafangst og produksjon
Førstegangsetablering av datasettet ble utført av Asplan Viak og Landbruksdirektoratet.

Oppdatering av datasettet utføres av kommuner og leveres til Kartverket for innlegging i Nasjonal inndelingsbase (NIBAS). Landbruksdirektoratet og Kartverket kvalitetssikrer nye oppdateringer i datasettet før innlegging i NIBAS. Kartverket distribuerer datasettet gjennom OGC API Features og kommunen kvalitetssikrer eventuelle oppdateringer.


## Vedlikehold

**Vedlikeholdsfrekvens**: Etter behov

## Leveranse

| Tjeneste | Endepunkt | Type | Format | Leveranseenheter |
| --- | --- | --- | --- | --- |
| OGC API-Features | [Lenke](https://inndelinger.api.kartverket.no/v1) | OGC:API-Features |  | landsfiler |
| GeoPackage: bopliktomrader-enkeltflate | [Lenke](https://raw.githubusercontent.com/juneih/produktspesifikasjon_omrader_med_nedsatt_konsesjon_ved_erverv_av_fast_eiendom/main/produktspesifikasjon/omrader-med-nedsatt-konsesjon-ved-erverv-av-fast-eiendom/bopliktomrader-enkeltflate/bopliktomrader-enkeltflate.gpkg) | Nedlasting | GPKG |  |
| GeoPackage: bopliktomrader-multiflate | [Lenke](https://raw.githubusercontent.com/juneih/produktspesifikasjon_omrader_med_nedsatt_konsesjon_ved_erverv_av_fast_eiendom/main/produktspesifikasjon/omrader-med-nedsatt-konsesjon-ved-erverv-av-fast-eiendom/bopliktomrader-multiflate/bopliktomrader-multiflate.gpkg) | Nedlasting | GPKG |  |
| GeoPackage: v1-collections-bopliktomraade | [Lenke](https://raw.githubusercontent.com/juneih/produktspesifikasjon_omrader_med_nedsatt_konsesjon_ved_erverv_av_fast_eiendom/main/produktspesifikasjon/omrader-med-nedsatt-konsesjon-ved-erverv-av-fast-eiendom/v1-collections-bopliktomraade/v1-collections-bopliktomraade.gpkg) | Nedlasting | GPKG |  |
| GML/XSD-skjema: bopliktomrader-enkeltflate | [Lenke](https://raw.githubusercontent.com/juneih/produktspesifikasjon_omrader_med_nedsatt_konsesjon_ved_erverv_av_fast_eiendom/main/produktspesifikasjon/omrader-med-nedsatt-konsesjon-ved-erverv-av-fast-eiendom/bopliktomrader-enkeltflate/schema/xsd/INPUT/bopliktomrader-enkeltflate.xsd) | Nedlasting | XSD |  |
| GML/XSD-skjema: bopliktomrader-multiflate | [Lenke](https://raw.githubusercontent.com/juneih/produktspesifikasjon_omrader_med_nedsatt_konsesjon_ved_erverv_av_fast_eiendom/main/produktspesifikasjon/omrader-med-nedsatt-konsesjon-ved-erverv-av-fast-eiendom/bopliktomrader-multiflate/schema/xsd/INPUT/bopliktomrader-multiflate.xsd) | Nedlasting | XSD |  |
| GML/XSD-skjema: v1-collections-bopliktomraade | [Lenke](https://raw.githubusercontent.com/juneih/produktspesifikasjon_omrader_med_nedsatt_konsesjon_ved_erverv_av_fast_eiendom/main/produktspesifikasjon/omrader-med-nedsatt-konsesjon-ved-erverv-av-fast-eiendom/v1-collections-bopliktomraade/schema/xsd/INPUT/v1-collections-bopliktomraade.xsd) | Nedlasting | XSD |  |
| JSON Schema: bopliktomrader-enkeltflate | [Lenke](https://raw.githubusercontent.com/juneih/produktspesifikasjon_omrader_med_nedsatt_konsesjon_ved_erverv_av_fast_eiendom/main/produktspesifikasjon/omrader-med-nedsatt-konsesjon-ved-erverv-av-fast-eiendom/bopliktomrader-enkeltflate/schema/jsonschema/INPUT/bopliktomraderenkeltflate/bopliktomrader-enkeltflate.json) | Nedlasting | JSON Schema |  |
| JSON Schema: bopliktomrader-multiflate | [Lenke](https://raw.githubusercontent.com/juneih/produktspesifikasjon_omrader_med_nedsatt_konsesjon_ved_erverv_av_fast_eiendom/main/produktspesifikasjon/omrader-med-nedsatt-konsesjon-ved-erverv-av-fast-eiendom/bopliktomrader-multiflate/schema/jsonschema/INPUT/bopliktomradermultiflate/bopliktomrader-multiflate.json) | Nedlasting | JSON Schema |  |
| JSON Schema: v1-collections-bopliktomraade | [Lenke](https://raw.githubusercontent.com/juneih/produktspesifikasjon_omrader_med_nedsatt_konsesjon_ved_erverv_av_fast_eiendom/main/produktspesifikasjon/omrader-med-nedsatt-konsesjon-ved-erverv-av-fast-eiendom/v1-collections-bopliktomraade/schema/jsonschema/INPUT/v1collectionsbopliktomraade/v1-collections-bopliktomraade.json) | Nedlasting | JSON Schema |  |

## Metadata

**Metadatastandard**: ISO19115

**Metadatastandardversjon**: 2003

**Metadatadato**: 17.11.2026

**språk**: nor

**Kontakt**:

- **Organisasjon**: Kartverket
- **Logo**: <https://register.geonorge.no/data/organizations/981544315_Landbruksdirektoratet_liten.png>
- **Epost**: kundesenter@kartverket.no
- **rolle**: pointOfContact

**Metadataidentifikator**:

- **Utsteder**: Geonorge
- **kode**: 49415185-d99f-4546-b976-18cfbf167827
- **koderom**: <https://kartkatalog.geonorge.no/metadata/>
- **Metadatalenke**: <https://kartkatalog.geonorge.no/metadata/49415185-d99f-4546-b976-18cfbf167827>

## Tilleggsinformasjon

Datasettet består av områder med nedsatt konsesjon slik disse er definert i forskrifter. Forskriftene vedtas i hver enkelt kommune og fastsettes av Landbruksdirektoratet. Datasettet oppdateres når nye forskrifter fastsettes og publiseres på Lovdata.

I tillegg til selve områder med nedsatt konsesjon inneholder datasettet informasjon om materielle vilkår knyttet til områdene som har nedsatt konsesjon.

I enkelte kommuner er forskriften formulert slik at en automatisk bekreftelse av hvorvidt en eiendom er omfattet av nedsatt konsesjonsgrense ikke er mulig. Disse områdene er gitt egenskapen "usikker = 1". I disse områdene forutsettes det en manuell verifisering av bopliktens geografiske avgrensning.

- **Hjelp:** [https://www.landbruksdirektoratet.no/nb/eiendom/konsesjon-paa-eiendom](https://www.landbruksdirektoratet.no/nb/eiendom/konsesjon-paa-eiendom)
