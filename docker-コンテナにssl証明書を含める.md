TUIがあるので dockerfileで完全にビルドするのは難しい。
コンテナをcommitするのが無難。
コンテナ起動時にcronも起動したい。

```
FROM nginx
COPY nginx.conf /etc/nginx
COPY conf.d/ /etc/nginx/conf.d/
RUN echo "deb http://ftp.debian.org/debian jessie-backports main" >> /etc/apt/sources.list && \
    apt-get update && \
    apt-get install -y certbot -t jessie-backports && \
    ln -s /etc/letsencrypt/live/ドメイン名/fullchain.pem /etc/nginx/server.crt && \
    ln -s /etc/letsencrypt/live/ドメイン名/privkey.pem /etc/nginx/server.key && \
    rm -rf /var/lib/apt/lists/*
```

```
$ docker run -ti --rm -p 80:80 443:443 イメージ名 bash
# certbot certonly --standalone -d ドメイン
$ docker commit コンテナ名 イメージ名
```