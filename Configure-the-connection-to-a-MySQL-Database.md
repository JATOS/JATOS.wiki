Note: This page is only revelant if you're installing JATOS on a server. 
It's not necessary if you just want to run JATOS locally! 

We tried JATOS extensively with the H2 database both in local and server installation. We

Although JATOS' default database H2 works perfectly fine in a server installation, for whatever reason, you might want to use a MySQL database instead of the default H2 one.

The installation of a MySQL database is beyond the aim of this wiki and is explained in many sites on the internet (e.g. [here](http://dev.mysql.com/doc/refman/5.5/en/creating-database.html)).

**JATOS requires MySQL >= 5.5**

After you installed your MySQL database, you'll need to configure JATOS to connect to it:

1. In the JATOS folder open `conf/production.conf` in an editor
1. Look for 'Database configuration'

    ```
    # Database configuration - MySQL database
    # ~~~~~
    #db.default.url="jdbc:mysql://localhost/MyDatabase?characterEncoding=UTF-8&zeroDateTimeBehavior=convertToNull"
    #db.default.user=myusername
    #db.default.password=mypassword
    #db.default.driver=com.mysql.jdbc.Driver
    #jpa.default=mysqlPersistenceUnit
    ```

1. Uncomment all lines that start with 'db' or 'jpa' (yes, remove '#' from all lines in this paragraph, after the `# ~~~~`)
1. Change 'MyDatabase' to the name of your database
1. Change 'myusername' and 'mypassword' to your database's user's username and password
1. Leave the rest unchanged and save the configuration file
1. Restart JATOS

To check whether the connection to your MySQL database is working properly, open JATOS' log file `logs/application.log`. You should find something like 
>play - database [default] connected at jdbc:mysql://localhost/MyDatabase?characterEncoding=UTF-8&zeroDateTimeBehavior=convertToNull