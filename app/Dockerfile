# --- Etapa 1: descargar WordPress y verificar el checksum ---
FROM alpine:3 AS wp
ARG WP_VERSION=latest
RUN apk add --no-cache curl \
 && curl -fsSL -o /tmp/wp.tar.gz https://wordpress.org/wordpress-${WP_VERSION}.tar.gz \
 && curl -fsSL -o /tmp/wp.sha1 https://wordpress.org/wordpress-${WP_VERSION}.tar.gz.sha1 \
 && echo "$(cat /tmp/wp.sha1)  /tmp/wp.tar.gz" | sha1sum -c - \
 && tar -xzf /tmp/wp.tar.gz -C /tmp

# --- Etapa 2: imagen final ---
FROM php:8.3-fpm-alpine

# Extensiones que necesita WordPress
ADD --chmod=0755 https://github.com/mlocati/docker-php-extension-installer/releases/latest/download/install-php-extensions /usr/local/bin/
RUN install-php-extensions mysqli pdo_mysql gd opcache zip intl exif

# Configuración propia (va después de las extensiones para aprovechar la caché)
COPY php/opcache.ini /usr/local/etc/php/conf.d/zz-opcache.ini
COPY php/www.conf    /usr/local/etc/php-fpm.d/zz-www.conf

# Código de WordPress desde la etapa 1, con dueño www-data
COPY --from=wp --chown=www-data:www-data /tmp/wordpress /var/www/html

USER www-data
EXPOSE 9000
