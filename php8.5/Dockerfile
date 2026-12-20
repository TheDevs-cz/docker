FROM dunglas/frankenphp:php8.5

ENV COMPOSER_ALLOW_SUPERUSER=1 \
    COMPOSER_MEMORY_LIMIT=-1 \
    COMPOSER_HOME="/.composer" \
    PHP_OPCACHE_VALIDATE_TIMESTAMPS=1 \
    PHP_DISPLAY_ERRORS=0 \
    PHP_OPCACHE_MAX_ACCELERATED_FILES=15000 \
    PHP_OPCACHE_MEMORY_CONSUMPTION=192 \
    PHP_OPCACHE_MAX_WASTED_PERCENTAGE=10 \
    SERVER_NAME=:80 \
    FRANKENPHP_WORKER="" \
    FRANKENPHP_WORKER_FILE="/app/public/index.php" \
    FRANKENPHP_WORKER_NUM="" \
    FRANKENPHP_WATCH="" \
    FRANKENPHP_WATCH_PATHS="./src/**/*.php ./config/**/*.{yaml,yml} ./templates/**/*.twig" \
    FRANKENPHP_CONFIG=""

# Sentry CLI: pinned, bump it on purpose. Unpinned, a nightly rebuild moved every app from v3 to v4 on its own
# (2026-12), and a later v4 drops the v3 syntax (`sentry-cli monitors run`) that the apps' cron jobs use.
# No update check: it calls api.github.com on every run, and each cron run is a fresh container, so the jobs of one
# server used up its 60 anonymous GitHub calls per hour.
ARG SENTRY_CLI_VERSION=4.8.0
ENV SENTRY_CLI_NO_UPDATE_CHECK=1

COPY wait-for-it.sh /usr/local/bin/wait-for-it
COPY bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint

RUN chmod +x /usr/local/bin/wait-for-it /usr/local/bin/docker-entrypoint \
    && mkdir -p /.composer /docker-entrypoint.d /etc/frankenphp/Caddyfile.d /data \
    && apt-get update && apt-get install -y --no-install-recommends \
        git \
        openssh-client \
        less \
        zip \
        ca-certificates \
        curl \
        lsb-release \
        gnupg \
        wget \
        nano \
        ghostscript \
        fonts-dejavu-core \
        fonts-dejavu-mono \
        fonts-droid-fallback \
        fonts-noto-mono \
        libheif-plugin-x265 \
        libjxr-tools \
        librsvg2-common \
        libwmf-0.2-7 \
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
        excimer \
    && curl -fsSL https://deb.nodesource.com/setup_lts.x | bash - \
    && apt-get install -y --no-install-recommends nodejs \
    && curl -fsSL https://sentry.io/get-cli/ | SENTRY_CLI_VERSION="$SENTRY_CLI_VERSION" bash \
    && sentry --version | grep -qF "$SENTRY_CLI_VERSION" \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

COPY Caddyfile /etc/caddy/Caddyfile
COPY static-cache.caddy /etc/caddy/static-cache.caddy
COPY php.ini /usr/local/etc/php/conf.d/99-app.ini

ENTRYPOINT ["docker-entrypoint"]
CMD ["frankenphp", "run", "--config", "/etc/caddy/Caddyfile"]
