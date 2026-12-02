# Documentation of the IdRef model

This page documents how to do federated queries with the IdRef endpoint.

The SPARQL Endpoint of the IdRef is: https://data.idref.fr/sparql

## Getting the IdRef in an SDHSS Endpoint

```
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX sdh-short: <https://sdhss.org/ontology/shortcuts/>

SELECT ?pUri ?pLabel ?idRefUri
WHERE {
  ?pUri a crm:E21 ;
        sdh-short:P9 ?pLabel ;
        owl:sameAs ?idRefUri .
  FILTER (CONTAINS(STR(?idRefUri), "idref"))
}
LIMIT 10
```

## Getting the BnF URIs through the IdRef Endpoint

```
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX sdh-short: <https://sdhss.org/ontology/shortcuts/>

SELECT ?s ?sLabel ?idRef ?bnf ?uri_about
WHERE {
  {
    SELECT ?s ?idRef ?sLabel
    WHERE {
      ?s owl:sameAs ?idRef ;
         sdh-short:P9 ?sLabel .
      FILTER (CONTAINS(STR(?idRef), 'idref'))
    }
    LIMIT 100
  }
  SERVICE <https://data.idref.fr/sparql> {
    ?idRef owl:sameAs ?bnf .

    FILTER (CONTAINS(STR(?bnf), 'bnf'))
    BIND (URI(REPLACE(STR(?bnf), 'foaf:Person', 'about')) AS ?uri_about)
  }
}
```

## Connecting to the IdRef Service and getting the bibliographic data

```
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX sdh-short: <https://sdhss.org/ontology/shortcuts/>

SELECT ?s ?sLabel ?idRef ?biblio
WHERE {
  {
    SELECT ?s ?idRef ?sLabel
    WHERE {
      ?s owl:sameAs ?idRef ;
         sdh-short:P9 ?sLabel .
      FILTER (CONTAINS(STR(?idRef), 'idref'))
    }
    LIMIT 100
  }
  SERVICE <https://data.idref.fr/sparql> {
    ?si <http://id.loc.gov/vocabulary/relators/aut> ?idRef ;
        <http://purl.org/dc/terms/bibliographicCitation> ?biblio .
  }
}
```

Getting the number of books written by each person

```
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX sdh-short: <https://sdhss.org/ontology/shortcuts/>

SELECT ?s ?sLabel ?idRef (COUNT(DISTINCT ?si) AS ?bookCount)
WHERE {
  {
    SELECT DISTINCT ?s ?idRef ?sLabel
    WHERE {
      ?s owl:sameAs ?idRef ;
         sdh-short:P9 ?sLabel .

      FILTER (CONTAINS(STR(?idRef), "idref"))
    }
    LIMIT 100
  }

  SERVICE <https://data.idref.fr/sparql> {
    ?si <http://id.loc.gov/vocabulary/relators/aut> ?idRef .
  }
}
GROUP BY ?s ?sLabel ?idRef
ORDER BY DESC(?bookCount)
```

The same query selecting only the members of the federal council in the Elites Suisses data

```
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX sdh-slc: <https://sdhss.org/ontology/social-life-core/>
PREFIX sdh-short: <https://sdhss.org/ontology/shortcuts/>
PREFIX swel: <https://elites-suisses.lod4hss.org/resource/>

SELECT ?s ?sLabel ?idRef (COUNT(DISTINCT ?si) AS ?bookCount)
WHERE {
  {
    SELECT DISTINCT ?s ?idRef ?sLabel
    WHERE {
    ?membership a sdh-slc:C5 ;
            sdh-slc:P1 ?s ;
	sdh-slc:P2 swel:g80.
      ?s owl:sameAs ?idRef ;
         sdh-short:P9 ?sLabel .

      FILTER (CONTAINS(STR(?idRef), "idref"))
    }
  }

  SERVICE <https://data.idref.fr/sparql> {
    ?si <http://id.loc.gov/vocabulary/relators/aut> ?idRef .
  }
}
GROUP BY ?s ?sLabel ?idRef
ORDER BY DESC(?bookCount)
```

## Getting the frequency of topics

This query gets the frequency of all topics written by people also in the IdRef KG

```
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX sdh-short: <https://sdhss.org/ontology/shortcuts/>

SELECT ?topic (COUNT(*) AS ?eff)
WHERE {
  {
    SELECT ?s ?idRef ?sLabel
    WHERE {
      ?s owl:sameAs ?idRef ;
         sdh-short:P9 ?sLabel .
      FILTER (CONTAINS(STR(?idRef), 'idref'))
    }
    LIMIT 100
  }
  SERVICE <https://data.idref.fr/sparql> {
    ?si <http://id.loc.gov/vocabulary/relators/aut> ?idRef ;
        <http://purl.org/dc/elements/1.1/subject> ?topic .
  }
}
GROUP BY ?topic
ORDER BY DESC(?eff)
```
