#### NOTES

- Single quotes -->'<-- in text need to be doubled so the text can be wrapped in single quotes.
 - "Mary's Avenue" would become, 'Mary''s Avenue'

### Create new BlockFaceSurvey

##### Pattern

```sql
SELECT OTK_NewBlockfaceSurvey(
    blockface_id, 
    who, 
    hastrees, 
    direction, 
    side,
    date_collected);
```

##### Example

```sql
SELECT OTK_NewBlockfaceSurvey( 136, 'Aaron'::text, TRUE, -1, 'left', '2013-07-26T17:41:24.781Z'::timestamp);
```

### Create new Tree

##### Pattern

```sql
SELECT OTK_NewTree(
    survey_id, 
    circ, 
    dist, 
    fastigiate, 
    genus, 
    housenum, 
    length, 
    orderonstreet, 
    position, 
    species, 
    speciesconfirmed, 
    status, 
    street, 
    treenum, 
    width);
```

##### Examples

```sql
SELECT OTK_NewTree( 1, 20, 50.3, true, 'ACER - MAPLE', '123', 6, 1, 'front', 'GINNALA', 1, 'alive', 'Test St.', 1, 3);
SELECT OTK_NewTree( 1, 22, 40, false, 'TSUGA - HEMLOCK', '145', 2, 1, 'front', 'CANADENSIS', 1, 'dead', 'Test St', 1, 2);
```

##### Variation

You can also send the OTK_NewTree function a 16th variable, ```end_d NUMERIC``` if you want to write and end distance for the block

### Create new Notes

##### Pattern

```sql
SELECT OTK_NewNotes(
    survey_id, 
    quitreason);
```

##### Example

```sql
SELECT OTK_NewNotes( 1 ,'ran out of time');
```

## A single, multi-tree, insert

```
WITH new_survey_id AS (
      SELECT 
        OTK_NewBlockfaceSurvey( 136, 'Aaron', TRUE, -1, '2013-07-26T17:41:24.781Z'::timestamp
      ) as sid
)
SELECT 
  OTK_NewTree( sid, 20, 50.3, true, 'ACER - MAPLE', '123', 6, 1, 'front', 'GINNALA', 1, 'alive', 'Test St.', 1, 3) 
FROM new_survey_id
UNION ALL 
SELECT 
  OTK_NewTree( sid, 22, 40, false, 'TSUGA - HEMLOCK', '145', 2, 1, 'front', 'CANADENSIS', 1, 'dead', 'Test St', 1, 2) 
FROM new_survey_id
UNION ALL
SELECT 
  OTK_NewNotes( sid , 'ran out of time') 
FROM new_survey_id;
```

The above ensure that the survey_id returned from OTK_NewBlockfaceSurvey is the one used for all the trees and the notes that are inserted afterwards
