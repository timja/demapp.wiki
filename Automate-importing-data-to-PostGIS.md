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
* [Wards](https://hub.kainos.com/f/9c337?)

Create a folder `docker-postgis/resources/data` if it doesn't exist and unzip them into it.

### First time:
Run the `docker-geoserver/resources/file-cache/build.sh` script to cache the build dependencies locally.   
Note this depends on having `wget` installed. If on a mac then you can `brew install wget`.

### Build the docker containers:

`docker-compose build`

### Running the docker containers:

`docker-compose up`

### Running the application: 

`cd map-demo && sbt run`

### Accessing Geoserver

[Geoserver](http://localhost:8080/geoserver/)
* Username: admin
* Password: geoserver

### Importing shape file into PostGIS:

Run:
```
shp2pgsql -s SRID <filepath> \
        | psql -d gis > /tmp/import1.log 2>/tmp/import1.err
```

### Adding layer into Geoserver:
1. Go to layers
2. Add a new resource
3. Add layer from demapp:demapp
4. It should show any available layers here from PostGIS
5. Select publish on your new layer
6. Enter "EPSG:27700" into the declared SRS field
7. In bounding boxes click: Compute from data and Compute from native bounds
8. Save