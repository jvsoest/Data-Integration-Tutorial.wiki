# Calculation & storage of DICOM derived information

Although the DICOM metadata already holds many data elements regarding the scans, image annotations (e.g. descriptions, derived information) are not directly available in the DICOM standard.

Several options are possible to store these annotations:
- Using DICOM structured reports (DICOM-SR), creating a new modality (scan type) with a free-text form
- Using the [AIM](https://wiki.nci.nih.gov/display/AIM/Annotation+and+Image+Markup+-+AIM) standard
- Using RDF and ontologies to describe your annotation in detail

In this tutorial, we will use the 3rd option. We have created a matlab script to calculate tumor volumes (based on available CT and RTSTRUCT DICOM files), and store the calculated volumes in an RDF store. The example script is available [here](https://github.com/jvsoest/Data-Integration-Tutorial/tree/master/scripts/matlab_calculate_volume).
The take-home message from this script is that we can generate custom insertion scripts for different calculations, to follow URI conventions and data standards. This could include provenance, as we currently included the timestamp of script execution, and the git commit hash to describe our code version.

As calculation time would consume 1,5 hour, we pre-processed this data, and made it available as a release. Please follow the steps below to download & load this data locally.

## Steps to to load image derived information
1. Download [this RDF file](https://github.com/jvsoest/Data-Integration-Tutorial/releases/download/dicom_1.0/dicom.rdf) to c:\tmp\rdf\derived.rdf
2. Go to <http://localhost:9999/blazegraph> and click on the tab "NAMESPACES"
3. At the bottom of the page, fill "derived" in the box, select mode: quads, and afterwards click on "create namespace"
4. Click on the "create" button in the overlay window
5. The table at the top of the screen shows a list of available namespaces, click on the link "Use" next to the namespace "derived".
6. Go to the tab called "UPDATE"
7. Enter the following command into the query textfield: ```LOAD <file:///C:/tmp/rdf/derived.rdf>;```
8. Click on the button "Update" at the bottom of the page, this will load the derived RDF data into a separate repository/namespace called "derived"

## Next steps
After loading the derived image data, all sources have been stored in different SPARQL endpoints. Please visit section 6 to query over all these sources at once. Please revise section 4 or section 5 before moving to section 6 as queries will become more complex/long.