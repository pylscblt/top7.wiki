# Intro

- Top7 tourne en php.5.4.45 qui était le PHP fournit par OVH en 2014 !
- Problème, aujourd'hui PHP est en version 7 et n'est plus compatible avec la version 5. De plus les distributions Linux ne proposent plus que du PHP dernière version.
- Donc, l'idée est d'utiliser [Docker](https://www.docker.com/) pour générer une image avec un Linux qui puisse faire tourner du PHP 5.
- Ceci est décrit ici [docker_lamp](https://doc.ubuntu-fr.org/docker_lamp)

# Usage

- Pour lancer l'image `$ docker-compose up`
- La config est définie dans [docker-compose.yml](https://github.com/pylscblt/top7/blob/master/docker/docker-compose.yml)

# PHP7 + PDO MySql
## Docker image for PHP

- Build an image from official PHP docker repo with PDO mysql extension. 
- See [Dockerfile](https://github.com/pylscblt/top7/blob/master/docker/Dockerfile)
- `$ docker build -t lamp_v7 .`

## Docker containers for Top7

- Run the 3 containers 
  - apache2 + php with mysql PDO
  - mysql
  - phpMyAdmin

- `$ docker-compose up`
- See [docker-compose.yml](https://github.com/pylscblt/top7/blob/master/docker/docker-compose.yml)


- /!\ check `[Date]` section in `php.ini`
```ini
[Date]
; Defines the default timezone used by the date functions
; http://php.net/date.timezone
date.timezone = "Europe/Paris"
```