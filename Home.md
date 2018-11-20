- https://www.openstreetmap.org/

# OSM data model
- node, way, relation elements
- tags
- object versions
- changesets

- https://wiki.openstreetmap.org/wiki/
- https://taginfo.openstreetmap.org

# Editing
- street level and aerial imagery - [Mapillary](https://mapillary.com/app)
- iD
- [JOSM](https://josm.openstreetmap.de/)

# Extracting data
## Downloads

* https://planet.openstreetmap.org/
* https://download.geofabrik.de/australia-oceania.html
* http://download.openstreetmap.fr/extracts/

PBF files compress better than the XML files, so download these.

## Extracts
### Overpass
https://overpass-turbo.eu/

### osmium

https://osmcode.org/osmium-tool/manual.html

- osmium extract
- `osmium tags-filter in.osm.pbf w/highway=residential,service -o out.osm.pbf`
- `osmium tags-filter australia-latest.osm.pbf w/highway=cycleway w/cycleway -o cycle.osm.pbf`

# Processing
## ogr2ogr
- `ogr2ogr -f GeoJSON -select 'highway,maxspeed' -oo CONFIG_FILE=osmconf.ini out.geojson in.osm.pbf lines`
- http://svn.osgeo.org/gdal/trunk/gdal/data/osmconf.ini
- `> ogr2ogr -f GeoJSON -select 'highway,cycleway' -where "cycleway != 'no'" -oo CONFIG_FILE=osmconf.ini cycle.geojson cycle.osm.pbf lines`

```
attribute_name_laundering=yes

[lines]
attributes=highway,cycleway,bicycle,foot,cycleway_left,cycleway_right,cycleway_both,segregated
other_tags=no
```
## tippercanoe

- https://github.com/mapbox/tippecanoe
- Tippecanoe GeoJSON extension
- `-L layer:file.geojson`
- https://github.com/mapbox/mbview

# Making your map
- Mapbox Studio to design your style json https://www.mapbox.com/studio
- Mapbox GL JS https://www.mapbox.com/mapbox-gl-js/api/