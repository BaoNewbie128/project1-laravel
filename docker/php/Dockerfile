FROM php:8.3-fpm

RUN apt-get update && apt-get install -y \
    git unzip zip libzip-dev \
    && docker-php-ext-install pdo pdo_mysql zip

WORKDIR /var/www
COPY . .

RUN chmod -R 777 storage bootstrap/cache

CMD ["php-fpm"]
