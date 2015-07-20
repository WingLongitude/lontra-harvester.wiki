
## Extracted package_id from the EML file doesn't match the provided one
```
net.canadensys.harvester.exception.ProcessException: The extracted package_id from the EML file doesn't match the provided one. [http://data.canadensys.net/ipt/resource.do?id=qfa-bryophyte-specimens] != [adb7138a-32a2-42ee-a2ff-9f349515786d]
```
This error means the identifier extracted from the Dwc-A (normally downloaded from an IPT) doesn't match what you previously set when registered the resource. Note that when you make a resource public in the IPT you may have to re-publish it to ensure the EML file included in the Dwc-A contains the packageId assigned by GBIF.

## Could not connect to broker URL
When starting a `lontra-harvester-node` if you have to following error:
```
javax.jms.JMSException: Could not connect to broker URL: tcp://127.0.0.1:61616. Reason: java.net.ConnectException: Connection refused
```
ActiveMQ is not started or not reachable.