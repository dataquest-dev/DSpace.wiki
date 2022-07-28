# Alter table
Update Handle table - add an `url` column there.
1. Add script to the `dspace-api/src/main/resources/org/dspace/storage/rdbms/sqlmigration/postgres`
2. Rebuild [dspace-source] to generate fresh _dspace_ folder
3. Run `dspace database migrate` command in the _dspace/bin_