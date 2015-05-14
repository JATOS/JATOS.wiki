## Easy installation on your local computer

**JATOS runs on MacOS X, MS Windows and Linux**

There are three possible ways to install JATOS: locally,  on a server, or in the cloud. This page explains the local installation.

A local installation is straightforward, can be done on any computer and requires no internet connection to run. This should be good enough to get you started and try out JATOS.   

However, if you want to publish your study on Mechanical Turk (or make it accessible through the internet in any other way) you should install [JATOS on a server](JATOS-on-a-server) or [in the cloud](JATOS-in-the-cloud).

**For convenience JATOS is available in a variant bundled with Java.**

To run JATOS, you need Java installed and running on your computer (to be precise, you need a Java Runtime Environment, aka JRE). Chances are, you already have Java installed. To check whether Java is installed on your system, type `java -version` in your terminal (MacOS X / Linux) or command window (MS Windows). 
If you don't have Java installed, you can either [download and install it directly](http://www.oracle.com/technetwork/java/javase/downloads/index.html) or download and install JATOS bundled with Java, according to your operating system. 


## Installation MS Windows 

1. Download the [latest JATOS release](https://github.com/JATOS/JATOS/releases/latest) (exchange 'x' with the current version)
 * Without Java: *jatos-x.x.x-beta.zip*
 * Bundled with Java: *jatos-x.x.x-beta_win_java.zip*
1. Unzip the downloaded file
1. In the File Explorer move to the unzipped JATOS folder and double-click on `loader.bat`. (Or `loader` alone, if your filename extensions are hidden). A command window will open and run your local JATOS installation. Simply close this window if you want to stop JATOS.
1. All set! Now go to the browser of your choice and open [http://localhost:9000](http://localhost:9000). You should see the login screen (wait a moment and reload the page if you don't). Login with username 'admin' and password 'admin'.

## Installation MacOS X and Linux

1. Download the [latest JATOS release](https://github.com/JATOS/JATOS/releases/latest)
   * Without Java: *jatos-x.x.x-beta.zip*
   * For MacOS bundled with Java: *jatos-x.x.x-beta_mac_java.zip*
   * For Linux bundled with Java: *jatos-x.x.x-beta_linux_java.zip*
1. Unzip the downloaded file
1. In your terminal window, cd into the unzipped JATOS folder
1. Run the loader shell script with the command `./loader.sh start` (You might have to change the file's permissions with the command `chmod u+x loader.sh` to make it executable)
1. All set! Now go to the browser of your choice and open [http://localhost:9000](http://localhost:9000). You should see the login screen (wait a moment and reload the page if you don't). Login with username 'admin' and password 'admin'.

Your local JATOS installation will run in the background. If you want to stop it, just type `./loader.sh stop` in your terminal window.

## How to go on from here

The easiest way to start with JATOS is to [download and import one of the example studies and play around with it](Example-Studies).
