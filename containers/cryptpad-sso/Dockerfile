# platforms: linux/amd64,linux/arm64
# renovate: datasource=docker depName=cryptpad/cryptpad versioning=loose extractVersion=^version-(?<version>.*)$
# app_version: 2026.10.2
# revision: 2
# description: CryptPad with SSO plugin preinstalled
FROM  cryptpad/cryptpad:version-2026.10.2@sha256:b6755f9337ffbf84636ab76031362896547ade43cab5c56023132b592d9486e7

# renovate: datasource=github-tags depName=cryptpad/sso
ARG   CRYPTPAD_SSO_PLUGIN_VERSION="1.0.0"

ADD   --chown=cryptpad:cryptpad \
      https://github.com/cryptpad/sso.git#${CRYPTPAD_SSO_PLUGIN_VERSION} lib/plugins/sso
RUN   cd lib/plugins/sso && \
      npm ci --omit=dev && \
      rm -rf /cryptpad/.npm
