# Runtime image for demo-platform.
#
# The CI pipeline builds the static bundle on the runner (npm ci && npm run build)
# BEFORE running `docker build`, so this image only serves the pre-built dist/.
# Build locally with:  npm ci && npm run build && docker build -t demo-platform .
FROM nginx:stable-alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY dist/ /usr/share/nginx/html/

EXPOSE 80
