We'll periodically update JATOS with new features and bug fixes. We recommend you try to stay up to date with the latest release!

## Updating a JATOS local instance

There are multiple ways to update your local JATOS instance:

### Without keeping your data 

If you don't care about the data stored in your JATOS, you can just install the new version and delete the old one. 

### Keeping your data

However, if you do want to keep your data (i.e. studies and results) you'll have to move them to the new JATOS. There are two ways to do this:

A. You could just export all your studies and import them into the new JATOS. The disadvantage of this is that all your results will be lost. Although if you don't care for the results (which is often the case for local instances) this is easy and fine.

B. This solution involves the file system.
  1. Stop JATOS (on Unix systems, type `$ ./loader.sh stop` on the terminal. On Windows MS, close your command window)

  1. Go to the JATOS folder of your old instance and copy your assets root folder and the contents of the folder `database` to the new one. (Note: Your study assets root folder is called `study_assets_root` by default, and is within your JATOS folder. You can find the location of your study assets root folder in the `production.conf` file, within the `conf` folder. The path to your study assets root folder is specified in the line beginning with `jatos.studyAssetsRootPath=`)

  1. Start the new JATOS.

  1. If you changed the `conf/production.conf` file in your old JATOS instance (for example to set a custom location for your `study_assets_root` folder) you'll have to do this again in the new JATOS version. We recommend re-editing the new version of the file, rather than just overwriting the new with the old version, in case anything in the `production.conf` file has changed.   

## Updating a JATOS server instance 
Updating the server instance is equivalent to doing it locally, but make sure that you know what you're doing; especially if you have paired JATOS with a MySQL database.

1. Stop JATOS using `./loader.sh stop` 

1. Copy the latest jatos version to the folder on your server where you store JATOS. You could use scp, like this: `scp /Local/path/to/JATOS/jatos-x.x.x-beta.zip yourUsername@your.ip.address:.`

1. Log on to the server

1. (This step is only required if you paired JATOS with a MySQL database) To be on the save side make a backup of your MySQL database in case everything goes wrong. Dump the database using `mysqldump -u yourUserName -p yourDatabaseName > yourDatabaseName.out`

1. Unzip JATOS using: `unzip jatos-x.x.x-beta.zip`

1. if you have an H2 database, simply copy the contents of the folder `database` from the old JATOS instance to the new one. 

1. Navigate to the `conf` folder and edit the `production.conf` file: uncomment the lines that specify the database parameters and set your `studyAssetsRootPath` to the correct path. Also, and replace the placeholders `MyDatabase` with your database name and `myusername` and `mypassword` with your credentials. 

1. Go back to the JATOS home folder and edit the `loader.sh` file: The first two lines specify the IP address and port. Replace them with the correct information for your system.  

1. That's it! Now start JATOS with the `loader.sh` file (change its permissions beforehand if you need to) using: `./jatos-x.x.x-beta/loader.sh start`
