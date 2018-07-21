[![Build Status](https://travis-ci.com/ankitrgadiya/nnpy.svg?branch=master)](https://travis-ci.com/ankitrgadiya/nnpy)

**nnpy** can be easily put inside a [Docker](https://docker.com/) container. In fact, this repository contains a [Dockerfile](https://github.com/ankitrgadiya/nnpy/blob/master/Dockerfile) and a Docker image is available at Docker Hub to be pulled directly.

The Docker image is very small in size, about 25mb and is based on [Alpine Linux](https://alpinelinux.org/). The image can be exposed to Internet directly, but a more recommended approach would be to put it behind a proxy server like [Nginx](https://nginx.com/). A very popular Docker image [jwilder/nginx-proxy](https://github.com/jwilder/nginx-proxy) can also be used.

# Build

To build the Docker image for **nnpy**, run the following command. It will use the default `Dockerfile` to build docker image.

```bash
$ docker build -t nnpy .
```

# Usage

Before using Docker image, you need a [Sqlite](https://www.sqlite.org/) Database. In order to create a database, first install `sqlite` package. 

**Debian**
```bash
$ apt-get install sqlite3
```

**Alpine**
```bash
$ apk add sqlite
```

Once the package is installed, initiate a database and create `pastes` table in it. You can use [`nnpy.sql`](https://github.com/ankitrgadiya/nnpy/blob/master/nnpy.sql) file to easily do that.

```bash
$ cat nnpy.sql | sqlite nnpy.db
```

Now, the database is ready to be used. We will mount it inside the Docker container using Docker volume. To start Docker container run the following command in shell.

```bash
$ docker run -v /absolute/path/nnpy.db:/app/nnpy.db -p 8080:80 -d ankitrgadiya/nnpy
```

This command will fetch the Docker image if it is not already available on your system, then run the container using that image. `-v` option is used to mount database inside the container, `-p` option expose the port `80` and map it to port `8080` on the system and `-d` option starts container in daemon mode. Optionally a restart policy can be added using `--restart always`, which will automatically start container when Docker daemon starts. For more information on restart policy, check [this page](https://docs.docker.com/config/containers/start-containers-automatically/#use-a-restart-policy).

## Use with Nginx-proxy

To use the Docker image with [nginx-proxy](https://github.com/jwilder/nginx-proxy), run the following command.

```bash
$ docker run -v /absolute/path/nnpy.db:/app/nnpy.db -e VIRTUAL_HOST=example.com -d ankitrgadiya/nnpy
```

In this version, we skipped the `-p` option for exposing port. This is because nginx-proxy uses Docker socket to access the container and server it using it's own port. Additionally, an environment variable `VIRTUAL_HOST` is added using `-e` option, that tells nginx-proxy which host to serve the application.

:warning: Nginx-proxy limits `client_max_body_size` to 2M by deaful that means pastes larger then 2mb will not be supported. The fix is to add custom size into Nginx-proxy. See [this comment](https://github.com/jwilder/nginx-proxy/issues/981#issuecomment-355765223) for more details.