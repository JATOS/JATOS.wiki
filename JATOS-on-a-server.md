To run studies online, e.g. with the Mechanical Turk, JATOS has to be installed on a server. For this JATOS has to be configured in a slightly different way than if it runs locally. This text aims at admins who setup this server.

The actual JATOS installation on a server isn't that different from a local one. Mostly you have to configure JATOS in which IP address and port it should use and maybe change the database. But there are other topics you have to consider that come with a server, topics like automatic, regular backups of your data, automatic restart of JATOS after a reboot, encryption, additional HTTP server etc. This text's purpose is not to teach you how to set up a server, it just covers those topics where JATOS is somehow involved.

## Java
It's probably best unless not necessary to install JATOS without a bundled Java JRE
## Database
If you intend to use MySQL instead of the default H2 database, you might want to [configure your MySQL connection](Configure-the-connection-to-a-MySQL-Database) before going on.

## Change admin's password
Every JATOS installation has the same default admin password 'admin'. You must change it before the server goes live.

## HTTP server
JATOS doesn't need an HTTP server (like Nginx or Apache) - it's its own HTTP server - but can be used in combination with one (e.g. as a proxy or for encryption). Actually JATOS is built with the [Play Framework](https://www.playframework.com/) which in turn uses a Netty HTTP server.

## Address and port
In `loader.sh` change the values of 'address' and 'port' accordingly. By default the address is 127.0.0.1 and the port 9000.

## Restart JATOS after server restart
Don't forget to automatically (re-)start JATOS after your server rebooted.

## Encryption and HTTPS
Since JATOS is build with the Play Framework you can easily setup encryption following their [Documentation about Configuring HTTPS](https://www.playframework.com/documentation/2.2.x/ConfiguringHttps).