## Writing JavaScripts for group studies

Like with all other JavaScript for JATOS components you use jatos.js to handle group studies. jatos.js provides functions to join or leave groups and to send messages to a single group member or all members.

Group study's corresponding parts of jatos.js reference:
* [jatos.js functions for group studies](jatos.js-Reference#functions-for-group-studies)
* [jatos.js group variables](jatos.js-Reference#group-variables)
* [jatos.js group session](jatos.js-Reference#groups-session-data)

## Messaging between group members
You can allow messaging in two different ways: direct messaging between group members and via the [Group Session Data].

1. Members can send direct messages with the jatos.XXXX and jatos.YYYY functions. 
Direct messaging is fast but (relatively) unreliable. Now and then, individual messages might not reach some members. Thus, direct messaging is useful for (e.g.) a Snake game, where each snake's coordinates are sent often, so dropping a couple of steps will most likely go unnoticed. 

2. Members can set the Group Session Data with the jatos.ZZZZZ function. 
The Group Session Data is stored **temporarily** in the database, while the group is active. This is a reliable method, that is even resistant to a member reloading the page (or temporarily losing internet connection). This is useful for (e.g.) the Prisoner's Dilemma study, where it is important that each message reaches its target.  
