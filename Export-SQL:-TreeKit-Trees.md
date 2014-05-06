```sql
WITH 
recent AS ( SELECT survey_id, array_agg(.3048*width::float order by orderonstreet) width, array_agg(.3048*coalesce(curb_offset)::float order by orderonstreet) curb_offset, array_agg(.3048*length::float order by orderonstreet) length, array_agg(.3048*dist::float order by orderonstreet) dist, array_agg(fastigiate order by orderonstreet) fastigiate, array_agg(position order by orderonstreet) tpos, array_agg(treenum order by orderonstreet) tnum, array_agg(status order by orderonstreet) status, array_agg(genus order by orderonstreet) genus, array_agg(species order by orderonstreet) species, array_agg(speciesconfirmed order by orderonstreet) speciesconfirmed, array_agg(circ order by orderonstreet) circ, array_agg(housenum order by orderonstreet) housenum, array_agg(street order by orderonstreet) street 
	FROM trees_live 
	GROUP BY survey_id ORDER BY survey_id ), 
aggs AS ( SELECT s.blockface_id, s.direction, CASE WHEN s.side = 'right' THEN false ELSE true END as left_side, s.cartodb_id, b.the_geom, r.survey_id, width, length, curb_offset, dist, fastigiate, tpos, tnum, housenum, status, genus, species, speciesconfirmed, circ, street
	FROM recent r, blockface_survey_live s, blockface_live b 
	WHERE r.survey_id = s.survey_id AND b.blockface_id = s.blockface_id ), 
layed AS ( SELECT cartodb_id, blockface_id, survey_id, layoutBoxes( ST_Transform( st_geometryn(CASE WHEN direction < 0 THEN ST_Reverse(the_geom) else the_geom END,1), _ST_BestSRID(the_geom::geometry) ), left_side, dist, length, width, curb_offset ) as tbeds, fastigiate, tnum, tpos, status, genus, species, speciesconfirmed, circ, housenum, street
	FROM aggs ) 
SELECT 
	survey_id,
	ST_Transform(ST_Centroid(unnest(tbeds)),4326) as the_geom,
	blockface_id AS blockid,
	unnest(status) AS status,
	unnest(genus) AS genus,
	unnest(species) AS species,
	unnest(fastigiate)::int AS fastigiate,
	unnest(speciesconfirmed) AS speciescon,
	round(unnest(circ)/pi()::numeric, 2) AS dbh, 
    unnest(housenum) AS addressnum,
    unnest(street) AS streetname,
    unnest(tnum) AS treenum, 
    unnest(tpos) AS treepos
FROM layed y
```