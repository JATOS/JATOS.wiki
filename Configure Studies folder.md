# Configure the studies folder
JATOS stores all the files that specify your studies (including HTML, JavaScript and CSS files and images) in the `/Path/to/JATOS/studies` folder. Each study that you create or import gets its own subfolder there. If you did not create or import any studies, the folder will not be there. 

If you try to import a study for which a subfolder within the studies folder exists, JATOS will show an error message. All you have to do is delete the subfolder for this specific study from the studies folder. YOu should then be able to import it. 

You might want to for whatever reasons choose a different path. You can choose any path you like. The only constraint is that the user who is running the JATOS application is allowed to read, write and execute this folder. 

## How to change the studies folder

1. In the JATOS folder open `conf/production.conf` in an editor
1. Look for 'JATOS' study folder path'

    ```
    # JATOS' study folder path
    # ~~~~~
    #jatos.studiesRootPath="~/jatos_studies"
    ```

1. Uncomment the line that starts with jatos.studiesRootPath (remove # in front)
1. Exchange `~/jatos_studies` with the full path to your studies folder. Don't forget to put quotes around your path.
1. Save the configuration file
1. Restart JATOS 