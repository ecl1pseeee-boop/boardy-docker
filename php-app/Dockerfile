FROM php:8.1-fpm

# Устанавливаем системные зависимости и расширения PHP для MySQL
RUN apt-get update && apt-get install -y \
    libpng-dev \
    libonig-dev \
    libxml2-dev \
    zip \
    unzip \
    && rm -rf /var/lib/apt/lists/*

# Устанавливаем расширения для работы с MySQL
RUN docker-php-ext-install pdo_mysql mysqli mbstring exif pcntl bcmath gd

# Устанавливаем рабочую директорию
WORKDIR /var/www/boardy

# Копируем файлы
COPY ./src /var/www/boardy

# Права доступа, чтобы PHP мог читать файлы
RUN chown -R www-data:www-data /var/www/boardy

# Запускаем php-fpm
CMD ["php-fpm"]