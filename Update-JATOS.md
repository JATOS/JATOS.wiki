We'll periodically update JATOS with new features and bug fixes. We recommend you try to stay up to date with the latest release!

Updating jatos is really simple. We'll describe here how to do the update on the <b>local</b> installation. Updating the server installation is equivalent, but make sure that you know what you're doing. Especially if you have paired JATOS with a MySQL database. 

There are multiple ways to update your local JATOS installation:
 
If you don't care about the data stored in your JATOS, you can just install the new version and delete the old one.

However, if you do want to keep your data (i.e. studies and results) you'll have to move them to the new JATOS. There are two ways to do this:

1. You could just export all your studies and import them into the new JATOS. The disadvantage of this is that all your results will be lost. Although if you don't care for the results (which is often the case for local installations) this is easy and fine.

1. The second solution involves the file system.
  * Stop JATOS (on Unix systems, type `$ ./loader.sh stop` on the terminal. On Windows MS, close your command window)
  * Go to the JATOS folder of your old installation and copy the your assets root folder (by default it's named `study_assets_root`) and the folder `database` to the new one.
  * Start the new JATOS.
  * If you changed the `conf/production.conf` file in your old JATOS installation (for example to set a custom location for your `study_assets_root` folder) you'll have to do this again in the new JATOS version. We recommend re-editing the new version of the file, rather than just overwriting the new with the old version, in case anything in the `production.conf` file has changed.   


