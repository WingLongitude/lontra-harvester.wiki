This page assumes you already read [SourceSetup](https://github.com/WingLongitude/lontra-harvester/wiki/SourceSetup) page.

# Database Setup
Database migration (and initialization) can be applied using the cli [database-migration](https://github.com/WingLongitude/lontra-harvester/wiki/Command-Line-usage#database-migration).

**Occurrence tables**

Occurrence tables are organized into 2 different schemas: the 'public' and the 'buffer' schemas. The 'public' schema contains all publicly visible data. Tables in the 'buffer' schema are used while preparing, processing and validating data. Their contents are migrated to tables in the 'public' schema at the completion of a successful harvesting and indexing routine. May the processing or validation fail, only the 'buffer' schema will be affected leaving the 'public' schema untouched and safe to be consumed without having lost integrity.

**Management tables**

To manage the different resources, the harvester's default implementation uses 3 tables. The `dwca_resource` table contains known resources. The `publisher` table keeps record of the publisher concept, representing the institution that published a resource. The `dwca_resource` table relates to the `publisher` table by the `publisher_fkey` field it possesses. 

The `import_log` table is used for information purposes but could eventually be used with the IPT RSS feed to trigger harvest events.

# Configuration file
The configuration file resides inside the `config` folders of both `lontra-harvester-ui` and `lontra-harvester-node` modules. The file must be named `harvester-config.properties` and the configurations in both node and ui modules must point to each other in order to ensure the modules communicate properly. You may want to simply copy and adjust `harvester-config.properties.example` file.

# Enable logging
An example is available in the `src/main/resources` folder. The file must be named `log4j.xml` and you may want to change the location of the generated log file. It is important to watch over the log information while indexing, because sometimes errors not displayed in the UI console will be output in log files only and help you detect and solve issues.

# Distributed Setup
## ActiveMQ
An [ActiveMQ](http://activemq.apache.org/) broker is required to run the lontra-harvester in a distributed environment. You also need to start ActiveMQ `activemq start`. If you need to access and manage the ActiveMQ queue, you can connect to it through a browser on the host machine at `http://localhost:8161/admin/queues.jsp` or access jconsole in command line, connecting to this default instance: `service:jmx:rmi:///jndi/rmi://localhost:1099/jmxrmi`.

## Nodes
You can start a lontra-harvester node on any computer where Java (>1.6) is installed. The computer must have access to the ActiveMQ broker and the targeted database. You can start a node (previously [built](https://github.com/WingLongitude/lontra-harvester/wiki/SourceSetup#wiki-build-the-application)) with the following command: `java -jar lontra-harvester-node-X.Y.jar -brokerip 127.0.0.1`. Notice that you must change `X`and `Y` values by the current proper version values. Ex.: version 0.4 would result in `X` = 0 and `Y` = 4: `java -jar lontra-harvester-node-0.4.jar -brokerip 127.0.0.1`

## Manager UI
The user interface is required to start jobs. You can start the UI (previously [built](https://github.com/WingLongitude/lontra-harvester/wiki/SourceSetup#wiki-build-the-application)) with the following command: `java -jar lontra-harvester-ui-X.Y.jar`. Notice that you must change `X`and `Y` values by the current proper version values. Ex.: version 0.4 would result in `X` = 0 and `Y` = 4: `java -jar lontra-harvester-ui-0.4.jar`.