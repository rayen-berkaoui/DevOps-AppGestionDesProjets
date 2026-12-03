# ---------- Stage 1 : build the Angular app ----------
FROM node:24-alpine AS build
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
# The services call http://localhost:8080 directly. Inside Docker we route the
# API through nginx instead (/api -> backend container), so rewrite the base URL.
RUN grep -rl "http://localhost:8080" src/app/services | xargs sed -i "s#http://localhost:8080#/api#g" \
 && npm run build

# ---------- Stage 2 : serve the static files with nginx ----------
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist/frontend/browser /usr/share/nginx/html

EXPOSE 80
