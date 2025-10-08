### STAGE 1: Build ###
FROM node:24-alpine AS build
WORKDIR /app
COPY . .

# Upgrade npm (optional — Node 20 comes with compatible npm already)
RUN npm install -g npm@latest

RUN npm config set registry https://registry.npmjs.org/
RUN npm set fetch-timeout 60000
RUN npm set fetch-retries 5

RUN npm install --force
RUN npm run build

### STAGE 2: Run ###
FROM nginx:stable-alpine
COPY .docker/nginx.conf /etc/nginx/conf.d/default.conf
RUN mkdir -p /etc/nginx/ssl
COPY ssl/server* /etc/nginx/ssl/
COPY --from=build /app/dist/spa /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
