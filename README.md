# plane-alert-home

The homepage at **<https://www.plane-alert.com/>**: what [Plane-Alert](https://github.com/sdr-enthusiasts/docker-planefence) is, how it works, what you need to run it, and live numbers from [plane-alert-db](https://github.com/sdr-enthusiasts/plane-alert-db). The aircraft list itself is searchable at [db.plane-alert.com](https://db.plane-alert.com/) ([plane-alert-db-web](https://github.com/sdr-enthusiasts/plane-alert-db-web)).

## Running it

```yaml
services:
  plane-alert-home:
    image: ghcr.io/sdr-enthusiasts/plane-alert-home:latest
    container_name: plane-alert-home
    restart: unless-stopped
    ports:
      - 8080:80
    environment:
      - UPDATE_INTERVAL=3h
    tmpfs:
      - /run:exec,size=64M
```

Then open `http://<host>:8080`. Images are built for amd64 and arm64.

| Variable | Default | What it does |
| --- | --- | --- |
| `UPDATE_INTERVAL` | `3h` | How often to check plane-alert-db for a new commit (any `sleep` duration) |

## How it works

The page is plain HTML, CSS and JavaScript in [`web/`](web), no build step. The aircraft, category and operator counts are worked out in the browser from `plane-alert-db.csv`, which a small service in the container downloads from GitHub whenever plane-alert-db has a new commit, so visitors never hit GitHub.

The screenshots in [`web/img/`](web/img) are from kx1t's station and real Plane-Alert posts on Discord, with the posting stations' names and avatars blurred. The light and dark screenshots follow the visitor's theme, and the alert shown is picked at random on each visit.

## License

[MIT](LICENSE)
