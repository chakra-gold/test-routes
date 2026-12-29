# test fillet

Small REST test (package `fillet-rest`) that asks Google Maps for driving directions through a list of stops. A
[Koa 2](https://koajs.com) server on port 1337 with two routes:

| Route | What it does |
| --- | --- |
| `GET /` | returns `{ "hello": "world" }` |
| `POST /route` | takes `origin` (string), `destination` (string) and `waypoints` (array) in the body and returns the result of [`google-maps-direction`](https://www.npmjs.com/package/google-maps-direction), with the waypoints joined by `\|` |

A missing or wrong field returns `{ "error": N, "message": "..." }`: 2 for `origin`, 3 for `destination`, 4 for
`waypoints`.

## Recap (2018)

- **Jan 17, 2018:** initial commit (MIT license, `.gitignore`) and, the same day, the "test fillet" server.
- **Status:** inactive, no commits since Jan 17, 2018. History in [`CHANGELOG.md`](CHANGELOG.md).

## Stack

Node.js · Koa 2 · `koa-router` · `koa-body` · `google-maps-direction`.

## Run

Tested on Node v9.4.0. `npm start` runs `nodemon index.js`, and `nodemon` is not in the dependencies, so install it
globally first (or run `node index.js`).

```sh
$ npm i
$ npm start      # Server listening on port: 1337
```

Example request:

```sh
$ curl -X POST http://localhost:1337/route \
    -H 'Content-Type: application/json' \
    -d '{"origin": "A", "destination": "B", "waypoints": ["C", "D"]}'
```

## License

[MIT](LICENSE).
