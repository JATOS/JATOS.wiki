# Easy installation on your local computer

The installation of JATOS is made to be easy. If you just want to try out JATOS download it to your local computer, unzip it, and run the start script. For an initial installation you don't have to setup anything else. However since initially JATOS is using an in-memory database all changes you do within JATOS will be lost when you stop the application. Therefore if you decide to keep on using JATOS it's recommended to [connect it to a MySQL database](Connect-to-a-MySQL-Database) that also shouldn't be too difficult to install. Furthermore if you want to publish your study on Mechanical Turk you should install [JATOS on a server](JATOS-on-a-server).

**Prerequisites: installed Java >= 1.7**

**Right now JATOS works on Linux and MacOS X (MS Windows is planned)**

JATOS is programmed in Java. So before you can use it you need an installation of [Java](https://java.com). 

## Installation

1. Download the [latest JATOS release](https://github.com/JATOS/JATOS/releases)
1. Unzip the downloaded file
1. Change into the unzipped JATOS folder
1. Run start.sh (You might have to change permission of this file to make it executable)

JATOS is running in the background now. If you want to stop it again, just use the 'kill' command in your terminal.

## Check it out

Now go to the browser of your choice and open [http://localhost:9000](http://localhost:9000). You should see the login screen. Login with username 'admin' and password 'admin'.

## Where to go on from here

* [Download and import the sample study to see how JATOS is working](Example-Study)
* [Configure the folder where you store all your studies files (like HTML, CSS, JavaScript, images)](Setup-Studies-folder)
* [Configure JATOS to connect with a MySQL database](Connect-to-a-MySQL-Database)
* [Install JATOS on a server](JATOS-on-a-server)



 