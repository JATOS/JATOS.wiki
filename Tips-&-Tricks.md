### Read log file in the browser

In a perfect world JATOS works smoothly or at least tells you in an error message what is going on. Unfortunately we aren't in a perfect world. Every now and then something goes wrong and one end up without an error message. In those (luckily rare) cases a look into JATOS' log file might bring some enlightenment. 

The standard way to read the log file is directly on the server in `jatos_directory/logs/application.log`. But it's always a hassle to login into a server and use the command line interface. Conveniently JATOS offers another way via the browser.

Just open the URL `http://your-jatos-server/jatos/admin/log`. For privacy/security reasons you must be logged in as **Admin**. So if you run JATOS locally with the standard settings it's 
[http://localhost:9000/jatos/admin/log](http://localhost:9000/jatos/admin/log).

By default the last 1000 lines of the application.log are shown. If you want to see more add the query parameter `limit`, e.g. for the last 10.000 lines on a local JATOS it's [http://localhost:9000/jatos/admin/log?limit=100000](http://localhost:9000/jatos/admin/log?limit=10000). 

### Imitate a run from Mechanical Turk

It can be cumbersome to check whether your study runs nicely via Mechanical Turk. Luckily it's easy to imitate.

All that MTurk is doing in the end is calling an URL of JATOS. This URL to start a study is `http://your-jatos-server/publix/study-id/start`. Exchange `study-id` with the ID of the study you want to run. Additionally JATOS needs two variables in the URL's query string to identify this run as one from MTurk: `workerId` and `assignmentId`. Both from MTurk. Both we can choose arbitrarily. The only constraint is for workerId. Because a MTurk worker can run a study only once, the same workerId can be used only once too.

So all together in an example: To run study with the ID 4 on a local JATOS use `http://localhost:9000/publix/4/start?workerId=123456&assignmentId=abcdef`.

Similarly it's possible to imitate a run from **MTurk's Sandbox**. Additional to the query strings `workerId` and `assignmentId` use `turkSubmitTo` with the value 'sandbox'. 

Again in an example it looks like:
`http://localhost:9000/publix/4/start?workerId=123456&assignmentId=abcdef&turkSubmitTo=sandbox`