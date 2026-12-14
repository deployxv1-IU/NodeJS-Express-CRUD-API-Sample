# NodeJS Express CRUD API Sample

A small REST API built with Node.js and Express. It keeps user records in memory, so records are lost when the server restarts.

## Requirements

- Node.js 24 LTS
- npm

## Run locally

```sh
npm ci
npm start
```

The server uses `PORT` when set and otherwise listens on port 3000. It binds to `0.0.0.0` so it is reachable from a container network.

## Endpoints

- `GET /health` returns `200` with `{"status":"ok"}`.
- `GET /users` returns the in-memory user list.
- `GET /users/:id` returns a user or `404`.
- `POST /users` creates a user from the JSON request body and returns `201`.
- `PUT /users/:id` updates a user or returns `404`.
- `DELETE /users/:id` removes a user and returns `204`.

For example, create and retrieve a user:

```sh
curl -i -X POST http://localhost:3000/users \
  -H 'Content-Type: application/json' \
  -d '{"id":"1","name":"Ada"}'
curl http://localhost:3000/users/1
```

## Docker

```sh
docker build -t nodejs-express-crud-api .
docker run --rm -p 3000:3000 nodejs-express-crud-api
```

The image uses `npm ci` and exposes the health endpoint at `/health`. The API uses in-memory storage and is intended as a simple sample.

## License

MIT
