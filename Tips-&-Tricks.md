### Read log file in the browser

In a perfect world JATOS works smoothly or at least tells you in an error message what is going on. Unfortunately we aren't in a perfect world. Every now and then something goes wrong and one end up without an error message. In those (luckily rare) cases a look into JATOS' log file might bring some enlightenment. 

The standard way to read the log file is directly on the server in `jatos_directory/logs/application.log`. But it's always a hassle to login into a server and use the command line interface. Conveniently JATOS offers another way via the browser.

Just open the URL `http://your-jatos-server/jatos/admin/log`. For privacy/security reasons you must be logged in as **Admin**. So if you run JATOS locally with the standard settings it's 
[http://localhost:9000/jatos/admin/log](http://localhost:9000/jatos/admin/log).

By default the last 1000 lines of the application.log are shown. If you want to see more add the query parameter `limit`, e.g. for the last 10.000 lines on a local, standard JATOS it's [http://localhost:9000/jatos/admin/log?limit=100000](http://localhost:9000/jatos/admin/log?limit=10000). 