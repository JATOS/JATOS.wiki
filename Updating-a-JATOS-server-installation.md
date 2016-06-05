Updating the server instance is equivalent to doing it [locally](Update-JATOS), but make sure that you know what you're doing; especially if you have paired JATOS with a MySQL database.

To be absolutely safe you can install the new JATOS version and keep the old one untouched. This way you can switch back if something fails. Just remember that only one JATOS can run at the same time.

Note: If you are using a MySQL database and to be on the safe side in case something goes wrong, make a backup of your MySQL database. Dump the database using `mysqldump -u yourUserName -p yourDatabaseName > yourDatabaseName.out`.

As when [updating of a local JATOS installation](Update-JATOS) you have two options: 1. Keep your studies but discard all your result data and batches. 2. Keep everything, including your studies and result data (might not always be possible).

## First option: quick and dirty (discarding result data)

You can just follow the [update instructions for the local installation](Update-JATOS#first-easy-way-discarding-your-result-data). If you use a mySQL database don't forget to [configure it with a clean and new one](Configure-the-connection-to-a-MySQL-Database) (not the one from your old JATOS). Do not use the new JATOS with the old MySQL database unless you choose to keep your data, as described below.

## Second option: keeping everything

This means that we have to configure the MySQL database or copy the H2 database files.

**However: Occasionally (on major version updates such as 1.X.X to 2.1.1) we will make big changes in JATOS, which will require some restructuring of the database. In these cases, the second way described here will not be possible. We will do our best to prevent these big changes and inform you explicitly in the release description.**

1. Stop the old JATOS using `./loader.sh stop` 
1. Copy the new JATOS version to your server, e.g. copy it into the same folder where your old JATOS is located. Don't yet remove the old JATOS instance. 
1. Unzip the new JATOS (`unzip jatos-x.x.x-beta.zip`)
1. From the old JATOS installation copy your assets root folder to the new JATOS installation (Note: By default your assets root folder is called `study_assets_root` and lays in the JATOS folder but you might have changed this. You can find the location and name in `conf/production.conf`. It is specified in the line beginning with `jatos.studyAssetsRootPath=`.).
1. If you are using the default H2 database: From your the folder of your old JATOS installation copy the folder `database` to the new JATOS installation.
1. Configure the new JATOS like the old one
    1. In `conf/production.conf` set the studyAssetsRootPath if you have a different assets root path.
    1. If you have a mySQL database: In `conf/production.conf` the database settings: Replace the placeholders `MyDatabase` with your database name and `myusername` and `mypassword` with your credentials.
    1. in `loader.sh`: The first two lines specify the IP address and port. Replace them with the correct one for your server.
1. That's it! Start the new JATOS using `./loader.sh start`
 