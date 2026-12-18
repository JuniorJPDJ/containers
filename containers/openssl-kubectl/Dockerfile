# platforms: linux/amd64,linux/arm64,linux/arm/v7
# renovate: datasource=repology depName=alpine_3_25/kubectl versioning=loose extractVersion=^(?<version>.*)-r\d+$
# app_version: 1.37.4
# revision: 1
# description: Small image with kubectl and openssl designed as a helper for kubernetes hook jobs
FROM  alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

# renovate: datasource=repology depName=alpine_3_25/openssl versioning=loose
ARG   OPENSSL_VERSION="3.5.10-r0"
# renovate: datasource=repology depName=alpine_3_25/kubectl versioning=loose
ARG   KUBECTL_VERSION="1.37.4-r0"
# renovate: datasource=repology depName=alpine_3_25/jq versioning=loose
ARG   JQ_VERSION="1.8.2-r0"
# renovate: datasource=repology depName=alpine_3_25/yq-go versioning=loose
ARG   YQ_VERSION="4.54.1-r1"
# renovate: datasource=repology depName=alpine_3_25/bash versioning=loose
ARG   BASH_VERSION="5.3.9-r2"
# renovate: datasource=repology depName=alpine_3_25/prometheus versioning=loose
ARG   PROMETHEUS_VERSION="3.13.5-r0"
# renovate: datasource=repology depName=alpine_3_25/openssh versioning=loose
ARG   OPENSSH_VERSION="10.6_p2-r0"
# renovate: datasource=repology depName=alpine_3_25/coreutils versioning=loose
ARG   COREUTILS_VERSION="9.11-r3"

RUN   apk add --no-cache \
        openssl=${OPENSSL_VERSION} \
        kubectl=${KUBECTL_VERSION} \
        jq=${JQ_VERSION} \
        yq-go=${YQ_VERSION} \
        bash=${BASH_VERSION} \
        prometheus=${PROMETHEUS_VERSION} \
        openssh-client=${OPENSSH_VERSION} \
        coreutils=${COREUTILS_VERSION} \
      && \
      rm -rf /var/cache/apk/* && \
      rm /usr/bin/prometheus    # unneccessary 130MB, we want just promtool
