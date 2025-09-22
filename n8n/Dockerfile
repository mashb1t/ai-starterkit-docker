# Dockerfile.n8n-proxy
FROM n8nio/n8n:latest

USER root

# 1) put npm back into the stripped-down Alpine image
RUN apk add --no-cache npm

# 2) install global-agent globally
RUN npm install -g --unsafe-perm global-agent@3

# 3) let Node know where global modules live
ENV NODE_PATH=/usr/local/lib/node_modules

USER node
