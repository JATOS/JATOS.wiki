
### Imitate a run from Mechanical Turk

It can be cumbersome to check whether your study runs nicely via Mechanical Turk. Luckily it's easy to imitate.

All that MTurk is doing in the end is calling an URL of JATOS. This URL to start a study is `http://your-jatos-server/publix/study-id/start`. Exchange `study-id` with the ID of the study you want to run. Additionally JATOS needs two variables in the URL's query string to identify this run as one from MTurk: `workerId` and `assignmentId`. Both from MTurk. Both we can choose arbitrarily. The only constraint is for workerId. Because a MTurk worker can run a study only once, the same workerId can be used only once too.

So all together in an example: To run study with the ID 4 on a local JATOS use `http://localhost:9000/publix/4/start?workerId=123456&assignmentId=abcdef`.

Similarly it's possible to imitate a run from **MTurk's Sandbox**. Additional to the query strings `workerId` and `assignmentId` use `turkSubmitTo` with the value 'sandbox'. 

Again in an example it looks like:
`http://localhost:9000/publix/4/start?workerId=123456&assignmentId=abcdef&turkSubmitTo=sandbox`