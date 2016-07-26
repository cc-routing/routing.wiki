# OSM
## Data format
### General
#### Ways
Parallel ways may exist
* key:highway - not all ways are usable, not all highways are usable
* key:oneway - can be yes/no, 1/0
* key:maxspeed - not always present
    * Also maxspeed:forward|backward exist
    * Depends on the area (inside/outside of the city, state laws)

##### Inside a city
* http://wiki.openstreetmap.org/wiki/OSM_tags_for_routing#Is_inside.2Foutside
* Is_in=*
* place=*
* Inside an area with boundary=administration, admin_level=8+
* Inside an area with landuse=*, when a place=* node exists
* Nearest place=* is distant less than default of *

##### Speed
*  [https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/car.lua ](https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/car.lua )

#### Nodes
Only crossroads and attribute change nodes are important, in the future points of interest

#### Relations
http://wiki.openstreetmap.org/wiki/Relation
* key:restriction - defines turn restrictions
    * http://wiki.openstreetmap.org/wiki/Relation:restriction 
* key:boundary - defines administrative boundaries
    * http://wiki.openstreetmap.org/wiki/Relation:boundary 

#### Turn restrictions
* http://wiki.openstreetmap.org/wiki/Relation:restriction
* https://www.mapbox.com/blog/turn-restrictions/
* http://map.comlu.com/ visualizer

##### Description
* From (way), To (way), Via (way or node), type (vehicle), restriction (concrete restriction)
* Simplified
    * no_* => no way from From to To
    * only_* => no other way than from From to To

##### Analysis
* Arc-Based
    * If only where necessary (not considering oneways)
    * +9% nodes (more like +200%) FIXME!
    * +6% edges (more like +200%) FIXME!
    * A lot of effort
        * Determine pattern
        * Split nodes
        * Multiply edges
            * Duplicate geometry issue
* Table
    * +1 reference per node
    * If null then nothing
    * Else check path with the table
* Crossroad table
    * Tables for all crossroads
    * +1 reference per node
    * Not null
    * Check path with the table

##### Optimization
Ignore turn restrictions forbidding path to one-ways (ending in the point of restriction) - covered by default

### Areas
* Connects certain ways using an area (walking mostly)
* https://wiki.openstreetmap.org/wiki/Area 

### Barriers
* https://wiki.openstreetmap.org/wiki/Key:barrier 

## XML
## PBF
## Common Issues
### Nearest Neighbour Problem
#### Description
* For a given point and geometries find the closest geometry to the point
* In other words, find the closest edge to the “clicked” coordinates.
#### Solutions
##### Compare, sort and limit
* Sort all the geometries by distance and select first N
* `SELECT *`
`FROM edges e`
`ORDER BY e.geom <-> point`
`LIMIT 1`

##### Limit area, compare, sort and limit
* In addition to the previous, first select only geometries in a certain distance from point
* Adds an issue of how to determine the actual distance
* Possible solution: gradually increase the distance until a fitting geometry is found (find an optimum start and a multiplier constant)
* `SELECT *`
`FROM edges e`
`WHERE ST_DWithin(point, e.geom, DIST_CONSTANT)`
`ORDER BY e.geom <-> point`
`LIMIT 1`

#### Resources
* http://www.bostongis.com/PrinterFriendly.aspx?content_name=postgis_nearest_neighbor 

## Process
1. Filter nodes (-> valid nodes)
2. Enhance nodes (-> additional node data)
3. Filter edges (-> valid edges)
4. Enhance edges (-> additional edge data)
5. Filter ways (-> way map)
6. Add coordinates (-> ways with coordinates)
7. Map and export coordinates (-> edges with coordinates)

### Turn restrictions
#### U-turns
* Determine u-turn, when there are two separate ways in the OSM, yet they are considered as one road

## Tools
### Parsing
#### Osmosis
* OSM data parsing tool, reads from various sources (xml, pbf, …), writes to various destinations.
* https://github.com/openstreetmap/osmosis 
* http://wiki.openstreetmap.org/wiki/Osmosis/Tuning 
* http://wiki.openstreetmap.org/wiki/Setting_up_a_local_copy_of_the_OpenStreetMap_database,_kept_up_to_date_with_minutely_diffs 
* http://www.paulnorman.ca/blog/2011/11/loading-a-pgsnapshot-schema-with-a-planet-take-2/ 

#### Tunning
* Osmosis.bat - JAVACMD_OPTIONS comment
* Before running: set JAVACMD_OPTIONS=-server -Xmx4g
    * Without “”
    * Server should be somewhat more efficient
    * XmxNUM_OF_GBg
* Run osmosis with option --buffer

#### Commands
##### Reduce file
`osmosis --read-pbf %inputpbf% --buffer --log-progress --tf accept-relations type=boundary,restriction --tf accept-ways highway=* access=* --tf reject-ways highway=motorway,motorway_link access=no,private,agricultural,forestry,emergency,psv,delivery --tf reject-relations --used-node --write-pbf %outputpbf%`

#### Osmium
* http://wiki.openstreetmap.org/wiki/Osmium 
* C++ library for fast data parsing
* http://www.floledermann.com/blog/tech/filtering-and-conversion-osm-files-osmium/ 

#### OsmConvert
* http://wiki.openstreetmap.org/wiki/Osmconvert
* Supposedly simpler and faster, limited functionality

##### Commands
###### Analyze file
`osmconvert file.osm.pbf --out-statistics`

#### Osm2po
* http://osm2po.de/ 
* Is not open-source, just freeware
* Filters nodes and edges based on a thorough configuration file

#### Osm2pgsql
* http://www.geofabrik.de/media/2012-09-08-osm2pgsql-performance.pdf
* Mostly for tile generating
* http://learnosm.org/en/osm-data/osm2pgsql/ 

### Analysis
#### Tags analysis
* http://overpass-turbo.eu/ 

## Resources
### Area extraction
* http://extract.bbbike.org/ 

### Configuration data
* https://github.com/Project-OSRM/osrm-backend/blob/develop/profiles/car.lua 