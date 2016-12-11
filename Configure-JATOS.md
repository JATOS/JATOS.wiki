everything has default variables 
possibilities 
  conf/production.conf
  command-line arguments -D
  environment variables
  loader.sh

## IP/domain and port
  loader.sh / loader.bat
  via command-line arguments 
   -Dhttp.port=9002 (default 9000)
   -Dhttp.address=localhost (default 127.0.0.1)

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