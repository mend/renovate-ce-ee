# Build arg
ARG RENOVATE_IMAGE_TAG_SUFFIX

# renovate: datasource=docker depName=ghcr.io/renovatebot/renovate versioning=docker
ARG RENOVATE_IMAGE_VERSION=45.47.1
ARG RENOVATE_IMAGE=ghcr.io/renovatebot/renovate:${RENOVATE_IMAGE_VERSION}${RENOVATE_IMAGE_TAG_SUFFIX}
ARG RENOVATE_IMAGE_SLIM=ghcr.io/renovatebot/renovate:${RENOVATE_IMAGE_VERSION}

# renovate: datasource=npm depName=renovate
ARG MEND_RNV_RENOVATE_VERSION=45.47.1

# renovate: datasource=node depName=node
ARG NODE_VERSION=26.15.1

ARG NODE_IMAGE=node:26.15.1-trixie-slim@sha256:733cc443cf6497f7bbaa3e522c0367f36a806b53713eae68cbc28bfbc5e8849b

# common root dir
ARG APP_ROOT=/usr/src/mend

# UID used by Renovate starting with v39
ARG USER_ID=12021

# Common Release labels
ARG DESC_LABEL="This Docker image contains proprietary software from Mend.io."
ARG INFO_URL_LABEL="https://github.com/mend/renovate-ce-ee"
ARG MAINTAINER_LABEL="Mend.io"
ARG TITLE_LABEL="Renovate CE/EE"
ARG VENDOR_LABEL="Mend.io (White Source Ltd.)"

# --------------------------------------------------------------
# Stage 1 - Prepare Renovate base image
# --------------------------------------------------------------
FROM ${RENOVATE_IMAGE} AS base-renovate

# Labels
ARG DESC_LABEL
ARG INFO_URL_LABEL
ARG MAINTAINER_LABEL
ARG RELEASE_VERSION
ARG TITLE_LABEL
ARG VENDOR_LABEL

# Empty values are used for overwriting inherited labels.
# https://github.com/opencontainers/image-spec/blob/main/annotations.md#pre-defined-annotation-keys
# http://label-schema.org/rc1/#build-time-labels
LABEL maintainer=${MAINTAINER_LABEL} \
    org.label-schema.vcs-url="" \
    org.label-schema.version=${RELEASE_VERSION} \
    org.opencontainers.image.description=${DESC_LABEL} \
    org.opencontainers.image.licenses="" \
    org.opencontainers.image.source="" \
    org.opencontainers.image.title=${TITLE_LABEL} \
    org.opencontainers.image.url=${INFO_URL_LABEL} \
    org.opencontainers.image.vendor=${VENDOR_LABEL} \
    org.opencontainers.image.version=${RELEASE_VERSION}

ENV RELEASE_VERSION=${RELEASE_VERSION}

ENV MEND_RNV_WORKER_CLEANUP_DIRS="/tmp/renovate/cache, /tmp/renovate/repos, /home/ubuntu"

ENV DOCKERFILE_NODE_DEFAULT_PATH=/usr/bin/node_default

# Required permissions for future 'ln' and 'apt' calls
USER root

RUN apt-get update -y \
    && apt-get upgrade -y \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

RUN COERCED_NODE_VERSION=$(node -v | grep '^v26' | sed 's/^v//') && \
    ln -s /usr/local/renovate/node $DOCKERFILE_NODE_DEFAULT_PATH

# Validate the expected node runtime installation path used by the worker for executing the Renovate CLI
RUN $DOCKERFILE_NODE_DEFAULT_PATH --version


# --------------------------------------------------------------
# Stage 2 - Prepare shared CE and worker build image
# --------------------------------------------------------------
FROM ${RENOVATE_IMAGE_SLIM} AS base-general

ARG NODE_VERSION

# Labels
ARG DESC_LABEL
ARG INFO_URL_LABEL
ARG MAINTAINER_LABEL
ARG RELEASE_VERSION
ARG TITLE_LABEL
ARG VENDOR_LABEL

# Empty values are used for overwriting inherited labels.
# https://github.com/opencontainers/image-spec/blob/main/annotations.md#pre-defined-annotation-keys
# http://label-schema.org/rc1/#build-time-labels
LABEL maintainer=${MAINTAINER_LABEL} \
    org.label-schema.vcs-url="" \
    org.label-schema.version=${RELEASE_VERSION} \
    org.opencontainers.image.description=${DESC_LABEL} \
    org.opencontainers.image.licenses="" \
    org.opencontainers.image.source="" \
    org.opencontainers.image.title=${TITLE_LABEL} \
    org.opencontainers.image.url=${INFO_URL_LABEL} \
    org.opencontainers.image.vendor=${VENDOR_LABEL} \
    org.opencontainers.image.version=${RELEASE_VERSION}

ENV RELEASE_VERSION=${RELEASE_VERSION}

# Required permissions for future 'ln' and 'apt' calls
USER root

RUN apt-get update -y \
    && apt-get upgrade -y \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# renovate: datasource=node
RUN install-tool node $NODE_VERSION

# renovate: datasource=npm
RUN install-tool pnpm 12.30.1

# --------------------------------------------------------------
# Stage 3 - pnpm install --frozen-lockfile
# --------------------------------------------------------------
FROM base-general AS pnpm-install-frozen-lockfile

ARG APP_ROOT
ARG NODE_ENV=development

WORKDIR ${APP_ROOT}

COPY \
    package.json \
    pnpm-lock.yaml \
    pnpm-workspace.yaml \
    ./

# node-gyp needs python to build native modules (node-rdkafka).
# renovate: datasource=github-releases packageName=containerbase/python-prebuild
RUN install-tool python 3.15.2

RUN pnpm install --frozen-lockfile --prod

# --------------------------------------------------------------
# Stage 4 - build SQLite UUID extension
# --------------------------------------------------------------
FROM base-general AS sqlite-ext-builder

ARG APP_ROOT

WORKDIR ${APP_ROOT}

RUN apt-get update -y \
    && apt-get install -y gcc libsqlite3-dev \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

COPY ./resources/sqlite/uuid.c ./resources/sqlite/uuid.c

RUN gcc -O3 -fPIC -shared -o resources/sqlite/uuid.so resources/sqlite/uuid.c

# --------------------------------------------------------------
# Stage 5 - Renovate CE (defaults to slim)
# --------------------------------------------------------------
FROM base-renovate AS community

ARG APP_ROOT
ARG USER_ID

ARG MEND_RNV_RENOVATE_VERSION

WORKDIR ${APP_ROOT}

COPY webpack/ce/core/lib/model/sqlite/drizzle-sqlite/migrations ./core/lib/model/sqlite/drizzle-sqlite/migrations
COPY webpack/ce/core/lib/model/postgres/drizzle-postgres/migrations ./core/lib/model/postgres/drizzle-postgres/migrations
COPY webpack/ce/community.js ./src/community.js

COPY --from=pnpm-install-frozen-lockfile ${APP_ROOT}/node_modules ./node_modules
COPY --from=sqlite-ext-builder ${APP_ROOT}/resources/sqlite/uuid.so ./resources/sqlite/uuid.so

COPY ./edition/bootstrap/node_opts_exec.sh ./node_opts_exec.sh

COPY package.json pnpm-lock.yaml ./

RUN apt-get update \
    && apt-get install -y sqlite3 \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Verify that the default node is executable
RUN node_default -v

CMD [ "/usr/src/mend/node_opts_exec.sh", "node_default", "/usr/src/mend/src/community.js" ]

EXPOSE 3000

ENV RENOVATE_X_EXEC_GPID_HANDLE=true
ENV MEND_RNV_RENOVATE_VERSION=${MEND_RNV_RENOVATE_VERSION}
ENV MEND_RNV_SQLITE_EXTENSIONS_PATHS="$APP_ROOT/resources/sqlite/uuid.so"
ENV MEND_RNV_SQLITE_MIGRATIONS_DIR="$APP_ROOT/core/lib/model/sqlite/drizzle-sqlite/migrations"
ENV MEND_RNV_POSTGRES_MIGRATIONS_DIR="$APP_ROOT/core/lib/model/postgres/drizzle-postgres/migrations"

# Use the working dir Renovate cli expects
WORKDIR /usr/src/app

USER $USER_ID


# --------------------------------------------------------------
# Stage 6.1 - Prepare Renovate Enterprise server runtime base
# --------------------------------------------------------------
FROM ${NODE_IMAGE} AS base-server

ARG APP_ROOT
ARG BUILD_DIR
ARG USER_ID
ARG MEND_RNV_RENOVATE_VERSION

ARG DESC_LABEL
ARG INFO_URL_LABEL
ARG MAINTAINER_LABEL
ARG RELEASE_VERSION
ARG TITLE_LABEL
ARG VENDOR_LABEL

LABEL maintainer=${MAINTAINER_LABEL} \
    org.label-schema.version=${RELEASE_VERSION} \
    org.opencontainers.image.description=${DESC_LABEL} \
    org.opencontainers.image.title=${TITLE_LABEL} \
    org.opencontainers.image.url=${INFO_URL_LABEL} \
    org.opencontainers.image.vendor=${VENDOR_LABEL} \
    org.opencontainers.image.version=${RELEASE_VERSION}

ENV RELEASE_VERSION=${RELEASE_VERSION}

WORKDIR ${APP_ROOT}

# curl also supplies libcurl4t64 for node-rdkafka.
RUN apt-get update \
    && apt-get install -y --no-install-recommends sqlite3 ca-certificates curl \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# --------------------------------------------------------------
# Stage 6.2 - Build server dependencies and SQLite UUID extension
# --------------------------------------------------------------
FROM base-server AS server-builder

RUN apt-get update \
    && apt-get install -y --no-install-recommends g++ make python3 pkg-config libsqlite3-dev libcurl4-openssl-dev \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./

# Node 25+ no longer bundles corepack
# renovate: datasource=npm depName=pnpm
ARG PNPM_VERSION=12.30.1
RUN npm install --global pnpm@${PNPM_VERSION} \
    && pnpm install --frozen-lockfile --prod

COPY ./resources/sqlite/uuid.c ./resources/sqlite/uuid.c

RUN gcc -O3 -fPIC -shared -o resources/sqlite/uuid.so resources/sqlite/uuid.c

# --------------------------------------------------------------
# Stage 6.3 - Build Renovate Enterprise server image
# --------------------------------------------------------------
FROM base-server AS ee-server

COPY webpack/ee/core/lib/model/sqlite/drizzle-sqlite/migrations ./core/lib/model/sqlite/drizzle-sqlite/migrations
COPY webpack/ee/core/lib/model/postgres/drizzle-postgres/migrations ./core/lib/model/postgres/drizzle-postgres/migrations
COPY webpack/ee/enterprise-server.js ./src/enterprise-server.js

COPY --from=server-builder ${APP_ROOT}/node_modules ./node_modules
COPY --from=server-builder ${APP_ROOT}/resources/sqlite/uuid.so ./resources/sqlite/uuid.so

COPY ./edition/bootstrap/node_opts_exec.sh ./node_opts_exec.sh

COPY package.json pnpm-lock.yaml ./

CMD [ "./node_opts_exec.sh", "node", "src/enterprise-server.js" ]

EXPOSE 3000

ENV MEND_RNV_RENOVATE_VERSION=${MEND_RNV_RENOVATE_VERSION}
ENV MEND_RNV_SQLITE_EXTENSIONS_PATHS="$APP_ROOT/resources/sqlite/uuid.so"
ENV MEND_RNV_SQLITE_MIGRATIONS_DIR="$APP_ROOT/core/lib/model/sqlite/drizzle-sqlite/migrations"
ENV MEND_RNV_POSTGRES_MIGRATIONS_DIR="$APP_ROOT/core/lib/model/postgres/drizzle-postgres/migrations"

USER $USER_ID


# --------------------------------------------------------------
# Stage 7 - Renovate EE worker (defaults to slim)
# --------------------------------------------------------------
FROM base-renovate AS ee-worker

ARG APP_ROOT
ARG BUILD_DIR
ARG USER_ID

WORKDIR ${APP_ROOT}

COPY webpack/ee/enterprise-worker.js ./src/enterprise-worker.js
COPY --from=pnpm-install-frozen-lockfile ${APP_ROOT}/node_modules ./node_modules

COPY ./edition/bootstrap/node_opts_exec.sh ./node_opts_exec.sh

COPY package.json pnpm-lock.yaml ./

# Verify that the default node is executable
RUN node_default -v

CMD [ "/usr/src/mend/node_opts_exec.sh", "node_default", "/usr/src/mend/src/enterprise-worker.js" ]

EXPOSE 3000

ENV RENOVATE_X_EXEC_GPID_HANDLE=true

# Use the working dir Renovate cli expects
WORKDIR /usr/src/app

USER $USER_ID
