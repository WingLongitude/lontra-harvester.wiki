The easiest way to add a resource to lontra-harvester is to use the `lontra-harvester-ui`.

To illustrate the required information the following resource will be used as example: http://data.canadensys.net/ipt/resource.do?r=qfa-bryophyte-specimens

From the main interface, press the 'Add resource' button.

Information required:
* Name: Name to give to this resource so can recognize it from a list e.g. `Herbier Louis-Marie (QFA) - Collection de bryophytes`
* URL: URL of the Darwin Core Archive file e.g. `http://data.canadensys.net/ipt/archive.do?r=qfa-bryophyte-specimens`
* sourceFileId: shortname to used to identify the resource e.g. `qfa-bryophyte-specimens`
* gbifPackageId (previously named resourceUUID): Identifier(UUID) assigned by the IPT to a resource when it becomes public. This can be found in the [EML of the resource](http://data.canadensys.net/ipt/eml.do?r=qfa-bryophyte-specimens) under the tag packageId e.g. `packageId="adb7138a-32a2-42ee-a2ff-9f349515786d/v2"` The gbifPackageId does **not** include the version number. In our example the gbifPackageId would be `adb7138a-32a2-42ee-a2ff-9f349515786d`. If a resource is not registered with GBIF the packageId will be an URL.

Optional information:
* Publisher