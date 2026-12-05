# syntax=docker/dockerfile:1
# The tag keeps Dependabot on Node 24 Alpine (a digest alone follows `latest`, which moved to Node 26).
FROM node:26-alpine@sha256:6bd9ab43c0ec0190ca7b2d193906cb8b7edf6e7f4afa43ddeccd6452710bffb5 AS build
WORKDIR /build
COPY package.json package-lock.json ./
RUN npm ci --ignore-scripts
COPY . .
RUN npx ng build

# The tag keeps Dependabot on the Alpine variant (a digest alone follows `latest`, which is Debian).
FROM nginxinc/nginx-unprivileged:1.31-alpine@sha256:b5047b9b76845eac124358373c6852377c52e4b05834a47647e955dd91cb8f1e
COPY --from=build /build/dist/frontend/browser /usr/share/nginx/html
# Fixed packages that the pinned base image does not have yet (openssl, zlib, musl, brotli, curl, libexpat, libxslt); Dependabot moves the base forward.
USER root
RUN apk upgrade --no-cache libcrypto3 libssl3 zlib musl musl-utils brotli-libs curl libcurl libexpat libxslt libxml2
# Minimum version: forces this layer to rebuild (the CI GHA cache kept an older libxml2) and fails the build if the repo lacks the fix.
RUN apk add --no-cache "libxml2>=2.13.9-r5" "libssl3>=3.5.9-r2" "libcrypto3>=3.5.9-r2" "busybox>=1.37.0-r32" "busybox-binsh>=1.37.0-r32" "ssl_client>=1.37.0-r32"
# Config baked into the image: nothing to mount, so the same image runs from compose or Portainer.
COPY nginx/default.conf.template /etc/nginx/templates/default.conf.template
COPY nginx/security-headers.conf /etc/nginx/security-headers.conf
COPY --chmod=755 nginx/40-addon.sh /docker-entrypoint.d/40-addon.sh
USER 101
HEALTHCHECK --interval=15s --timeout=5s --retries=3 CMD ["wget", "-qO-", "http://127.0.0.1:8080/healthz"]
