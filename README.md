# router-example

An example of the [router](https://github.com/lerta-lang/router) package for [Lerta](https://lerta.org): a small JSON API of notes, kept in memory. It shows how a program depends on a package and uses it; it is not an application to deploy.

```sh
lerta run main.lerta
```

Then, from another terminal:

```sh
curl -d '{"title": "buy milk", "tags": ["home"]}' localhost:8080/notes
curl localhost:8080/notes
curl 'localhost:8080/notes?tag=home'
curl localhost:8080/notes/1
curl -X DELETE localhost:8080/notes/1
```

`package.llit` names the router by its URL and version; the first build fetches it into Lerta's cache and records its hash in `package.lock`.

## License

MIT or Apache-2.0, at your option.
