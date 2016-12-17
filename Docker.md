Why using? If Docker already installed locally and just want to try it. Sometimes it's easier to install int the cloud. Easy to pair it with an external database in another docker without having to install the database locally in your computer.

JATOS has a Docker image https://hub.docker.com/r/jatos/jatos/

1. Have Docker installed locally (not covered here)

2. Pull the JATOS image in your shell: use `docker pull jatos/jatos:x.x.x` and specify the release, e.g. to get version 2.2.4 use `docker pull jatos/jatos:2.2.4`

3. Check that you actually downloaded the image: 'docker images'. It should show 'jatos/jatos' in one line. 

4. Create a container and run it with `docker run -d -p 9000:9000 jatos/jatos:x.x.x`, e.g. to for version 2.2.4 use `docker run -d -p 9000:9000 jatos/jatos:2.2.4`

5. Check that the container is running: Go to your browser: [localhost:9000](http://localhost:9000) or use `docker ps -a`: the status should say 'up'.

### Change port

### Configure the docker container with environment variables

All environment variables that can be used in a normal server installation can be used in a docker installation. Use Docker's `-e` argument to set them.

E.g. to setup JATOS with a MySQL database running under IP `172.17.0.2` that uses the table `jatos` use the following (but change the JATOS version and use username and password of your database account):

```
docker run -e JATOS_DB_URL='jdbc:mysql://172.17.0.2/jatos?characterEncoding=UTF-8' -e JATOS_DB_USERNAME='root' -e JATOS_DB_PASSWORD='password' -e JATOS_DB_DRIVER=com.mysql.jdbc.Driver -e JATOS_JPA=mysqlPersistenceUnit -p 9000:9000 jatos/jatos:2.2.4`
```

Or the same with an external H2 database running under IP `172.17.0.1` and port `1521` (but change the JATOS version and use username and password of your database account):

```
docker run -e JATOS_DB_URL='jdbc:h2:tcp://172.17.0.1:1521/home/madsen/Downloads/h2;MODE=MYSQL' -e JATOS_DB_USERNAME='sa' JATOS_DB_PASSWORD='sa' -e JATOS_DB_DRIVER=org.h2.Driver -e JATOS_JPA=h2PersistenceUnit -p 9000:9000 jatos/jatos:2.2.4
```
