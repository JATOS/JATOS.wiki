The installation of JATOS is made to be easy. 

Prerequisites: Installed Java >= 1.7 and MySQL >= 5.5

JATOS doesn't need an HTTP server (like Nginx or Apache) - it's its own HTTP server - but can be used together with one (maybe as a proxy or for encryption). 

1. [Download the latest release](https://github.com/kristian-lange/MechArg/releases)

1. Unpack it into a directory of your choice on your server

1. Setup a MySQL database with the name 'MechArg' (e.g. like [here](http://dev.mysql.com/doc/refman/5.5/en/creating-database.html))

1. Setup MechArg

 A start script for Linux servers is already provided. It's `start.sh` in your MechArg directory. Edit the script and change the parameter according to your setup:
 * `studiespath` - path to your study's HTML, JavaScript, and CSS files
 * `dbuser` - username to access your database
 * `dbpassword` - password to access your database
 * `port` - port MechArg should listen on (e.g. 80 or 8080)
 * `address` - IP address MechArg should listen on

1. Start MechArg

 Now you can run MechArg simply with `./start.sh` in your MechArg directory. Now the GUI should be visible in a browser under your specified address and port.

1. First Login

 Login with email 'admin' and password 'admin'. The first thing you should do, is to change the password of the admin account. In the Home page click on 'Admin, admin' in the User box and change it.

 The second thing is to create your own user. In the Home page, in the Manage box, click on 'New User' and create one. Your email address will be your username. 

Your installation of MechArg is now ready. From here you could go on and create a first study: [Hello World example study](Hello-World-example-study). 

 