### Table: blockface

| column | type |
|--------------|-----------|
| blockface_id | UUID |
| the_geom | LINESTRING |
| created_at | DATE |

##### SQL

```sql
CREATE TABLE blockface_live (blockface_id SERIAL UNIQUE)
```

* the_geom and created_at are CartoDB defaults added by the system to any new table

### Table: blockface_survey

| column | type |
|--------------|-----------|
| survey_id | UUID |
| blockface_id | foreign key |
| who | TEXT |
| hastrees | INT |
| direction | INT |
| date_collected | DATE |

 * currently we are thinking direction will be 1 for starting at first node in linestring, -1 for walks that start at the last node in the linestring

##### SQL

```sql
CREATE TABLE blockface_survey_live (survey_id SERIAL UNIQUE, blockface_id INTEGER, who TEXT, hastrees INT, direction INT, date_collected DATE)
```

### Table: trees

| column | type |
|--------------|-----------|
| survey_id | foreign key |
| housenum | TEXT |
| orderonstreet | INT |
| dist | NUMERIC |
| length | NUMERIC |
| circ | NUMERIC |
| width | NUMERIC |
| position | TEXT |
| fastigate | INT |
| status | TEXT |
| treenum | INT |
| genus | TEXT |
| species | TEXT |
| speciesconfirmed | INT |
| end_d | NUMERIC |

* fastigate is boolean 0/1/null

* speciesconfirmed is 0/1/2/null so not boolean


##### SQL

```sql
CREATE TABLE trees_live (survey_id INTEGER, housenum TEXT, orderonstreet INT, dist NUMERIC, length NUMERIC, circ NUMERIC, width NUMERIC, position TEXT, fastigate INT, status TEXT, treenum INT, genus TEXT, species TEXT, speciesconfirmed INT, end_d NUMERIC)
```

### Table: blockface_notes

| column | type |
|--------------|-----------|
| survey_id | foreign key |
| notes | TEXT |
| date_collected | DATE |

##### SQL

```sql
CREATE TABLE blockface_notes_live (survey_id INT, notes TEXT, date_collected DATE)
```

## Old schema proposal

### Table: blockface

| column | type |
|--------------|-----------|
| blockface_id | UUID |
| who | TEXT |
| workshop | TEXT |
| the_geom | LINESTRING |
| onstreet | TEXT |
| hastrees | INT |
| side | TEXT |
| startx | NUMERIC |
| starty | NUMERIC |
| startxstreet | TEXT |
| endx | NUMERIC |
| endy | NUMERIC |
| endxstreet | TEXT |
| date_collected | DATE |

* blockface_id is currently INT I need to see if a real UUID would cause any problems for existing things

* LINESTRINGS are pending Liz's work

* hastrees is boolean 0/1