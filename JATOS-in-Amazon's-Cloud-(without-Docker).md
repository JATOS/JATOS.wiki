### Caveats
First you should be aware of the major difference between JATOS installed on your own server and an installation in the cloud. On your own server you have complete control - in the cloud, not so much. This is especially important when it comes to privacy of your stored data. Many studies' ethics demand that your data are stored in a secure place. But on a cloud instance your data are stored on a private company's servers, potentially in a different country. The chances are high your ethics doesn't allow this. On the other side if it is allowed then deploying JATOS in the cloud is a very easy way to bring your study to the Internet.

A short notice about the cost. Of course no cloud solution is for free, but some offer at least a free trial period which might be already enough to get a study on its way. For pricing information, check the cloud service's web page.

### So you still want to go on?

1. First you need to register at [AWS (Amazon Web Services)](https://aws.amazon.com/) (they'll want your credit card).
1. In AWS webpage move to EC2 and launch a new instance with Ubuntu (you can use other Linux too - I tested it with Ubuntu 14.04)
1. During the creation of the new EC2 instance you will be ask whether you want to create a key pair. Do so. Download the file with the key (a *.pem file). Store it in a safe place - with this key you will access your server.
1. Login via SSH: `ssh -i /path/to/your/pem_key_file ubuntu@xx.xx.xx.xx` (Use your instance's IP address: In AWS / EC2 / Instances / Description are two IPs 'Private IP' and 'Public IP'. Use the **public** one.)
1. Get the latest JATOS bundled with Java `wget https://github.com/JATOS/JATOS/releases/download/v2.1.12-beta/jatos-x.x.x-linux_java.zip`
1. `unzip jatos-x.x.x-linux_java.zip` (You probably have to install 'unzip' first with `sudo apt-get install unzip`.)
1. Configure IP and port in `jatos.sh`: Use the '**Private IP**' from your instance description (the one that starts with 172.x.x.x) and port 80
1. (Optional) [make JATOS auto-start](JATOS-on-a-server#auto-start-jatos-on-linuxunix-as-a-daemon)
1. Change admin password
