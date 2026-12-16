FROM alpine:3.24

RUN addgroup -g 1000 nginx \
    && adduser -u 1000 -G nginx -s /bin/sh -D nginx
RUN apk update && \
    apk upgrade && \
    apk add --no-cache \
        nginx
COPY --chmod=0775 --chown=nginx:nginx ./1.30.2/nginx.conf /etc/nginx/nginx.conf   
COPY --chmod=0775 --chown=nginx:nginx ./default.conf /etc/nginx/conf.d/defualt.conf
COPY --chmod=0775 --chown=nginx:nginx index.html /usr/share/nginx/html/index.html
USER nginx
CMD ["nginx", "-g", "daemon off;"] 
        