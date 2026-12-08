# Build the React application with its API base path.
FROM public.ecr.aws/docker/library/node:18.14.2-alpine3.17 AS build
ARG REACT_APP_MOVIE_API_URL=/api
ENV REACT_APP_MOVIE_API_URL=${REACT_APP_MOVIE_API_URL}
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Serve the static application and proxy API requests to the in-cluster backend.
FROM public.ecr.aws/nginx/nginx:1.27-alpine
COPY --from=build /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
