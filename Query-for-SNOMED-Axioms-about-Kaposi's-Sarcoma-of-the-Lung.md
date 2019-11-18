See 

[Query for SNOMED Axioms about Kaposi's Sarcoma of the Lung](u)

Query for SNOMED Axioms about Kaposi's Sarcoma of the Lung

```SPARQL
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX umls: <http://bioportal.bioontology.org/ontologies/umls/>
PREFIX snomed: <http://purl.bioontology.org/ontology/SNOMEDCT/>
select * where {
    graph <http://purl.bioontology.org/ontology/SNOMEDCT/> {
        <http://purl.bioontology.org/ontology/SNOMEDCT/109390005> rdfs:subClassOf* ?parent .
        ?parent skos:prefLabel ?parentlab .
        ?parent rdfs:subClassOf+ <http://purl.bioontology.org/ontology/SNOMEDCT/64572001> .
        optional {
            ?parent ?p ?o .
            filter(isuri(?o))
            filter(?p not in 
                (
                    rdf:type , rdfs:subClassOf , umls:hasSTY , snomed:focus_of 
                )
            )
            ?o skos:prefLabel ?olab
        }
    }
}
order by ?p ?olab
```