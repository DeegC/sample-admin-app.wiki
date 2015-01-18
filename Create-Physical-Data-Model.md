The Physical Data Model is one or mappings between the ERD and a DB.  A Zeidon application can have multiple PDMs.  This allows the application to be rapidly developed using a simple RDBMS like Sqlite before being deployed to a more robust RDBMS like MySql or SQL Server.

Start he Physical Data Model tool.  Right-click on the "Data Source" listbox and select "New...".  Set the name and DB Handler like the following and click OK:

Back on the main PDM window select the "Database/DataModel" menu and then "Build/Rebuild Tables/Rels...".  This will import entities and attributes from the ERD and create table and column mappings for the DB.  The result will look like this:

Double-click on the 'professor' table to see the column mappings:

We can now generate the SQL for creating the tables in Sqlite.  Select "Database/DataModel" and then "Generate DDL".  This will create the file zobjects/Sqlite.ddl.  To create the Sqlite DB run the following on the command line

sqlite3 src/test/resources/sample-db.sqlite < zobjects/Sqlite.ddl
