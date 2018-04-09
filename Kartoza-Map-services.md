# Introduction
Kartoza is one of the leading giants in the provision of GIS Services in Africa and the world. Most of our work is centred on spatial data and we thrive by outsourcing open source data from public institutions and private companies. We sometimes encounter challenges in sourcing this data on demand due to :
   *  Public servers crashing and no immediate backups for data services when we need it.
   *  Internet connectivity issues from the service providers.
   *  Data quality is sometimes poor and does not meet our standards.
The list above is not exhaustive but it's an indication of the challenges we encounter when outsourcing data.

## Plan of action
we decided that we need to source the datasets we need most and store them locally so that they can be availed to our clients and the public in the future. We have always had a map gallery service where we showcase our artistic skills when designing maps. We have recently elevated this to a service that will be serving vector and raster data in accordance with the OGC standards.

## Software Stack
### Database
we utilize PostgreSQL and PostGIS to store our vector data. PostgreSQL has the ability to store large datasets and can be indexed allowed for fast access. Many web maps we build can interact directly with the spatial database and can render data in various formats eg Geojson.
### GIS Servers
In the open source GIS world, they are a lot of GIS servers and we decided on using two of the most popular services QGIS and Geoserver.
#### QGIS Server
QGIS server capabilities and usage have grown exponentially over the past couple of years. QGIS server is easy to use and is tightly integrated with QGIS Desktop and publishing maps is seamless. One limitation of using QGIS Server is the lack of a caching mechanism for its services.

#### GeoServer
GeoServer provides OGC services and has also inbuilt caching which allows it to render large data sets.

### Caching
Because QGIS Server does not have an inbuilt caching mechanism we will use Mapproxy which is a popular caching software and it also allows us to generate XYZ tiles.

## Deploying the stack
The above-mentioned software stack has been deployed with the rancher. Rancher allows us to scale our services on demand and it is tightly integrated with docker.

## Data organisation

All QGIS web maps and raster data served by their respective projects are maintained in a btsync folder. If you want to publish a map on the maps.kartoza.com you need the read-write key for btsync.

### Vector data
All vector data will be stored in a PostGIS database which is accessible from maps.kartoza.com. The structure of the database is centred on the source. Each schema will represent the custodians of the data. For example, data that is has been sourced from [NGI](http://www.ngi.gov.za/) will be in the ngi schema.

Data that will are not certain of their origins will be maintained in the kartoza schema. The public schema should never be populated with any spatial data.

Example of schemas populated in the database.

* csir
* dwa
* geoscience
* kartoza
* ngi
* sanbi
* sg
* statssa

### Raster data
All raster data will be shared through btsync and in their particular project. For instance, public layers will be in the kartoza folder and Swellendam will be in it's own folder.

### Access to the database
Currently, Tim, Gavin and Admire have access to the database and read-write keys for Btsync.
So loading of data will be done by these people and all other developers will need to access services (WFS, WMS) etc.

## Mapping strategy
### QGIS Server vs GeoServer
These two software packages are the same in their offering because they are OGC compliant. Their functionalities can also be enhanced by extensions which are unique to each software. QGIS Server allows users to develop a plugin and use it whilst Geoserver has its own extensions.

#### QGIS Server
QGIS Server will be used as the primary choice for web map service in most instances. QGIS Server allows us to achieve better and sophisticated cartography without too much fiddling. GeoServer will only be used in situations where QGIS Server is limited and where performance is greater.

For large layers that do not change unless the data source has been updated, we will utilize Geoserver because it has inbuilt caching that is provided though Geowebcache.

The table below is not meant to be used for benchmarking speed between Geoserver and QGIS but merely to highlight why we might need to use one.

| QGIS Server  | Geoserver |
| ------------- | ------------- |
| Easy to deploy  | Not easy to deploy  |
| User-friendly GUI for symbolisation  | SLD / CSS for map symbolisation  |
| Plugins | Geoserver extensions
| No inbuilt caching | Inbuilt Caching
| No RestAPI  | RestAPI
| Limited service endpoints (eg topojson) | Multiple endpoints (KML,Geojson,TopoJson,Vector tiles)
| Slow on big rasters | Can accomodate gdal tiles 

Based on each individual project we should consider the above issues and other extras so that we can choose which service to use.

## Which data layers are available.

GeoServer is accessible from [Kartoza geoserver](http://maps.kartoza.com/geoserver/) and performing get capabilities should provide you with a list of all resources available: [Geoserver capabilities](http://maps.kartoza.com/geoserver/wms?service=wms&version=1.1.1&request=GetCapabilities)

QGIS Server is accessible from [Kartoza qgis server](http://maps.kartoza.com/web) and performing get capabilities on each project should provide you with the list of resources available.

All public layers are available from the kartoza project the following request [kartoza qgis capabilities](http://maps.kartoza.com/web?map=/web/kartoza/kartoza.qgs&service=WMS&request=GetCapabilities)

Sometimes available layers are not available in the project but are still available in the database we need a way to identify if the layer exists in the database.









 

