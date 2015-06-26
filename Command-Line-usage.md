# Requirements
* Application is setup and [built](https://github.com/WingLongitude/lontra-harvester/wiki/SourceSetup#build-the-application)

## Database migration
The `lontra-cli` allows you to apply database migration script. Migration scripts are managed by Liquibase, more information available in the [liger-data-access](https://github.com/WingLongitude/liger-data-access/wiki/Liquibase) wiki.

**Note: Rollback scripts are not yet fully functional, in doubt about the migration scripts, backup you database manually before going further.**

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