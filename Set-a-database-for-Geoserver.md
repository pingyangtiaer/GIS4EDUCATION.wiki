First Step, install the database and import a shapefile

Import shapefile into PostgreSQL:
Good tutorial from here:http://suite.opengeo.org/docs/latest/dataadmin/pgGettingStarted/shp2pgsql.html

first install postgresql database (with client and posgis instaled)
also need to create a template-gis-db 
with the command:
createdb template_postgis
psql -d template_postgis -c "CREATE EXTENSION postgis;"
Then use the shp2pgsql tool to import
shp2pgsql -I -s 4269 C:\MyData\roads\roads.shp roads | psql -U postgres -d <DBNAME>
shp2pgsql -I -s 4269 /home/chrisphilip/Downloads/wfst/wfst_test.shp wfst | psql -U postgres -d gisdb
