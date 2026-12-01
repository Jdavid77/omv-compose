# omv-compose

Docker Compose stacks for the OpenMediaVault NAS, managed by the openmediavault-compose plugin.
The cluster in [home-cluster](https://github.com/Jdavid77/home-cluster) depends on some of them.

| Stack | Role |
|---|---|
| `postgres19/` | Shared PostgreSQL 19 + PostGIS instance. Cluster apps keep their databases here |
| `vectorchord/` | Immich's Postgres with VectorChord and pgvector, on port 6001 |
| `pihole/` | DNS server for the local network |
| `exit-node/` | Tailscale exit node through NordVPN. Builds the `tailnord` image from its `Dockerfile` |
| `otel-collector/` | Ships the container logs of every stack to VictoriaLogs in the cluster |

## Layout

The repo is checked out as the plugin's Compose Files shared folder. Each stack is
`<name>/<name>.yml`, and its secrets go in `<name>/<name>.env` next to it, which you can edit in
the plugin UI. The stacks load that file through the `.env` symlink the plugin creates.

The `.env` files and the plugin's generated `compose.yml` and `compose.override.yml` are
gitignored and stay on the NAS. `<name>.env.example` lists the keys each stack needs.

Data lives in the `appdata` shared folder. The stacks reference it as `${APPDATA}`, which is set in
`global.env`, the plugin's global environment file. That file is committed, so keep secrets out of
it, and edit it here rather than in the plugin UI. Compose refuses to start a stack if `APPDATA` is
unset.

Don't use the plugin's `${{ sf:"..." }}` or `CHANGE_TO_COMPOSE_DATA_PATH` placeholders. The plugin
only replaces them in files saved from its editor, not in files pulled from git.

The exit-node stack also needs its entrypoint scripts, `nordvpn/nordvpn.sh` and
`tailscale/tailscale.sh`, in `${APPDATA}/scripts`. They aren't in this repo.

## Adding a stack

1. Create `<name>/<name>.yml`. Renovate and CI only pick up files that match this pattern.
2. Add `<name>/<name>.env.example`, even if the stack has no secrets. CI needs it.
3. Mount data from `${APPDATA:?APPDATA is not set in global.env}/<name>`.
4. Copy the `logging` block from an existing stack.
5. On the NAS, run `git pull`, import the stack in the plugin with **Files → Import**, fill in
   `<name>.env`, then **Up**.

## Logging

Every stack sends its container logs with Docker's `fluentd` logging driver to the
`otel-collector` stack on `127.0.0.1:24224`. The collector forwards them to VictoriaLogs in the
cluster, one stream per container (`container.name`, with `host.name` set to `nas`).

With `fluentd-async`, dockerd buffers the logs while the collector is down, so the containers keep
running. The collector doesn't use the driver, since it would ship its own logs to itself, so its
logs are only in `docker logs`.

## CI

On every push to `main`, the Lint workflow runs
[dclint](https://github.com/zavoloklom/docker-compose-linter) and `docker compose config` on each
stack. The real `.env` files only exist on the NAS, so CI copies `<name>.env.example` to `.env`,
which is why every stack needs one. `.dclintrc` turns off the rules the stacks break on purpose and
says why for each.
