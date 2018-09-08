Nnpy is a very simple Pastebin and a clone of [nnmm](https://nnmm.nl/). It
is implemented in [Python 3](https://www.python.org/) and uses the
[Flask](http://flask.pocoo.org/) web framework. To store data, it uses the
[SQLite](https://www.sqlite.org/) database. It does not include a form to
submit data. Instead, it relies on other software to send *POST* request
directly.

A simple example of pasting the output of `ls` command to Nnpy using
`curl`.

```bash
$ ls -l | curl --data-urlencode c@- https://example.com
https://example.com/U01mj
```

Another example of pasting the contents of a plain text file to nnpy by
redirecting the input to `curl` command.

```bash
$ curl --data-urlencode c@- https://exampe.com < plain.txt
https://example.com/jSnn4
```

# License

[BSD 3-Clause](https://github.com/ankitrgadiya/nnpy/blob/master/LICENSE) License