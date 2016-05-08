Updating the server instance is equivalent to doing it locally, but make sure that you know what you're doing; especially if you have paired JATOS with a MySQL database.

To be absolutely safe you can install the new JATOS version and keep the old one untouched. This way you can switch back if something fails. Just remember that only one JATOS can run at the same time.

Like with the update of a [local JATOS installation](Update-JATOS) you have two possibilities: 1. Keep your studies but throw away all your result data and most batches. 1. Keep your studies and your result data (might not always be possible).

For the first possibility you can just follow the [update instructions for the local installation](Update-JATOS#first-easy-way-discarding-your-result-data).

1. Stop the old JATOS using `./loader.sh stop` 
1. Copy the new JATOS version to your server, e.g. copy it into the same folder where your old JATOS is located. Don't yet remove the old JATOS instance. 
1. Unzip the new JATOS (`unzip jatos-x.x.x-beta.zip`)
1. Configure the new JATOS like the old one
    1. In `conf/production.conf` set the studyAssetsRootPath if you have a different assets root path.
    1. In `conf/production.conf` the database settings: Replace the placeholders `MyDatabase` with your database name and `myusername` and `mypassword` with your credentials.
    1. in `loader.sh`: The first two lines specify the IP address and port. Replace them with the correct one for your server.
1. That's it! Start the new JATOS using `./loader.sh start`



-1. (This step is only required if you paired JATOS with a MySQL database) To be on the save side make a backup of your MySQL database in case everything goes wrong. Dump the database using `mysqldump -u yourUserName -p yourDatabaseName > yourDatabaseName.out`
-1. if you have an H2 database, simply copy the contents of the folder `database` from the old JATOS instance to the new one. 

 