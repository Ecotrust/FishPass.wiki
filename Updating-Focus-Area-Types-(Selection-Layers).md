# Focus Areas
Focus Areas are the geo-data layers used for the spatial selection performed by the user in step 1 of the tool.
Note that in reality, focus areas are only the information in the database, and so this document will cover both updating options, the spatial data, and the visible data presented to the users.

# Options
If you wish to change what selection layer options are presented to the user, or if you wish to upload new data for selection, you will have to start by updating the [project's settings](https://github.com/Ecotrust/FishPass/blob/master/project_settings.py#L220) or override them in your server's local settings.

To update your options, you need to change 3 settings in particular:
* FOCUS_AREA_TYPES
* FOCUS_AREA_FIELD_ID_LOOKUP
* FOCUS_AREA_TYPE_NAME_LOOKUP

### FOCUS_AREA_TYPES
This is a simple python list of the names of the selection options.
### FOCUS_AREA_FIELD_ID_LOOKUP
This is a python dictionary mapping the items in your FOCUS_AREA_TYPES setting (as keys, the string before the colon) to the field ('attribute') in the shapefile you are importing that you will be using as a unique identifier (this string is the second item after the colon, or the 'value' for the dictionary entry). Note that the values for each feature in the shapefile MUST be unique within the shapefile, but does not have to be unique to features of other FOCUS_AREA_TYPES.
### FOCUS_AREA_TYPE_NAME_LOOKUP
This is another python dictionary, again using the FOCUS_AREA_TYPES as keys, but this time the values are the field name (or 'attribute') in the shapefile that can be used as a human-readable or friendly name. If no good human-readable fields exist, just use the same field you used in FOCUS_AREA_FIELD_ID_LOOKUP.

# Data
For importing new data, follow along in [README.md](https://github.com/Ecotrust/FishPass/blob/master/README.md#installation) for how to run `dj import_focus_areas ...`.
For preparing new data, please be sure of the following.
YOUR FILE MUST:
* be a zipped ESRI Shapefile
* have features that are Polygon or Multipolygon (not Line or Point)
* be projected in Web Mercator (EPSG:3857)
* have an attribute providing a unique ID for each feature
* be uploaded somewhere onto the server where you can access it while SSHed in. (scp or WinSCP are good tools to accomplish this)

Your file SHOULD:
* have an attribute with a human-readable name for each feature
* be complex enough to be accurate
   * If your shapefile is too complex (more than 15 MB zipped) the server may struggle to load it. 
   * If it's more than a few MB, it may not be served correctly from MapBox when zoomed out.
   * You Can create two versions of the file - one complex enough to be accurate and load that into the DB, and one that is simplified with the EXACT same attributes to be served by MapBox in the next step.

# Web Layer
Finally, you must upload your shapefile to be served as a Tileset by MapBox and tell the FISHPass tool where to find it.

