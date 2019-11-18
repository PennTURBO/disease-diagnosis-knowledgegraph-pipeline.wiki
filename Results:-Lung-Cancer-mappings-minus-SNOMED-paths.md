See [[Lung Cancer Query, avoiding SNOMED paths |Lung Cancer Query, avoiding SNOMED paths]]

The current TURBO disease-diagnosis mapping finds 57 ICDx codes with paths to MonDO's lung cancer class. Five of those are variants of Kaposi's sarcoma of the lung (ICD9CM:176.4 and ICD10CM:C46.5*). All of those can be eliminated by excluding paths that traverse SNOMED. That exclusion also eliminates four variants of 'Secondary malignant neoplasm of lung' (ICD10CM:C78.0*) but nothing else. How can we help users make filtering choices that have the most desirable impact?

```R
library(readr)
# could have embedded the SAPRQL query
# more self contained but longer
unfiltered <-
  read_delim(
    "C:/Users/Mark Miller/Downloads/unfiltered-sparql-query-result.tsv",
    "\t",
    escape_double = FALSE,
    trim_ws = TRUE
  )

snomed_filtered <-
  read_delim(
    "C:/Users/Mark Miller/Downloads/snomed-filtered-sparql-query-result.tsv",
    "\t",
    escape_double = FALSE,
    trim_ws = TRUE
  )

would_also_.be_filtered <-
  unfiltered[unfiltered$`?code` %in% setdiff(unfiltered$`?code`, snomed_filtered$`?code`) ,]

length(unique(unfiltered$`?code`))
length(unique(snomed_filtered$`?code`))
length(unique(would_also_$`?code`))
print(would_also_.be_filtered)
```

length(unique(unfiltered$`?code`))
> [1] 57

length(unique(snomed_filtered$`?code`))
>[1] 48

length(unique(temp$`?code`))
> [1] 9

print(would_also_.be_filtered)

**MonDO disease class**|**MonDO label**|**path**|**billing code**|**code label**
:-----:|:-----:|:-----:|:-----:|:-----:
obo:MONDO_0008903|lung cancer|path:m-dbxr-snomed-shared_cui-i10|ICD10CM:C46.52|Kaposi's sarcoma of left lung
obo:MONDO_0008903|lung cancer|path:m-dbxr-snomed-shared_cui-i10|ICD10CM:C46.5|Kaposi's sarcoma of lung
obo:MONDO_0008903|lung cancer|path:m-dbxr-snomed-shared_cui-i10|ICD10CM:C46.51|Kaposi's sarcoma of right lung
obo:MONDO_0008903|lung cancer|path:m-dbxr-snomed-shared_cui-i10|ICD10CM:C46.50|Kaposi's sarcoma of unspecified lung
obo:MONDO_0008903|lung cancer|path:m-dbxr-snomed-shared_cui-i10|ICD10CM:C78.02|Secondary malignant neoplasm of left lung
obo:MONDO_0008903|lung cancer|path:m-dbxr-snomed-shared_cui-i10|ICD10CM:C78.0|Secondary malignant neoplasm of lung
obo:MONDO_0008903|lung cancer|path:m-dbxr-snomed-shared_cui-i10|ICD10CM:C78.01|Secondary malignant neoplasm of right lung
obo:MONDO_0008903|lung cancer|path:m-dbxr-snomed-shared_cui-i10|ICD10CM:C78.00|Secondary malignant neoplasm of unspecified lung
obo:MONDO_0008903|lung cancer|path:m-dbxr-snomed-shared_cui-i9|ICD9CM:176.4|Kaposi's sarcoma, lung
obo:MONDO_0008903|lung cancer|path:m-eqClass-snomed-shared_cui-i10|ICD10CM:C46.52|Kaposi's sarcoma of left lung
obo:MONDO_0008903|lung cancer|path:m-eqClass-snomed-shared_cui-i10|ICD10CM:C46.5|Kaposi's sarcoma of lung
obo:MONDO_0008903|lung cancer|path:m-eqClass-snomed-shared_cui-i10|ICD10CM:C46.51|Kaposi's sarcoma of right lung
obo:MONDO_0008903|lung cancer|path:m-eqClass-snomed-shared_cui-i10|ICD10CM:C46.50|Kaposi's sarcoma of unspecified lung
obo:MONDO_0008903|lung cancer|path:m-eqClass-snomed-shared_cui-i10|ICD10CM:C78.02|Secondary malignant neoplasm of left lung
obo:MONDO_0008903|lung cancer|path:m-eqClass-snomed-shared_cui-i10|ICD10CM:C78.0|Secondary malignant neoplasm of lung
obo:MONDO_0008903|lung cancer|path:m-eqClass-snomed-shared_cui-i10|ICD10CM:C78.01|Secondary malignant neoplasm of right lung
obo:MONDO_0008903|lung cancer|path:m-eqClass-snomed-shared_cui-i10|ICD10CM:C78.00|Secondary malignant neoplasm of unspecified lung
obo:MONDO_0008903|lung cancer|path:m-eqClass-snomed-shared_cui-i9|ICD9CM:176.4|Kaposi's sarcoma, lung
obo:MONDO_0008903|lung cancer|path:m-exMatch-snomed-shared_cui-i10|ICD10CM:C46.52|Kaposi's sarcoma of left lung
obo:MONDO_0008903|lung cancer|path:m-exMatch-snomed-shared_cui-i10|ICD10CM:C46.5|Kaposi's sarcoma of lung
obo:MONDO_0008903|lung cancer|path:m-exMatch-snomed-shared_cui-i10|ICD10CM:C46.51|Kaposi's sarcoma of right lung
obo:MONDO_0008903|lung cancer|path:m-exMatch-snomed-shared_cui-i10|ICD10CM:C46.50|Kaposi's sarcoma of unspecified lung
obo:MONDO_0008903|lung cancer|path:m-exMatch-snomed-shared_cui-i10|ICD10CM:C78.02|Secondary malignant neoplasm of left lung
obo:MONDO_0008903|lung cancer|path:m-exMatch-snomed-shared_cui-i10|ICD10CM:C78.0|Secondary malignant neoplasm of lung
obo:MONDO_0008903|lung cancer|path:m-exMatch-snomed-shared_cui-i10|ICD10CM:C78.01|Secondary malignant neoplasm of right lung
obo:MONDO_0008903|lung cancer|path:m-exMatch-snomed-shared_cui-i10|ICD10CM:C78.00|Secondary malignant neoplasm of unspecified lung
obo:MONDO_0008903|lung cancer|path:m-exMatch-snomed-shared_cui-i9|ICD9CM:176.4|Kaposi's sarcoma, lung
