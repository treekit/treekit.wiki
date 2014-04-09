* [Table: blockface](DB-Schema#table-blockface)
* [Table: survey_areas](DB-Schema#table-survey_areas)
* [Table: blockface_survey](DB-Schema#table-blockface_survey)
* [Table: trees](DB-Schema#table-trees)
* [Table: blockface_notes](DB-Schema#table-blockface_notes)
* [Table: flagged_survey](DB-Schema#table-flagged_survey)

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

### Table: survey_areas

| column | type |
|--------------|-----------|
| area_prefix | TEXT |
| the_geom | POINT |
| zoom | INT |

##### SQL

```sql
CREATE TABLE survey_areas (area_prefix TEXT, zoom INTEGER)
```

* the_geom and created_at are CartoDB defaults added by the system to any new table

### Table: blockface_survey

| column | type |
|--------------|-----------|
| survey_id | UUID |
| blockface_id | foreign key |
| who | TEXT |
| hastrees | BOOLEAN |
| direction | INT |
| side | TEXT |
| date_collected | DATE |

 * currently we are thinking direction will be 1 for starting at first node in linestring, -1 for walks that start at the last node in the linestring

##### SQL

```sql
CREATE TABLE blockface_survey_live (survey_id SERIAL UNIQUE, blockface_id INTEGER, who TEXT, hastrees INT, direction INT, side TEXT, date_collected DATE)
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
| street | TEXT |
| fastigiate | BOOLEAN |
| status | TEXT |
| treenum | INT |
| genus | TEXT |
| species | TEXT |
| speciesconfirmed | INT |
| end_d | NUMERIC |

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


### Table: flagged_survey

| column | type |
|--------------|-----------|
| survey_id | foreign key |
| notes | TEXT |
| flagged | BOOLEAN |

##### SQL

```sql
CREATE TABLE flagged_survey_live (survey_id INT, notes TEXT, flagged BOOLEAN)
```
