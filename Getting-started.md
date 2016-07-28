# Prerequisites
* [JDK 1.7+](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [maven](https://maven.apache.org/download.cgi)
* [OSM data](http://extract.bbbike.org/)
* [PostgreSQL](https://www.postgresql.org/download/)
* [PostGIS](http://postgis.net/install/)
* [osmosis](http://wiki.openstreetmap.org/wiki/Osmosis)
* [SQLite](https://www.sqlite.org/download.html) 
* [SpatiaLite](http://www.gaia-gis.it/gaia-sins/)
* [SQL scripts](https://github.com/blahami2/routing-sql)
* [SQLite parser](https://github.com/blahami2/routing-parser)
* [Command line interface](https://github.com/blahami2/routing-cmd) or [web interface](https://github.com/blahami2/routing-web)

_For detailed installation tutorials, see [tutorials](https://github.com/blahami2/routing/wiki/Tutorials)_

# Process
## Map data
1. Download the map file [here](http://extract.bbbike.org/)
1. Install the PostgreSQL database with the PostGIS extension
1. Edit `runner.bat` script, change to actual data (line #6 to #14), edit for bash if necessary
1. Run `runner.bat` and await completion
1. In the `RoutingParser`, edit `postgresql.properties` and `spatialite.properties` as necessary
1. Run the `parse_to_sqlite.bat` script or its bash equivalent and await completion
1. The newly created sqlite file is now filled with the routing data