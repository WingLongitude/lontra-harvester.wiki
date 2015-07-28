This page assumes you already read [SourceSetup](https://github.com/WingLongitude/lontra-harvester/wiki/SourceSetup) page.

# Database Setup
Database migration (and initialization) can be applied using the cli [database-creation](https://github.com/WingLongitude/lontra-harvester/wiki/Command-Line-usage#database-creation).

# Configuration file
There is 2 ways to use the configuration file(s). It is possible to use the same configuration file for all applications by using the `config` in the root `lontra-harvester` folder and running applications from the `dist/target` folder. Additionally, each application can have its own configuration file in its own `config` folder if it's run from its own `target` folder.

In all cases the file must be named `harvester-config.properties`. You may want to simply copy and adjust `harvester-config.properties.example` file.

# Enable logging
An example is available in the `src/main/resources` folder. The file must be named `log4j.xml` and you may want to change the location of the generated log file. It is important to watch over the log information while indexing, because sometimes errors not displayed in the UI console will be output in log files only and help you detect and solve issues.

# Distributed Setup
## ActiveMQ
An [ActiveMQ](http://activemq.apache.org/) broker is required to run the lontra-harvester in a distributed environment. See installation instruction on [ActiveMQ wiki page](ActiveMQ).

If you need to access and manage the ActiveMQ queue, you can connect to it through a browser on the host machine at `http://localhost:8161/admin/queues.jsp` or access jconsole in command line, connecting to this default instance: `service:jmx:rmi:///jndi/rmi://localhost:1099/jmxrmi`.

## Nodes
You can start a lontra-harvester node on any computer where Java (>1.6) is installed. The computer must have access to the ActiveMQ broker and the targeted database. You can start a node (previously [built](https://github.com/WingLongitude/lontra-harvester/wiki/SourceSetup#wiki-build-the-application)) with the following command: `java -jar lontra-harvester-node-X.Y.jar -brokerip 127.0.0.1`. Notice that you must change `X`and `Y` values by the current proper version values. Ex.: version 0.4 would result in `X` = 0 and `Y` = 4: `java -jar lontra-harvester-node-0.4.jar` or with a broker on the network `java -jar lontra-harvester-node-0.4.jar -brokerip 127.1.2.3`

## Manager UI
The user interface is required to start jobs. You can start the UI (previously [built](https://github.com/WingLongitude/lontra-harvester/wiki/SourceSetup#wiki-build-the-application)) with the following command: `java -jar lontra-harvester-ui-X.Y.jar`. Notice that you must change `X`and `Y` values by the current proper version values. Ex.: version 0.4 would result in `X` = 0 and `Y` = 4: `java -jar lontra-harvester-ui-0.4.jar`.

Next Steps: [Add Resource](Add-Resource), [Harvest Sequence](Harvest-Sequence)