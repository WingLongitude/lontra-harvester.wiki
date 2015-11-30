## Requirements
 * Java >= 7
 * Maven >= 3

Maven should point to the Java >= 7 JDK. You can check that by running `mvn -version`.

## Local dependencies
The Lontra Harvester relies on 1 component that is not yet available in a central repository. You would need to clone it and install it locally:

**narwhal-processor**
```bash
git clone https://github.com/Canadensys/narwhal-processor.git
cd narwhal-processor
mvn clean install
```

## The project
Checkout the code:
```bash
git clone https://github.com/WingLongitude/lontra-harvester.git
```
The Lontra Harvester is split into 4 modules:
 * lontra-harvester-lib
 * lontra-harvester-ui
 * lontra-harvester-node
 * lontra-harvester-cli

There is a 5th module called `dist` that is used to simplify binaries access.

## Build the application
Inside 'lontra-harvester' folder:
```bash
mvn clean package
```
The resulting jars will be available in the `dist/target` folder.

To run the application on another machine, you will need the the jar file, the `lib` and the `config` folder. The configuration file will be covered in the [Setup](https://github.com/WingLongitude/lontra-harvester/wiki/Setup#configuration-file) page.

Alternatively, you might want to build only the lontra-harvester-lib to include it in your project:
```bash
mvn --projects lontra-harvester-lib clean package
```

## Eclipse project
If you want to generate an Eclipse project:
```bash
mvn eclipse:eclipse
```

## Possible issues
* Maven failing on `Fatal error compiling: invalid target release: 1.7`
 * Check that `mvn -version` points to a JDK >= 7

Next step: [Setup](Setup)