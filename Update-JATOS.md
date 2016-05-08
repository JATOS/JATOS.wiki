We'll periodically update JATOS with new features and bug fixes. We recommend you stay up to date with the [latest release](https://github.com/JATOS/JATOS/releases).


## Updating a JATOS local instance 
(The procedure is different if you want to [update JATOS on a server installation](https://github.com/JATOS/JATOS/wiki/Updating-a-JATOS-server-installation))


You can update your local JATOS instance in two main ways:
 
### First way: discarding your result data

If you don't care about data stored in JATOS:

1. Simply download and install the new version as if it were a new fresh download. 
1. Export / import any studies you wish to keep from the old JATOS installation into the new one. This will transfer the files and subfolders in your study's asset folder (HTML, JavaScript, CSS files). 
1. Delete the folder containing the old JATOS version. 

**What will be transferred:**

1. Files and subfolders in study's assets folder
1. All your study and components' properties
1. The **properties** of the first (Default) batch
 
**What will be lost:** 

1. **All result data will be lost**
1. All workers in all batches (including Default batch)
1. All batches other than the Default batch

### Second way: keeping your result data

If you do want to keep your data (i.e. studies and results) you'll have to move them to the new JATOS. 

1. Stop JATOS (on Unix systems, type `$ ./loader.sh stop` on the terminal. On Windows MS, close your command window)
1. Go to the JATOS folder of your old instance and copy your assets root folder and the contents of the folder `database` to the new one. (Note: Your study assets root folder is called `study_assets_root` by default, and is within your JATOS folder. You can find the location of your study assets root folder in the `production.conf` file, within the `conf` folder. The path to your study assets root folder is specified in the line beginning with `jatos.studyAssetsRootPath=`)
1. Start the new JATOS. 
1. If you had changed the `conf/production.conf` file in your old JATOS instance (for example to set a custom location for your `study_assets_root` folder) you'll have to do this again in the new JATOS version. We recommend re-editing the new version of the file, rather than just overwriting the new with the old version, in case anything in the `production.conf` file has changed.   


**What will be transferred:**

1. Files and subfolders in study assets folder
1. All your study and components properties
1. All batches, together with its workers, generated links and results

**However:**

**Occasionally (on version updates such as 1.X.X to 2.1.1) we will make big changes in JATOS, which will require some restructuring of the database. In these cases, the second option described above will not be possible. We will do our best to prevent these big changes, but it's always safest to use the same JATOS version throughout a whole experiment.**

To be absolutely safe you can install the new JATOS version and keep the old one untouched. This way you can switch back if something fails. Just remember that only one JATOS can run at the same time. Always end JATOS before starting another one. This works only if you have the default JATOS with the internal database.