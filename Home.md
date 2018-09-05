# Nnpy

**Nnpy** is a very simple Pastebin server and a clone of
[nnmm](https://nnmm.nl/). It is written in [Python 3](https://www.python.org/)
and uses [Flask](http://flask.pocoo.org/) web framework. To store data, it
relies on [SQLite](https://www.sqlite.org/) database. It differs from
traditional pastebin servers in the way of pasting data as it do not include a
form to submit data. It relies on other software to send *POST* request
directly which it processes and returns back a url string with some random
letters which acts as a key to retrive data from the database when it receives
*GET* request at that url.

A very simple example of piping output of `ls` command to `curl` which sends it
to **nnpy**.

```bash
$ ls -l | curl --data-urlencode c@- https://example.com
https://example.com/U01mj
```

Another example of pasting the contents of a plain text file by redirecting the
input to `curl` command.

```bash
$ curl --data-urlencode c@- https://exampe.com < plain.txt
https://example.com/jSnn4
```

# License

[BSD 3-Clause](https://github.com/ankitrgadiya/nnpy/blob/master/LICENSE) License