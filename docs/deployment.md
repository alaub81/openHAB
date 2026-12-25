# Deploy and operate the Docker stack

The [quick start](../README.md#quick-start-docker-stack) is for a new installation.
Run commands from the Compose project directory and keep the same project name,
Compose files and environment file for an existing deployment.

## Host requirements and storage

Use Linux with Docker Engine 25+ and Compose 2.20.2+ for the configured
`start_interval` healthchecks. Check with `docker version` and
`docker compose version`. Install Git and OpenSSL for checkout and certificate
preparation. Choose image versions available for the host's CPU architecture.

openHAB uses `network_mode: host` for local device access and discovery. Its
HTTP/HTTPS ports are configured through `.env`. Mosquitto, InfluxDB and Grafana
publish their configured ports; PostgreSQL and the renderer have no published
host ports. The internal backend network connects the database and rendering
services. The app network also allows services to reach external sources.

### Testing on macOS with Docker Desktop

The deployment target remains Linux. A disposable macOS/Apple Silicon checkout
was used for the [manual first-setup check](#manual-first-setup-results).
Start Docker Desktop and enable **Settings → Resources → Network → Enable host
networking**, then apply and restart. Docker Desktop requires version 4.34+ for
this feature; its host networking does not provide all Linux discovery behavior.
See [Docker's host-networking guide](https://docs.docker.com/engine/network/drivers/host/#docker-desktop).

Keep the standard Compose file unchanged. For a new disposable Mac checkout,
create an ignored `docker-compose.local.yml` with the following content. Merge
this service setting into an existing local file instead of overwriting it:

```yaml
services:
  openhab:
    volumes: !override
      - "./data/openhab/conf:/openhab/conf"
      - "./data/openhab/addons:/openhab/addons"
      - "data_openhab_userdata:/openhab/userdata"
```

`!override` requires Compose **2.24.4+** and replaces the entire mount list. This
omits the Linux `/etc/localtime` and `/etc/timezone` mounts while retaining the
existing configuration, add-ons and userdata. An ordinary list would merge with
the base list and leave the unwanted mounts in place. See
[Compose merge rules](https://docs.docker.com/reference/compose-file/merge/#replace-value).
The [local example](../docker-compose.local.yml.example) includes the same block
as an optional comment; its image-version, InfluxDB tuning and `/backup` settings
are independent and are not required for the Mac adjustment.

Set the existing `COMPOSE_FILE` assignment in `.env` to load Local last:

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.local.yml
```

If Advanced is already selected, retain it in the file list:

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.advanced.yml:docker-compose.local.yml
```

Keep `TZ` configured and Docker Desktop host networking enabled; that desktop
setting cannot be enabled by a Compose override. If you previously commented
out the two base mounts during the manual test, restore those lines after
preparing Local. Do not carry this Mac-only override to the Linux deployment.
The README's numeric `chown` example is for Linux; do not apply it blindly to a
macOS checkout. The manual Mac test did not require that ownership change.
Use the normal shared `pull` and full-stack `up` steps after these adjustments.

## Optional service profiles

Copy `.env.example` to `.env` for a new installation. openHAB is the only service
without a profile and always participates in ordinary `up` commands. Configure
`COMPOSE_PROFILES` in the local `.env`:

| Profile | Services |
| --- | --- |
| `mqtt` | Mosquitto |
| `influxdb` | InfluxDB |
| `grafana` | Grafana, PostgreSQL and the Image Renderer together |

The example enables the complete stack with
`COMPOSE_PROFILES=mqtt,influxdb,grafana`. Remove profiles you do not need, or
leave the value empty for openHAB alone. The Grafana
profile can use an external InfluxDB or another data source; the local InfluxDB
profile is independent. Configure external connections in the applications.

```bash
# Start the selection saved in .env.
docker compose up -d

# Enable all optional services for this command.
docker compose --profile '*' up -d
```

Command-line profiles add to those selected in `.env`; they do not subtract
profiles already enabled there. An explicitly targeted service can also start
without enabling its profile manually. For normal operation, use the profile
selection so related services are managed together. Disabling a profile does
not stop an already running container: stop the unwanted services explicitly
before changing the selection. For example, stop `grafana renderer postgres`
together when retiring the bundled Grafana package. Keep their volumes.

Compose resolves variables before filtering profiles. Retain the complete
template's declarations, even for unused services. The renderer-token `:?`
checks still reject an empty or missing token during configuration parsing;
the template placeholder may remain only while `grafana` is disabled. Set a
real shared token before enabling it.

## Storage

| Storage | Purpose |
| --- | --- |
| `data/openhab/conf/` and `data/openhab/addons/` | Bind-mounted configuration and add-ons |
| `data/mosquitto/conf/` | Bind-mounted broker configuration, password file and TLS certificates |
| `data/influxdb/conf/` | Bind-mounted optional InfluxDB configuration |
| `data_openhab_userdata` | openHAB runtime state, JSONDB and installed add-ons |
| `data_influxdb` | InfluxDB database |
| `data_postgres` | Grafana's PostgreSQL database |
| `data_grafana` | Grafana plugins and local files |
| `data_mosquitto_data` and `data_mosquitto_log` | MQTT persistence and logs |

Docker derives the Compose project name from the directory containing the base
Compose file and uses it to prefix named volumes, containers and networks.
Preserve that directory name when updating to reuse the same volumes.
`PROJECT_NAME` in `.env` controls only the Linux bridge-interface names; it does
not select the Compose project name. Keep it short as documented in `.env`.

## Credentials and permissions

The repository tracks a sanitized `.env.example`; local `.env` files are ignored.
Copy the template once for a new installation, then replace placeholders for
enabled services in the server's local `.env`. Generate
separate values with `openssl rand -hex 32`. The renderer token is shared by
Grafana and the renderer; missing or empty values fail Compose validation.

InfluxDB initialization variables and PostgreSQL's initial password apply when
initializing empty database storage. Editing them alone does not rotate
credentials in an existing database. Preserve working credentials when updating.

The Compose file sets openHAB's `USER_ID` and `GROUP_ID` to `9001`. Ensure its
bind-mounted directories are writable by those IDs, or adapt both IDs and
ownership to your existing installation. Creating a matching host account is
optional; numeric ownership is sufficient. Do not change ownership of an
existing deployment until its current IDs and mounts have been checked.

Grafana uses its image-default non-root user. Existing root-based installations
should follow the [Grafana migration guide](grafana-non-root-migration.md) before
removing their user override. When enabling `mqtt`, complete
[MQTT preparation](mqtt.md) before the broker's first startup: create active
`mosquitto.conf` and `mosquitto.passwd` from the inactive `.example` templates,
point `password_file` at the active password file, replace the public credentials,
and provide readable certificates. Keep existing working broker files during
updates; the active files are ignored by Git. The configuration, password file
and certificates are bind-mounted from the host.

## Connect the applications

Compose starts infrastructure; it does not create Things, linked Items, Grafana
dashboards, data sources or application-specific rules.

Complete the [README preparation and full-stack startup](../README.md#quick-start-docker-stack)
first. There is no need to start services one by one or complete UI setup between
container starts. Follow only the integrations enabled by your profiles.
No additional application configuration file is required for these UI steps.

### Initial accounts and tokens

- Open openHAB at `http://YOURSERVERNAME:8080` and create its administrator account.
- Sign in to InfluxDB at `http://YOURSERVERNAME:8086` using
  `INFLUXDB_INIT_USERNAME` and `INFLUXDB_INIT_PASSWORD`. With `INFLUXDB_INIT_MODE=setup`,
  empty storage is initialized with the organization and bucket from `.env`.
  These initialization settings do not reset an existing database.
- Under InfluxDB **Load Data → API Tokens → Generate API Token → Read/Write API
  Token**, create `openhab-persistence` with **Read and Write** for that bucket.
  Create a separate `grafana-read` token with **Read only** for the same bucket.
  Copy each token when created and store it securely.
- Sign in to Grafana at `http://YOURSERVERNAME:3000` with `admin` / `admin` for
  fresh storage, then set a new administrator password. PostgreSQL is already
  configured through the container environment; no database setup in Grafana is
  required.

The example ports above follow `.env.example`; use your configured ports.
Never paste private tokens or passwords into diagnostic reports.

### openHAB MQTT

Install the **MQTT Binding**, then create an MQTT Broker Thing using the
[TLS and certificate-pinning instructions](mqtt.md#connect-openhab-using-tls-and-certificate-pinning).
Check that it becomes **ONLINE**. Because openHAB uses host networking, connect
through the published broker port and a certificate-matching host address.
Port 1883 is plaintext; use 8883 for the default TLS listener. For an external
broker, use its reachable address and configured authentication/trust settings.

### openHAB InfluxDB persistence: explicitly select V2

Install **InfluxDB Persistence** from the persistence add-ons, then open
**Settings → Other Services → InfluxDB Persistence Service**:

| Setting | Value |
| --- | --- |
| Version (`version`) | **V2**; the add-on defaults to V1 |
| URL (`url`) | `http://127.0.0.1:8086`, using `INFLUXDB_HTTP_PORT` if changed |
| Database / Organization (`db`) | `INFLUXDB_INIT_ORG` |
| Retention policy / Bucket (`retentionPolicy`) | `INFLUXDB_INIT_BUCKET` |
| Token (`token`) | The new `openhab-persistence` read/write token |

The ENV names in the table mean their configured values, not literal text to
enter. Username/password can remain empty when using the token. For V2, `db`
means the organization and `retentionPolicy` means the bucket. Leaving V1
selected prevented writes during the manual test; changing it to V2 resolved
the problem.

Save the settings and configure persistence for the intended Items. The included
[`influxdb.persist.example`](../data/openhab/conf/persistence/influxdb.persist.example)
is inactive, so a fresh clone does not enable its broad policy. It illustrates
`everyUpdate` and `restoreOnStartup` for all Items. Adapt the Item selection and
strategies before copying it to `influxdb.persist`, or retain your existing
persistence configuration. The active local file is ignored by Git.

Send a new Item update and verify that it was persisted; a value already displayed
in openHAB does not prove persistence. A pre-existing
`services/influxdb.cfg` overrides UI settings; no such file is needed for this
setup. See the [add-on configuration](https://www.openhab.org/addons/persistence/influxdb/#configuration).

### Grafana InfluxDB data source

Under **Connections → Data sources → Add data source → InfluxDB**, set:

| Setting | Value |
| --- | --- |
| Product, if shown | InfluxDB OSS 2.x |
| Query language | Flux |
| URL | `http://db:8086` |
| Basic auth | Disabled |
| Organization | Your `INFLUXDB_INIT_ORG` value |
| Default Bucket | Your `INFLUXDB_INIT_BUCKET` value |
| Token | The new `grafana-read` token |

Select **Save & test**. `db` is the Compose network alias; `localhost` inside
Grafana would refer to Grafana itself. This internal port remains 8086 when the
published host port changes. For an external database, use its reachable URL.

For email, enable `GRAFANA_SMTP_ENABLED` and configure its SMTP settings in
`.env`. The SMTP password must match the existing mail account.

### Widgets and Blockly libraries

The bundled YAML is mounted into openHAB. Follow the
[widget catalog](../data/openhab/conf/yaml/widgets/README.md) to select Items and
the [library guide](../data/openhab/conf/yaml/block_libraries/README.md) for rules.
Install **JavaScript Scripting** before using Blockly scripts. Loading a library
does not create or execute a rule.

### Optional integration checks

These checks are separate from the short installation path:

- Verify MQTT authentication, TLS and delivery with the
  [publish/subscribe check](mqtt.md#optional-publishsubscribe-check).
- Create a Generic MQTT Thing using the local broker, with a Number channel's
  state topic set to `firstsetup/value` and no command topic. Link a Number Item,
  then publish a synthetic numeric value to that state topic. The Item should
  update and the persistence service should store it.
- In Grafana **Explore**, select the configured InfluxDB source and run the
  query below. Replace `YOUR_TEST_ITEM` with the actual Item name, not its label
  or Channel ID. By default openHAB uses the Item name as the measurement and
  `value` as the field; custom InfluxDB Item metadata can change the measurement.
  A single point is easiest to inspect in table view.

```flux
from(bucket: v.defaultBucket)
  |> range(start: -1h)
  |> filter(fn: (r) =>
    r._measurement == "YOUR_TEST_ITEM" and
    r._field == "value"
  )
```

If no row appears, check V2, the organization/bucket and write-token permissions
first, then inspect the openHAB log. Send a new update after fixing settings.

For a renderer check, save a temporary dashboard with a Text panel. In the panel
menu select **Share → Share link → Generate image**. A visible image confirms
the renderer connection, shared token and callback path. Delete temporary test
dashboards, Things and Items after checking; leave normal connections intact.

### Manual first-setup results

On 2026-11-12, the user manually tested a fresh clone at commit `2f46e40` on
macOS/Apple Silicon with Docker Desktop. For that run the two Linux time-file
mounts were initially commented out directly. The subsequent
[Local test](#manual-local-override-results) used the override documented above.
The following results were confirmed:

- All six standard services started and reported healthy.
- MQTT password authentication, verified TLS publish/subscribe and the openHAB
  broker connection with a preconfigured certificate pin worked.
- InfluxDB initialized its account, organization and bucket. openHAB persistence
  and Grafana querying worked after explicitly selecting V2 in openHAB.
- Grafana login, PostgreSQL-backed health and rendered panel images worked.
- Widgets and Blockly libraries were present; individual component behavior was
  not tested.

The services were started in stages for diagnosis. The shortened shared-start
sequence above uses the existing Compose dependency ordering but was not itself
repeated against empty storage. The later full-stack Local application retained
the existing data. [Advanced checks](bridges.advanced.md#manual-advanced-test-results)
covered disabled profiles, SMA configuration and the BMW container environment,
without real device or BMW access. Native Linux startup, `restoreOnStartup`,
actual backups/restores and authenticated bridge operation remain unverified
by these manual checks. A dashboard `managedFields` schema error also appeared in Grafana's
logs; rendering succeeded, but the cause and dashboard reload behavior were not
confirmed. Healthchecks and static lint do not establish those results.

## Healthchecks and shutdown

All six available services have healthchecks. openHAB and the renderer inherit their
probe commands from the images; Compose adjusts timings. Other probes check
the MQTT listener, InfluxDB health, PostgreSQL readiness and Grafana's database
health. openHAB's local MQTT/InfluxDB dependencies and Grafana's local InfluxDB
dependency use `required: false`, allowing those profiles to stay disabled.
When selected, healthchecks coordinate startup; unavailable optional dependencies
can generate warnings without preventing the application from starting.
Grafana requires its PostgreSQL and renderer services, both in the same profile.

openHAB is checked every five minutes after startup, with 30-second checks during
its startup period. Grafana is checked every five minutes; the other services
every minute. Database and broker startup checks run every five seconds.
`unhealthy` is a status: Docker's restart policy alone does not restart an
unhealthy but still running container. Autoheal and Watchtower are not included.
Watchtower labels are provided as optional comments for an existing external
Watchtower deployment; its own selection settings determine what it updates.

Graceful stop periods are two minutes for openHAB and one minute each for
InfluxDB and PostgreSQL. These are maximum shutdown waits, not ongoing delays.

```bash
docker compose ps
docker compose logs --tail=100 openhab
```

When the `grafana` profile is enabled, check its HTTP endpoint after startup:

```bash
docker compose exec -T grafana wget -qO- http://localhost:3000/api/health
```

Run the Grafana HTTP check after startup; an immediate connection refusal can
mean the HTTP listener is not ready yet. A successful Grafana check reports
`database: ok`. If a dependency remains unhealthy, inspect its logs before
recreating dependent services.

## Image versions and local overrides

The five versioned standard-stack images have literal tags in
[`docker-compose.yml`](../docker-compose.yml). That file is the canonical source
for recommended default image versions. `.env.example` contains deployment
settings and credential placeholders, without active version assignments.
Its commented version choices are examples for optional local overrides.
The renderer and optional bridge images keep their existing `latest` selection.

A new clone receives the current defaults. After an update is merged, `git pull`
updates the Compose files; it does not download images or change running
containers. The deployment owner reviews and applies the update explicitly.
Tags such as `18-alpine`, `13.2` and `latest` can also receive new image contents
without changing their names. A more precise version tag exposes more version
changes in Git, while only a digest fixes the exact image content. This project
keeps its existing tag precision and does not introduce digest pins.

For host-specific versions, use the prepared
[`docker-compose.local.yml.example`](../docker-compose.local.yml.example).
It selects all five standard image versions through `.env` and includes active
InfluxDB tuning and the `/backup/influxdb:/backup` mount. Copying and loading the
complete example enables these settings whenever the InfluxDB profile is active.
Before using it, adapt or remove the 8 GiB Raspberry Pi tuning examples and create
the backup directory on the Docker host with suitable write permissions.
The mount provides a destination; it does not create or schedule backups.

For a **new** local override:

```bash
cp docker-compose.local.yml.example docker-compose.local.yml
```

If the local file already exists, merge the desired entries instead of replacing
it. Choose and uncomment the five version examples at the bottom of `.env.example`
in your **existing `.env`**; preserve all other settings and credentials. Update
existing version assignments instead of adding duplicates. Every
version variable referenced by the local file must be set, including services
whose profiles are disabled, because Compose interpolates before profile filtering.
Remove individual service overrides if those services should follow repository
defaults instead. For example, selecting only openHAB through `.env` needs:

```yaml
services:
  openhab:
    image: openhab/openhab:${OPENHAB_VERSION:?Set OPENHAB_VERSION in .env}
```

Add the desired tag to your existing `.env`, for example
`OPENHAB_VERSION=5.2.3`. This is a local selection, not a second repository
default. Apply the same pattern to another service when needed. Load the local
file last, and retain the existing profile selection and Compose project name:

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.local.yml
```

When using the optional bridges, include Advanced before Local instead:

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.advanced.yml:docker-compose.local.yml
```

All referenced files must exist. Git leaves the ignored `.env` and
local file unchanged. A locally selected version continues to override later
repository defaults until you change or remove that override.

### Manual Local override results

On 2026-11-12, the user applied Standard + Advanced + Local to the existing
macOS/Apple Silicon test stack. Both bridge profiles were disabled. Local used
the existing standard image tags through `.env`, the Mac-specific openHAB mount
replacement, the example InfluxDB tuning and a relative host backup directory.
The full-stack command was:

```bash
docker compose config --quiet
docker compose config --images
docker compose up -d --pull never --wait --wait-timeout 1200
docker compose ps
```

All six services returned healthy and the existing application data remained
available. The running InfluxDB container reported all ten expected query/storage
variables from the [Local example](../docker-compose.local.yml.example).
`docker inspect` confirmed a writable bind mount at `/backup`, and an in-container
directory/write-permission check succeeded. These checks confirm configuration
delivery and mount permissions; no backup or file-write/restore round trip was
performed, and no performance benefit or memory ceiling was measured.

For a disposable Mac test, use this host directory in the Local InfluxDB service
instead of the example's Linux `/backup/influxdb` host path:

```bash
mkdir -p backups/influxdb
```

```yaml
services:
  influxdb:
    volumes:
      - "./backups/influxdb:/backup"
```

Merge that entry into the existing service. The host directory is `backups`
(plural), already ignored by Git; the container destination remains `/backup`
(singular). This host-specific change belongs only in the private Local file.
The [Mac openHAB mount override](#testing-on-macos-with-docker-desktop) is a
separate service setting in that same file. A native Linux deployment and an
image-version upgrade were not tested by this run.

### Existing deployment migration

The old `OPENHAB_VERSION`, `MOSQUITTO_VERSION`,
`INFLUXDB_VERSION`, `POSTGRES_VERSION` and `GRAFANA_VERSION` assignments in `.env`
no longer select standard-service images on their own. Before applying the new
Compose file, review `docker compose config --images`. Add local `image`
overrides if the host must retain different versions. The ignored personal
files are not rewritten by this repository change. Bridge image variables
`SMAB_BRIDGE_VERSION` and `BMB_VERSION` continue to work in Advanced.

### Weekly Dependabot proposals

[`.github/dependabot.yml`](../.github/dependabot.yml) checks the five versioned
standard images weekly on Monday at 09:00 Europe/Berlin and allows up to five
open version-update PRs. The renderer and both bridge images are outside the
allowlist and keep their `latest` behavior. InfluxDB major upgrades are ignored:
this repository's persistence examples and tools require InfluxDB 2 and Flux.
Other major upgrades need manual compatibility and database-migration review.

The configuration takes effect after it reaches the repository's default branch
on GitHub; it does not run from a local working tree. Dependabot proposes changes
to the public defaults. It does not edit deployment `.env` files, merge its own
PRs, update running containers or prove application compatibility. The existing
linter runs on PRs and validates syntax and configuration, not live upgrades.
Review the first run under GitHub's **Insights → Dependency graph → Dependabot**.
See [GitHub's version-update guide](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/secure-your-dependencies/configure-version-updates).

## Updates and backups

When first updating from the older revision that tracked `.env`, save a copy
outside the checkout before pulling. The update removes that tracked path;
restore your deployment copy afterward if needed. Do not overwrite it with the
new example. For the previous full-stack behavior, add
`COMPOSE_PROFILES=mqtt,influxdb,grafana` to the preserved local `.env` before
running Compose commands. This repository-local migration leaves an existing
local `.env` in place while removing it from Git tracking.

Back up the deployment configuration, openHAB userdata, databases and other
persistent volumes before an upgrade. The separate
[Docker backup scripts repository](https://github.com/alaub81/backup_docker_scripts)
provides Compose-directory, Docker-volume, PostgreSQL and InfluxDB backup tools.
Use the Compose backup for bind-mounted configuration and the volume backup for
`data_openhab_userdata`; database backups need the database-specific tool or a
consistent stopped snapshot. Adapt its examples to this project's names and
backup destinations. See [InfluxDB backups](influxdb.md#manual-backups)
and the database/volume backup procedure in the
[Grafana guide](grafana-non-root-migration.md). Keep copies off the Docker host.

Review the Git changes and resolved image tags while preserving real credentials,
any local version overrides, project identity and host-specific mounts. Check
database release and major-version migration requirements before changing image
tags. The PostgreSQL 18 mount in
this repository must not be applied blindly to older PostgreSQL installations.
For the existing PostgreSQL 18 Alpine service, follow the
[PostgreSQL 18 to 19 guide](postgres-major-upgrade.md) for a one-shot upgrade,
backups and rollback. Its temporary override is never part of normal startup.

After taking appropriate backups and reviewing the release/migration requirements:

```bash
git pull --ff-only
docker compose config --quiet
docker compose config --images
docker compose pull
docker compose up -d
docker compose ps
```

Review the image list before continuing with `pull` and `up`. Keep the existing
`.env`, `smab.env`, local overrides and Compose project identity. No fresh copy of
the ENV example is needed for ordinary updates; add genuinely new settings to
the existing file. A Compose `pull` downloads images but does not start them;
`up -d` applies changed images/configuration and can restart affected services.

Validate with `docker compose config --quiet`. `docker compose up -d` recreates
services with changed configuration, retaining their mounted volumes. An ordinary
`restart` does not apply changed environment variables or mounts. Use
`--pull never` for configuration-only work when the required image tags already
exist locally; it prevents downloads but does not pin a tag to the image ID of
the currently running container. The Grafana migration guide shows exact-image
pinning when that is required.

Do not use `down -v` for routine updates: it removes the project's named volumes.
The optional [InfluxDB tuning block](influxdb.md) is disabled by default and should
be adapted separately from an image upgrade.

## References

- [Docker Compose services](https://docs.docker.com/reference/compose-file/services/)
- [Compose up](https://docs.docker.com/reference/cli/docker/compose/up/)
- [openHAB Docker deployment](https://www.openhab.org/docs/installation/docker.html)
- [InfluxDB Persistence](https://www.openhab.org/addons/persistence/influxdb/)
- [Grafana InfluxDB data source](https://grafana.com/docs/grafana/latest/datasources/influxdb/configure-influxdb-data-source/)
