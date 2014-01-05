# Adding new edges to blockface_live

This describes the few steps that should be taken when updating the blockface_live table. We could streamline this a bit in the future, but for now it works.

### Step 1: Create a backup

Enter the blockface_live table. Click the ```options``` menu and select ```duplicate table```. Give the backup a new and identifiable name. E.g. blockface_backup

### Step 2: Import your new data

The best way to do this is to just import the data into a new table. For now, let's assume the new table is called ```new_blockface_data```

### Step 3: Insert new data into blockface_live

There are a few ways to do this depending on what your new data contains for information. I'll show you two ways. First, assuming new_blockface_data is _only_ geometries. Second, assuming new_blockface_data has geometries _and_ some external ID you want to keep track of. 

#### Only geometries

You are going to insert the new data into blockface_live using SQL. The SQL statement you need to run looks like this,

```sql
INSERT INTO blockface_live (the_geom, area_name) 
(SELECT the_geom, 'Some name for my new blockface data' FROM new_blockface_data) 
```

All we are doing is copying over the data and giving it a new name. You can replace _Some name for my new blockface data_ with whatever name you choose. Examples, ```highbridge```. This name will be included with the entire set of new data. 

#### Geometries and IDs

This is very similar to before, just now we want to include an ID that you have with your new_blockface_data. We turn it into a ```text``` here so that if any future datasets have non-numeric IDs we can support them. So, assuming the column in new_blockface_data with your IDs is street_id, the SQL is as follows,

```sql
INSERT INTO blockface_live (the_geom, external_id_if_any, area_name) 
(SELECT the_geom, street_id::text, 'Some name for my new blockface data' FROM new_blockface_data) 
```

### Step 4: Assigning new blockface_ids

Here we want to give each new geometry a blockface_id, but they need to be unique across all blockfaces and can not change in the future. We are going to simply copy the cartodb_id value, because this definition works. The SQL we are going to run is as follows,

```sql
UPDATE blockface_live SET blockface_id = cartodb_id WHERE blockface_id IS NULL
```

The filter, ```WHERE blockface_id IS NULL``` is very important or you may overwrite existing blockface_ids, this would be no good. 

### Emergency abort

If you have screwed something up, don't stress, we made a backup in Step 1. If this is the case, we are going to overwrite blockface_live in place. To do that, run this SQL (all at the same time!),

```sql
DELETE FROM blockface_live; INSERT INTO blockface_live 
(the_geom, area_name, blockface_id, external_id_if_any, shape_leng) 
(SELECT the_geom, area_name, blockface_id, external_id_if_any, shape_leng FROM blockface_backup)
```

### Remove a dataset

You can remove a dataset by deleting on the area_name value. For example, if you added a dataset called ```Springfield```, you could delete just this dataset by running

```sql
DELETE FROM blockface_live WHERE area_name = 'Springfield'
```

### Step 5: Remove the backup

If you're happy with everything, go ahead and get rid of the backup. You can also delete the ```new_blockface_data``` table when you are done.