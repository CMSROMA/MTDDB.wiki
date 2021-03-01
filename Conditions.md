Conditions are data collected during activities done on a part. Conditions can be collected either during construction or while running. At the moment, construction conditions are supported.

In order to define conditions generated during an activity you must assign to each condition:
1. its name
2. its type

Each activity can provide more than one condition. For each activity generating one or more conditions, a table must be created in the DB. Such a table has at least three columns. The first two columns must be
1. ``RECORD_ID``
2. ``CONDITION_DATA_SET_ID``
both ``NOT NULL`` and of type ``NUMBER(38)``. The following columns have a name corresponding to the generated condition and its corresponding type. Column ``RECORD_ID`` is the table primary key (PK), while ``CONDITION_DATA_SET_ID`` is a foreign key (FK), linking the conditions to the corresponding Dataset id.

Condition tables are stored in tablespace ``CMS_MTD_PROCERNIT_DATA``. 

We create an index for the PK and one for the FK. Finally we grant reading access to everyone. 

## gen_create_condition_sql.pl
``gen_create_condition_sql.pl`` takes care of generating the SQL commands needed to create a condition table. The SQL statements are printed on screen. The user can then redirect the output to a file and execute it as an SQL procedure. The script uses a template in ``btl_conditions_template.sql``.

## Adding conditions to parts
In order for a part to be associated to a condition the following steps must be followed.

1. A row must be inserted in ``CMS_MTD_CORE_COND.KINDS_OF_CONDITIONS`` with, at least, the following columns:
   - ``NAME``: the condition given name. Such a name must be agreed with people providing the data and must reflect its nature.
   - ``EXTENSION_TABLE_NAME``: the name of the table aimed at storing actual data (the one defined above).
   - ``COMMENT_DESCRIPTION``: an optional long description of the condition