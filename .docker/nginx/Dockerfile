
ARG NGINX_CONF=http

# Pin the exact Nginx version and multi-platform digest for traceable Dependabot updates.
FROM nginx:1.31.10-alpine3.24@sha256:7fc0fb4af7bf006aeb31aea88069976060f8f0a0a86b667126742cc17f4e31ae

# Update Alpine packages to their latest available security fixes.
RUN apk update && apk upgrade --no-cache

ARG NGINX_CONF
ENV NGINX_PORT=80

COPY "conf.d/${NGINX_CONF}.conf" /etc/nginx/templates/default.conf.template

WORKDIR /var/www/html
