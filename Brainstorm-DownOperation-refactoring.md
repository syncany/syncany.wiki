## Pain points:
* DownOp.readWinnersDatabase: Loads entire winning database into memory (`databaseSerializer.load(winnerBranchDatabase, databaseVersionFile, rangeVersionFrom, rangeVersionTo, DatabaseReadType.FULL);`

--> `saxParser.parse(is, new DatabaseXmlParseHandler(db, fromVersion, toVersion, readType));`   
--> Should load one DBV at a time; as in: load->process->load->process..

* Array returned by `determineFileSystemActions` is too big. Should return iterator: Iterator for file system actions (ApplyChangesOperation)
* Each `FileSystemAction` creates new `FileVersionComparator`
* `FileCreatingFileSystemAction`: Creating a new `SqlDatabase` and `Assembler` for every action:

```java
SqlDatabase localDatabase = new SqlDatabase(config);
Assembler assembler = new Assembler(config, localDatabase, winningDatabase);
```
* Limit UpOperation dbv to 5k files

## Potential pain points:
* database-* files are not decrypted before writing to disk; reading it N times is inefficient

```sql
CREATE table temp2.multichunk AS (SELECT * FROM public.multichunk) with data;
```