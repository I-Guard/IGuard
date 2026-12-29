# syntax=docker/dockerfile:1
FROM node:22-alpine AS build
WORKDIR /app
# .npmrc carries legacy-peer-deps, which the lock file was generated with; npm ci fails without it.
COPY package.json package-lock.json .npmrc ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:1.30-alpine-slim
# Pick up Alpine security fixes released after the base image was built.
RUN apk upgrade --no-cache
COPY nginx.conf /etc/nginx/nginx.conf
COPY iguard-proxy.conf /etc/nginx/iguard-proxy.conf
COPY --from=build /app/dist /usr/share/nginx/html
# nginx.conf listens on 8080 and writes only to /tmp, so the unprivileged nginx user is enough.
USER 101
EXPOSE 8080
HEALTHCHECK --interval=15s --timeout=3s CMD wget -qO- http://127.0.0.1:8080/healthz || exit 1
