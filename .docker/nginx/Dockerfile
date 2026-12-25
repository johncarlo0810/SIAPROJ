
ARG NGINX_CONF=http

# Pin the exact Nginx version and multi-platform digest for traceable Dependabot updates.
FROM nginx:1.31.11-alpine3.24@sha256:25a0ee122bb000ec1286aa01f6dd34c8e01fb1a2c730e723398c513093cdc2c8

# Update Alpine packages to their latest available security fixes.
RUN apk update && apk upgrade --no-cache

ARG NGINX_CONF
ENV NGINX_PORT=80

COPY "conf.d/${NGINX_CONF}.conf" /etc/nginx/templates/default.conf.template

WORKDIR /var/www/html
