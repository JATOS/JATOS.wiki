# Installation on a Server

change admin's password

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