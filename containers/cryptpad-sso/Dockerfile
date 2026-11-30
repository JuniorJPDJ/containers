# platforms: linux/amd64,linux/arm64
# renovate: datasource=docker depName=cryptpad/cryptpad versioning=loose extractVersion=^version-(?<version>.*)$
# app_version: 2026.10.2
# revision: 1
# description: CryptPad with SSO plugin preinstalled
FROM  cryptpad/cryptpad:version-2026.10.2@sha256:c5c4104eaa39e11382ea3151c3c90a5533fafa277971b0db6f6c98987477b408

# renovate: datasource=github-tags depName=cryptpad/sso
ARG   CRYPTPAD_SSO_PLUGIN_VERSION="1.0.0"

ADD   --chown=cryptpad:cryptpad \
      https://github.com/cryptpad/sso.git#${CRYPTPAD_SSO_PLUGIN_VERSION} lib/plugins/sso
RUN   cd lib/plugins/sso && \
      npm ci --omit=dev && \
      rm -rf /cryptpad/.npm
