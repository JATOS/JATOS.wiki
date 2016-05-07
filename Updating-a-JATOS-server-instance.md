Updating the server instance is equivalent to doing it locally, but make sure that you know what you're doing; especially if you have paired JATOS with a MySQL database.

1. Stop JATOS using `./loader.sh stop` 
1. Copy the new JATOS version to your server. Don't yet remove the old JATOS instance. E.g. copy it into the folder where your old JATOS is located.
1. Log on to the server
1. Unzip JATOS (`unzip jatos-x.x.x-beta.zip`)
1. Configure JATOS
    1. In `conf/production.conf` set the studyAssetsRootPath if you have a different asset root path.

Navigate to the `conf` folder and edit the `production.conf` file: uncomment the lines that specify the database parameters and set your `studyAssetsRootPath` to the correct path. Also, and replace the placeholders `MyDatabase` with your database name and `myusername` and `mypassword` with your credentials. 

-1. (This step is only required if you paired JATOS with a MySQL database) To be on the save side make a backup of your MySQL database in case everything goes wrong. Dump the database using `mysqldump -u yourUserName -p yourDatabaseName > yourDatabaseName.out`


-
-1. if you have an H2 database, simply copy the contents of the folder `database` from the old JATOS instance to the new one. 
-
-1. Navigate to the `conf` folder and edit the `production.conf` file: uncomment the lines that specify the database parameters and set your `studyAssetsRootPath` to the correct path. Also, and replace the placeholders `MyDatabase` with your database name and `myusername` and `mypassword` with your credentials. 
-
-1. Go back to the JATOS home folder and edit the `loader.sh` file: The first two lines specify the IP address and port. Replace them with the correct information for your system.  
-
-1. That's it! Now start JATOS with the `loader.sh` file (change its permissions beforehand if you need to) using: `./jatos-x.x.x-beta/loader.sh start`
+To be absolutely safe you can install the new JATOS version and keep the old one untouched. This way you can switch back if something fails. Just remember that only one JATOS can run at the same time. Always end JATOS before starting another one. This works only if you have the default JATOS with the internal database.
 