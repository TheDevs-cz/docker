FROM dunglas/frankenphp:php8.4

ENV COMPOSER_ALLOW_SUPERUSER=1 \
    COMPOSER_MEMORY_LIMIT=-1 \
    COMPOSER_HOME="/.composer"

COPY wait-for-it.sh /usr/local/bin/wait-for-it

# Browser caching of static files; the stock Caddyfile of the base image takes extra site directives from this variable.
COPY static-cache.caddy /etc/caddy/static-cache.caddy
ENV CADDY_SERVER_EXTRA_DIRECTIVES="import /etc/caddy/static-cache.caddy"

# The base image ships no php.ini (PHP defaults: display_errors=1, expose_php=1).
# Never leak errors or the PHP version to clients; errors go to the log.
RUN printf 'display_errors = Off\ndisplay_startup_errors = Off\nlog_errors = On\nexpose_php = Off\n' \
        > /usr/local/etc/php/conf.d/98-production.ini

RUN chmod +x /usr/local/bin/wait-for-it \
    && mkdir -p /.composer \
    && apt-get update && apt-get install -y \
        git \
        zip \
        ca-certificates \
        curl \
        lsb-release \
        gnupg \
        wget \
        nano \
        libmagickwand-dev \
    && install-php-extensions \
        @composer \
        bcmath \
        intl \
        pcntl \
        zip \
        uuid \
        pdo_mysql \
        pdo_pgsql \
        opcache \
        apcu \
        gd \
        exif \
        redis \
        xdebug \
        xsl \
        imagick \
    && curl -fsSL https://deb.nodesource.com/setup_lts.x | bash - \
    && apt-get install -y nodejs \
    && apt-get clean && rm -rf /var/lib/apt/lists/*
