# php82redis image for USSD
FROM php:8.2-fpm-alpine

# 1. Install system utilities and production dependencies
RUN apk add --no-cache git curl libpng-dev libxml2-dev zip unzip

# 2. Compile and cache heavy extensions natively (MySQL dropped)
RUN docker-php-ext-install bcmath opcache \
    && apk add --no-cache --virtual .build-deps $PHPIZE_DEPS \
    && pecl install redis \
    && docker-php-ext-enable redis \
    && apk del .build-deps

# 4. Enforce production php.ini baselines early
RUN mv "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini"

WORKDIR /var/www/html