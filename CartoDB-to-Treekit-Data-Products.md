Treekit Tree Beds

Live: https://treekit.cartodb.com/tables/treekit_treebeds/

```sql
WITH recent AS ( 
  SELECT 
    survey_id, 
    array_agg(.3048*width::float order by orderonstreet) width, 
    array_agg(.3048*length::float order by orderonstreet) length, 
    array_agg(.3048*dist::float order by orderonstreet) dist, 
    array_agg(orderonstreet order by orderonstreet) orderonstreet,
    array_agg(position order by orderonstreet) pos,
    array_agg(treenum order by orderonstreet) treenum,
    array_agg(housenum order by orderonstreet) housenum
  FROM trees_live 
  GROUP BY survey_id 
  ORDER BY survey_id 
), 
aggs AS ( 
  SELECT 
    s.blockface_id, 
    CASE WHEN s.direction = -1 THEN false ELSE true END left_side, 
    s.cartodb_id, 
    s.who, 
    to_char(s.date_collected, 'MM-DD-YYYY') as date,
    b.the_geom, 
    r.survey_id, 
    width, 
    length, 
    dist, 
    orderonstreet,
    pos as pos,
    treenum,
    housenum
  FROM 
    recent r, 
    blockface_survey_live s, 
    blockface_old b 
  WHERE 
    r.survey_id = s.survey_id AND 
    b.blockface_id = s.blockface_id 
), 
layed AS ( 
  SELECT 
    cartodb_id,
    who,
    date,
    width, 
    length, 
    dist, 
    survey_id, 
      layoutBoxes( 
        ST_Transform( 
          st_geometryn(the_geom,1), 
          _ST_BestSRID(the_geom::geometry) 
        ), 
        left_side, 
        dist, 
        length, 
        width 
      ) 
    as tbeds, 
    orderonstreet,
    treenum,
    pos,
    housenum
  FROM aggs 
) 
SELECT
  (SELECT count(*) FROM flagged_survey_live WHERE survey_id = y.survey_id AND flagged=True) as flagged,
  survey_id, 
  who, 
  date,
  unnest(width) width, 
  unnest(length) length, 
  unnest(dist) dist, 
  unnest(treenum) treenum,
  unnest(pos) position_,
  unnest(housenum),
  st_area(
    ST_Transform(
      unnest(tbeds),4326)::geography
  ) as area_sqmt,
  unnest(orderonstreet) as orderonstreet, 
  CDB_TransformToWebmercator(unnest(tbeds)) as the_geom_webmercator, 
  ST_Transform(unnest(tbeds),4326) as the_geom 
FROM layed y
```

Treekit Trees

Live: https://treekit.cartodb.com/tables/treekit_trees/

```sql
WITH recent AS ( 
  SELECT 
    survey_id, 
    array_agg(.3048*width::float order by orderonstreet) width, 
    array_agg(.3048*length::float order by orderonstreet) length, 
    array_agg(.3048*dist::float order by orderonstreet) dist, 
    array_agg(orderonstreet order by orderonstreet) orderonstreet,
    array_agg(position order by orderonstreet) pos,
    array_agg(treenum order by orderonstreet) treenum,
    array_agg(housenum order by orderonstreet) housenum,
    array_agg(fastigiate order by orderonstreet) fastigiate,
    array_agg(circ order by orderonstreet) circ,
    array_agg(status order by orderonstreet) status, 
    array_agg(genus order by orderonstreet) genus, 
    array_agg(species order by orderonstreet) species, 
    array_agg(speciesconfirmed order by orderonstreet) speciesconfirmed
  FROM trees_live 
  GROUP BY survey_id 
  ORDER BY survey_id 
), 
aggs AS ( 
  SELECT 
    s.blockface_id, 
    CASE WHEN s.direction = -1 THEN false ELSE true END left_side, 
    s.cartodb_id, 
    s.who, 
    to_char(s.date_collected, 'MM-DD-YYYY') as date,
    b.the_geom, 
    r.survey_id, 
    width, 
    length, 
    dist, 
    orderonstreet,
    pos as pos,
    treenum,
    housenum,
    fastigiate,
    circ, 
    status, genus, species, speciesconfirmed
  FROM 
    recent r, 
    blockface_survey_live s, 
    blockface_old b 
  WHERE 
    r.survey_id = s.survey_id AND 
    b.blockface_id = s.blockface_id 
), 
layed AS ( 
  SELECT 
    cartodb_id,
    who,
    date,
    width, 
    length, 
    dist, 
    survey_id, 
    layoutBoxes( 
        ST_Transform( 
          st_geometryn(the_geom,1), 
          _ST_BestSRID(the_geom::geometry) 
        ), 
        left_side, 
        dist, 
        length, 
        width 
      )
    as tpoints, 
    orderonstreet,
    treenum,
    pos,
    housenum,
    fastigiate,
    circ, 
    status, genus, species, speciesconfirmed
  FROM aggs 
) 
SELECT
  (SELECT count(*) FROM flagged_survey_live WHERE survey_id = y.survey_id AND flagged=True) as flagged,
  survey_id, 
  who, 
  date,
  unnest(treenum) treenum,
  unnest(pos) position_,
  unnest(housenum) housenum,
  unnest(orderonstreet) as orderonstreet,
  unnest(fastigiate) fastigiate,
  unnest(circ) circ,
  unnest(status) status, unnest(genus) genus, unnest(species) species, unnest(speciesconfirmed) speciesconfirmed,
 CDB_TransformToWebmercator(ST_Centroid(unnest(tpoints))) as the_geom_webmercator, 
  ST_Transform(ST_Centroid(unnest(tpoints)),4326) as the_geom 
FROM layed y
```

Treekit Survey Blocks

Live: https://treekit.cartodb.com/tables/treekit_survey_blocks/

```sql
SELECT 
  b.the_geom, 
  b.the_geom_webmercator, 
  b.blockface_id,
  s.survey_id,
  sum(treenum) numtrees,
  count(*) numbeds,
  sum(case when status = 'dead' then 1 else 0 end) dead,
  sum(case when status = 'stump' then 1 else 0 end) stump,
  sum(case when status = 'none' then 1 else 0 end) empty,
  sum(length + dist + end_d) as sumlength,
  st_length(b.the_geom::geography) * 3.28084 linelength,
  CASE WHEN st_length(b.the_geom::geography) * 3.28084 > sum(length) + sum(dist) + sum(end_d) THEN 'less' ELSE 'greater' END diffstatus
FROM 
    blockface_old b, 
    blockface_survey_live s,
    trees_live t
WHERE 
    t.survey_id = s.survey_id AND 
    b.blockface_id = s.blockface_id 
group by 
    s.survey_id, b.the_geom, b.the_geom_webmercator, b.blockface_id
ORDER BY b.blockface_id DESC, s.survey_id
```

BONUS All Surveys Map 

```sql
WITH recent AS ( 
  SELECT 
    survey_id, 
    array_agg(.3048*width::float order by orderonstreet) width, 
    array_agg(.3048*length::float order by orderonstreet) length, 
    array_agg(.3048*dist::float order by orderonstreet) dist, 
    array_agg(orderonstreet order by orderonstreet) orderonstreet,
    array_agg(position order by orderonstreet) pos,
    array_agg(treenum order by orderonstreet) tnum
  FROM trees_live 
  GROUP BY survey_id 
  ORDER BY survey_id 
), 
aggs AS ( 
  SELECT 
    s.blockface_id, 
    s.direction,
    CASE WHEN s.direction = -1 THEN false ELSE true END as left_side,
    s.cartodb_id, 
    s.who, 
    to_char(s.date_collected, 'MM-DD-YYYY') as date,
    b.the_geom, 
    r.survey_id, 
    width, 
    length, 
    dist, 
    orderonstreet,
    pos as position,
    tnum as treenum
  FROM 
    recent r, 
    blockface_survey_live s, 
    blockface_live b 
  WHERE 
    r.survey_id = s.survey_id AND 
    b.blockface_id = s.blockface_id 
), 
layed AS ( 
  SELECT 
    cartodb_id,
    who,
    date,
    width, 
    length, 
    dist, 
    survey_id, 
      layoutBoxes( 
        ST_Transform( 
           st_geometryn(CASE WHEN direction < 0 THEN ST_Reverse(the_geom) else the_geom END,1), 
          _ST_BestSRID(the_geom::geometry) 
        ), 
        left_side, 
        dist, 
        length, 
        width 
      ) 
    as tbeds, 
    orderonstreet,
    treenum,
    position
  FROM aggs 
) 
SELECT
  cartodb_id,
  (SELECT count(*) FROM flagged_survey_live WHERE survey_id = y.survey_id AND flagged=True) as flagged,
  survey_id, 
  who, 
  date,
  unnest(width) width, 
  unnest(length) length, 
  unnest(dist) dist, 
  unnest(treenum) treenum,
  unnest(position) position_,
  st_y(st_centroid(ST_Transform(unnest(tbeds),4326))) center_lat,
  st_x(st_centroid(ST_Transform(unnest(tbeds),4326))) center_lon,
  st_area(
    ST_Transform(
      unnest(tbeds),4326)::geography
  ) as area_sqmt,
  unnest(orderonstreet) as orderonstreet, 
  CDB_TransformToWebmercator(unnest(tbeds)) as the_geom_webmercator, 
  ST_Transform(unnest(tbeds),4326) as the_geom 
FROM layed y
```