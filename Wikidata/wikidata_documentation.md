# Documentation of the Wikidata model

This page documents how to do federated queries with the IdRef endpoint.

The SPARQL Endpoint of the Wikidata is: https://query.wikidata.org/sparql

## Getting the Wikidata in a SDHSS endpoint

```
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX sdh-short: <https://sdhss.org/ontology/shortcuts/>

SELECT ?pUri ?pLabel ?wdUri
WHERE {
  ?pUri a crm:E21 ;
        sdh-short:P9 ?pLabel ;
        owl:sameAs ?wdUri .
  FILTER (CONTAINS(STR(?wdUri), "wikidata"))
}
LIMIT 10
```

## Accessing the Wikidata Endpoint

Since 2026, Wikidata has restricted the possibility of querying its endpoint, which makes federated queries more difficult.

Here is the query to access the SPARQL Endpoint of Wikidata

```
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX sdh-short: <https://sdhss.org/ontology/shortcuts/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>

SELECT ?pUri ?pLabel ?wdUri ?idref
WHERE {
  ?pUri a crm:E21 ;
        sdh-short:P9 ?pLabel ;
        owl:sameAs ?wdUri .
  FILTER (CONTAINS(STR(?wdUri), "wikidata"))

  SERVICE <https://query.wikidata.org/sparql> {
    ?wdUri wdt:P269 ?idref .
  }
}
LIMIT 10
```

However, we get the following error: `Endpoint is not accessible from the Matgui server and website, and the endpoint is not CORS-enabled`


Getting the occupations from Wikidata

```
#+ endpoint: https://swiss-elites.lod4hss.cloud/wisski/endpoint/default_wisski_distillery_adapter
PREFIX sdh-slc: <https://sdhss.org/ontology/social-life-core/>
PREFIX sdh-short: <https://sdhss.org/ontology/shortcuts/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?personName ?wikidataID
WHERE {
  # --- 1️⃣  Get Federal Council members from the Swiss-Elites graph ----------
  GRAPH <https://swiss-elites.lod4hss.cloud/resource/> {
    ?membership a sdh-slc:C5 ; # a membership/mandate
                sdh-slc:P1 ?person ; # person holding the mandate
                sdh-slc:P2 ?group . # the group (the Federal Council)

    ?group sdh-short:P9 ?groupName .
    FILTER (LCASE(STR(?groupName)) = "conseil fédéral") # French label

    ?person sdh-short:P9 ?personName .
    OPTIONAL {
      ?person owl:sameAs ?wikidataURI .
      FILTER (STRSTARTS(STR(?wikidataURI), "http://www.wikidata.org/entity/"))
    }
  }

  # Keep only those persons that have a Wikidata link
  BIND (REPLACE(STR(?wikidataURI), "^.*(Q[0-9]+)$", "$1") AS ?wikidataID)
  FILTER (BOUND(?wikidataID))

  # --- 2️⃣  Federated part: ask Wikidata for occupations --------------------
  SERVICE <https://query.wikidata.org/sparql> {
    BIND (IRI(CONCAT("http://www.wikidata.org/entity/", ?wikidataID)) AS ?wdPerson)
    ?wdPerson wdt:P106 ?occupation . # occupation (P106)

    OPTIONAL {
      ?occupation rdfs:label ?occupationLabel .
      FILTER (lang(?occupationLabel) = "en")
    }
  }
}
ORDER BY ?personName ?occupation
```
