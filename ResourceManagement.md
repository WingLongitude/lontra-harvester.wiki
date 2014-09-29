The lontra-harvester is managing resource with a simple table (`resource_management`) allowing to harvest DarwinCore Archive files from local and/or remote locations.

Required fields:

* `name` : Name to identifier this resource internally, this name will not be exposed
* `archive_url` : URL to reach the DarwinCore Archive file
* `resource_uuid` : Universally unique identifier normally assigned by the IPT
* `source_file_id` : legacy resource identifier but still used