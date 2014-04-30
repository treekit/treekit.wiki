```sql
SELECT 
	b.the_geom, 
	b.blockface_id::int AS blockid, 
	sum(treenum)::int AS numtrees,
	count(*) AS numbeds,
	sum(case when status = 'dead' then 1 else 0 end)::int AS dead,
	sum(case when status = 'stump' then 1 else 0 end)::int AS stump,
	sum(case when status = 'none' then 1 else 0 end)::int AS empty,
	st_length(b.the_geom::geography) * 3.28084 AS linelength,
	sum(length + dist + end_d) AS sumlength,
	CASE WHEN st_length(b.the_geom::geography) * 3.28084 > sum(length) + sum(dist) + sum(end_d) THEN 'less' ELSE 'greater' END diffstatus,
	s.who AS who,
	s.date_collected AS date
FROM 
	blockface_live b, 
	blockface_survey_live s, 
	trees_live t 
WHERE 
	t.survey_id = s.survey_id AND b.blockface_id = s.blockface_id 
GROUP BY 
	s.survey_id, b.the_geom, b.the_geom_webmercator, b.blockface_id 
ORDER BY b.blockface_id DESC, s.survey_id
```

## Against the SQL API 

http://treekit.cartodb.com/api/v2/sql?format=shp&q=SELECT%20%0A%09b.the_geom%2C%20%0A%09b.blockface_id%3A%3Aint%20AS%20blockid%2C%20%0A%09sum(treenum)%3A%3Aint%20AS%20numtrees%2C%0A%09count(*)%20AS%20numbeds%2C%0A%09sum(case%20when%20status%20%3D%20%27dead%27%20then%201%20else%200%20end)%3A%3Aint%20AS%20dead%2C%0A%09sum(case%20when%20status%20%3D%20%27stump%27%20then%201%20else%200%20end)%3A%3Aint%20AS%20stump%2C%0A%09sum(case%20when%20status%20%3D%20%27none%27%20then%201%20else%200%20end)%3A%3Aint%20AS%20empty%2C%0A%09st_length(b.the_geom%3A%3Ageography)%20*%203.28084%20AS%20linelength%2C%0A%09sum(length%20%2B%20dist%20%2B%20end_d)%20AS%20sumlength%2C%0A%09CASE%20WHEN%20st_length(b.the_geom%3A%3Ageography)%20*%203.28084%20%3E%20sum(length)%20%2B%20sum(dist)%20%2B%20sum(end_d)%20THEN%20%27less%27%20ELSE%20%27greater%27%20END%20diffstatus%2C%0A%09s.who%20AS%20who%2C%0A%09s.date_collected%20AS%20date%0AFROM%20%0A%09blockface_live%20b%2C%20%0A%09blockface_survey_live%20s%2C%20%0A%09trees_live%20t%20%0AWHERE%20%0A%09t.survey_id%20%3D%20s.survey_id%20AND%20b.blockface_id%20%3D%20s.blockface_id%20%0AGROUP%20BY%20%0A%09s.who%2C%20s.date_collected%2C%20s.survey_id%2C%20b.the_geom%2C%20b.the_geom_webmercator%2C%20b.blockface_id%20%0AORDER%20BY%20b.blockface_id%20DESC%2C%20s.survey_id