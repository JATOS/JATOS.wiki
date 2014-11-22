# Easy Evaluation Installation

The installation of JATOS is made to be easy. If you just want to try out JATOS download it, unzip, and run the start script. For an initial installation you don't have to setup anything else. However if you decide to keep on using JATOS it's recommended to connect it to a MySQL database that also shouldn't be too difficult to install.  

## Prerequisites: Installed Java >= 1.7

JATOS is programmed in Java. So before you can use it you have to install [Java](https://java.com). 

## Installation

1. Download the latest JATOS release
1. Unzip the downloaded file
1. Change into the unzipped JATOS folder
1. run start.sh (You might have to change permission of this file so it's executable.)

## Check it out

Now go to the browser of your choice and open http://localhost:9000.

JATOS doesn't need an HTTP server (like Nginx or Apache) - it's its own HTTP server - but can be used together with one (maybe as a proxy or for encryption). 

1. [Download the latest release](https://github.com/kristian-lange/JATOS/releases)

1. Unpack it into a directory of your choice on your server

1. Setup a MySQL database with the name 'JATOS' (e.g. like [here](http://dev.mysql.com/doc/refman/5.5/en/creating-database.html))

1. Setup JATOS

 A start script for Linux servers is already provided. It's `start.sh` in your JATOS directory. Edit the script and change the parameter according to your setup:
 * `studiespath` - path to your study's HTML, JavaScript, and CSS files
 * `dbuser` - username to access your database
 * `dbpassword` - password to access your database
 * `port` - port JATOS should listen on (e.g. 80 or 8080)
 * `address` - IP address JATOS should listen on

1. Start JATOS

 Now you can run JATOS simply with `./start.sh` in your JATOS directory. Now the GUI should be visible in a browser under your specified address and port.

1. First Login

 Login with email 'admin' and password 'admin'. The first thing you should do, is to change the password of the admin account. In the Home page click on 'Admin, admin' in the User box and change it.

 The second thing is to create your own user. In the Home page, in the Manage box, click on 'New User' and create one. Your email address will be your username. 

Your installation of JATOS is now ready. From here you could go on and create a first study: [Hello World example study](Hello-World-example-study). 

 