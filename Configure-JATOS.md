everything has default variables 
possibilities 
  conf/production.conf
  command-line arguments -D
  environment variables
  loader.sh

## IP / domain and port
By default the address is 127.0.0.1 and the port 9000. There are two ways to configure the host name or IP address and the port:
  1. In `loader.sh` change the values of 'address' and 'port' according to your IP address or domain name and port.

    ```
    address="172.16.0.1"
    port="8080"
    ```

  2. Via command-line arguments `-Dhttp.address` and `-Dhttp.port`, e.g. with the following command you'd start JATOS with IP 10.0.0.1 and port 8080

    ```
    loader.sh start -Dhttp.address=10.0.0.1 -Dhttp.port=8080
    ```

## Study assets root path
By default the study assets root folder (where all your study's HTML, JavaScript files etc. are stored) is located within JATOS installation's folder in `path_to_my_JATOS/study_assets_root`. There are three ways to change this path:
  1. Via the command-line argument `-DJATOS_STUDY_ASSETS_ROOT_PATH`, e.g. 

    ```
    loader.sh start -DJATOS_STUDY_ASSETS_ROOT_PATH="/path/to/my/assets/root/folder"
    ```

  2. Via `conf/production.conf`: Change `jatos.studyAssetsRootPath`

    ```
    jatos.studyAssetsRootPath="/path/to/my/jatos_study_assets_root"
    ```

  3. Via the environment variable `JATOS_STUDY_ASSETS_ROOT_PATH`, e.g. the following export adds it to the env variables: 

    ```
    export JATOS_STUDY_ASSETS_ROOT_PATH="/path/to/my/assets/root/folder"
    ```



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