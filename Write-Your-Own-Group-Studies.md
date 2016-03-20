## Writing JavaScripts for group studies

Group studies differ from single-worker studies simply in that the JavaScript needs to handle groups and communications between members. The jatos.js library provides some useful functions for this.

If you like to dive right into jatos.js' reference:
* [jatos.js functions for group studies](jatos.js-Reference#functions-for-group-studies)
* [jatos.js group variables](jatos.js-Reference#group-variables)
* [jatos.js group session](jatos.js-Reference#groups-session-data)

### Joining a group and opening group channels

There are two requisites for allowing group members to interact:

1. Workers can only communicate with members of their own group. So, interacting workers must all join the same group. 
**A worker will remain in a group until jatos.js is explicitly told to leave the group (or the study run is finished). This means that if a worker moves between components or reloads a page they will remain in the same group.** This feature makes groups much more robust. 

1. Communication can only be done if a group channel is open. Although jatos.js opens and closes all necessary group channels so you don't have to care for them directly while writing components. Group channels in turn use [WebSockets](https://en.wikipedia.org/wiki/WebSocket). WebSockets are supported by [all modern browsers](http://caniuse.com/#feat=websockets). 

So here's how a typical JATOS group study run would look like:

Component 1
  * _jatos.joinGroup_ -> joins group and opens group channel
  * _jatos.nextComponent_ -> closes group channel and jumps to next component

Component 2
  * _jatos.joinGroup_ -> opens group channel in the **same group**
  * _jatos.nextComponent_ -> closes group channel and jumps to next component

Component 3
  * _jatos.joinGroup_ -> opens group channel **same group**
  * _jatos.endStudy_ -> closes group channel, leaves group, ends component, and ends study

Notice that by calling _[jatos.joinGroup](jatos.js-Reference#jatosjoingroupcallbacks)_ in the second and third component JATOS does not let workers join a new group but just opens a group channel in the already joined group. To make a worker leave a group,  use the function [_jatos.leaveGroup_](jatos.js-Reference#jatosleavegrouponsuccess-onerror).

### Reassigning to a different group

To move a worker from one group to a different one, use [_jatos.reassignGroup_](jatos.js-Reference#jatosreassigngrouponsuccess-onfail). This function will make a worker leave their group and join a different one. If there is no other group (because the batch properties don't allow it) the worker will be sent to the same group.  

### Fixing a group

Sometimes you want to stay with the group like it is in the moment and don't let new members join - although it would be allowed according to the group properties. For example in the [Prisoner's Example study](https://github.com/JATOS/JATOS_examples/wiki/Example-Studies#prisoners-dilemma-group-study-example) after the group is assembled in some waiting room component it is necessary to keep the two members as it is. Even if one of the members leaves in the middle of the game JATOS shouldn't just assign a new member. To do this call jatos.js' function [_jatos.setGroupFixed_](jatos.js-Reference#jatossetgroupfixed).

## Communication between group members

JATOS provides two ways for communicating within the group: direct messaging between group members or via the group session.

### Direct messaging
Members can send direct messages to other members of the same group with the [_jatos.sendGroupMsg_](jatos.js-Reference#jatossendgroupmsgmsg) and [_jatos.sendGroupMsgTo_](jatos.js-Reference#jatossendgroupmsgtorecipient-msg) functions. This way of communication is fast but tends to be less reliable in case of an unstable network connection. For example the [Snake example](https://github.com/JATOS/JATOS_examples/wiki/Example-Studies#snake-group-study-example) uses direct messaging to constantly send the coordinates of the snakes. For this the message delivery has to be fast and if a couple of coordinates are missing the game isn't interrupted (just a little stutter).

### Group session
Members can set the group session data with the [_jatos.setGroupSessionData_](jatos.js-Reference#jatossetgroupsessiondatagroupsessiondata-onerror) function. At any time the group session data are available in the variable [_jatos.groupSessionData_](jatos.js-Reference#groups-session-data). The group session data are stored in JATOS database **only while the group is active. It is deleted when the group is finished.** Communication via group session is slower, nut more reliable than group messaging. If one member has an unstable internet connection or does a page reload, the group session will be automatically restored after the member reopens the group channel. Workers communicate via de group session data in the [Prisoner's Example study](https://github.com/JATOS/JATOS_examples/wiki/Example-Studies#prisoners-dilemma-group-study-example), because it is important that each message reaches the other player. 
