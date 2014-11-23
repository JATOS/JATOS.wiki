# Configure the studies folder

In the studies folder JATOS will store all files like HTML, JavaScript and CSS files or images - all files that belong to your studies. Each study of yours gets its own subfolder there.

Initially this studies folder is located within JATOS folder and called 'studies'. It only appears if you have at least created or imported one study.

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

To check whether JATOS is using the new studies folders, open JATOS' log file `logs/application.log`. You should find something like 
>ExternalAssets: Path to studies is /my_jatos_studies_folder_path