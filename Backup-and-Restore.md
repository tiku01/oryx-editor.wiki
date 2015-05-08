# Backup
To create a backup of all data stored in Oryx, one basically needs two things:
* the content of the database, and
* the files used (to ensure they are compatible with that database).

Often one can omit the files, as these are available from repositories or similar. In this case it is important to note down the version used together with database being backed up.

To create a file with the content of all databases, one can use:
````
postgres@machine:~$ pg_dumpall > database_all-db.psql
````
If one uses other databases on the same postgres installation, it probably is better to save the database used by Oryx, only:
````
postgres@machine:~$ pg_dump poem > database_poem-db.psql
````
Note that in this case, the user used to access that database and his privileges etc. are not saved and need to be restored manually.

# Restore
Restoring from the files created above is easy. To restore all databases including users etc. from the pg_dumpall result, use:
````
postgres@machine:~$ psql -f 2015-04-29_all.psql postgres
````
