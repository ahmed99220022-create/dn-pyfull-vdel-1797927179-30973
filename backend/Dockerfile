FROM node:26.14.0-alpine@sha256:454d0b047f8c94058fee4e5c4c05c6ff84eb61989321c334cbb6f343f295a9eb AS build
WORKDIR /app
COPY package*.json ./
# Install scripts OFF in build (tsc needs no native code).
RUN npm ci --ignore-scripts
COPY . .
RUN npm run build

FROM node:26.14.0-alpine@sha256:454d0b047f8c94058fee4e5c4c05c6ff84eb61989321c334cbb6f343f295a9eb
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
# Install scripts OFF, then rebuild ONLY allowlisted bcrypt.
RUN npm ci --omit=dev --ignore-scripts && npm rebuild bcrypt && npm cache clean --force
COPY --from=build /app/dist ./dist
# Ultimate-infra: run unprivileged. mail-outbox is the only path the
# app writes (dev/fallback mail sink) — pre-create it owned by node
# so dropping root cannot break that fallback.
RUN mkdir -p /app/mail-outbox && chown -R node:node /app
USER node
EXPOSE 3000
# Liveness only (/health never touches the DB); readiness is
# /health/ready for external probes. Uses Node's fetch — no curl/wget
# in the image. Platforms may override/ignore this; harmless either way.
HEALTHCHECK --interval=30s --timeout=5s --start-period=40s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:'+(process.env.PORT||3000)+'/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"
CMD ["node", "dist/main.js"]
