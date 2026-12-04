# platforms: linux/amd64,linux/386,linux/arm64,linux/arm/v7,linux/arm/v6,linux/ppc64le,linux/s390x
# renovate: datasource=repology depName=alpine_3_24/rsync versioning=loose extractVersion=^(?<version>.*)-r\d+$
# app_version: 3.5.2
# revision: 3
# description: Rsync running in cron, with ability to be just used as rsync when running with overwritten command
FROM  alpine:3.25.0@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc

# renovate: datasource=repology depName=alpine_3_24/rsync versioning=loose
ARG   RSYNC_VERSION="3.5.2-r1"


RUN   apk add --no-cache \
        rsync=${RSYNC_VERSION} \
      && \
      rm -rf /var/cache/apk/* && \
      echo "nobody" > /etc/crontabs/cron.update

COPY  crontab /etc/crontabs/nobody

CMD   echo Starting cron && \
      /usr/sbin/crond -f
