# Introduction
This section details the procedure for publishing layers in GeoServer, QGIS Server, and Mapproxy and adding a working example to the gallery page.
This section assumes users are already familiar with publishing layers in the PostgreSQL database.

## Publishing Workflows

Users can publish layers either using GeoServer or QGIS Server. Once the layers are published the map services can be deployed. All files need to be uploaded through `filebrowser`.

Currently [filebrowser](https://maps.kartoza.com/files/login?redirect=%2Ffiles%2F) has the following folders:

![image](https://user-images.githubusercontent.com/2510900/236007991-72f509d9-b16f-4898-b5dd-99ae54cb606d.png)

1. `geoserver_user_data` - This is the folder which is used to store all raster data, images and sld styles.
2. `qgis_user_data` - This is used to store all QGIS projects and related data. In the future QGIS projects are encouraged to be stored in a `PostgreSQL` database.

**NOTE:** Additional folders can be created and users are encouraged to only manage files they upload, not existing files.


### Publishing Layers in GeoServer

1. log in to `filebrowser` https://maps.kartoza.com/files
2. Upload the files into the folder `geoserver_user_data`.
3. Navigate to the GeoServer instance https://maps2.kartoza.com/geoserver/web/?0
4. Navigate to the store and select the appropriate type i.e. Geotiff.
 ![image](https://user-images.githubusercontent.com/2510900/236010278-6c204c5a-fc04-4860-a682-20af8852d124.png)

5. Publish the layer and it will be accessible depending on permissions.

### Publishing QGIS Projects

1. In QGIS Desktop prepare your project. 
**Note:** The QGIS projects should exit the following features 
* QGIS projects should have relative links.
* Connection to the database should use PostgreSQL service names.
* The QGIS Server section should be activated so that QGIS Server can read the project.
2. Navigate to the `filebrowser` URL and login.
3. Open the folder `qgis_user_data` and upload your data there. Currently, the folder has the following files
 ![image](https://user-images.githubusercontent.com/2510900/236395236-b2892440-0f9e-445b-99d9-cfcefb49c3fd.png)
4. Make sure all the files are uploaded properly and the project will be available from the URL: 
  https://maps.kartoza.com/qgis/ows/?map=folder_name/project_name.qgz


### Caching Layers with mapproxy

This section should be done by someone familiar with mapproxy configuration. This section is only done through interaction with the pods using the rancher interface or command line:

1. Get a list of pods that are available in the workspace by executing:
 ```
 kubectl get pods -n kartoza-maps
 ```
 This will show the running pods and their names
 ![image](https://user-images.githubusercontent.com/2510900/236397057-9c1f33ec-f3d9-4012-b0e2-3a926d59be83.png)
2. Execute into the mapproxy pod by executing:
 ```
 kubectl exec -it -n kartoza-maps mapproxy-658fb845d-qcjsx --bash
 ```
3. Install your favourite editor inside the image. Example nano or vim. Open the file `/multi_mapproxy/mapproxy.yaml` and adjust accordingly.
 The three sections that need to be added are listed below:

 Layer names:
 ```
 layers:
  # layer with minimal options
  - name: Pipeline_centreline
    title: Pipeline_centreline
    sources: [pipeline_centreline_cache]
 ```
 Caches:
 ```
 pipeline_centreline_cache:
    sources: [pipeline_centreline_wms]
    grids: [osm_grid]
    meta_size: [5, 5]
    meta_buffer: 100
    use_direct_from_level: 5
    concurrent_tile_creators: 4
    cache:
      type: mbtiles
      filename: ./cache_data/MapServerDemo/pipeline_centreline.mbtiles
 ```

 Sources:
 ```
 sources:
  
  pipeline_centreline_wms:
    type: wms
    wms_opts:
      version: '1.3.0'
      legendgraphic: true
    concurrent_requests: 4
    req:
      url: http://qgis:8080/ows/?map=map/demo.qgs
      layers: Pipeline_centreline
      transparent: true
    supported_formats: [png]
    supported_srs: ['EPSG:3857', 'CRS:84']
 ```

**Note** Mapproxy reloads the configurations on each save so make sure you save the file when all changes have been done otherwise it will end up with broken configurations


### Publishing Map Gallery maps
1. Get a list of pods that are available in the workspace by executing:
 ```
 kubectl get pods -n kartoza-maps
 ```
 This will show the running pods and their names
 ![image](https://user-images.githubusercontent.com/2510900/236397057-9c1f33ec-f3d9-4012-b0e2-3a926d59be83.png)
2. Execute into the nginx pod by running:
 ```
 kubectl exec -it -n kartoza-maps ngnix-7d874f8df9-vvxhw -- bash
 ```
3. Install your favourite text editor i.e. nano or Vim.
4. Open the file `/web/index.html` and add an entry i.e 
 ```
 <div class="row equal">
            <div class="col-sm-12 col-md-6">
                <div class="thumbnail">
                    <img src="/Folder/thumbnail.png" alt="Boosmansbos thumbnail">

                    <div class="caption">
                        <h3>Demo</h3>

                        <p>This is an example.
                        </p>

                        <p>
                            The digital elevation model was created by extracting
                            nodes from the national 1:50 000 contour lines and then using the QGIS
                            interpolation tool to create a DEM - which was subsequently converted to a
                            hillshade model.
                        </p>

                        <p><a href="/Folder/" class="btn btn-default btn-small" role="button">View</a></p>
                    </div>
                </div>
            </div>

 ```
5. Add the corresponding files to the folder i.e
 
![image](https://user-images.githubusercontent.com/2510900/236412517-6b6a1fb3-5768-4dae-8555-3ae1333191df.png)


