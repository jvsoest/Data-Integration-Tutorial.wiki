# Querying Clinical data

After succesfully finishing step 1 of this tutorial, it is possible to query the clinical data converted into RDF. This conversion uses the [Radiation Oncology Ontology (ROO)](http://bioportal.bioontology.org/ontologies/ROO), which re-uses terms from the NCI Thesaurus, ICD-10 and the Unit Ontology.
A visual representation of the clinical data structure is shown (here)[https://github.com/jvsoest/Data-Integration-Tutorial/blob/master/figures/ROO_Data_Model.png]. Although our current example holds less variables, the overall structure is still relevant.

An example query is [shown here](https://github.com/jvsoest/Data-Integration-Tutorial/blob/master/queries/queryClinicalData.sparql). This query will also check for a relationship between the treatment (radiation therapy) and the disease (rectal cancer), as shown on [line 15](https://github.com/jvsoest/Data-Integration-Tutorial/blob/master/queries/queryClinicalData.sparql#L15).
Furthermore, all triple patterns to find a certain variable are grouped in curly brackets. This creates the opportunity to make some variables optional. For example, the following tripple patterns:

``` 
?patient roo:100218 ?ecogRes.
?ecogRes rdf:type ?ecogStatus.
```

Can easily be made optional:

```
OPTIONAL { 
    ?patient roo:100218 ?ecogRes.
    ?ecogRes rdf:type ?ecogStatus.
}
```

The [example query](https://github.com/jvsoest/Data-Integration-Tutorial/blob/master/queries/queryClinicalData.sparql) can be used directly in programming languages / statistical languages to request valid data matrices. For example, in R using the [SPARQL package](https://cran.r-project.org/web/packages/SPARQL/index.html).