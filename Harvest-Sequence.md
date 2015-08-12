This page explains the different 'steps' involved in the lontra harvesting process. This process is split into different jobs. Those jobs are based on some [assumptions](https://github.com/Canadensys/canadensys-harvester/wiki/Assumptions).

# ImportDwcA Job 
Import Darwin Core Archive into buffer space

This job allows to import the content of a Darwin Core Archive into the buffer schema. The usage of a buffer schema ensure data integrity on the public portion of the portal during the import process. The class responsible for this job is [ImportDwcaJob](https://github.com/WingLongitude/lontra-harvester/blob/master/lontra-harvester-lib/src/main/java/net/canadensys/harvester/occurrence/job/ImportDwcaJob.java).

## Distributed setup (using nodes)
* Read Dwc-A (locally or remotely) - [PrepareDwcaTask](https://github.com/WingLongitude/lontra-harvester/blob/master/lontra-harvester-lib/src/main/java/net/canadensys/harvester/occurrence/task/PrepareDwcaTask.java)
* Remove previous records from this resource in buffer schema - [taskDefinitions.xml](https://github.com/WingLongitude/lontra-harvester/blob/master/lontra-harvester-lib/src/main/resources/taskDefinitions.xml)
* Read EML file (to extract contact information) - [DwcaEmlReader](https://github.com/WingLongitude/lontra-harvester/blob/master/lontra-harvester-lib/src/main/java/net/canadensys/harvester/occurrence/reader/DwcaEmlReader.java)
* Read Dwc file line - [DwcaItemReader](https://github.com/WingLongitude/lontra-harvester/blob/master/lontra-harvester-lib/src/main/java/net/canadensys/harvester/occurrence/reader/DwcaItemReader.java)
* Process data line - [OccurrenceProcessor](https://github.com/WingLongitude/lontra-harvester/blob/master/lontra-harvester-lib/src/main/java/net/canadensys/harvester/occurrence/processor/OccurrenceProcessor.java)
* Stream raw data line as JSON in JMS - [StreamDwcContentStep](https://github.com/WingLongitude/lontra-harvester/blob/master/lontra-harvester-lib/src/main/java/net/canadensys/harvester/occurrence/step/stream/StreamDwcContentStep.java)
* Stream resource information object in JMS
* Wait from completion

# MoveToPublic Job
Move to public schema

Once we have the entire Dwc-A file loaded into the buffer schema, we can move it to the publicly visible schema.
The class responsible for this job is [MoveToPublicSchemaJob](https://github.com/WingLongitude/lontra-harvester/blob/master/lontra-harvester-lib/src/main/java/net/canadensys/harvester/occurrence/job/MoveToPublicSchemaJob.java).

* Process GIS columns (in buffer schema) - [ComputeGISDataTask](https://github.com/WingLongitude/lontra-harvester/blob/master/lontra-harvester-lib/src/main/java/net/canadensys/harvester/occurrence/task/ComputeGISDataTask.java)
* Process multimedia columns - [taskDefinitions.xml](https://github.com/WingLongitude/lontra-harvester/blob/master/lontra-harvester-lib/src/main/resources/taskDefinitions.xml)
* Delete previous records and move the new records for the resource - [ReplaceOldOccurrenceTask](https://github.com/WingLongitude/lontra-harvester/blob/master/lontra-harvester-lib/src/main/java/net/canadensys/harvester/occurrence/task/ReplaceOldOccurrenceTask.java)
* Record import event - [RecordImportTask](https://github.com/WingLongitude/lontra-harvester/blob/master/lontra-harvester-lib/src/main/java/net/canadensys/harvester/occurrence/task/RecordImportTask.java)
* Post process data (Eg.: update record counts, set occurrence fields required to build unique values, etc.)

# ComputeUniqueValue job
This job is used to pre-compute different counts. It could be replaced by an indexing tool once ready.
The class responsible for this job is [ComputeUniqueValueJob](https://github.com/WingLongitude/lontra-harvester/blob/master/lontra-harvester-lib/src/main/java/net/canadensys/harvester/occurrence/job/ComputeUniqueValueJob.java). This job shall always run alone to avoid wrong counts of values. 