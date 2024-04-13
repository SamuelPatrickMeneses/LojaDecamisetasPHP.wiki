## how to run

### Tools

-   Docker
-   Docker Compose

### Enviroment
the enviroment variables must declared in the ./.env file, are they:

##### DB_NAME
the database name, usade by db and php containers.

##### DB_HOST
the database host, usade by db and php containers, defalt value db.

##### DB_PORT
the database port, usade by db and php containers, defalt value 3306.

##### DB_PASSWORD
the aplication database password, usade by db and php containers.

##### DB_USER
the aplication database user, usade by db and php containers.

##### MYSQL_ROOT_PASSWORD
the database root password, used by db container.

##### MYSQL_ROOT_USER
the database root user, used by db container.

##### PAGBANK_API
the babanck api url, used by php container.

##### PAGBANK_API_TOKEN
the pagbank api token, used by php containher.

##### DATASET
according to the value select a data set in the database folder, used by database/generateUserAndDB.
values:
-   development = database/dev.sql
-   test = database/test.sql

in case of anofer value, it try use the value as the dataset file path. 

### Run

```
$ git clone https://github.com/SamuelPatrickMeneses/LojaDecamisetasPHP.git
$ cd /LojaDecamisetasPHP/
$ ./run composer install
$ ./run composer dump-autoload
$ ./run up -d
$ ./run db:reset 
```

### Run tests 
```
$ ./run <test path> 
```

Access http://localhost