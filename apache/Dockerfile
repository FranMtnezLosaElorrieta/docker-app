# Imagen base: Debian + Apache + PHP
FROM php:8.2-apache

# Extensiones de PHP que necesita la aplicación
RUN docker-php-ext-install pdo_mysql

# Solo lo que se publica: nunca .git, README ni el .sql
COPY biblioteca-web/css/ /var/www/html/css/
COPY biblioteca-web/img/ /var/www/html/img/
COPY biblioteca-web/*.html biblioteca-web/*.php /var/www/html/
