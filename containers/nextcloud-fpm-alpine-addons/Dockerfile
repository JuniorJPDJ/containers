# platforms: linux/amd64,linux/arm64,linux/arm/v7,linux/386,linux/ppc64le,linux/s390x
# renovate: datasource=docker depName=nextcloud extractVersion=^(?<version>.*)-fpm-alpine$
# app_version: 33.0.11
# revision: 3
# description: Nextcloud fpm alpine image with addons (ffmpeg, smb support, imap support)
FROM  nextcloud:33.0.11-fpm-alpine@sha256:f09c7ca965a7922de3681ca69ba2b6a8f95323dfcd27a9e4e2d510bdee149d0d

# renovate: datasource=repology depName=alpine_3_24/ffmpeg versioning=loose
ARG   FFMPEG_VERSION="8.1.3-r0"
# renovate: datasource=repology depName=alpine_3_24/samba-client versioning=loose
ARG   SAMBA_VERSION="4.23.8-r0"
# renovate: datasource=repology depName=alpine_3_24/imap-dev versioning=loose
ARG   IMAP_VERSION="2007f-r16"
# renovate: datasource=repology depName=alpine_3_24/krb5-dev versioning=loose
ARG   KRB5_VERSION="1.22.3-r0"
# renovate: datasource=repology depName=alpine_3_24/openssl-dev versioning=loose
ARG   OPENSSL_VERSION="3.5.10-r0"


COPY  fpm.conf /usr/local/etc/php-fpm.d/z_nextcloud_fpm.conf
COPY  php.ini /usr/local/etc/php/conf.d/z_nextcloud_php.ini

RUN   set -ex; \
      apk add --no-cache \
        ffmpeg=${FFMPEG_VERSION} \
        samba-client=${SAMBA_VERSION}

RUN   set -ex; \
      apk add --no-cache --virtual .build-deps \
        $PHPIZE_DEPS \
        imap-dev=${IMAP_VERSION} \
        krb5-dev=${KRB5_VERSION} \
        openssl-dev=${OPENSSL_VERSION} \
        samba-dev=${SAMBA_VERSION} \
      && \
      pecl install imap && \
      docker-php-ext-enable imap && \
      pecl install smbclient && \
      docker-php-ext-enable smbclient && \
      runDeps="$( \
        scanelf --needed --nobanner --format '%n#p' --recursive /usr/local/lib/php/extensions \
          | tr ',' '\n' \
          | sort -u \
          | awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' \
      )" && \
      apk add --virtual .nextcloud-phpext-rundeps $runDeps && \
      apk del .build-deps
