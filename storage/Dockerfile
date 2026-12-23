# Home Assistant builds this add-on locally. It fetches the app source for the
# release that matches this add-on's version, builds it, and runs it.
ARG BUILD_VERSION=0.3.3
FROM node:24-alpine AS build
ARG BUILD_VERSION
RUN apk add --no-cache git
# Prefer the release tag; if it isn't on GitHub, build the commit this release was made from.
ARG BUILD_COMMIT=a799d0d7c59075ce176da0e9949d5b0143810017
RUN git clone --depth 1 --branch "v${BUILD_VERSION}" https://github.com/gorick1/storage.git /src \
 || (git clone https://github.com/gorick1/storage.git /src && git -C /src checkout "${BUILD_COMMIT}")
WORKDIR /src
RUN npm ci && npm run build && npm prune --omit=dev

FROM node:24-alpine
ENV NODE_ENV=production PORT=3000 DATA_DIR=/data BODY_SIZE_LIMIT=60M
WORKDIR /app
COPY --from=build /src/build ./build
COPY --from=build /src/node_modules ./node_modules
COPY --from=build /src/package.json /src/docker-entrypoint.mjs ./
EXPOSE 3000
CMD ["node", "--disable-warning=ExperimentalWarning", "docker-entrypoint.mjs"]
