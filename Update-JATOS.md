We'll periodically update JATOS with new features and bug fixes. We recommend you stay up to date with the [latest release](https://github.com/JATOS/JATOS/releases).



-## Updating a JATOS local instance
+After updating, you can easily export / import your study from the old JATOS into the new JATOS installation. This will copy the files and subfolders in your study asset folder (HTML, JavaScript, CSS files) into the new one. 
 
-There are multiple ways to update your local JATOS instance:
+**What will be transferred:**
 
-### Without keeping your data 
+1. Files and subfolders in study assets folder
+1. All your study and components properties
+1. The **properties** of the first (Default) batch
 
-If you don't care about the data stored in your JATOS, you can just install the new version and delete the old one. 
+**What will be lost:**
 
-### Keeping your data
+1. **All result data will be lost**
+1. All workers in all batches (including Default batch)
+1. All batches other than the Default batch
 
-However, if you do want to keep your data (i.e. studies and results) you'll have to move them to the new JATOS. There are two ways to do this:
-
-A. You could just export all your studies and import them into the new JATOS. The disadvantage of this is that all your results will be lost. Although if you don't care for the results (which is often the case for local instances) this is easy and fine.
-
-B. This solution involves the file system.
-  1. Stop JATOS (on Unix systems, type `$ ./loader.sh stop` on the terminal. On Windows MS, close your command window)
-
-  1. Go to the JATOS folder of your old instance and copy your assets root folder and the contents of the folder `database` to the new one. (Note: Your study assets root folder is called `study_assets_root` by default, and is within your JATOS folder. You can find the location of your study assets root folder in the `production.conf` file, within the `conf` folder. The path to your study assets root folder is specified in the line beginning with `jatos.studyAssetsRootPath=`)
-
-  1. Start the new JATOS.
-
-  1. If you changed the `conf/production.conf` file in your old JATOS instance (for example to set a custom location for your `study_assets_root` folder) you'll have to do this again in the new JATOS version. We recommend re-editing the new version of the file, rather than just overwriting the new with the old version, in case anything in the `production.conf` file has changed.   
-
After updating, you can easily export / import your study from the old JATOS into the new JATOS installation. This will copy the files and subfolders in your study asset folder (HTML, JavaScript, CSS files) into the new one. 

**What will be transferred:**

1. Files and subfolders in study assets folder
1. All your study and components properties
1. The **properties** of the first (Default) batch

**What will be lost:**

1. **All result data will be lost**
1. All workers in all batches (including Default batch)
1. All batches other than the Default batch

To be absolutely safe you can install the new JATOS version and keep the old one untouched. This way you can switch back if something fails. Just remember that only one JATOS can run at the same time. Always end JATOS before starting another one. This works only if you have the default JATOS with the internal database.












