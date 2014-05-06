```sql
SELECT 
	b.the_geom, 
    s.survey_id::int AS survey_id,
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
	s.who, s.date_collected, s.survey_id, b.the_geom, b.the_geom_webmercator, b.blockface_id 
ORDER BY b.blockface_id DESC, s.survey_id
```