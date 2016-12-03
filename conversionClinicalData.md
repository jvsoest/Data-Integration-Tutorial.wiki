# Conversion of clinical data

Conversion of clinical data happens in several steps. These steps are described below.

## Step 1: Configure postgreSQL
After installing and starting the postgresql database service, please login to the server using the username and password "postgres", and create a new database called "thunder". Afterwards, use this database, and execute the creation script in <https://github.com/jvsoest/Data-Integration-Tutorial/blob/master/scripts/postgresql/createTable.sql>.

## Step 2: Download dataset & install and run ETL tooling
The dataset we are working with, is a subset of the [THUNDER trial](https://clinicaltrials.gov/ct2/show/NCT00969657). The current subset contains 85 patients, with both clinical data and PET/CT scans at different timepoints (before, during and after radiotherapy).
Please follow the steps below:

1. Create the folder-tree C:\tmp\data
2. Download the [csv data file](https://github.com/jvsoest/Data-Integration-Tutorial/blob/master/data/original/thunderSubSet.csv) and store in C:\tmp\data
3. Download Pentaho Data Integration Community Edition [here](https://sourceforge.net/projects/pentaho/files/Data%20Integration/7.0/pdi-ce-7.0.0.0-25.zip/download), and extract it into C:\tmp\pdi
4. Download the Pentaho conversion script [here](https://github.com/jvsoest/Data-Integration-Tutorial/blob/master/scripts/pentaho_conversion/csv_to_db.ktr)
5. Start Pentaho Data Integration (PDI) by running the c:\tmp\pdi\spoon.bat (or spoon.sh on linux/unix) file
6. Open the downloaded conversion script (step 4) in PDI
7. Click the "Play button". This will read the CSV file, and store the contents in the postgreSQL database.

## Step 3: Download and run BlazeGraph

1. Download the latest version of Blazegraph from <https://sourceforge.net/projects/bigdata/files/latest/download>, and store it in c:\tmp\BlazeGraph\blazegraph.jar
2. Download the other BlazeGraph configuration files from <https://github.com/jvsoest/Data-Integration-Tutorial/blob/master/scripts/blazegraph>
3. Run BlazeGraph by executing c:\tmp\BlazeGraph\run.bat. A local webpage should now be available at <http://localhost:9999/blazegraph>


## Step 4: Convert the clinical dataset into RDF

1. Download D2R from the [project website](https://github.com/downloads/d2rq/d2rq/d2rq-0.8.1.zip), and store it into c:\tmp\d2rq-0.8.1
2. Download the contents from <https://github.com/jvsoest/Data-Integration-Tutorial/blob/master/scripts/d2r>, and store it in c:\tmp\d2r\
3. Run the conversion of database contents into RDF using the file c:\tmp\d2r\dump.bat. This file executes d2r using the registry_mapping.ttl conversion "script". The created triples are stored in output.ttl, and afterwards uploaded to a local BlazeGraph instance.

To query the clinical data, please look at [section 4](queryClinicalData). To convert the DICOM metadata into RDF, please go to [section 2](conversionDicomMetadata).
