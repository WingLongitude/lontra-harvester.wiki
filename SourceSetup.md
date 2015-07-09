## Requirements
 * Java >= 7
 * Maven >= 3

Maven should point to the Java >= 7 JDK. You can check that by running `mvn -version`.

## Local dependencies
The Lontra Harvester relies on 2 components that is not yet available in a central repository. You would need to clone them and install it locally:

**narwhal-processor**
```bash
git clone git@github.com:Canadensys/narwhal-processor.git
cd narwhal-processor
mvn install

git clone git@github.com:WingLongitude/shared-dictionaries.git
cd shared-dictionaries
mvn install
```

## The project
Checkout the code:
```bash
git clone git@github.com:WingLongitude/lontra-harvester.git
```
The Lontra Harvester is split into 4 modules:
 * lontra-harvester-lib
 * lontra-harvester-ui
 * lontra-harvester-node
 * lontra-harvester-cli

Create an Eclipse project:
```bash
mvn eclipse:eclipse
```

## Build the application
```bash
mvn clean package
```
The resulting jar(s) will be:
 * UI, in `lontra-harvester-ui/target` folder.
 * Node, in `lontra-harvester-node/target` folder.
 * Command-line tool, in `lontra-harvester-cli/target` folder.

To run the application on another machine, you will need the node jar file, the `lib` and the `config` folder.

Alternatively, you might want to build only the lontra-harvester-lib to include it in your project:
```bash
mvn --projects lontra-harvester-lib clean package
```

## Possible issues
* Maven failing on `Fatal error compiling: invalid target release: 1.7`
 * Check that `mvn -version` points to a JDK >= 7