```sql
WITH 
recent AS ( SELECT survey_id, array_agg(.3048*width::float order by orderonstreet) width, array_agg(.3048*coalesce(curb_offset)::float order by orderonstreet) curb_offset, array_agg(.3048*length::float order by orderonstreet) length, array_agg(.3048*dist::float order by orderonstreet) dist, array_agg(position order by orderonstreet) tpos, array_agg(treenum order by orderonstreet) tnum, array_agg(housenum order by orderonstreet) housenum, array_agg(street order by orderonstreet) street 
	FROM trees_live 
	GROUP BY survey_id ORDER BY survey_id ), 
aggs AS ( SELECT s.blockface_id, s.direction, CASE WHEN s.side = 'right' THEN false ELSE true END as left_side, s.cartodb_id, b.the_geom, r.survey_id, width, length, curb_offset, dist, tpos, tnum, housenum, r.street
	FROM recent r, blockface_survey_live s, blockface_live b 
	WHERE r.survey_id = s.survey_id AND b.blockface_id = s.blockface_id ), 
layed AS ( SELECT cartodb_id, blockface_id, width, length, survey_id, layoutBoxes( ST_Transform( st_geometryn(CASE WHEN direction < 0 THEN ST_Reverse(the_geom) else the_geom END,1), _ST_BestSRID(the_geom::geometry) ), left_side, dist, length, width, curb_offset ) as tbeds, tnum, tpos, housenum, street FROM aggs ) 
SELECT 
	survey_id,
	ST_Transform(unnest(tbeds),4326) as the_geom,
	blockface_id AS blockid,
	unnest(length) AS bedlength,
	unnest(width) AS bedwidth,
	unnest(housenum) AS addressnum,
	unnest(street) AS StreetName,
	unnest(tnum) AS treenum, 
	unnest(tpos) AS treepos
FROM layed y
```

