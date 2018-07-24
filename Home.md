# nnpy

**nnpy** is a very simple implementation of [Pastebin](https://en.wikipedia.org/wiki/Pastebin) service. It is a Python based web application with [Flask](http://flask.pocoo.org/) framework, which is inspired by [nnmm](https://nnmm.nl/) which is originally implemented in PHP. It uses [Sqlite](https://www.sqlite.org/index.html) database to store and retrieve data.

**nnpy** is very small in size and therefore, do not have a built-in web form to post data. However, it relies on tools like [cURL](https://en.wikipedia.org/wiki/CURL) to send *POST* requests directly to the web server with data. To post something to **nnpy** server following commands can be executed.

```bash
$ <cmd> | curl --data-urlencode c@- "https://example.com/"
$ curl --data-urlencode c@- "https://example.com/" < file.txt
```

In response to the above request, server will respond with a url string with base url, followed by 5 randomly generated characters. On visiting this url, data can be retrieved from the server.

# License

[BSD 3-Clause](https://github.com/ankitrgadiya/nnpy/blob/master/LICENSE) License