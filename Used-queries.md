`{
Prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>
Prefix ogc: <http://www.opengis.net/ont/geosparql#>
Prefix geom: <http://geovocab.org/geometry#>
Prefix coord: <http://www.w3.org/2003/01/geo/wgs84_pos#>
Prefix lgdo: <http://linkedgeodata.org/ontology/>
Prefix lgdm: <http://linkedgeodata.org/meta/>
Prefix lgda: <http://linkedgeodata.org/ontology/addr%3A>
Prefix bif: <bif:>

Select ?street ?hsn ?l ?lat ?lon ?g
From <http://linkedgeodata.org> {
	  {?s a lgdo:%(cat1) .}
	  union
	  {?s a lgdo:%(cat2) .}
	  ?s
		a lgdm:Node ;
		lgda:street ?street ;
		lgda:housenumber ?hsn ;
		rdfs:label ?l ;
		coord:lat ?lat ;
		coord:long ?lon ;
		geom:geometry [
		  ogc:asWKT ?g
		] .
	Filter(bif:st_intersects (?g, bif:st_point (%(lon), %(lat)), %(radius))) .
}



Prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>
Prefix ogc: <http://www.opengis.net/ont/geosparql#>
Prefix geom: <http://geovocab.org/geometry#>
Prefix coord: <http://www.w3.org/2003/01/geo/wgs84_pos#>
Prefix lgdo: <http://linkedgeodata.org/ontology/>
Prefix lgdm: <http://linkedgeodata.org/meta/>
Prefix lgda: <http://linkedgeodata.org/ontology/addr%3A>


Select ?street2 ?hsn2 ?l2 ?lat2 ?lon2 ?geo2
From <http://linkedgeodata.org> {
	{?s a lgdo:%(scat1) .}
	union
	{?s a lgdo:%(scat2) .}
	?s
	  a lgdm:Node ;
	  coord:lat ?lat ;
	  coord:long ?lon ;
	  geom:geometry [
		ogc:asWKT ?geo1
	  ] .

	{?x a lgdo:%(cat1) .}
	union
	{?x a lgdo:%(cat2) .}
	?x
	  a lgdm:Node ;
	  lgda:street ?street2 ;
	  lgda:housenumber ?hsn2 ;
	  rdfs:label ?l2 ;
	  coord:lat ?lat2 ;
	  coord:long ?lon2 ;
	  geom:geometry [
		ogc:asWKT ?geo2
	  ] .

  Filter (
	bif:st_intersects (?geo1, bif:st_point (%(lon), %(lat)), %(radius)) &&
	bif:st_intersects (?geo1, ?geo2, 1)
  ) .
}
LIMIT 25
`