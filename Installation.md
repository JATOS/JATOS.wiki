## Easy installation on your local computer

**JATOS is available for Linux and MacOS X (MS Windows coming soon)**

There are two possible ways to install JATOS: locally or on a server. 

A local installation is straightforward, can be done on a computer and requires no internet connection to run. This should be good enough to get started and try out JATOS. However, all changes (including results collected) will be lost when you stop the application.  

Therefore if you decide to keep on using JATOS, we strongly recommend to [connect it to a MySQL database](Connect-to-a-MySQL-Database). This will allow you to store changes and data permanently. 

Furthermore, if you want to publish your study on Mechanical Turk (or make it accessible through the internet in any other way) you should install [JATOS on a server](JATOS-on-a-server).

**Prerequisites: installed Java >= 1.7**

JATOS is programmed in Java. So before you can use it you need an installation of [Java](https://java.com). 

## Installation

1. Download the [latest JATOS release](https://github.com/JATOS/JATOS/releases)
1. Unzip the downloaded file
1. In your terminal window, cd into the unzipped JATOS folder
1. Run the shell script with `./start.sh` (You might have to change permission of this file with `chmod u+x start.sh` to make it executable)

JATOS is running in the background now. If you want to stop it, just use the 'kill' command in your terminal to terminate the appropriate process.

## Check it out

Now go to the browser of your choice and open [http://localhost:9000](http://localhost:9000). You should see the login screen. Login with username 'admin' and password 'admin'.

## Where to go on from here

* [Download and import the basic example study to see how JATOS works](Basic-Example-Study)
* [Configure the folder where you store all your studies files (like HTML, CSS, JavaScript, images)](Configure-the-studies-folder)
* [Configure JATOS to connect with a MySQL database](Configure-the-connection-to-a-MySQL-Database)
* [Install JATOS on a server](JATOS-on-a-server)



 