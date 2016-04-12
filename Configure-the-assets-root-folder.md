All files belonging to a single study (including HTML, JavaScript and CSS files and images), called study assets, are stored within a folder, called study assets folder. Each study assets folder is a subfolder of the assets root folder. By default, this folder's path is `/path_to_my_JATOS/study_assets_root`.

The default path to the assets root folder is perfectly fine, but if you want you can change it, and it can be any path you like. The only constraint is that the user running JATOS should be allowed to read, write and execute all files in this folder. 

## How to change the assets root folder

1. In the JATOS folder open `conf/production.conf` in any text editor
1. Look for `JATOS' study assets root directory path`

    ```
    # JATOS' study assets root directory path
    # ~~~~~
    #jatos.studyAssetsRootPath="~/jatos_study_assets_root"
    ```

1. Uncomment the line that starts with `jatos.studyAssetsRootPath` (remove # in front)
1. Exchange `~/jatos_study_assets_root` with the full path to your assets root folder. Don't forget to keep the double quotes around your path.
1. Save the configuration file
1. Restart JATOS (Linux / MacOS X: with `./loader.sh restart`, MS Windows: close command window and double-click on `loader.bat`)