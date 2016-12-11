everything has default variables 
possibilities 
  conf/production.conf
  command-line arguments -D
  environment variables
  loader.sh

## IP / domain and port
  There are two possibilities to configure the host name or IP address and the port:
  1. In `loader.sh` change the values of 'address' and 'port' according to your IP address or domain name and port. By default the address is 127.0.0.1 and the port 9000.
  2. Via command-line arguments `-Dhttp.address` and `-Dhttp.port`, e.g. with `loader.sh start -Dhttp.address=172.0.0.1 -Dhttp.port=8080` you'd start JATOS with IP 172.0.0.1 and port 8080.

## configure study assets root path
  via command-line arguments -DJATOS_STUDY_ASSETS_ROOT_PATH
  via production.conf

## configure DB
  via command-line arguments
  -DJATOS_DB_URL
  -DJATOS_DB_USERNAME
  -DJATOS_DB_PASSWORD
  -DJATOS_DB_DRIVER
  -DJATOS_JPA
  e.g. loader.sh start -DJATOS_DB_URL=jdbc:h2:tcp://localhost:1521/home/madsen/Downloads/h2;MODE=MYSQL -DJATOS_DB_USERNAME=sa -DJATOS_DB_PASSWORD=sa -DJATOS_JPA=h2PersistenceUnit
  via production.conf
  via environment variables
  JATOS_DB_URL
  JATOS_DB_USERNAME
  JATOS_DB_PASSWORD
  JATOS_DB_DRIVER
  JATOS_JPA