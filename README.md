# docker-cleanup

Clean unused Docker images volumes networks

A small dependency-free docker cheatsheet with **20 entries** — one page each, plus a
searchable index.

## Contents

- [docker build -t app:dev .](entries/01-docker-build-t-app-dev.html)
- [docker run -it --rm app:dev sh](entries/02-docker-run-it-rm-app-dev-sh.html)
- [docker run -d -p 8080:80 --name web nginx](entries/03-docker-run-d-p-8080-80-name-web-nginx.html)
- [docker ps -a](entries/04-docker-ps-a.html)
- [docker images](entries/05-docker-images.html)
- [docker logs -f --tail 100 web](entries/06-docker-logs-f-tail-100-web.html)
- [docker exec -it web sh](entries/07-docker-exec-it-web-sh.html)
- [docker inspect web](entries/08-docker-inspect-web.html)
- [docker stats --no-stream](entries/09-docker-stats-no-stream.html)
- [docker stop web](entries/10-docker-stop-web.html)
- [docker rm -f web](entries/11-docker-rm-f-web.html)
- [docker image prune -a](entries/12-docker-image-prune-a.html)
- [docker system df](entries/13-docker-system-df.html)
- [docker network ls](entries/14-docker-network-ls.html)
- [docker network create backend](entries/15-docker-network-create-backend.html)
- [docker volume create data](entries/16-docker-volume-create-data.html)
- [docker cp web:/etc/nginx/nginx.conf .](entries/17-docker-cp-web-etc-nginx-nginx-conf.html)
- [docker save app:dev -o app.tar](entries/18-docker-save-app-dev-o-app-tar.html)
- [docker load -i app.tar](entries/19-docker-load-i-app-tar.html)
- [docker compose up -d --build](entries/20-docker-compose-up-d-build.html)

## Run it

```
open index.html        # no build step, no server
```

Or serve it: `python3 -m http.server 8000`

## Layout

```
index.html          index with live search
entries/            one page per entry
data/entries.json   the data behind the pages
assets/style.css    dark theme
assets/app.js       search filter
tests/              smoke checks
```

## License

MIT — see [LICENSE](LICENSE).
