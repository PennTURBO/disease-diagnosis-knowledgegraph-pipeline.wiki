This post contains a tidied-up accounting of [MonDO's knowledge about lung cancer](http://www.ontobee.org/ontology/rdf/MONDO?iri=http://purl.obolibrary.org/obo/MONDO_0008903), as provided by OntoBee. 

It's intended as background for understanding a TURBO disease-diagnosis mapping that might be undesirable to some oncologists: from "lung cancer" to "Kaposi's sarcoma of the lung".

## Disclaimers

The `MONDO_0008903.ttl` Turtle block below doesn't explicitly show MonDO's inbound triples like

```SPARQL
{ ?code owl:equivalentClass ?mondo }
```

And there is also some inconsistency in the term styles. These different URIs and literals all mean the same thing:
- `obo:SCTID_363358000`
- `snomedct:363358000`
- "SCTID:363358000"

But the creation of a TURBO disease-to-diagnosis repository normalizes all of that to statements with a MonDO term as the subject and URIs in NCBO's style `http://purl.bioontology.org/ontology/SNOMEDCT/`.

### For example, here are the paths that point to an ICD code for Pulmonary Kaposi's sarcoma
1. m-dbxr-snomed-shared_cui-i10
1. m-dbxr-snomed-shared_cui-i9
1. m-eqClass-snomed-shared_cui-i10
1. m-eqClass-snomed-shared_cui-i9
1. m-exMatch-snomed-shared_cui-i10
1. m-exMatch-snomed-shared_cui-i9

Also note the extent to which `skos:closeMatch` relationships are or are not "close." For example, the connection  between MonDO's lung cancer class and the UMLS CUI `C1968897` ("LUNG CANCER, PROTECTION AGAINST")

## What can MonDO axiom filters accomplish? What about other filter types?

Many of the current TURBO disease-diagnosis mappings spider from a SNOMED term asserted by MonDO, through its SNOMED subClasses (with no current opportunity for filtering), to the ICD terms asserted by SNOMED, and on to the ICD "subClasses" (only filtering out subclasses of ICD9 ranges, like [Chronic Obstructive Pulmonary Disease And Allied Conditions, 490-496](http://www.icd9data.com/2014/Volume1/460-519/490-496/default.htm)

The MonDO snippet below asserts that `snomedct:363358000` (Malignant tumor of lung) is a `skos:exactMatch` for `obo:MONDO_0008903` (lung cancer), and SNOMED asserts that `snomedct:109390005` (Kaposi sarcoma of lung) is a `subClassOf` `snomedct:363358000` (Malignant tumor of lung)

- [[TURBO path filtering|Lung Cancer Query, avoiding SNOMED paths]] would be useful for discarding lung cancer -> Kaposi sarcoma of lung mappings
    - specifically the 6 paths listed above
    - see also this [[list of all named graphs, which includes all paths| Graphs in a typical disease diagnosis mapping repository]]
- [[MonDO's clinical axioms|Query: MonDO Axioms on Lung Cancer subClasses]] would not be useful in this case
    - SNOMED's Kaposi's sarcoma of the lung is mapped directly to MonDO's lung Cancer, not some more specific variant of lung cancer
- filtering on [[SNOMED's clinical axioms|Query: SNOMED Axioms re. Kaposi's Sarcoma of the Lung]] would be useful, but that has not been implemented yet
    - for example, exclude diseases whit the morphology "Kaposi's sarcoma - category"
        - `?s snomed:has_associated_morphology snomed:372147008` 
    - how to emphasize this as an outlier in a web UI?

----

```Turtle
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix oboInOwl: <http://www.geneontology.org/formats/oboInOwl#> .
@prefix snomedct: <http://identifiers.org/snomedct/> .
@prefix umls: <http://linkedlifedata.com/resource/umls/id/> .

# equivalentClass and subClassOf definitions of obo:MONDO_0008903 "lung cancer
#   plus cross references and object relations to 
#      *active* ICD codes, SNOMED codes and UMLS CUIs 

obo:MONDO_0008903
  a owl:Class ;
  rdfs:label "lung cancer" ;
  
  owl:equivalentClass obo:SCTID_363358000, 
  
  [
    a owl:Class ;
    owl:intersectionOf (
     obo:MONDO_0004992
     _:genid3
   )
  ] ;
  
  rdfs:subClassOf obo:MONDO_0000376, obo:MONDO_0003274, obo:MONDO_0021117, 
  
  [
    a owl:Restriction ;
    owl:onProperty obo:RO_0004029 ;
    owl:someValuesFrom obo:HP_0030828
  ], 
  
  [
    a owl:Restriction ;
    owl:onProperty obo:RO_0004029 ;
    owl:someValuesFrom obo:HP_0012735
  ] ;
  
  oboInOwl:hasDbXref 
  "ICD10:C34.1", 
  "ICD10:C34.2", 
  "ICD10:C34.3", 
  "ICD9:162.3", 
  "ICD9:162.4", 
  "ICD9:162.5", 
  "ICD9:162.8", 
  "ICD9:162.9", 
  "SCTID:363358000" ;
  
  skos:exactMatch snomedct:363358000 ;

  skos:closeMatch 
  snomedct:187864008, 
  snomedct:187868006, 
  snomedct:269464000, 
  umls:C0007120, 
  umls:C0024624, 
  umls:C0153491, 
  umls:C0153492, 
  umls:C0153493, 
  umls:C0242379, 
  umls:C1968897 .

### terms needed to understand axioms
###   which use [ blank nodes ] or _:genidN notation in this file

obo:RO_0004026
  a owl:ObjectProperty ;
  rdfs:label "disease has location" .

obo:RO_0004029
  a owl:ObjectProperty ;
  rdfs:label "disease has feature" .

obo:DOID_1324 a owl:Class .
obo:HP_0012735
  a owl:Class ;
  rdfs:label "Cough" .

obo:HP_0030828
  a owl:Class ;
  rdfs:label "Wheezing" .
  
obo:UBERON_0002048
  a owl:Class ;
  rdfs:label "lung" .

obo:MONDO_0000376
  a owl:Class ;
  rdfs:label "respiratory system cancer" .

obo:MONDO_0003274
  a owl:Class ;
  rdfs:label "thoracic cancer" .

obo:MONDO_0004992
  a owl:Class ;
  rdfs:label "cancer" .

obo:MONDO_0021117
  a owl:Class ;
  rdfs:label "lung neoplasm" .

_:genid3
  a owl:Restriction ;
  owl:onProperty obo:RO_0004026 ;
  owl:someValuesFrom obo:UBERON_0002048 .
```