# Stage 1: Build React (Vite) static bundle
FROM node:20-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

ARG VITE_API=http://localhost:8080
ARG VITE_SERVER_URL=http://localhost:8080
ARG VITE_STRIPE_PUBLISH_KEY

ENV VITE_API=$VITE_API
ENV VITE_SERVER_URL=$VITE_SERVER_URL
ENV VITE_STRIPE_PUBLISH_KEY=$VITE_STRIPE_PUBLISH_KEY

COPY . .
RUN npm run build

# Stage 2: Serve static files with Nginx
FROM nginx:1.27-alpine AS runtime

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]