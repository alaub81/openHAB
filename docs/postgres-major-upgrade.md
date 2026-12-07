# Upgrade Grafana's PostgreSQL database from 18 to 19

This is a manual maintenance procedure for the repository's `postgres:18-alpine`
service, named `data_postgres` volume mounted at `/var/lib/postgresql`, and Grafana
configuration database. The temporary [upgrade override](../docker-compose.postgres-upgrade.yml)
uses `pgautoupgrade:19-alpine` once, then normal operation uses the official
`postgres:19-alpine` image. Adding these files does not perform an upgrade.

Run the commands on the Docker server in **Bash**, from the existing Compose
project directory. Execute sections in order in the same shell. Stop on any
error; do not continue from a failed backup or migration. The upgrade uses
`pg_upgrade --link`; the old cluster is removed after success. Changing the image
back to 18 is not a rollback. A rollback restores the pre-upgrade state and loses
changes made after the backup, including later Grafana configuration changes.

Grafana and its alert evaluation are unavailable during maintenance. Keep other
database clients stopped too. Pause automatic container updates, deployments and
image/volume pruning until acceptance or rollback. Leave openHAB, InfluxDB,
Mosquitto and the renderer alone. Never run `down -v` or start PostgreSQL 18 and
19 against the same volume at the same time.

## 1. Select the existing project and verify prerequisites

Use the **same ordered file list, project name and environment file** as the
running deployment. Explicit `-f` options replace `.env`'s `COMPOSE_FILE` selection;
they do not append to it. Adjust this array before proceeding. The example is the
repository's Base + Advanced + private Local deployment. For Base alone, retain
only `-f "$PWD/docker-compose.yml"`. If normally used, add the existing `-p NAME`
and `--env-file PATH` arguments. Do not select `docker-compose.yml.pi5` just
because the host is a Raspberry Pi.

```bash
set -euo pipefail
umask 077
compose_args=(
  -f "$PWD/docker-compose.yml"
  -f "$PWD/docker-compose.advanced.yml"
  -f "$PWD/docker-compose.local.yml"
)
dc() { docker compose "${compose_args[@]}" "$@"; }
dc19() { dc -f "$pg_backup_dir/postgres19.yml" "$@"; }
dcu() {
  dc -f "$PWD/docker-compose.postgres-upgrade.yml" \
    -f "$pg_backup_dir/upgrade-image.yml" "$@"
}

dc config --quiet
dc config --images
pg_cid="$(dc ps -q postgres)"
grafana_cid="$(dc ps -q grafana)"
test -n "$pg_cid"
test -n "$grafana_cid"
test "$(docker inspect -f '{{.State.Running}}' "$pg_cid")" = true
test "$(docker inspect -f '{{.State.Running}}' "$grafana_cid")" = true
old_pg_image="$(docker inspect -f '{{.Image}}' "$pg_cid")"
old_grafana_image="$(docker inspect -f '{{.Image}}' "$grafana_cid")"
pg_volume="$(docker inspect -f '{{range .Mounts}}{{if and (eq .Destination "/var/lib/postgresql") (eq .Type "volume")}}{{.Name}}{{end}}{{end}}' "$pg_cid")"
grafana_volume="$(docker inspect -f '{{range .Mounts}}{{if and (eq .Destination "/var/lib/grafana") (eq .Type "volume")}}{{.Name}}{{end}}{{end}}' "$grafana_cid")"
test -n "$pg_volume"
test -n "$grafana_volume"
dc exec -T postgres sh -ec '
  test -f /etc/alpine-release
  test "$PGDATA" = /var/lib/postgresql/18/docker
  test "$(cat "$PGDATA/PG_VERSION")" = 18
  exec psql -X -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
    -c "SELECT version();" -c "SELECT extname, extversion FROM pg_extension;"
'
printf 'PostgreSQL volume: %s\nGrafana volume: %s\n' "$pg_volume" "$grafana_volume"
```

Confirm these are the intended running instances. This guide requires named
volumes, the default 18 directory layout, Alpine images and no custom PostgreSQL
tablespaces, external WAL directory or additional database mounts. Inspect mounts
with `docker inspect --format '{{json .Mounts}}' "$pg_cid"`. Stop and adapt the
procedure if the layout differs or extensions require additional binaries.
The upstream image must support the host architecture (including ARM64 on Pi 5).

Prepare space for two volume archives, saved images, logical dumps and new
rollback volumes. Keep the backup on persistent host storage, outside Docker
volumes, and copy it off the host before upgrading.

```bash
pg_backup_dir="$PWD/backups/postgres18-to-19-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$pg_backup_dir/config"
docker pull pgautoupgrade/pgautoupgrade:19-alpine
docker pull postgres:19-alpine
upgrade_image="$(docker image inspect -f '{{index .RepoDigests 0}}' pgautoupgrade/pgautoupgrade:19-alpine)"
target_pg_image="$(docker image inspect -f '{{index .RepoDigests 0}}' postgres:19-alpine)"
printf 'services:\n  postgres:\n    image: "%s"\n' "$upgrade_image" \
  > "$pg_backup_dir/upgrade-image.yml"
printf 'services:\n  postgres:\n    image: "%s"\n  grafana:\n    image: "%s"\n' \
  "$target_pg_image" "$old_grafana_image" > "$pg_backup_dir/postgres19.yml"
declare -p compose_args pg_backup_dir pg_volume grafana_volume \
  old_pg_image old_grafana_image upgrade_image target_pg_image \
  > "$pg_backup_dir/session.env"
for pg_config_file in docker-compose.yml docker-compose.advanced.yml \
  docker-compose.local.yml .env smab.env; do
  if [ -f "$pg_config_file" ]; then
    cp -p "$pg_config_file" "$pg_backup_dir/config/"
  fi
done
dc config > "$pg_backup_dir/compose-before.yml"
docker image save "$old_pg_image" "$old_grafana_image" \
  | gzip > "$pg_backup_dir/images-before.tar.gz"
gzip -t "$pg_backup_dir/images-before.tar.gz"
dcu config --quiet
dc19 config --quiet
```

The generated files pin the downloaded target/upgrade digests and the installed
Grafana image, avoiding a simultaneous Grafana upgrade. Configuration snapshots
and role dumps contain secrets; keep the directory private. Back up any custom
environment/Compose files outside the listed paths separately. The resolved
Compose snapshot is for reference, not for launching containers.

## 2. Stop Grafana and back up the databases

```bash
dc stop grafana
dc exec -T postgres sh -ec '
  exec pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc
' > "$pg_backup_dir/grafana.dump"
test -s "$pg_backup_dir/grafana.dump"
dc exec -T postgres pg_restore --list \
  < "$pg_backup_dir/grafana.dump" > "$pg_backup_dir/grafana-dump-contents.txt"
dc exec -T postgres sh -ec '
  exec pg_dumpall -U "$POSTGRES_USER" --globals-only
' > "$pg_backup_dir/globals.sql"
dc exec -T postgres sh -ec '
  exec pg_dumpall -U "$POSTGRES_USER"
' > "$pg_backup_dir/cluster.sql"
test -s "$pg_backup_dir/globals.sql"
test -s "$pg_backup_dir/cluster.sql"
dc stop postgres
test "$(docker inspect -f '{{.State.Running}}' "$pg_cid")" = false
test "$(docker inspect -f '{{.State.Running}}' "$grafana_cid")" = false
```

`cluster.sql` covers other databases too. The full cold volume backup below is
the primary rollback source; logical dumps provide a separate recovery option.
If backup preparation fails before migration, keep the 18 configuration and
restart PostgreSQL, wait for readiness, then restart Grafana.

## 3. Archive the stopped volumes

These helpers run only `tar` in the installed PostgreSQL image, with no network
or database server. They preserve numeric ownership when restored as root.

```bash
docker run --rm --pull never --network none --user 0 --entrypoint sh \
  --mount "type=volume,src=$pg_volume,dst=/data,readonly" \
  --mount "type=bind,src=$pg_backup_dir,dst=/backup" \
  "$old_pg_image" -ec 'tar -czpf /backup/postgres-volume.tar.gz -C /data .'
docker run --rm --pull never --network none --user 0 --entrypoint sh \
  --mount "type=volume,src=$grafana_volume,dst=/data,readonly" \
  --mount "type=bind,src=$pg_backup_dir,dst=/backup" \
  "$old_pg_image" -ec 'tar -czpf /backup/grafana-volume.tar.gz -C /data .'
docker run --rm --pull never --network none --entrypoint sh \
  --mount "type=bind,src=$pg_backup_dir,dst=/backup,readonly" \
  "$old_pg_image" -ec '
    tar -tzf /backup/postgres-volume.tar.gz > /dev/null
    tar -tzf /backup/grafana-volume.tar.gz > /dev/null
    test "$(tar -xzOf /backup/postgres-volume.tar.gz ./18/docker/PG_VERSION)" = 18
  '
(
  cd "$pg_backup_dir"
  sha256sum postgres-volume.tar.gz grafana-volume.tar.gz images-before.tar.gz \
    grafana.dump globals.sql cluster.sql > SHA256SUMS
  sha256sum -c SHA256SUMS
)
```

Use `sha256sum` on the Linux deployment host. Archive and dump listings verify
readability, not a complete recovery. For stronger assurance, rehearse a restore
on an isolated Docker host before maintenance. Copy this whole backup directory
to your off-host backup destination and verify its checksums there before
continuing. Keep the originals and both old images until acceptance.

## 4. Run the one-shot upgrade explicitly

This is the first step that migrates the database. Do not add the temporary
override to normal `COMPOSE_FILE` or use it with a full-stack `up` command.
There must be no other running container using the PostgreSQL volume.

```bash
test "$(docker inspect -f '{{.State.Running}}' "$pg_cid")" = false
test -z "$(docker ps -q --filter "volume=$pg_volume")"
dcu run --rm --no-deps --pull never postgres \
  2>&1 | tee "$pg_backup_dir/upgrade.log"
```

`pipefail` makes an upgrade failure fail the pipeline. Inspect the log for an
actual successful 18-to-19 upgrade, not merely a successful no-op exit. The
override inherits credentials, networks and the existing volume; it sets the
19 target directory, disables the inherited service healthcheck and exits after
migration. Keep default reindexing enabled. Do not delete lock files or retry
blindly after an interrupted migration; use the cold-backup rollback below.

## 5. Start PostgreSQL 19 and verify Grafana

```bash
dc19 up -d --no-deps --pull never --wait --wait-timeout 180 postgres
dc19 exec -T postgres sh -ec '
  test "$(cat "$PGDATA/PG_VERSION")" = 19
  exec psql -X -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
    -c "SHOW server_version;" -c "SELECT count(*) FROM public.dashboard;"
'
dc19 up -d --no-deps --pull never --wait --wait-timeout 180 grafana
dc19 exec -T grafana wget -qO- http://localhost:3000/api/health
dc19 logs --tail=100 postgres grafana
```

Require `database: ok` from Grafana's health response. Check login, dashboards,
data sources, alert evaluation and a rendered panel. The dashboard count is
only a basic query check, not a completeness test.

Before resuming normal deployments, merge the generated `postgres19.yml` image
settings into the existing ignored `docker-compose.local.yml` (preserve its
other settings), and ensure that Local is loaded last in normal `COMPOSE_FILE`.
Keep the recorded `postgres@sha256:...` digest for PostgreSQL and the current
Grafana version/digest. An installed Grafana image ID is local to this host;
retain its saved image or select the matching published digest for other hosts.
Do not add `PGAUTO_ONESHOT`, change the mount or retain the upgrade override.
The public base file intentionally remains on 18 until a separate reviewed
default-version change; failing to persist the local 19 override would select
18 again on the next normal deployment.

Verify `dc config --images` selects the intended images and `dc config --quiet`
passes. Keep the backup and temporary pinned configuration until acceptance.

## 6. Roll back to the cold PostgreSQL 18 backup

Use this after an upgrade failure or failed acceptance. Never start the old
image on the migrated volume. This restores **both** pre-upgrade volumes into
new named volumes and pins the exact old PostgreSQL and Grafana images. Leave
the original/migrated volumes untouched for investigation.

If starting a fresh Bash session, first set `pg_backup_dir` to the actual backup
directory, then source its trusted `session.env`, enable `set -euo pipefail`,
and redefine the `dc` function from section 1. Restore the original deployment
files from `config/` if changed, including the matching `.env` and any private
overrides; preserve their permissions. Do not use the resolved Compose snapshot.
The commands below assume the original project/file selection is restored.

```bash
dc stop grafana postgres
test -z "$(docker ps -q --filter "volume=$pg_volume")"
test -z "$(docker ps -q --filter "volume=$grafana_volume")"
(
  cd "$pg_backup_dir"
  sha256sum -c SHA256SUMS
)
gzip -dc "$pg_backup_dir/images-before.tar.gz" | docker image load
pg_rollback_volume="${pg_volume}_rollback_$(date +%Y%m%d%H%M%S)"
grafana_rollback_volume="${grafana_volume}_rollback_$(date +%Y%m%d%H%M%S)"
# Refuse existing names: never extract over an existing cluster.
if docker volume inspect "$pg_rollback_volume" > /dev/null 2>&1 \
  || docker volume inspect "$grafana_rollback_volume" > /dev/null 2>&1; then
  echo 'Rollback volume already exists; choose new names.' >&2
  exit 1
fi
docker volume create "$pg_rollback_volume"
docker volume create "$grafana_rollback_volume"
docker run --rm --pull never --network none --user 0 --entrypoint sh \
  --mount "type=volume,src=$pg_rollback_volume,dst=/data" \
  --mount "type=bind,src=$pg_backup_dir,dst=/backup,readonly" \
  "$old_pg_image" -ec '
    test -z "$(ls -A /data)"
    tar -xzpf /backup/postgres-volume.tar.gz -C /data
    test "$(cat /data/18/docker/PG_VERSION)" = 18
  '
docker run --rm --pull never --network none --user 0 --entrypoint sh \
  --mount "type=volume,src=$grafana_rollback_volume,dst=/data" \
  --mount "type=bind,src=$pg_backup_dir,dst=/backup,readonly" \
  "$old_pg_image" -ec '
    test -z "$(ls -A /data)"
    tar -xzpf /backup/grafana-volume.tar.gz -C /data
  '
cat > "$pg_backup_dir/rollback.yml" <<EOF
services:
  postgres:
    image: "$old_pg_image"
    volumes:
      - pg18_rollback:/var/lib/postgresql
  grafana:
    image: "$old_grafana_image"
    volumes:
      - grafana_rollback:/var/lib/grafana
volumes:
  pg18_rollback:
    external: true
    name: "$pg_rollback_volume"
  grafana_rollback:
    external: true
    name: "$grafana_rollback_volume"
EOF
dcr() { dc -f "$pg_backup_dir/rollback.yml" "$@"; }
dcr config --quiet
dcr up -d --no-deps --pull never --wait --wait-timeout 180 postgres
dcr exec -T postgres sh -ec '
  test "$(cat "$PGDATA/PG_VERSION")" = 18
  exec psql -X -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
    -c "SHOW server_version;" -c "SELECT count(*) FROM public.dashboard;"
'
dcr up -d --no-deps --pull never --wait --wait-timeout 180 grafana
dcr exec -T grafana wget -qO- http://localhost:3000/api/health
dcr logs --tail=100 postgres grafana
```

Repeat the UI and alert checks from section 5. Then merge the rollback file's
image settings, service mounts and external volume declarations into the private
Local file, or load `rollback.yml` last for **every** future deployment. Check the
normal resolved configuration points to the new rollback volumes before using
normal `up` again. Otherwise Compose would reconnect the old/migrated volumes.
Do not delete any original volume or backup until recovery is accepted.

## Validation scope and references

The repository checks can validate YAML, Compose merging and documentation
examples without a Docker daemon. They do not execute this migration, verify
published image availability on your host, or prove that a backup restores.

- [pgautoupgrade usage, one-shot mode and the 18-to-19 layout](https://github.com/pgautoupgrade/docker-pgautoupgrade)
- [PostgreSQL 19 pg_upgrade and link-mode restrictions](https://www.postgresql.org/docs/19/pgupgrade.html)
- [Official PostgreSQL image and volume layout](https://hub.docker.com/_/postgres)
- [Grafana volume permissions and backup guide](grafana-non-root-migration.md)
