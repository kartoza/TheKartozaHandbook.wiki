# Introduction
This section details the procedure for publishing layers in GeoServer, QGIS Server, and Mapproxy and adding a working example to the gallery page.
This section assumes users are already familiar with publishing layers in the PostgreSQL database.

## Publishing Workflows

Users can publish layers either using GeoServer or QGIS Server. Once the layers are published the map services can be deployed. All files need to be uploaded through `filebrowser`.

Currently `filebrowser` has the following folders:

![image](https://user-images.githubusercontent.com/2510900/236007991-72f509d9-b16f-4898-b5dd-99ae54cb606d.png)

1. `geoserver_user_data` - This is the folder which is used to store all raster data, images and sld styles.
2. `qgis_user_data` - This is used to store all QGIS projects and related data. In the future QGIS projects are encouraged to be stored in a `PostgreSQL` database.


### Publishing Layers in GeoServer
1. log in to `filebrowser` https://maps.kartoza.com/files
2. Upload the files into the folder `geoserver_user_data`.
3. Navigate to the GeoServer instance https://maps2.kartoza.com/geoserver/web/?0
4. Navigate to the store and select the appropriate type i.e. Geotiff.
 ![image](https://user-images.githubusercontent.com/2510900/236010278-6c204c5a-fc04-4860-a682-20af8852d124.png)

5. Publish the layer and it will be accessible depending on permissions.

### Publishing QGIS Projects
*TODO* Populate

### Caching Layers with mapproxy

*TODO* Populate

### Publishing Map Gallery maps

*TODO* Populate


