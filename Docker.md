[![Build Status](https://travis-ci.com/ankitrgadiya/nnpy.svg?branch=master)](https://travis-ci.com/ankitrgadiya/nnpy)

For easier deployment, **nnpy** docker image can be used instead of manually
installing everything. The docker image is very lightweight and is based on
[Alpine Linux](https://www.alpinelinux.org/).

The repository includes a `Dockerfile` which can be used to build the docker
image manually. This can be done by simply running the following command in the
**nnpy** directory.

```bash
$ docker build -t nnpy .
```

Alternatively, you can pull the pre-built image from [Docker
Hub](https://hub.docker.com/r/ankitrgadiya/nnpy/).

```bash
$ docker pull ankitrgadiya/nnpy
```

As **nnpy** uses [SQLite](https://sqlite.org/) database to store data, you will
need a database in place which will be mounted inside Docker container before
actually running the container.

Once, you have the image pulled and SQLite database in place, to run the
container you can run the following command.

```bash
$ docker run -v /absolute/path/nnpy.db:/app/nnpy.db -p 8080:80 -d ankitrgadiya/nnpy
```

* `-v` option mounts the `nnpy.db` inside the container at `/app/nnpy.db`.
* `-p` option exposes port 80 of container and map it to port 8080 of the
  machine, effectively serving Pastebin at port 8080 of the local machine.
* `-d` option makes the container run in daemon mode.
