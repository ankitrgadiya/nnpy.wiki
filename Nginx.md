Once the installation is done, a proxy server can be used to forward requests to **nnpy** server. This section provides information to configure Nginx as a proxy server under Debian.

Add a new file named `nnpy` under `/etc/nginx/sites-available/` directory for **nnpy** with the following content and modify the necesarry things.

```nginx
server {
        listen 80;

	# SSL
        # listen 443 ssl;
        # ssl_certificate /etc/nginx/certs/debian/final.crt;
        # ssl_certificate_key /etc/nginx/certs/debian/debian.key;
        # ssl_client_certificate /etc/nginx/certs/debian/client-ca.crt;
        # ssl_verify_client optional;

        server_name example.com;

        location / {
                include /etc/nginx/uwsgi_params;
                uwsgi_pass unix:/var/run/nnpy.sock;
        }
}
```

To enable it so that Nginx can see and process it, you will need to create a symlink to this file in `/etc/nginx/sites-enabled/` directory.

```bash
$ ln -s /etc/nginx/sites-enabled/nnpy /etc/nginx/sites-available/nnpy
```

Once enabled it is always a good thing to verify configuration for errors, which can be done by simply running nginx command with `-t` option.

```bash
$ nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Now just reload the server and Pastebin will be up and running.

```bash
$ service nginx reload
```