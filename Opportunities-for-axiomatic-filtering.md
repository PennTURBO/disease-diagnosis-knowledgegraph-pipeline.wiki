## Searching for codes indicative of lung cancer

```SPARQL
PREFIX mydata: <http://example.com/resource/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
select 
distinct
?md ?mdl ?route ?code ?codelab
where {
    graph obo:mondo.owl {
        ?md rdfs:subClassOf* <http://purl.obolibrary.org/obo/MONDO_0008903> ;
                           rdfs:label ?mdl.
    }
    graph ?route {
        ?code mydata:directEvidenceFor ?md
    }
    ?code skos:prefLabel ?codelab
}
```

gets some [[intentionally inclusive results|Unfiltered Lung Cancer Results]], some of which might surprise a clinician... like Kaposi' sarcoma of the lungs.

See [[also this annotated accounting of Lung Cancer according to MonDO|Annotated MONDO_0008903.ttl (Lung Cancer)]]

