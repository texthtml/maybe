FROM php:8.6

COPY dev.sh /tmp/library-scripts/

USER root

ARG USERNAME=dev
ARG USER_UID=1000
ARG USER_GID=${USER_UID}

RUN groupadd --gid ${USER_GID} ${USERNAME} && \
    useradd -s /bin/bash --uid ${USER_UID} --gid ${USERNAME} -m ${USERNAME}

COPY --from=composer:2.11 /usr/bin/composer /usr/bin/composer

RUN apt-get update && export DEBIAN_FRONTEND=noninteractive && \
    bash /tmp/library-scripts/dev.sh "${USERNAME}"

RUN export DEBIAN_FRONTEND=noninteractive && apt-get update && \
    apt-get install -y libzip-dev && \
    docker-php-ext-install zip

# renovate: datasource=github-tags depName=xdebug/xdebug versioning=regex:^(?<major>\d+)\.(?<minor>\d+)\.(?<patch>\d+)(?<prerelease>[a-zA-Z]+\d*)?$
ARG XDEBUG_VERSION=3.5.3
RUN pecl install xdebug-${XDEBUG_VERSION} && docker-php-ext-enable xdebug

# renovate: datasource=github-releases depName=phpDocumentor/phpDocumentor extractVersion=^v(?<version>.+)$
ARG PHPDOCUMENTOR_VERSION=3.10.0
RUN curl -fsSLo /usr/bin/phpdoc https://github.com/phpDocumentor/phpDocumentor/releases/download/v${PHPDOCUMENTOR_VERSION}/phpDocumentor.phar && chmod +x /usr/bin/phpdoc

RUN mkdir /app && chown ${USERNAME}: /app

WORKDIR /app

USER ${USERNAME}
