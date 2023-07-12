**Tutorial**: How to upload and store ShapeFile in PostgreSQL on GeoServer

1. Set up Postgis extension for PostgresQL in Pgadmin <br>

2. Go to http://localhost:8080/geoserver/, signing in and follow up on the next step<br>

3. Entering the Workspaces menu on the left navigation bar and click Add new workspace<br>
![Create Workspace](https://drive.google.com/uc?id=1f370wE5qlF5lmH-Jz6dXem7k9_IzYnU0)
4. Fill in the field under the basic info tab and hit Save<br>
![New Workspace](https://drive.google.com/uc?id=10eS23_tS-YAbVGZ9ggvXEBSTSQEvo63B)

5. Click Add new Store in Stores menu<br>
![Add new store](https://drive.google.com/uc?id=1e4IUoz4Pw2MDhWwgXaM2wrRY26jytAjg)

6. Select PostGIS <br>
![PostGis select](https://drive.google.com/uc?id=1lb0xrqqttmD0tM4OMCNZ3THgAu8lPrGD)

7. Choose a workspace that we have already setup, and fill PostgreSQL information in Connection Parameter section<br>
![Setup PostgreSQL](https://drive.google.com/uc?id=1ksh2ra0oKjOTtrtbNw_YQn13PGEMXU1m)

8. The page will show layer page that have no layer inside<br>
![New Layer Page](https://drive.google.com/uc?id=1A6xQ4qX8hbuMaxIWYE_SdEMfiIxgNEc9)

9. Open PostGIS Shapefile Import/Export Manager and click View connection details... to connect to PostgreSQL<br>
![Connect to PostgreSQL](https://drive.google.com/uc?id=1zm6ZPov9SB_TzqmYea8YQGfKKKKG8Gpw)

10. Click add file, and go to the directory that contains a ShapeFile, then click open<br>
![Add file on PostGIS](https://drive.google.com/uc?id=1sjcZek1DGiDnisN8S3m4f3IIEI0jzY1t)

11. Click import, it should say "Shapefile Import Complete". It will show error if the program can't import Shapefile as utf-8, you can change it in<br> option menu.
![Import ShapeFile](https://drive.google.com/uc?id=1ddoXngWZU6Fs5DDj9rqyATjofJfMC9cG)

12. Verify that a shapefile has been saved in PostgreSQL by opening pgAdmin and take a look in the Table menu<br>
![Check import status in PgAdmin](https://drive.google.com/uc?id=12zTpY0A0BhHfAsRSdchTK5K0q236NiX_)

13. Returning to GeoServer, select Add a new layer from the Layers menu<br>
![Add new Layer](https://drive.google.com/uc?id=1301UgUP_rqGfDo5-nhZWj_ULvEt9eYNx)

14. Choose the layer that was just stoed in PostgreSQL, then click public<br>
![Public Layer](https://drive.google.com/uc?id=1he-FqgZkWSogg5RMJ9H0E8N7SVxmcZTg)

15. Scroll down and press compute from data and native bounds to framed layer area position<br>
![Compute bounding Box](https://drive.google.com/uc?id=1_A8F375iUkhIC6ANZ1UvwmXlASa8Z5hI)

16. Done!<br>
![Check result](https://drive.google.com/uc?id=1k3ARDtU7stv3ZEI6rE_wVAYb2d-hkIqu)

