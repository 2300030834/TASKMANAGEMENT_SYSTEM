# frontend/Dockerfile (Vite or similar)
# Stage 1: build
FROM node:18 AS build
WORKDIR /app

# copy package files first for better caching
COPY package*.json ./
RUN npm install --legacy-peer-deps

# copy rest and build
COPY . .
RUN npm run build

# Stage 2: serve with nginx
FROM nginx:alpine
# remove default site
RUN rm -rf /usr/share/nginx/html/*
COPY --from=build /app/dist /usr/share/nginx/html

# optional: expose port 80
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]