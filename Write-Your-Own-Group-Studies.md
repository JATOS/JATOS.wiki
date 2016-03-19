## Writing JavaScripts for group studies
For group studies, you can use the jatos.js functions that will allow you to get workers to join, quit or switch groups,  and send messages to a single or all workers [LINK TO JATOS.JS SUBSECTION]

[Group variables](jatos.js-Reference#group-variables)
[Group session](jatos.js-Reference#groups-session-data)
[Functions for group studies](jatos.js-Reference#functions-for-group-studies)

## Messaging between group members
You can allow messaging in two different ways: direct messaging between group members and via the [Group Session Data].

1. Members can send direct messages with the jatos.XXXX and jatos.YYYY functions. 
Direct messaging is fast but (relatively) unreliable. Now and then, individual messages might not reach some members. Thus, direct messaging is useful for (e.g.) a Snake game, where each snake's coordinates are sent often, so dropping a couple of steps will most likely go unnoticed. 

2. Members can set the Group Session Data with the jatos.ZZZZZ function. 
The Group Session Data is stored **temporarily** in the database, while the group is active. This is a reliable method, that is even resistant to a member reloading the page (or temporarily losing internet connection). This is useful for (e.g.) the Prisoner's Dilemma study, where it is important that each message reaches its target.  
