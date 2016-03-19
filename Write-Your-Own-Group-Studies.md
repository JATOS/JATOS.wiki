## Writing JavaScripts for group studies

Like with all other JavaScript for JATOS components you use jatos.js to handle group studies. jatos.js provides functions to join or leave groups and to send messages to a single group member or all members.

If you like to dive right into jatos.js' reference:
* [jatos.js functions for group studies](jatos.js-Reference#functions-for-group-studies)
* [jatos.js group variables](jatos.js-Reference#group-variables)
* [jatos.js group session](jatos.js-Reference#groups-session-data)

### Joining a group and group channels

In group studies the internal communication is done via group channels. Group channels in turn use [WebSockets](https://en.wikipedia.org/wiki/WebSocket). WebSockets are supported by [all modern browsers](http://caniuse.com/#feat=websockets). 

Luckily jatos.js is handling the opening and closing of group channels so you don't have to care for them while writing components. But it is important to know the difference between joining a group and opening a group channel.

**Group assignments are kept until jatos.js is explicitly told to leave the group (or the study run is finished) - even over changing components or page reloads.**

Let us have a look at a typical JATOS group study run:

1. Component
  * _jatos.joinGroup_ -> joins group and opens group channel
  * _jatos.nextComponent_ -> closes group channel and jumps to next component
2. Component
  * _jatos.joinGroup_ -> opens group channel in the **same group**
  * _jatos.nextComponent_ -> closes group channel and jumps to next component
3. Component
  * _jatos.joinGroup_ -> opens group channel **same group**
  * _jatos.endStudy_ -> closes group channel, leaves group, ends component, and ends study

Notice that by calling _[jatos.joinGroup](jatos.js-Reference#jatosjoingroupcallbacks)_ in the second and third component JATOS does not let you join a new group but just opens a group channel with the already joined group. If you want to leave a group you have to use the function [_jatos.leaveGroup_](jatos.js-Reference#jatosleavegrouponsuccess-onerror).

### Reassigning to a different group

Say you are already in a group and you call _jatos.leaveGroup_ and afterwards _jatos.joinGroup_. JATOS might just assign you to the same group again. But sometimes it's necessary to change the group. For theses occasions exists [_jatos.reassignGroup_](jatos.js-Reference#jatosreassigngrouponsuccess-onfail). Anyway if JATOS can't find another group (because the group properties doesn't allow it) it might still assign you into the same group again.

### Fixing a group

Sometimes you want to stay with the group like it is in the moment and don't let new members join - although it would be allowed according to the group properties. For example in the [Prisoner's Example study](https://github.com/JATOS/JATOS_examples/wiki/Example-Studies#prisoners-dilemma-group-study-example) after the group is assembled in some waiting room component it is necessary to keep the two members as it is. Even if one of the members leaves in the middle of the game JATOS shouldn't just assign a new member. To do this call jatos.js' function [_jatos.setGroupFixed_](jatos.js-Reference#jatossetgroupfixed).

## Communication between group members

JATOS provides two ways for communicating within the group: direct messaging between group members or via the group session.

### Direct messaging
Members can send direct messages to other members of the same group with the [_jatos.sendGroupMsg_](jatos.js-Reference#jatossendgroupmsgmsg) and [_jatos.sendGroupMsgTo_](jatos.js-Reference#jatossendgroupmsgtorecipient-msg) functions. This way of communication is fast but tends to be less reliable in case of an unstable network connection. For example the [Snake example](https://github.com/JATOS/JATOS_examples/wiki/Example-Studies#snake-group-study-example) uses direct messaging to constantly send the coordinates of the snakes. For this the message delivery has to be fast and if a couple of coordinates are missing the game isn't interrupted (just a little stutter).

### Group session
Members can set the group session data with the [_jatos.setGroupSessionData_](jatos.js-Reference#jatossetgroupsessiondatagroupsessiondata-onerror) function. At any time the group session data are available in the variable [_jatos.groupSessionData_](jatos.js-Reference#groups-session-data). The group session data are stored in JATOS database, while the group is active and deleted when the group is finished. This communication via group session is more reliable. If one member has an unstable internet connection or does a page reload, the group session will be automatically restored after the member reopens the group channel. On the other side this way is slower than direct messaging. 

 

 This is a reliable method, that is even resistant to a member reloading the page (or temporarily losing internet connection). This is useful for (e.g.) the [Prisoner's Example study](https://github.com/JATOS/JATOS_examples/wiki/Example-Studies#prisoners-dilemma-group-study-example), where it is important that each message reaches its target.  
