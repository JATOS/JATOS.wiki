JATOS stores all study files (including HTML, JavaScript and CSS files and images) in the same 'studies' folder, which is created when you import or create your first study. By default, this folder is `/path_to_JATOS/studies`. Each study you create or import will get its own subfolder there. 

The default path  to the studies folder is perfectly fine, but if you want you can change it, and it can be any path you like. The only constraint is that the user running JATOS should be allowed to read, write and execute all files in this folder. 

## How to change the studies folder

1. In the JATOS folder open `conf/production.conf` in any text editor
1. Look for `JATOS' study folder path`

    ```
    # JATOS' study folder path
    # ~~~~~
    #jatos.studiesRootPath="~/jatos_studies"
    ```

1. Uncomment the line that starts with `jatos.studiesRootPath` (remove # in front)
1. Exchange `~/jatos_studies` with the full path to your studies folder. Don't forget to keep the double quotes around your path.
1. Save the configuration file
1. Restart JATOS (Linux / MacOS X: with `./loader.sh restart`, MS Windows: close command window and double-click on `loader.bat`)