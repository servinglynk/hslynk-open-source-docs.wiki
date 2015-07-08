* From the Tableau Desktop - go to Server menu and choose the Open Workbook. This will list all the available work books that are published
![](https://raw.githubusercontent.com/servinglynk/OpenHMISDataWarehouse/master/doc/5.png?token=AKParIBeqT_4AoAFVWkcHNdDNLk1C6XMks5VpX8gwA%3D%3D)

* Choose any Data source (it might prompt for the username and password to connect to the server). 

* Once you open the data source, Go to the Data source tab (left bottom corner of the screen where you can see all the entities that are available (client, bed inventory etc)
![](https://raw.githubusercontent.com/servinglynk/OpenHMISDataWarehouse/master/doc/6.png?token=AKParPlzm2be2avu0cEbUvgaIev3JSbZks5VpX9uwA%3D%3D)

* You can drag / drop / filter /join the entities for the reports. Here is a sample Client report (published on server now).
![](https://raw.githubusercontent.com/servinglynk/OpenHMISDataWarehouse/master/doc/4.png?token=AKParIub1m5GpiRz7KPX9Juy3urYhI8dks5VpX-wwA%3D%3D)

### Creating a new data source
* From Tableau Desktop, select MS SQL Server from the connect menu.
![](https://raw.githubusercontent.com/servinglynk/OpenHMISDataWarehouse/master/doc/8.png?token=AKParH6vbAKuJu98BrMed2olHvHr8btIks5VpeVXwA%3D%3D)
DB host name : datamart.cvvhlvb3ryja.us-west-2.rds.amazonaws.com
username : datamart
* From the "Data" Menu , choose New Data source
![](https://raw.githubusercontent.com/servinglynk/OpenHMISDataWarehouse/master/doc/10.png?token=AKParAInPn3EC_u9qRg-Effr6A2BbU8zks5VpeWlwA%3D%3D)
* In the Datasource screen, from the database drop down, choose the option **datamart** 
You should see list of entities available from the DB 
![](https://raw.githubusercontent.com/servinglynk/OpenHMISDataWarehouse/master/doc/9.png?token=AKParOWfhw9Y9dRdGSc5DUkqw7Lj3m2vks5VpeXBwA%3D%3D)