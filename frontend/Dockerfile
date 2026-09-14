# ─── STAGE 1: Build React App ────────────────────────
FROM node:20-alpine AS build
WORKDIR /app

# Copy package files first (for Docker caching)
COPY package.json package-lock.json ./
RUN npm ci --silent

# Copy source and build
COPY . .
RUN npm run build \
	&& printf 'window.__ENV__ = { VITE_API_URL: "${VITE_API_URL}" };' > dist/env.js.template

# ─── STAGE 2: Serve with Nginx ────────────────────────
FROM nginx:alpine AS runtime

# Install envsubst for runtime templating
RUN apk add --no-cache gettext

# Copy Nginx config
COPY default.conf.template /etc/nginx/templates/default.conf.template

# Copy React build output (includes env.js.template)
COPY --from=build /app/dist /usr/share/nginx/html

# Create entrypoint to render env.js from env vars at container start
RUN printf '#!/bin/sh\nset -e\nif [ -f /usr/share/nginx/html/env.js.template ]; then\n  envsubst < /usr/share/nginx/html/env.js.template > /usr/share/nginx/html/env.js\nfi\nexec nginx -g "daemon off;"\n' > /docker-entrypoint.sh \
	&& chmod +x /docker-entrypoint.sh

EXPOSE 80
ENTRYPOINT ["/docker-entrypoint.sh"]
