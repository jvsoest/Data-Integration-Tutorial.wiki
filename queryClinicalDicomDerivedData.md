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