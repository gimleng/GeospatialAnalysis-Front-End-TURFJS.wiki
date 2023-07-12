**Tutorial**: How to Setup PostgreSQL and create PostGIS database to store shape file

1. open pgAdmin and waiting to start program completely<br>
![pgAdmin program](https://drive.google.com/uc?id=14_y9GFzzVBMmOx_2fqK_KeJLB6WIzCfD)

2. enter your master password to connect to the server, click ok<br>
![master password](https://drive.google.com/uc?id=1k6B6GgUFTmQfEmycsWFFhHI9vGjorBTQ)

3. click at the server in the navigation menu, enter your password to connect to the PostgreSQL server, click ok<br>
![Server menu](https://drive.google.com/uc?id=1_ObMWsuw7WoWVf_Wp5_GiSbi4tJmY6gZ)

4. Right click at PostgreSQL :point_right: Create :point_right: Database... <br>
![Create Database](https://drive.google.com/uc?id=1c0n0GIR859u7LhvNU2VMIVnTrJmsDT8a)

5. Enter the Database name, click Save  <br>
![Database name](https://drive.google.com/uc?id=1iwCTzTZVvKmMnczSmVk8Qoy4XwNWc0WO)

6. Right click at the database that just create, click CREATE script <br>
![Create script](https://drive.google.com/uc?id=1e7x70PJ67AYPB6YQhCbsLVjSZpsunxOP)

7. In the query box put <br>
```
CREATE EXTENSION postgis;
```
and press F5 to execute to enable PostGIS extention in this database
<br>
You can find out what version of PostGIS you used by 
```
SELECT PostGIS_Full_Version();
```
the result will show in Data output section
![output result](https://drive.google.com/uc?id=1i-jOW9bcj_cBXGQXX41XiqPWdHUH9C0h)

8. Done! the database is ready to use.