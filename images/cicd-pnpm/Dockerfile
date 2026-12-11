FROM node:26.15.0-trixie

# Base tools come from the tools image (see images/tools/Dockerfile)
RUN --mount=type=bind,source=bricks,target=/tmp/bricks \
    --mount=type=bind,from=tools,source=/,target=/tools \
    bash -x /tmp/bricks/install-base-tools.sh && \
    bash -x /tmp/bricks/install-sonarqube-tools.sh && \
    bash -x /tmp/bricks/install-docker-tools.sh

RUN npm install pnpm@latest --global && \
    pnpm --version
