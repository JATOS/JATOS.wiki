JATOS has a Docker container. It's stored at [Docker Hub](https://hub.docker.com/r/jatos/jatos/).

All this Docker Cloud, Docker Hub, Docker Registry, Docker Engine, Docker Container, Docker xxx can be quite confusing (at least it was to me). This is a little tutorial in how to install JATOS on Amazon's Cloud by using Docker Cloud as a deployment service. But this is just an example. There are many other Docker hosting services like like Google Cloud, Digital Ocean, Microsoft Azure, etc. - a nice comparison is in this [blog post of Cris Ward](https://blog.codeship.com/the-shortlist-of-docker-hosting/).

 I used Docker Cloud as a helping service to bring my Docker container with JATOS that is stored on Docker Hub to Amazon's EC2 cloud. :)

But if you have any questions or problems, please [contact us](Contact-us).

### Registering

First you need to register.

1. Register at [AWS (Amazon Web Services)](https://aws.amazon.com/) (they want your credit card)
1. Register at [Docker Cloud](https://cloud.docker.com/)

### Setup on Docker Cloud

Now we follow the first steps of [Docker Cloud's tour](https://cloud.docker.com/onboarding/).

1. As cloud provider choose Amazon. There you have to provide credentials from AWS to Docker Cloud. This is some kind of authentication. Follow this [tutorial](https://docs.docker.com/docker-cloud/infrastructure/link-aws/) (it's less than it looks).
1. Go back to [Docker Cloud's tour](https://cloud.docker.com/onboarding/) and deploy a node on AWS. You can go with the defaults, but I would suggest to use a micro instance instead of the nano one.
1. Go back to [Docker Cloud's tour](https://cloud.docker.com/onboarding/) and create a service:
  1. Select Public Repositories and search for 'jatos/jatos'. Then select the 'jatos/jatos' one.
  1. In the Service Configuration leave everything as it is except the ports. There add a port and use 9000 as Container Port, check Published, and use 80 in Node port. Here is a screen shot of the ports:

![GUI Screenshot](https://github.com/JATOS/JATOS/wiki/images/screenshot_docker_cloud_port.png)

     Then click 'Create and deploy'. You should get to a new page and somewhere should be a status 'Starting' and then after a couple of seconds 'Running'. Here Docker Cloud did all the magic: it deployed the JATOS Docker container to AWS' EC2. You can have a look in your AWS services / EC2. There should be a new instance with a name that has dockerapp.io in it.
  1. Check out your freshly created JATOS web page in the cloud: Go to your AWS / EC2 / Instances. Click on the one with dockerapp.io in it. In the bottom is the public IP and public DNS. Both lead you to your JATOS web page. Try!

(The two other points from the tour in Docker Cloud aren't necessary for JATOS since we have only one container.)

Docker Cloud free only for 30 days or so.
Missing so far is encryption with HTTPS.
Cost