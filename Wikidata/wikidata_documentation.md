# Documentation of the Wikidata model

This page documents how to do federated queries with the IdRef endpoint.

The SPARQL Endpoint of the BnF is: https://query.wikidata.org/sparql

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