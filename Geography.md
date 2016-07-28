# Distance
## Haversine formula
* Calculates great-circle distance between two points (the shortest distance over the earth’s surface).
* JavaScript pseudocode:
```javascript
var R = 6371000; // metres
var φ1 = lat1.toRadians();
var φ2 = lat2.toRadians();
var Δφ = (lat2-lat1).toRadians();
var Δλ = (lon2-lon1).toRadians();
var a = Math.sin(Δφ/2) * Math.sin(Δφ/2) +
        Math.cos(φ1) * Math.cos(φ2) *
        Math.sin(Δλ/2) * Math.sin(Δλ/2);
var c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
var d = R * c;
```
# GPS
## GPS coordinates and a metric system
* http://gis.stackexchange.com/questions/8650/how-to-measure-the-accuracy-of-latitude-and-longitude/8674#8674 
* A single unit point is 111 km (0.1 is 11 km, 10 is 1111 km, etc.)

# References
* Haversine - http://www.movable-type.co.uk/scripts/latlong.html
