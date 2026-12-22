
#
# Build the app
#
FROM php:7.4-apache

RUN rm -f /etc/apt/sources.list.d/* && \
    printf 'deb http://archive.debian.org/debian bullseye main\n\
deb http://archive.debian.org/debian-security bullseye-security main\n' \
    > /etc/apt/sources.list && \
    apt-get -o Acquire::Check-Valid-Until=false update && \
    apt-get install -yqq unzip libzip-dev && \
    docker-php-ext-install pdo_mysql opcache zip && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Enable AutoProfile for PHP
RUN echo "instana.enable_auto_profile=1" > "/usr/local/etc/php/conf.d/zzz-instana-extras.ini"

COPY status.conf /etc/apache2/mods-available/status.conf

RUN a2enmod rewrite && a2enmod status

WORKDIR /var/www/html

COPY html/ /var/www/html

COPY --from=composer /usr/bin/composer /usr/bin/composer

RUN composer install

RUN rm -Rf /var/www/var/*
RUN chown -R www-data /var/www
RUN chmod -R 777 /var/www
