# php 8.2 apache mssql image for portal
FROM php:8.2-apache

RUN apt-get update && apt-get install -y \
    curl \
    gnupg \
    unixodbc-dev \
    libgssapi-krb5-2 \
    ca-certificates \
    git \
    unzip \
    libzip-dev \
    libonig-dev \
    && rm -rf /var/lib/apt/lists/*

# Add Microsoft repository (Debian 12)
RUN mkdir -p /etc/apt/keyrings \
    && curl -fsSL https://packages.microsoft.com/keys/microsoft.asc \
       | gpg --dearmor -o /etc/apt/keyrings/microsoft.gpg \
    && echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/microsoft.gpg] https://packages.microsoft.com/debian/12/prod bookworm main" \
       > /etc/apt/sources.list.d/mssql-release.list

RUN apt-get update && ACCEPT_EULA=Y apt-get install -y msodbcsql18 && rm -rf /var/lib/apt/lists/*

# Laravel required PHP extensions
RUN docker-php-ext-install pdo mbstring bcmath opcache zip

# SQL Server PHP drivers (PHP 8.2 compatible)
RUN pecl install sqlsrv-5.12.0 pdo_sqlsrv-5.12.0 && docker-php-ext-enable sqlsrv pdo_sqlsrv

# Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html