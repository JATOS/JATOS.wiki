> # Easy Evaluation Installation on Your Local Computer

The installation of JATOS is made to be easy. If you just want to try out JATOS download it to your local computer, unzip it, and run the start script. For an initial installation you don't have to setup anything else. However since initially JATOS is using an in-memory database all changes you do within JATOS will be lost when you stop the application. Therefore if you decide to keep on using JATOS it's recommended to connect it to a MySQL database that also shouldn't be too difficult to install. Furthermore if you want to publish your study on Mechanical Turk you should install JATOS on a server.

## Prerequisites: Installed Java >= 1.7

JATOS is programmed in Java. So before you can use it you have to install [Java](https://java.com). 

## Installation

1. Download the latest JATOS release
1. Unzip the downloaded file
1. Change into the unzipped JATOS folder
1. run start.sh (You might have to change permission of this file so it's executable.)

## Check it out

Now go to the browser of your choice and open http://localhost:9000. You should see the login screen. Login with username 'admin' and password 'admin'.

The installation is finished. Now you could import the sample study to see how JATOS is working. 

# Setup a MySQL Database

The installation of a MySQL database isn't the objective of this wiki and is explained in countless sites on the internet (e.g. like [here](http://dev.mysql.com/doc/refman/5.5/en/creating-database.html)).

## Requisite MySQL >= 5.5

After you installed a MySQL database configure JOTAS.

1. In the JOTAS folder open conf/production.conf in an editor
1. Look for 'Database configuration'

> \# Database configuration - MySQL database
> \# ~~~~~
> \#db.default.url="jdbc:mysql://localhost/MyDatabase?characterEncoding=UTF-8&zeroDateTimeBehavior=convertToNull"
\#db.default.user=myusername
\#db.default.password=mypassword
\#db.default.driver=com.mysql.jdbc.Driver
\#jpa.default=mysqlPersistenceUnit

# Installation on a Server

JATOS doesn't need an HTTP server (like Nginx or Apache) - it's its own HTTP server - but can be used together with one (maybe as a proxy or for encryption). 

 * `port` - port JATOS should listen on (e.g. 80 or 8080)
 * `address` - IP address JATOS should listen on


1. Setup JATOS

 A start script for Linux servers is already provided. It's `start.sh` in your JATOS directory. Edit the script and change the parameter according to your setup:
 * `studiespath` - path to your study's HTML, JavaScript, and CSS files
 * `dbuser` - username to access your database
 * `dbpassword` - password to access your database


1. Start JATOS

 Now you can run JATOS simply with `./start.sh` in your JATOS directory. Now the GUI should be visible in a browser under your specified address and port.

1. First Login

 Login with email 'admin' and password 'admin'. The first thing you should do, is to change the password of the admin account. In the Home page click on 'Admin, admin' in the User box and change it.

 The second thing is to create your own user. In the Home page, in the Manage box, click on 'New User' and create one. Your email address will be your username. 

Your installation of JATOS is now ready. From here you could go on and create a first study: [Hello World example study](Hello-World-example-study). 

 