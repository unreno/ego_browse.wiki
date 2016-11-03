
The EGO Web database contains the following tables.

```SQL
MariaDB [egoweb]> show tables;
+------------------------+
| Tables_in_egoweb       |
+------------------------+
| alterList              |
| alterPrompt            |
| alters                 |
| answer                 |
| answerList             |
| ar_internal_metadata   |
| expression             |
| graphs                 |
| interview              |
| interviewers           |
| legend                 |
| matchedAlters          |
| notes                  |
| otherSpecify           |
| question               |
| questionOption         |
| schema_migrations      |
| session                |
| study                  |
| tbl_migration          |
| user                   |
+------------------------+
```

Several of the fields in these tables are encrypted.

The encryptionKey is near the end of the file `egoweb/app/protected/config/main.php`

Being encrypted eliminates the ability to use some of SQL's features like grouping.




