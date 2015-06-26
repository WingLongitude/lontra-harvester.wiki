
## Database migration
The `lontra-cli` allows you to apply database migration script.

Before you apply a database migration, you can run it as `dryrun` to display all changes that will be applied:
```bash
java -jar lontra-harvester-cli-1.1-SNAPSHOT.jar --migrate dryrun
```

If you want to apply the migration simply run:
```bash
java -jar lontra-harvester-cli-1.1-SNAPSHOT.jar --migrate apply
```