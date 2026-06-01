FROM node:lts-alpine

ENV COMPOSER_ALLOW_SUPERUSER=1

RUN set -x \
    && sed -ri "s/https?:\/\/dl-cdn\.alpinelinux\.org/https:\/\/mirror.yandex.ru\/mirrors/g" /etc/apk/repositories \
    && apk add --no-cache \
        sudo \
        git \
        shadow \
        tzdata

RUN npm install --global gulp-cli \
    && rm -rf /tmp/*
