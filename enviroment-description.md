## Environment description

### Network

All container run on same bridge network named **app-network**.

### Volumes

The **db** container use a volume named **dbdata** to persist your state.

### Containers

#### db
the database container is based in **mysql:8.1.0** image, overwrite the initialisation command with the flag **--default-authentication-plugin=mysql_native_password**, that config the mysql authentication plugin.

The following environment variables is passed to the container:

  | In the container    | In the host         |
  |---------------------|:-------------------:|
  | MYSQL_ROOT_PASSWORD | MYSQL_ROOT_PASSWORD |
  | MYSQL_ROOT_USER     | MYSQL_ROOT_USER     |
  | MYSQL_TCP_PORT      | DB_PORT             |

for more details see the [hoe to run](https://github.com/SamuelPatrickMeneses/LojaDecamisetasPHP/wiki/how-to-run)

#### php

The container is build from the **Dockerfile**, has the work directory based in **/var/www**, use the user id 1000 for the to secure access permissions, mirror the current directory for the **/var/www** volume.

##### php Dpckerfile

Its bases the container in the **php:8.2.10-fpm** image, install end enable **mysqli pdo pdo_mysql** extensions.

The following environment variables is passed to the container with the same name:

  | In the container    |
  |---------------------|
  | DB_PASSWORD         |
  | DB_USER             |
  | DB_NAME             |
  | DB_PORT             |
  | DB_HOST             |    
  | PAGBANK_API         |
  | PAGBANK_API_TOKEN   |

for more details see the [hoe to run](https://github.com/SamuelPatrickMeneses/LojaDecamisetasPHP/wiki/how-to-run)

#### web

The web server container based in **nginx:latet** image, has the work directory based in **/var/www**, mirror the current directory for the **/var/www** volume and mirror the file  **server/nginx.conf** to  volume **/etc/nginx/conf.d/default.conf** and expose the port **80**.

##### server/nginx.config

config the ngix server.