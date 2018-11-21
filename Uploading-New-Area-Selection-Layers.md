## Overview
The data for 'area' selection layers (step one of FISHPass) has to exist in two locations for the tool to function:
1. Served as a web map
1. Inside a spatial database on the tool's server

For the web map, we use MapBox to serve "Vector Tiles" - a light weight technology that offers the context of vector with the modularity and low overhead of raster tiles. MapBox offers this service for free so long as your files aren't too large and you don't query too much. For the purposes of this tool, we should be well within the quotas.

However, due to some functionality needs of the tool, including spatial filtering (only selecting PAD records that fall within given areas) the database also needs to know the definitions of these geometries. This guide will cover how to import/upload data into both of these tools, and how to make them coordinate.

## Requirements
* Shapefile
* Projection: WGS 84 Web Mercator (EPSG:3857)
* Simplified if possible (large, busy, or precise datasets may be too large to interpret or view at all zoom levels)
* A unique ID field/Attribute

## Review the Data
* Open the shapefile in your preferred GIS data viewer (ArcMap or QGIS most likely).
* Check that what you have is indeed an ESRI shapefile
   * If you have GeoJSON, KML/KMZ, WKT, or some other format then you will need to convert it, which is beyond the scope of this document
* Check that the projection is correct (EPSG:3857)
   * if not, save the shapefile with the correct projection
* Identify and write down the attribute that can be used as a unique ID
   * be sure to note which layer this attribute belongs to
   * CAPITALIZATION matters!
* For layers with lots of data, it may be best to delete any fields/Attributes/columns that aren't needed.
   * You NEED the Unique ID field
   * You may optionally select a "description" or a "name" type field
      * if you do not, the "ID" will be used for this purpose
* Be sure to know WHO TO GIVE CREDIT TO for making this data set.

## Prepare the Data
Once the data checkout out (the previous step), all you need to do now is:
* zip the shapefile together 
   * with a name you will recognize
   * in a location you can access
   * be sure to make a true zipfile (.zip), not a .tar, .gzip, .bz2, .rar, .war, or .7z
   * As a proper shapefile, it must contain files with the following extensions (at least):
      * .shp
      * .dbf
      * .shx

## Upload to MapBox
* Log in to MapBox. 
   * Ecotrust has created an account. Please reach out to us if you need access to this and do not have credentials. There is nothing stopping you from creating your own account, but further configurations to the code will need to be made to support this.
* Navigate to MapBox Studio -> Tilesets
   * [Tilesets Page](https://www.mapbox.com/studio/tilesets/)
* Click on "New Tileset" and use the pop-up box to upload your zipped shapefile

Once the file finishes uploading (this is done in the background) a new Tileset will appear on the screen with a similar name to what you just uploaded. You can click on these to get more information:
* Map ID
   * This is REQUIRED during the configuration step
* Size
   * This is good to watch to keep from going over the free-use quota (which is several gigs, so not a big concern)
   * This is also a good indicator as to whether you should consider simplifying the data further:
      * 15MB is roughly the upper limit of how much data a layer should contain to be usable
* Zoom extent
   * This tells you which zoom levels you will be able to see the data in the tool
      * For users to see data without zooming in, you will want the lower "z" number to be 7 or less.
* Layer details
   * you should see at least 1 field (the field used for Unique ID)

## Configuration
### Adding a new layer
* add new 'in_type' and matching 'id_field' and 'desc_field' in `fishpass/management/commands/import_focus_areas.py`
   * if you do not have a description field to use for `desc_field`, please use your ID field again.
* In `project_settings.py` update:
   * FOCUS_AREA_TYPES
      * must include a string representing the 'type' of layer you're loading (HUC X, County borders, etc...)
   * FOCUS_AREA_FIELD_ID_LOOKUP
      * Must pair your 'type' with the Unique ID field name discussed several times above
* In `fishpass/static/fishpass/js/map/layers.js`:
   * Add your layer to `app.mapbox.layers`:
```
'__LAYER_NAME__': {                          // Make this one up, use it below, too
   id: '__MAPBOX_ID__',                      // The ID value copied from the MapBox Tileset record
   id_field: '__UNIQUE_ID_FIELD__',          // The unique ID field we've been using all along
   name_field: '__LAYER_NAME_FIELD__',       // Either a separate data field used for the layer, or just 
                                                // __LAYER_NAME_FIELD__ over again
   name: '__A_NICE_NAME_FOR_YOUR_LAYER__',  // The name of the layer that users will see in the picker
   report_methods: ['filter'],
   map_layer_id: '__LAYER_NAME__'           // The same __LAYER_NAME__ from above
},
```
* Also in `fishpass/static/fishpass/js/map/layers.js` update:
   * app.map.layer - must include an ol4 definition of your new layer:
```
   __LAYER_NAME__: {                                   // same __LAYER_NAME__ as above
      layer: new ol.layer.VectorTile({
        name: '__A_NICE_NAME_FOR_YOUR_LAYER__',        // same __...NICE_NAME...___ as above
        title: '__A_NICE_NAME_FOR_YOUR_LAYER__',       // same __...NICE_NAME...___ as above
        unitType: '__LAYER_TYPE_FROM_SETTINGS.PY__',   // What you named your layer 'type' in 
                                                          // `project_settings.py`
        id: '__LAYER_NAME__',                          // set id equal to x in app.map.layer.x
        source: new ol.source.VectorTile({
          attributions: '__LAYER_ATTRIBUTIONS__',      // Who deserves credit for the data
          format: new ol.format.MVT({
            featureClass: ol.Feature
          }),
          url: 'https://api.mapbox.com/v4/' + app.mapbox.layers.__LAYER_NAME__.id + '/{z}/{x}/{y}.mvt?access_token=' + app.mapbox.key
        }),
        style: app.map.styles.FocusArea,
        visible: false,
        renderBuffer: 500
      }),
      selectAction: focusAreaSelectAction
    },
```

* in `fishpass/static/fishpass/js/map.js` update:
   * find "if (app.map.overlays) {"
      * add `app.map.overlays.getLayers().push(app.map.layer.__LAYER_NAME__.layer);
         * Once again, __LAYER_NAME__ is the same value as above

### Updating an existing layer
* If your ID or DESCRIPTION field names changed, update `fishpass/management/commands/import_focus_areas.py`:
   * update 'id_field' and 'desc_field' for your 'in_type'
* In `project_settings.py` update:
   * FOCUS_AREA_FIELD_ID_LOOKUP
      * Must pair your 'type' with the Unique ID field name discussed several times above
* In `fishpass/static/fishpass/js/map/layers.js`:
   * Update the relevant entry under `app.mapbox.layers`
      * id - make it reflect the new MapBox Tileset record ID
      * id_field - update this if it changed
      * name_field - update this if it changed

## Import Process
```
WARNING: At the time of this writing, this process will alter any already extant project records that rely on Focus Areas of the specified layer 'type'. This script could be re-written to keep this data (storing layer type name with a list of unit IDs for each impacted project, then re-setting them with the new records) but there is not time now.
```
* upload the zipped shapefile onto your server (scp is likely the best tool for this)
* ssh into your server
* activate your virtual environment
   * most likely `source /usr/local/apps/marineplanner-core/env/bin/activate`
* cd to your project directory, so that you are in the same directory as `manage.py`
   * this is most likely `cd /usr/local/apps/marineplanner-core/marineplanner`
   * if the alias `dj` was created during installation, you can skip:
      * activating your local environment
      * cd-ing to `manage.py`
      * typing `python manage.py` below, `dj` is shorthand for this.
* run:
```
python manage.py import_focus_areas __SHAPEFILE_WITH_ABSOLUTE_PATH__ __LAYER_TYPE__
```
__SHAPEFILE_WITH_ABSOLUTE_PATH__: the location to which you uploaded your zipped shapefile, shapefile name included
__LAYER_TYPE__: The type of the layer you specified for this in `project_settings.py` - FOCUS_AREA_TYPES