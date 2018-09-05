To setup **nnpy** on your server, you will need following packages under
[Debian](https://debian.org/) system (or similar packages for other
distributions).

* virtualenv
* python3
* sqlite3
* python3-dev (Build Only)
* build-essential (Build Only)

Once, you have the aforementioned packages installed, create a virtual
environment under the root directory of **nnpy** and activate it.

```bash
$ virtualenv -p python3 env/
Already using interpreter /usr/bin/python3
Using base prefix '/usr'
New python executable in /app/env/bin/python3
Also creating executable in /app/env/bin/python
Installing setuptools, pkg_resources, pip, wheel...done.
$ source env/bin/activate
```

Now, install the dependencies of **nnpy**:

* flask
* uwsgi

```bash
(env) $ pip3 install -r requirements.txt
```

The packages marked as "Build Only" in the required packages list are required
to build the dependencies and can be removed once the dependencies are
installed.

Now we need to create a database with the `pastes` table with two columns for
`id` and `data`.

```bash
$ cat nnpy.sql | sqlite3 nnpy.db
```

Now, once the dependencies are in place, **nnpy** is ready to run. It can be
run either directly, which means it will start the web server, or can be setup
to create a UNIX socket which can be used by proxy servers like
[Nginx](https://www.nginx.org/) to proxy the web requests to **nnpy**. This can
be configured by editing the `wsgi.ini` file which is included in the
repository. The default setup will run it in `http` mode and start web server
which will listen at port 5000.

To test the `uwsgi` in place you can run the following command under the
directory.

```bash
(env) $ uwsgi --ini wsgi.ini
```

`uwsgi` can be control by [Systemd](https://en.wikipedia.org/wiki/Systemd) by
adding a  service file (after making appropriate changes) to systemd.

```ini
[Unit]
Description=nnpy paste
After=network.target

[Service]
WorkingDirectory=/path/to/nnpy/
Environment='PATH=/path/to/nnpy/env/bin'
ExecStart=/path/to/nnpy/env/bin/uwsgi --ini nnpy.ini
Restart=on-failure
RestartSec=5s
KillSignal=SIGQUIT
Type=notify
StandardError=syslog
NotifyAccess=all
Group=www-data

[Install]
WantedBy=multi-user.target
```

Note: To install the service, you will need root permissions.

To install the service, copy the above file after making changes as required,
to `/etc/systemd/system/` folder.

```bash
$ cp nnpy.service /etc/systemd/system/
```

Once, the service file is added in the systemd folder, you need to reload
systemd daemon in order for it to recognise the `nnpy.service` file.

```bash
$ sudo systemctl daemon-reload
```

After installation is done, the web app can be run by executing the following
command.

```bash
$ sudo service nnpy start
```

To set the service to run on boot, execute the following command.

```bash
$ sudo systemctl enable nnpy.service
```
