# dataprodukt-forstegangsbehandling

Lager et dataprodukt som viser om en søknad om sykepenger er en førstegangsbehandling eller en forlengelse.

## Hva appen gjør

Appen lagrer alle søknader som er sendt til Nav, gruppert per person og arbeidsgiver. Søknader som henger sammen i tid, også over en helg, regnes som én sammenhengende periode. Den første søknaden i hver periode markeres som førstegangsbehandling, og resten som forlengelser. Markeringene regnes ut på nytt hver gang det kommer en ny søknad for samme person og arbeidsgiver.

Dataene ligger i appens egen Postgres-database, og strømmes derfra til BigQuery med Datastream. Oppsettet av Datastream og BigQuery ligger i [bomlo-bigquery-terraform](https://github.com/navikt/bomlo-bigquery-terraform).

## Integrasjoner

- **Mottar** søknader sendt til Nav fra rapiden, i praksis fra Spedisjon.
- **Sender** dataene videre til datasettet `forstegangsbehandling_dataset` i BigQuery, via Datastream.
