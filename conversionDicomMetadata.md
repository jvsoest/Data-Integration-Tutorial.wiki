# Conversion of DICOM Metadata

The Digital Imaging and Communications in Medicine (DICOM) standard consists of two parts. The first part is the storage of clinical images (e.g. CT, PET, MRI, Ultrasound). The second part describes the communication between computers to send/receive images, or to question whether a certain computer has information regarding a specific question.

In this tutorial, we will focus on the first part. Especially storing the metadata of these images. Metadata involves information on the patient level, study level (e.g. a hospital encounter), series level (a specific CT/PET/MR scan) and image level (one individual slice of a scan). In general, every image is stored in a separate file, meaning that every image stores redundant information on the series/study/patient level.

In the [Semantic DICOM (SeDI) project](http://semantic-dicom.org/), we developed a tool to store all metadata fields non-redundant in RDF. The ontology do describe DICOM metadata into RDF is available on the [NCBO Bioportal](bioportal.bioontology.org/ontologies/SEDI).
The application developed in this project, is now available as a product of Sohard Software GmbH: <http://semantic-dicom.com>.

For this tutorial, we used a de-identified patient set of the THUNDER trial, and sent these images to the Semantic DICOM system using the DICOM communication protocol, as used in clinical practice. The resulting RDF file is available as a [release in this repository](https://github.com/jvsoest/Data-Integration-Tutorial/releases/tag/dicom_1.0).

## Steps to load this RDF file
1. Download [this RDF file](https://github.com/jvsoest/Data-Integration-Tutorial/releases/download/dicom_1.0/dicom.rdf) to c:\tmp\rdf\dicom.rdf
2. Go to <http://localhost:9999/blazegraph> and click on the tab "NAMESPACES"
3. At the bottom of the page, fill "dicom" in the box, select mode: quads, and afterwards click on "create namespace"
4. Click on the "create" button in the overlay window
5. The table at the top of the screen shows a list of available namespaces, click on the link "Use" next to the namespace "dicom".
6. Go to the tab called "UPDATE"
7. Enter the following command into the query textfield: ```LOAD <file:///C:/tmp/rdf/dicom.rdf>;```
8. Click on the button "Update" at the bottom of the page, this will load the DICOM RDF data into a separate repository/namespace called "dicom"

# Next steps
To calculate derived information from DICOM data, please go to the [next section](calculationDicomDerived). To perform queries on the clinical + dicom derived information, please go to section five.
