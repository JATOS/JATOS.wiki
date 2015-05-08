To publish your studies you have to make JATOS accessible from the Internet. For this you now have two possibilities: First you can install [JATOS on a server](https://github.com/JATOS/JATOS/wiki/JATOS-on-a-server). The second possibility which is described in this page is to deploy it 'in the cloud' or more precise on a **platform as a service** (PaaS).

[Heroku](https://www.heroku.com/home) is a cloud application platform aka platform as a service (PaaS) – a way of deploying web apps. JATOS should in principle work on other PaaS (like Clever Cloud or Amazon) too but we've just had enough time to test it with Heroku.

### Deploy to Heroku

Deploying JATOS to Heroku is a simple as pressing a button (yes the button in the bottom of this page) but wait and read on before you do so, because things can get expensive otherwise.

First you should be aware of the major difference between JATOS installed on your own server and an installation on a PaaS. On your own server you have complete control - on a PaaS not so much. This is especially important when it comes to **privacy** of your stored data. Many study's ethics demand that your data are stored in a secure place. But with a PaaS your data are stored on a private company's servers, potentially in a different country. The chances are high your ethics doesn't allow this. On the other side if it is allowed then deploying JATOS to a PaaS a very easy way to bring your study to the Internet.

A short notice about the **cost**. Of course no PaaS is for free. In particular Heroku is initially free which is great for just trying it out. For a production installation please look at their webpage.

So you still want to go on? Then follow the list:

1. Get an [Heroku account](https://signup.heroku.com/www-header) (they need a credit card)

1. Press the button

    [![Deploy](https://www.herokucdn.com/deploy/button.png)](https://heroku.com/deploy?template=https://github.com/JATOS/JATOS/tree/master){:target="_blank"}

    (The button tells Heroku to deploy the latest JATOS release on GitHub to your Heroku account. Follow Heroku's instructions.)

1. Wait until the installation is finished. This can take several minutes.

1. Enjoy JATOS accessible from everywhere with Internet access

1. You definitely should **change JATOS' admin password** after the installation is complete.
