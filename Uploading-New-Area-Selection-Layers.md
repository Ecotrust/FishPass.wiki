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
   * You may optionally select a "description" or a "name" type field (this will not be used explicitly)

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

### Updating an existing layer

## Import Process