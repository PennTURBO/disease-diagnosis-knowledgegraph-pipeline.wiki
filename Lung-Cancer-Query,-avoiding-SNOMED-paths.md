See [[Results: Lung Cancer mappings minus SNOMED paths |Results: Lung Cancer mappings minus SNOMED paths]]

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
    #filter(contains(?codelab,"Kaposi"))
    filter(?route not in (
            mydata:m-dbxr-snomed-shared_cui-i10 ,
            mydata:m-eqClass-snomed-shared_cui-i10 ,
            mydata:m-exMatch-snomed-shared_cui-i10 ,
            mydata:m-dbxr-snomed-shared_cui-i9 ,
            mydata:m-eqClass-snomed-shared_cui-i9 ,
            mydata:m-exMatch-snomed-shared_cui-i9))
}
```