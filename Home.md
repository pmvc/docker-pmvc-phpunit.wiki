Welcome to the docker-pmvc-phpunit wiki!

## Install extension

* use docker-php-ext-install

* use docker-php-extension-installer
   * docker-php-ext-install wrapper
      * https://github.com/mlocati/docker-php-extension-installer/blob/d466cc52665911c22cc4804fc4f26fa41b8cd2c2/install-php-extensions#L15
   * https://github.com/mlocati/docker-php-extension-installer


## Resolve version conflict

### PHP docker hub
* https://hub.docker.com/_/php?tab=tags&page=1&ordering=last_updated&name=7.1-fpm-alpine

### alpine package
* https://pkgs.alpinelinux.org/packages

## Debug
docker run -it hillliu/pmvc-phpunit bash

## COVERALLS (Code coverage)
COVERALLS_REPO_TOKEN