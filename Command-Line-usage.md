# Requirements
* Application is [setup](https://github.com/WingLongitude/lontra-harvester/wiki/Setup)
* The file `dist/harvester-config.properties` contains the information to access the database

All commands are from `dist/target` folder and the jar file will have a version number (e.g. lontra-harvester-cli-1.1-SNAPSHOT.jar).

# Usage

## View status of resources
```bash
java -jar lontra-harvester-cli.jar --status
```

## View all resources
```bash
java -jar lontra-harvester-cli.jar --list
```

## Harvest a resource
Harvest a specific resource:
```bash
java -jar lontra-harvester-cli.jar --harvest 4
```
Harvest a resource that requires to be harvested:
```bash
java -jar lontra-harvester-cli.jar --harvest
```

Harvest a specific resource while excluding some records:
```bash
java -jar lontra-harvester-cli.jar --harvest 4 -e excluded.txt
```
The format used for 'excluded.txt' is simply one id per line. The id refers to the column defined as the core id in the DarwinCore archive.

# Database creation/migration
## Database creation
Follow [PostgreSQL Setup](https://github.com/WingLongitude/liger-data-access/wiki/PostgreSQL-Setup) if is your first time installing database.

To create the database structure:
```bash
java -jar lontra-harvester-cli.jar --migrate create
```
This command will create the reference database structure and apply all migrations. After successfully running this command on an empty database the result will be an up-to-date database structure.

**Note**: Liquibase will not create geospatial columns. Please refer to [this page](https://github.com/WingLongitude/liger-data-access/wiki/PostgreSQL-Setup#geospatial-columns).

## Database migration
If you already have the database structure but need to 'upgrade' to a newer version, you can migrate your database structure.

**Note: Rollback scripts are not yet fully functional, in doubt about the migration scripts, backup you database manually before going further.**

Before you apply a database migration, use the option `dryrun` to display all changes that will be applied:
```bash
java -jar lontra-harvester-cli.jar --migrate dryrun
```

If you want to apply the migration simply run:
```bash
java -jar lontra-harvester-cli.jar --migrate apply
```

Migration scripts are managed by Liquibase, more technical information can be found on the [liger-data-access](https://github.com/WingLongitude/liger-data-access/wiki/Liquibase) wiki.
