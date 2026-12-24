# Image officielle, légère, version précisée même que la ci
FROM node:26-alpine
# Correctifs de sécurité publiés depuis la construction de l'image de base
RUN apk upgrade --no-cache

ENV NODE_ENV=production
WORKDIR /app

# Dépendances d'abord : cette couche reste en cache
COPY package*.json ./
# Production seulement, sans scripts d'installation ; npm ne sert qu'à installer, on le retire ensuite
RUN npm ci --omit=dev --ignore-scripts && npm cache clean --force \
 && rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx \
           /opt/yarn-* /usr/local/bin/yarn /usr/local/bin/yarnpkg

# Le code, qui change souvent, en dernier
COPY src ./src

USER node

# Version fournie au build, puis gravée dans l'image
ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION \
    PORT=3000
EXPOSE 3000
CMD ["node", "src/server.js"]