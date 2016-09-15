# Demapp

### Prerequisites

* Java 8
* Git
* Docker (If on mac then don't use the homebrew one 2016/09/13)

## Running the application

### Fetch data
Data isn't stored in this repo due to its size
Currently data can be fetched from the hub:
* [Westminster](https://hub.kainos.com/f/9c256?)
* [Population and postcodes](https://hub.kainos.com/f/9c2e6?)

Create a folder `docker-postgis/resources/data` if it doesn't exist and unzip them into it.

### Build the docker containers:

`docker-compose build`

### Running the docker containers:

`docker-compose up`

### Running the application: 

`cd map-demo && sbt run`

### Accessing Geoserver

[Geoserver](http://localhost:8080/geoserver/)
Username: admin
Password: geoserver

### Importing shape file into PostGIS:

Run:
```
shp2pgsql -s SRID <filepath> \
        | psql -d gis > /tmp/import1.log 2>/tmp/import1.err
```
### Setting up a datastore and workspace:
In order to use geoserver and postgis together you need to link them up.

1. Click 'workspaces'
2. Add new workspace
3. Fill out fields:
  - Name: 'demapp' 
  - Namespace: 'http://demapp.com:8080'
  - Tick default workspace
4. Click 'stores'
  - Add new store
5. Click 'PostGIS'
6. Fill out fields
  - Name: demapp
  - Host: postgis
  - Database: gis
  - User: docker
  - Password: docker

### Adding layer into Geoserver:
1. Go to layers
2. Add a new resource
3. Add layer from demapp:demapp
4. It should show any available layers here from PostGIS
5. Select publish on your new layer
6. Enter "EPSG:27700" into the declared SRS field
7. In bounding boxes click: Compute from data and Compute from native bounds
8. Save