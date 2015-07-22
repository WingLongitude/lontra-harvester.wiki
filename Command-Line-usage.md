# Requirements
* Application is [setup](https://github.com/WingLongitude/lontra-harvester/wiki/SourceSetup)
* The file `dist/harvester-config.properties` contains the information to access the database

## Database migration
The `lontra-cli` allows you to create the initial database schema and apply database migration scripts. Migration scripts are managed by Liquibase, more technical information can be found on the [liger-data-access](https://github.com/WingLongitude/liger-data-access/wiki/Liquibase) wiki.

**Note: Rollback scripts are not yet fully functional, in doubt about the migration scripts, backup you database manually before going further.**

All commands are from `dist/target` folder and the version number (e.g. 1.1-SNAPSHOT) will be different in the version you are running).
Before you apply a database migration, use the option `dryrun` to display all changes that will be applied:
```bash
java -jar lontra-harvester-cli-1.1-SNAPSHOT.jar --migrate dryrun
```

If you want to apply the migration simply run:
```bash
java -jar lontra-harvester-cli-1.1-SNAPSHOT.jar --migrate apply
```

## View status of resources
```bash
java -jar lontra-harvester-cli-1.1-SNAPSHOT.jar --status
```