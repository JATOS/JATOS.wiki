# Easy Evaluation Installation on Your Local Computer

The installation of JATOS is made to be easy. If you just want to try out JATOS download it to your local computer, unzip it, and run the start script. For an initial installation you don't have to setup anything else. However since initially JATOS is using an in-memory database all changes you do within JATOS will be lost when you stop the application. Therefore if you decide to keep on using JATOS it's recommended to connect it to a MySQL database that also shouldn't be too difficult to install. Furthermore if you want to publish your study on Mechanical Turk you should install JATOS on a server.

## Prerequisites: Installed Java >= 1.7

JATOS is programmed in Java. So before you can use it you have to install [Java](https://java.com). 

## Installation

1. Download the latest JATOS release
1. Unzip the downloaded file
1. Change into the unzipped JATOS folder
1. run start.sh (You might have to change permission of this file so it's executable.)

## Check it out

Now go to the browser of your choice and open http://localhost:9000. You should see the login screen. Login with username 'admin' and password 'admin'.

The installation is finished now.

## What to do now

* [Download and import the sample study to see how JATOS is working]()
* [Setup JATOS with a MySQL database](Connect-to-a-MySQL-Database)
* [Install JATOS on a server]()



 