# Querying clinical + DICOM metadata + DICOM derived data

As a subsequent step on querying clinical + DICOM metadata elements, we could also calculate image-derived information, as processed in [step 4](calculationDicomDerived).
The advantage is that image-derived can be calculated on a separate, high-throughput infrastructure, which is not directly connected to the clinical data. Results are only linked to the actual DICOM images where the information was calculated on.

Furthermore, all image results have added, although limited, provenance information by adding a processing date and reference to the algorithm used for calculation.

The example query, based on the calculated information in [step 4](calculationDicomDerived) is available [here](https://github.com/jvsoest/Data-Integration-Tutorial/blob/master/queries/queryClinicalDicomDerivedData.sparql).

## Query explanation

This query has three building blocks, for the three data locations:

* Line [11-66](https://github.com/jvsoest/Data-Integration-Tutorial/blob/master/queries/queryClinicalDicomDerivedData.sparql#L11-L66) holds the clinical query pattern
* Line [68-83](https://github.com/jvsoest/Data-Integration-Tutorial/blob/master/queries/queryClinicalDicomDerivedData.sparql#L68-L83) holds the dicom query pattern
* Line [85-100](https://github.com/jvsoest/Data-Integration-Tutorial/blob/master/queries/queryClinicalDicomDerivedData.sparql#L85-L100) holds the dicom-derived query pattern

Different in comparison to the previous queries, is that the clinical data is accessed via the SPARQL endpoint of the clinical data. This creates the opportunity to execute this on a proxy station which has access to both datasets. Furthermore, it creates the possibility for researchers to have their own image-derived variables on a local machine, where the clinical and DICOM metadata are centrally available.

## DICOM-RT additional information

In this example, we did link the volume to the RTSTRUCT object, where it was calculated on. As one RTSTRUCT file can hold multiple structures, the unique URI of the derived volume resource embeds the structure name. Unfortunately, we did not include this as a queryable property in this example. This ís possible by adding a triple to the [insertion query](https://github.com/jvsoest/Data-Integration-Tutorial/blob/master/scripts/matlab_calculate_volume/insertQuery.sparql) of our calculation algorithm. This statement would look like:

```
thunder:##STRUCTUID##_##LABEL##_vol myPrefix:structureLabelReference "##LABEL##"^^xsd:string.
```

In this example, every occurence of `##LABEL##` is a placeholder for the actual structure name. This would mean we had define the predicate `myPrefix:structureLabelReference`, and store it in a new ontology or add it to the Radiation Oncology Ontology. However it is more interesting to create an ontology to describe image derived information, and store/define multiple classes and predicates there.

Secondary, we did not mention the calculation of dose-volume histogram (DVH) parameters in this example. It is possible to calculate and store these values, however imposes more complexity. First, DVH parameters should be related to an RTDOSE object, for which we should lookup the plan label or ID (part of the RTPLAN DICOM object). This plan label/ID could then be related to the clinical dataset, assuming this was recorded. As this assumption is large (not all centers do store this information in their EMR or clinical system), we did not include this in this tutorial.

