FROM busybox:1.36.1 AS builder
FROM node:20-buster

WORKDIR /opt/deploy

# Only copy what rush needs to install & build the server.
COPY rush.json ./
COPY common/config ./common/config
COPY common/scripts ./common/scripts
COPY common/autoinstallers ./common/autoinstallers
COPY packages/canonical-bridge-sdk ./packages/canonical-bridge-sdk
COPY packages/canonical-bridge-widget/package.json ./packages/canonical-bridge-widget/package.json
COPY apps/canonical-bridge-ui/package.json ./apps/canonical-bridge-ui/package.json
COPY apps/canonical-bridge-server ./apps/canonical-bridge-server
RUN node common/scripts/install-run-rush.js install -t canonical-bridge-server
# Rush's local build cache requires a Git repo, which is not part of the image.
RUN RUSH_BUILD_CACHE_ENABLED=0 node common/scripts/install-run-rush.js build -t canonical-bridge-server

COPY --from=builder /bin/sleep /usr/local/bin/sleep

WORKDIR /opt/deploy/apps/canonical-bridge-server

RUN useradd -u 9000 appuser
RUN chown -R appuser /opt/deploy/apps/canonical-bridge-server
USER appuser

EXPOSE 3000

ENV NODE_ENV production

CMD ["yarn", "start"]
