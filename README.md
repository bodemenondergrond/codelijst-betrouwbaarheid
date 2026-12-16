# codelijst-betrouwbaarheid

## Samenvatting

De codelijst 'betrouwbaarheid' geeft aan hoe betrouwbaar een object is na evaluatie: goed, twijfelachtig, onbetrouwbaar of onbekend.
De lijst wordt gepubliceerd als SKOS concept scheme via Linked Data op https://data.bodemenondergrond.vlaanderen.be/id/conceptscheme/betrouwbaarheid.

## Projectinhoud

In dit project worden het bronbestand en de verschillende verspreidingsvormen van de codelijst beheerd.
Het project bevat ook de scripts om de lijst om te zetten naar webformaten.

| Pad | Inhoud |
| --- | --- |
| `src/source/codelijst-source.csv` | bronbestand van de codelijst |
| `src/source/config.yml` | configuratie: paden, prefixen en metadata (DCAT) |
| `src/source/context.json` | JSON-LD context: mapping van de csv-kolommen naar RDF |
| `src/main/resources/.../conceptscheme/betrouwbaarheid/` | gegenereerde verspreidingsvormen: ttl, nt, jsonld, json, csv, parquet en xsd |
| `src/main/resources/.../ontology/betrouwbaarheid-ap-constraints/` | applicatieprofiel (SHACL) waartegen de codelijst gevalideerd wordt |

## Vereisten

- Node.js (zie `node.version` in `pom.xml`)
- pnpm 9.15.9 (zie `packageManager` in `package.json`), bijvoorbeeld via `corepack enable`
- Maven, voor een volledige build

Installeer de libraries met:

```
pnpm install --frozen-lockfile
```

Gebruik geen `npm install`: de versies liggen vast in `pnpm-lock.yaml`.

## Wijzigingen aan de codelijst doorvoeren

1. Pas het bronbestand `src/source/codelijst-source.csv` aan.
2. Controleer dat elke rij evenveel kolommen heeft als de hoofding:

   ```
   pnpm run csv:check
   ```

   `pnpm run csv:fix` vult ontbrekende kolommen aan.
3. Genereer de verspreidingsvormen:

   ```
   pnpm run create_skos
   ```

   Dit zet de csv om naar SKOS en schrijft ttl, nt, jsonld, json, csv, parquet en een xsd-enumeratie naar `src/main/resources`.
   De RDF wordt eerst gevalideerd tegen het applicatieprofiel. Als de validatie faalt, wordt er niets geschreven en staat het rapport in `validation/`.
4. Commit het bronbestand samen met de gegenereerde bestanden. Vermeld in de commitboodschap het Jira-ticket.

Een kolom in de csv komt alleen in de output terecht als ze in `context.json` gemapt is en als het applicatieprofiel het bijhorende predicaat toelaat.

## Versienummer

Het `version`-element in `pom.xml` bevat het SNAPSHOT-versienummer van de volgende release.
Voorbeeld: is `0.2.0` de huidige release, dan staat er `0.3.0-SNAPSHOT`.

## Build en release

Een push naar `main` start een build in Jenkins (`Jenkinsfile.groovy`). Maven installeert daarbij node en pnpm, genereert de SKOS-bestanden en de metadata, en zet het resultaat in Artifactory.

Lokaal een volledige build draaien:

```
mvn clean install
```

Een release start je in Jenkins door een build van `main` te starten met de release-parameter.
Jenkins verhoogt dan het versienummer, maakt de tag en zet de release-jars in Artifactory.

## Publicatie in Virtuoso

`src/99_deploy_latest.js` haalt de laatste release uit Artifactory en zet die in de named graph
`https://data.bodemenondergrond.vlaanderen.be/id/graph/codelijst-betrouwbaarheid`.

1. Zet `omgeving` in `src/99_deploy_latest.js` op `on` (ontwikkel), `oe` (oefen) of `pr` (productie). Commit deze wijziging niet.
2. Voer uit:

   ```
   pnpm run deploy
   ```

De credentials worden door `src/utils/setenv.js` in `src/.env` gezet. Beide bestanden staan in `.gitignore`.
