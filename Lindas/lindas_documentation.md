# Documentation of the Lindas model

This page documents how to do federated queries with the IdRef endpoint.

The SPARQL Endpoint of Lindas is: https://lindas.admin.ch/sparql/#

You need to specify the graph, such as <https://lindas.admin.ch/fch/curia> for the The Swiss political system namedgraph (https://politics.ld.admin.ch/.well-known/void/dataset/curia).

## Getting the liste of classes and their frequency

```
PREFIX schema: <http://schema.org/>

SELECT ?class (COUNT(DISTINCT ?instance) AS ?instanceCount)
FROM <https://lindas.admin.ch/fch/curia>
WHERE {
    ?instance a ?class .
}

GROUP BY ?class
ORDER BY DESC(?instanceCount)

```

## Getting the list persons

```
PREFIX schema: <http://schema.org/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?person ?personLabel
FROM <https://lindas.admin.ch/fch/curia>
WHERE {
    ?person a schema:Person ;
  		schema:name ?personLabel.
}
```

## Getting the outgoing and incoming properties of instances of the class Person

```
PREFIX schema: <http://schema.org/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?p
FROM <https://lindas.admin.ch/fch/curia>
WHERE {
    ?person a schema:Person ;
  		?p ?o.
}
```

```
PREFIX schema: <http://schema.org/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?p
FROM <https://lindas.admin.ch/fch/curia>
WHERE {
    ?person a schema:Person .
  	?s ?p ?person.
}
```

## List of political parties

```
PREFIX schema: <http://schema.org/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?party ?partyLabel
FROM <https://lindas.admin.ch/fch/curia>
WHERE {
    ?party a schema:PoliticalParty ;
  		schema:name ?partyLabel.
}
```