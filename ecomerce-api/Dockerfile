
# ETAPA 1: BASE PHP


FROM php:8.2-fpm-alpine AS base



WORKDIR /var/www/html

# Bibliotecas necesarias para las extensiones PHP


RUN apk add --no-cache oniguruma libxml2 \
    && apk add --no-cache --virtual .build-deps \
        
$PHPIZE_DEPS \
        
oniguruma-dev \
        
libxml2-dev \
    
&& docker-php-ext-install \
        
pdo_mysql \
        
mbstring \
        
bcmath \
        
opcache \
        
dom \
        
xml \
    
&& apk del .build-deps




# ETAPA 2: DEPENDENCIAS



FROM base AS dependencies

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer


COPY composer.json composer.lock ./


RUN composer install \
    --no-dev \
    --no-interaction \
    --prefer-dist \
    --optimize-autoloader \
    --no-scripts




# ETAPA 3: PRODUCCIÓN


FROM base AS production


WORKDIR /var/www/html


COPY . .


COPY --from=dependencies /var/www/html/vendor ./vendor

# Descubrir paquetes y preparar directorios

RUN php artisan package:discover --ansi \
    && mkdir -p \
        storage/framework/cache \
        storage/framework/sessions \
        storage/framework/views \
        storage/logs \
        bootstrap/cache \
    && chown -R www-data:www-data storage bootstrap/cache


ENV APP_ENV=production

ENV APP_DEBUG=false


USER www-data


EXPOSE 9000


CMD ["php-fpm"]



