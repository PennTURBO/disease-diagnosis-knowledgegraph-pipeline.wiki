See [[Results: MonDO Lung Cancer subClasss Axioms|Results: MonDO Lung Cancer subClasss Axioms]].

```SPARQL
PREFIX mydata: <http://example.com/resource/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX obo: <http://purl.obolibrary.org/obo/>
select 
distinct
?md ?mdl ?rel ?rell ?dest ?destl 
where {
    graph obo:mondo.owl {
        ?md rdfs:subClassOf* <http://purl.obolibrary.org/obo/MONDO_0008903> .
    }
    graph mydata:materializedMondoAxioms
    {
        ?md ?rel ?dest .
    }
    optional {
        graph obo:mondo.owl {
            ?md rdfs:label ?mdl .
        } 
    }
    optional {
        graph obo:mondo.owl {
            ?dest  rdfs:label ?destl .
        } 
    }
    optional {
        graph obo:mondo.owl {
            ?rel  rdfs:label ?rell .
        }
    }
}
```