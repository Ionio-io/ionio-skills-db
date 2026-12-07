# Deploying to the CAP server

The library runs on the CAP server (`ssh cap`, 95.217.19.43) as one long-lived Node process:
dashboard, `/api` and `/mcp` on port 4711, bound to the Docker bridge (172.21.0.1) so only the
Caddy container can reach it. Caddy (`~/caddy`, container `caddy-caddy-1`) serves
`skills.ionio.ai` and terminates TLS.

| Piece   | Where |
|---------|-------|
| Code    | `/srv/ionio-skills-db`, owned by system user `ionio-skills` (includes `.git`, so history shows) |
| Service | `/etc/systemd/system/ionio-skills-db.service` (copy of `ionio-skills-db.service` here) |
| Proxy   | `skills.ionio.ai` block in `~/caddy/Caddyfile` → `172.21.0.1:4711` |
| Firewall | ufw: 4711 allowed only from 172.21.0.0/16 on the Caddy bridge |

## Redeploy

Build locally (the server is short on memory), then ship the tree with `dist/` and install
runtime dependencies there:

```sh
npm run check && npm run build
rsync -az --delete --rsync-path="sudo rsync" \
  --exclude node_modules --exclude .claude --exclude image.png --exclude '.env*' \
  --exclude coverage --exclude .vercel --exclude '_imports/*.zip' --exclude .DS_Store \
  ./ cap:/srv/ionio-skills-db/
ssh cap 'sudo chown -R ionio-skills:ionio-skills /srv/ionio-skills-db \
  && cd /srv/ionio-skills-db && sudo -u ionio-skills env HOME=/tmp npm ci --omit=dev \
  && sudo systemctl restart ionio-skills-db'
```

Content-only changes (skills, READMEs) need no restart: the server watches the folder.

## Caddy

Edit `~/caddy/Caddyfile` in place (it is a single-file bind mount: `sed -i` or `mv` leaves the
container on the old file), keep a dated `.bak`, then:

```sh
docker exec caddy-caddy-1 caddy validate --config /etc/caddy/Caddyfile
docker exec caddy-caddy-1 caddy reload --config /etc/caddy/Caddyfile
```

Never restart the container: every other Ionio site shares it.

## Check

```sh
curl https://skills.ionio.ai/api/server   # mcpUrl should be https://skills.ionio.ai/mcp
```
