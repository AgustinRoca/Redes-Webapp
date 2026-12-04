# the-wall

Web front end for the Redes de la Información project at ITBA (first semester of 2021, group 12). It is a Nuxt 2 app
with Vuetify: a login page, a page that triggers a slow request on the API (`POST /process`) and a wall that lists the
posts returned by the API. Its server-side requests are logged with winston to `logs/info.log` and, optionally, to
Logstash, which the group used to feed an ELK stack.

The API is a separate project that is not in this repository.

Status: finished coursework, not maintained. Writing new posts from the wall is not implemented.

## Authors

- Nicolás Britos ([@nicobritos](https://github.com/nicobritos))
- Agustín Roca ([@AgustinRoca](https://github.com/AgustinRoca))

Forked from [nicobritos/uni-redes-webapp-2021c1](https://github.com/nicobritos/uni-redes-webapp-2021c1).

## Requirements

- Node.js 16 (see `.nvmrc`; Nuxt 2.15 uses webpack 4, which does not build on Node 17 or newer without
  `NODE_OPTIONS=--openssl-legacy-provider`)
- Yarn 1

## Build and run

```bash
# install the versions locked in yarn.lock
yarn install --frozen-lockfile

# dev server with hot reload on http://localhost:3000
yarn dev

# production build and server
yarn build
yarn start
```

The server listens on `0.0.0.0:3000`.

## Configuration

| Variable | Default | Use |
|----------|---------|-----|
| `API_URL` | `http://100.24.143.124:5000/` (the course deployment, no longer up) | Base URL of the API |
| `LOGSTASH_HOST` | unset | If set, logs are also sent to Logstash over TCP |
| `LOGSTASH_PORT` | `28777` | Logstash TCP port |

## Folders

- `pages/`: `index.vue` (heavy request button), `login.vue` and `posts.vue` (the wall)
- `layouts/`: page layout and error page; both log each server-side render
- `components/`: toolbar
- `middleware/`: redirects to the login page when not logged in
- `store/`: Vuex store with the session and the posts
- `plugins/`: exposes the incoming request to the app so the layouts can log the client IP

## License

[MIT](LICENSE.md)
