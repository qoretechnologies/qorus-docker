# Qorus in Docker

## Qorus Integration Engine(R) Enterprise Edition in Docker

 There are four images available, two based on Ubuntu, and two based on Alpine Linux.  Docker images contain a minimal set of packages able to run everything.  All Docker images as of Qorus v5.1+ are multiarch images, supporting amd64 (x86_64) and arm64 (aarch64) processors.

The latest `latest` tag is for version `7.1.x`.

Available images for Qorus Integration Engine(R) Enterprise Edition:
- `public.ecr.aws/qorus/qorus-ee:latest` (Ubuntu 24.04 LTS with Java 17, Python 3.11, Oracle Instant Client 21.1, Firebird ODBC drivers)
- `public.ecr.aws/qorus/qorus-ee-go:latest` (`qorus-ee:latest` with Python 3.8 + `go` and `grpcurl`)
- `public.ecr.aws/qorus/qorus-ee-alpine:latest` (Alpine Linux 3.21, Java 17, Python 3.11, Oracle Instant Client 21.1)
- `public.ecr.aws/qorus/qorus-ee-alpine-minimal:latest` (Alpine Linux 3.21, Python 3.11, without Java or Oracle client libraries)

More information here: https://gallery.ecr.aws/qorus

**NOTE**: All Docker images have been moved to `public.ecr.aws`; the `dregistry.qoretechnologies.com` registry is no longer used
---

## Pulling

In order to use the image you have to first pull it:
```
docker pull public.ecr.aws/qorus/qorus-ee:latest
```

## Quick start

### Docker Compose

The easiest way to start Qorus and its DB in a simple configuration for test and evaluation is to use Docker Compose.  A compose file is included in this repository.  To use it, make sure that you have `docker-compose` installed and available in your `PATH`. Then simply navigate to this directory and run the following:
```
docker-compose up
```

This will start up the database using `postgres:17` image and also start up a Qorus container that will connect to it as well as persistent volumes for the DB and for Qorus logs, configuration, and user code.

If you want to launch the containers in background, add `-d` option to the command:
```
docker-compose up -d
```

To check the container state, you can run `docker-compose ps` and to see all the running processes in the containers, you can run `docker-compose top`.

If you want to run additional containers/services or modify any settings, you can simply copy the compose file and edit it appropriately.

The `docker-compose` configuration also creates the `omquser` datasource in the PostgreSQL database at the same time as creating the system schema (in the system `omq` datasource).

### Linux example

First start the DB container.

For dev and evaluation purposes, a single-node, non-clustered database is sufficient; the following
command will start a PostgreSQL 17 database for Qorus with a persistent volume for the DB files:

```
docker run --name pg -v $HOME/qorus/postgres-data:/var/lib/postgresql/data -e POSTGRES_PASSWORD=omq -e TZ=Europe/Prague -e PGTZ=Europe/Prague -d postgres:17
```

*NOTE*: Modify the DB password and time zone names appropriately (see https://en.wikipedia.org/wiki/List_of_tz_database_time_zones for valid time zone names)

Create persistent directories for Qorus:
```
mkdir -p $HOME/qorus/etc $HOME/qorus/user $HOME/qorus/log
```

Download and start the Qorus image in a Docker container:

```
docker run --name qorus \
    --link pg:postgres \
    --restart always
    -p 8011:8011 \
    --ulimit nofile=8192:8192 \
    --ulimit nproc=8192:8192 \
    -e OMQ_DB_NAME=postgres \
    -e OMQ_DB_TYPE=pgsql \
    -e OMQ_DB_HOST=postgres \
    -e OMQ_DB_USER=postgres \
    -e OMQ_DB_PASS=omq \
    -e TZ=Europe/Prague \
    -e QORUS_ADMIN_PASS=changeme \
    -e QORUS_UID=1000 \
    -e QORUS_GID=100 \
    -v $HOME/qorus/etc:/opt/qorus/etc \
    -v $HOME/qorus/log:/opt/qorus/log \
    -v $HOME/qorus/user:/opt/qorus/user \
    -d public.ecr.aws/qorus/qorus-ee:latest
```

*NOTE*:
- Ensure that the `OMQ_DB_PASS` environment variable value matches the password set for the PostgreSQL image above
- Ensure that the `-v` options match the directories created above
- Update the first part of the `-p` option to expose the Qorus instance on another local port (ex: `-p 10011:8011`
  will expose the Qorus instance on local port `10011`)
- Update the value of the `QORUS_ADMIN_PASS` environment variable option above to set a custom admin password (Enterprise Edition only)
- Update the image name if necessary before starting

### Minimal Volumeless Example (Qorus 7.1+)

Qorus 7.1+ can run without any mounted volumes, making Docker deployments simpler and more portable:

```
docker run --name pg -e POSTGRES_PASSWORD=omq -d postgres:17
docker run --name qorus \
    --link pg:postgres \
    -p 8011:8011 \
    -e QORUS_SYSTEMDB="pgsql:omq/omq@postgres(utf8)%postgres" \
    -e QORUS_MASTER_PASSWORD="your-secure-password" \
    -e TZ=Europe/Prague \
    -d public.ecr.aws/qorus/qorus-ee:latest
```

No volumes, no UID/GID configuration, no options files — just the database connection and a master password.

See [Volumeless Operation](#volumeless-operation-qorus-71), [Master Password](#master-password-qorus-71), and [Setting Options via Environment Variables](#setting-qorus-options-via-environment-variables-qorus-71) below for details.

### Podman / Rootless Docker Example

Podman and Docker rootless mode both run containers without real root privileges. The container process runs as root inside the container, but this is mapped to the current user on the host. Therefore `QORUS_UID` and `QORUS_GID` are unnecessary and should not be used.

In Qorus 7.1+, `chown` operations are automatically skipped when the container detects it is running in rootless mode or when directories are not writable, so no special configuration is needed.

Download and start the Qorus image in a podman or rootless Docker container:

```
podman run --name qorus \
    --link pg:postgres \
    --restart always
    -p 8011:8011 \
    -e QORUS_SYSTEMDB="pgsql:omq/omq@postgres(utf8)%postgres" \
    -e QORUS_MASTER_PASSWORD="your-secure-password" \
    -e TZ=Europe/Prague \
    -e QORUS_ADMIN_PASS=changeme \
    -d public.ecr.aws/qorus/qorus-ee:latest
```

For rootless Docker, simply replace `podman` with `docker` in the command above.

*NOTE*: Qorus on podman requires Qorus 6.0.14 or better. Rootless Docker is supported starting with Qorus 7.1.

## Volumeless Operation (Qorus 7.1+)

Qorus 7.1+ can run without any mounted volumes, which simplifies deployment and makes containers fully disposable. This is achieved through several features that eliminate the need for persistent filesystem state:

- **Logs default to stdout** — when no log volume is detected (the container's log directory is on the same device as `/`), Qorus automatically configures all loggers to write to stdout. This integrates naturally with `docker logs`, Kubernetes log collectors, and centralized logging systems.
- **Options stored in the database** — system options are stored in the `system_options` database table instead of the `$OMQ_DIR/etc/options` file. Options can be set via environment variables (see [Setting Options via Environment Variables](#setting-qorus-options-via-environment-variables-qorus-71)).
- **Encryption keys derived from master password** — when `QORUS_MASTER_PASSWORD` is set, encryption keys are derived using PBKDF2 and stored in the database wrapped with AES-256-GCM. No key files need to be mounted. See [Master Password](#master-password-qorus-71) for details.
- **HTTPS certificates auto-generated** — a self-signed certificate is generated inside the container if none is mounted.

**Minimal volumeless example:**
```
docker run --name pg -e POSTGRES_PASSWORD=omq -d postgres:17
docker run --name qorus \
    --link pg:postgres \
    -p 8011:8011 \
    -e QORUS_SYSTEMDB="pgsql:omq/omq@postgres(utf8)%postgres" \
    -e QORUS_MASTER_PASSWORD="your-secure-password" \
    -e TZ=Europe/Prague \
    -d public.ecr.aws/qorus/qorus-ee:latest
```

Volumes can still be mounted for backward compatibility or when persistent local storage is desired (e.g. for user code or log files on the host).

**Option priority** (highest to lowest):
1. Command-line arguments
2. Environment variables (`QORUS_*`)
3. Database (`system_options` table)
4. Options file (`$OMQ_DIR/etc/options`)
5. Defaults

## Master Password (Qorus 7.1+)

The `QORUS_MASTER_PASSWORD` environment variable enables volumeless operation by allowing Qorus to store encryption keys in the database instead of on the filesystem.

**How it works:**
- On first startup with `QORUS_MASTER_PASSWORD` set, Qorus generates encryption keys (for network encryption, sensitive data, and sensitive values) and stores them in the `system_options` database table, encrypted with a key derived from the master password using PBKDF2-HMAC-SHA256 (600,000 iterations) and AES-256-GCM key wrapping.
- On subsequent startups, the master password is used to unwrap the stored keys from the database.
- If the master password is incorrect, Qorus will exit with a `MASTER-KEY-ERROR`.
- If encryption keys already exist as files (from a previous installation), they are automatically migrated to the database.

**When `QORUS_MASTER_PASSWORD` is NOT set:**
- Qorus falls back to file-based encryption keys in `$OMQ_DIR/etc/` (`network.key`, `sensitive_data.key`, `sensitive_value.key`).
- The `$OMQ_DIR/etc` directory must be writable or the key files must already exist.
- This is the traditional behavior and works with mounted volumes.

**Important notes:**
- The master password must be the same on every startup — changing it requires `qctl change-master-password`.
- To migrate existing file-based keys to the database, set `QORUS_MASTER_PASSWORD` and use `qctl migrate-keys`.
- Store the master password securely (e.g. Docker secrets, Kubernetes secrets, or a vault).

## Rootless Containers (Qorus 7.1+)

Qorus 7.1+ supports rootless containers natively, including both podman and Docker rootless mode.

**Key improvements in 7.1:**
- `QORUS_UID`/`QORUS_GID` are auto-detected and unnecessary in rootless mode.
- `chown` operations are automatically skipped when the container is running rootless or when directories are not writable.
- The `--user` flag works with Docker (previously required root).
- No special configuration is needed — rootless mode is detected automatically.

**Running with Docker rootless mode:**
```
docker run --name qorus \
    --link pg:postgres \
    -p 8011:8011 \
    -e QORUS_SYSTEMDB="pgsql:omq/omq@postgres(utf8)%postgres" \
    -e QORUS_MASTER_PASSWORD="your-secure-password" \
    -e TZ=Europe/Prague \
    -d public.ecr.aws/qorus/qorus-ee:latest
```

**Running with podman:**
```
podman run --name qorus \
    --link pg:postgres \
    -p 8011:8011 \
    -e QORUS_SYSTEMDB="pgsql:omq/omq@postgres(utf8)%postgres" \
    -e QORUS_MASTER_PASSWORD="your-secure-password" \
    -e TZ=Europe/Prague \
    -d public.ecr.aws/qorus/qorus-ee:latest
```

## Setting Qorus Options via Environment Variables (Qorus 7.1+)

Any Qorus option can be set via an environment variable using the following naming convention:

| Option Format | Environment Variable Format |
| --- | --- |
| `qorus.<option-name>` | `QORUS_<OPTION_NAME>` |
| `qorus-client.<option-name>` | `QORUS_CLIENT_<OPTION_NAME>` |

Hyphens in option names are replaced with underscores, and the name is uppercased.

**Common examples:**

| Qorus Option | Environment Variable |
| --- | --- |
| `qorus.systemdb` | `QORUS_SYSTEMDB` |
| `qorus.http-secure-server` | `QORUS_HTTP_SECURE_SERVER` |
| `qorus.rbac-security` | `QORUS_RBAC_SECURITY` |
| `qorus.openai-api-key` | `QORUS_OPENAI_API_KEY` |
| `qorus.disable-telemetry` | `QORUS_DISABLE_TELEMETRY` |
| `qorus-client.allow-test-execution` | `QORUS_CLIENT_ALLOW_TEST_EXECUTION` |
| `qorus-client.omq-data-tablespace` | `QORUS_CLIENT_OMQ_DATA_TABLESPACE` |

This is the preferred way to configure Qorus in containers — it is more Docker-native than editing options files and works with volumeless deployments.

*NOTE*: Environment variables take precedence over database-stored and file-based options, but command-line arguments take the highest precedence. See [Volumeless Operation](#volumeless-operation-qorus-71) for the full priority order.

## Docker Usage Info

To run a Qorus container in the background, you can run a command similar to the following:

```
docker run --name <CONTAINER> \
    --link <DB_CONTAINER>:<DB_HOSTNAME> \
    --restart always
    -p 8011:8011 \
    --ulimit nofile=8192:8192 \
    --ulimit nproc=8192:8192 \
    -e OMQ_DB_NAME=postgres \
    -e OMQ_DB_TYPE=pgsql \
    -e OMQ_DB_HOST=postgres \
    -e OMQ_DB_USER=postgres \
    -e OMQ_DB_PASS=omq \
    -e TZ=Europe/Prague \
    -e QORUS_ADMIN_PASS=changeme \
    -e QORUS_UID=1000 \
    -e QORUS_GID=100 \
    -v /path/to/omqdir/etc:/opt/qorus/etc \
    -v /path/to/omqdir/log:/opt/qorus/log \
    -v /path/to/omqdir/user:/opt/qorus/user \
    -d public.ecr.aws/qorus/qorus-ee:latest
```

The `--link` option is used to connect the Qorus container to another container. In this case a DB container since Qorus requires a database for functioning.

The `--restart` option configures the behaviour when the container exits, whether it be through an error, a normal exit etc. Since we usually want Qorus to always be running, we select the `always` flag.

The `-p` options are used to forward/publish internal container ports to host's ports.
By default, Qorus is set up to run on port 8011 for HTTPS traffic
(note that a self-signed certificate is used).  If you want to have multiple Qorus containers running on
the same machine with the default config, you can simply map them to different outer ports, for example
like this: `-p 12345:8011`. Without these port options, you won't be able to connect to Qorus from outside the container.
With the given option, you can connect to the Qorus instance with `https://localhost:8011` in the browser or using the
REST API.  Note that the format is *-p host_post:container_port*, so if you use `-p 12345:8011`, then you would connect
to Qorus with `https://localhost:12345` on the host.

The `-e` options set up environment variables. In Qorus 7.1+, the `QORUS_SYSTEMDB` environment variable is the preferred way to configure the system DB connection (see [System DB configuration](#system-db-configuration)). The `OMQ_DB_*` variables are also supported for backward compatibility but only work on the first initialization.

The `-v` options are used for mounting volumes (host filesystem directories) into the container. In Qorus 7.1+, volumes are optional — see [Volumeless Operation](#volumeless-operation-qorus-71). When volumes are not mounted, they can still be accessed from the Docker data directory.

**NOTE** Omit the `QORUS_UID` and `QORUS_GID` environment variables with podman or rootless Docker (Qorus 7.1+ auto-detects these)

## Minimal example for testing

**Qorus 7.1+ (recommended):**
```
docker run --name pg -e POSTGRES_PASSWORD=omq -e TZ=Europe/Prague -e PGTZ=Europe/Prague -d postgres:17
docker run --name qorus --link pg:postgres -p 8011:8011 -e QORUS_SYSTEMDB="pgsql:omq/omq@postgres(utf8)%postgres" -e QORUS_MASTER_PASSWORD="test" -e TZ=Europe/Prague -d public.ecr.aws/qorus/qorus-ee:latest
docker exec -it qorus bash -l
```

**Pre-7.1 (using `OMQ_DB_*` variables):**
```
docker run --name pg -e POSTGRES_PASSWORD=omq -e TZ=Europe/Prague -e PGTZ=Europe/Prague -d postgres:17
docker run --name qorus --link pg:postgres -p 8011:8011 --ulimit nofile=8192:8192 --ulimit nproc=8192:8192 -e OMQ_DB_NAME=postgres -e OMQ_DB_TYPE=pgsql -e OMQ_DB_HOST=postgres -e OMQ_DB_USER=postgres -e OMQ_DB_PASS=omq -e QORUS_TZ=Europe/Prague -d public.ecr.aws/qorus/qorus-ee:latest
docker exec -it qorus bash -l
```

*NOTE*:
- The above examples do not mount any config directories from the host. With Qorus 7.1+ and `QORUS_MASTER_PASSWORD`, options and encryption keys are stored in the database, so no volumes are needed. Without `QORUS_MASTER_PASSWORD`, neither the DB nor Qorus will run with persistent configuration; this should only be used for quick testing.

## Logging

Qorus supports three logging modes: **stdout** (default in volumeless containers), **file-based** (default when a log volume is mounted), and **Elasticsearch** (for centralized log management).

### Auto-detection (Qorus 7.1+)

Qorus automatically detects the logging mode based on whether a log volume is mounted:
- **No log volume mounted** — all loggers are directed to stdout, integrating naturally with `docker logs`, Kubernetes log collectors, and Docker log drivers.
- **Log volume mounted** — loggers write to rotating files in `$OMQ_DIR/log` (detected by comparing the device ID of `/opt/qorus/log` with its parent directory).

### Stdout logging

This is the default in volumeless containers. To view logs:
```
docker logs <CONTAINER>
```

To force stdout logging even when a log volume is mounted:
```
-e QORUS_FORCE_LOG_STDOUT=1
```

### File-based logging

To enable file-based logging, mount a volume at `/opt/qorus/log`:
```
-v $HOME/qorus/log:/opt/qorus/log
```

Qorus writes rotating log files for workflows, services, jobs, and system components. Logs can be read by connecting to the container or from the mounted directory on the host.

To reset loggers to file-based defaults (e.g. after previously switching to stdout or Elasticsearch):
```
-e QORUS_FORCE_RESET_LOGGERS=1
```

*NOTE*: `QORUS_FORCE_LOG_STDOUT` and `QORUS_FORCE_RESET_LOGGERS` conflict with each other — do not set both.

### Elasticsearch logging

Qorus can ship logs directly to Elasticsearch using the built-in `LoggerAppenderElasticSearch` appender. Set the `QORUS_ELASTICSEARCH_URL` environment variable:

```
docker run --name qorus \
    --link pg:postgres \
    -p 8011:8011 \
    -e QORUS_SYSTEMDB="pgsql:omq/omq@postgres(utf8)%postgres" \
    -e QORUS_MASTER_PASSWORD="your-secure-password" \
    -e QORUS_ELASTICSEARCH_URL="http://elasticsearch:9200" \
    -e TZ=Europe/Prague \
    -d public.ecr.aws/qorus/qorus-ee:latest
```

This configures all loggers to write to Elasticsearch with date-based index patterns (e.g. `qorus-wf-2026.02.28`, `qorus-svc-2026.02.28`).

Logger configuration is stored in the database and persists across container restarts.

## Connecting to running container

To connect to running instance with shell access, run the following:

```
docker exec -it <CONTAINER> bash -l
```

This will open a root bash login shell inside the container.  The `-l` option ensures that a login shell is used which
will set up the shell's environment so that programs and scripts in the container can communicate with Qorus properly.

## Qorus user and directory permissions

The Qorus Docker image is set up so that the `runit` init system runs under *root* user and Qorus runs under a special *qorus* user. By default, this user will have UID and GID both set to 999.

The following directories will also always get "chowned" (get their owner user and group set) to these UID and GID values during the container initialization (before launching Qorus):

* `$OMQ_DIR/etc`
* `$OMQ_DIR/log`
* `$OMQ_DIR/user`

This is done so that the *qorus* user is able to write to these directories.

If you want to have Qorus run under a different user, please create the user in the host system and supply the user's UID and GID to the Docker container with `QORUS_UID` and `QORUS_GID` environment variables. The affected OMQ_DIR directories will then get their owner UID and GID set to these values as well. Be aware that both of these environment variables have to be set, if you want to use them.

Another way how to set up the *qorus* user and group is to mount the `$OMQ_DIR/etc`, `$OMQ_DIR/log` and/or `$OMQ_DIR/user` directories as container volumes, and have them be owned under the correct user and group in the host filesystem. The container will then set up *qorus* user to match this UID and GID, and will also "chown" the other directories if they are owned by someone else.

The order in which these possibilities are checked:

1. If `QORUS_UID` and `QORUS_GID` environment variables are set up, they will be used.
2. If the affected `$OMQ_DIR` directories are owned by other user/group than root (UID or GID different from 0), then UID and GID will be taken from the first directory with different owner than root. These directories are checked in the following order:
    1. `$OMQ_DIR/etc`
    2. `$OMQ_DIR/log`
    3. `$OMQ_DIR/user`
3. The mounted `$OMQ_DIR` directories are either owned by the *root* user and group, or the volumes were not mounted (and are owned by *root* by default). In this case the default *qorus* user with UID and GID 999 will be used and the directories "chowned" by this user and group.

In Qorus versions before 7.1, you must run the Qorus Docker image under the *root* user (i.e. don't use the `--user` option of `docker run` command), otherwise the above setup will fail.

**Qorus 7.1+**: In rootless mode (podman or Docker rootless), `chown` is skipped automatically when directories are not writable, and `QORUS_UID`/`QORUS_GID` are auto-detected. The `--user` flag is also supported. See [Rootless Containers](#rootless-containers-qorus-71) for details.

## Enabling RBAC

RBAC (Role-Based Access Control) is disabled by default in a new Docker instance of Qorus Enterprise Edition.  To enable it, use one of the following methods:

**Using an environment variable (Qorus 7.1+, recommended for containers):**
```
-e QORUS_RBAC_SECURITY=true
```

**Using the options file:**

Edit the `$OMQ_DIR/etc/options` file in the container (the `$OMQ_DIR/etc` directory is mounted from the host as well, so this file can also be edited on the host) and enable the `qorus.rbac-security` option by including a line like the following in the file:
```
qorus.rbac-security: true
```

Then restart qorus (ex: `docker restart qorus`)

See the next section for information on how to set the password for the *admin* user.

**NOTE** RBAC is not supported in the Community Edition

## Qorus admin account

The *admin* account is created by `schema-tool` during schema alignment during initialization phase of the Qorus Enterprise Edition container.  Its password is set to a random string.  If the `QORUS_ADMIN_PASS` environment variable is set when the Docker container is started for the first time, the account password will be set to the value of this environment variable.

If no password environment variables were set, then the random string used to set the *admin* user's password is logged in the output during the container's initialization.

To reset the *admin* password on subsequent runs of the Docker container, set `FORCE_UPDATE_ADMIN_USER=1` and restart the container (ex: `docker restart qorus`).

**NOTE**
- If RBAC is not enabled then user authentication is not required to access Qorus.
- RBAC is not supported in the Community Edition.

## Ports

Qorus is set to run on port `8011` for HTTPS traffic by default (using a self-signed certificate).  The port can be changed via the `QORUS_HTTP_SECURE_SERVER` environment variable (Qorus 7.1+) or by editing the `$OMQ_DIR/etc/options` file.  In order to be able to connect to these ports from outside the container, you have to "publish" these ports using the `-p` option of the `docker run` command.

## System DB configuration

There are three ways to configure Qorus's system DB:

1. **`QORUS_SYSTEMDB` environment variable (Qorus 7.1+, recommended for containers)**. Set the full connection string directly:

    ```
    -e QORUS_SYSTEMDB="pgsql:omq/omq@postgres(utf8)%postgres"
    ```

    This is the preferred method for containerized deployments. Unlike the `OMQ_DB_*` variables, `QORUS_SYSTEMDB` works on every startup (not just the first initialization) and supports the full Qore datasource connection string format.

2. **`OMQ_DB_*` environment variables** during the initial setup. Simply set the correct environment variables with DB connection
info. For example:

    ```
    -e OMQ_DB_NAME=postgres -e OMQ_DB_TYPE=pgsql -e OMQ_DB_HOST=postgres -e OMQ_DB_USER=postgres -e OMQ_DB_PASS=omq
    ```

    These could also be set from the Docker Compose configuration file.

    *NOTE*: The `OMQ_DB_*` environment variables only work when Qorus is initialized for the first time.  To change the DB
    connection after the initial setup, use `QORUS_SYSTEMDB` (Qorus 7.1+) or edit the `qorus.systemdb` option in the `options` file as described in the
    following item.

3. Edit the `$OMQ_DIR/etc/options` file with `qorus.systemdb` option set to the desired value
   (`/opt/qorus/etc/options` in the Docker container, `qorus-etc/options` on the host). For example:

    ```
    qorus.systemdb: pgsql:omq/omq@omq(utf8)%db-host
    ```

    For more information on this option, see:
    https://qoretechnologies.com/manual/qorus/current/qorus/systemoptions.html#systemdb and
    https://qoretechnologies.com/manual/qorus/current/qore/lang/html/group__dbi__functions.html#ga5bc0c2cfb4f1bfbf73c527f9441a6dbe

## Environment variables

The following are environment variables that you can set when running the Docker container with the `-e` options, or that you can configure in the Docker Compose file. They are read during the container initialization phase, before launching Qorus.

In Qorus 7.1+, any Qorus option can also be set via a `QORUS_*` environment variable — see [Setting Options via Environment Variables](#setting-qorus-options-via-environment-variables-qorus-71) for the naming convention.

| Variable | Description |
| --- | --- |
| `DISABLE_QORUS_TELEMETRY` | if set to `Y` will disable telemetry which will disable all access to Qore Technologies' cloud APIs as well as any associated functionality (Qorus 7+)
| `FORCE_INIT_STEPS` | will force all init steps to be done |
| `FORCE_LOAD_SYSTEM_SERVICES` | will force oloading of all system jobs and services from the `$OMQ_DIR/system` directory |
| `FORCE_UPDATE_ADMIN_USER` | will force the init step of updating admin user password to run; the password won't be updated if the `QORUS_ADMIN_PASS` environment variable isn't set (see `2` below) |
| `OMQ_DB_NAME` | database name (see `1` below) |
| `OMQ_DB_TYPE` | database type, one of `pgsql`, `oracle` or `mysql` (see `1` below) |
| `OMQ_DB_HOST` | database host, assumed to be `localhost` if omitted (see `1` below) |
| `OMQ_DB_USER` | database username (see `1` below) |
| `OMQ_DB_PASS` | database password (see `1` below) |
| `OMQ_DB_ENC` | database encoding, assumed to be `utf8` if omitted (see `1` below) |
| `OMQ_DB_TABLESPACE` | DB tablespace, assumed to be `pg_default` if omitted and the system DB is PostgreSQL; note that this tablespace is used for both data and indexes; for separate tablespaces, use env vars `QORUS_CLIENT_OMQ_DATA_TABLESPACE` and `QORUS_CLIENT_OMQ_INDEX_TABLESPACE` (Qorus 7.1+) or edit the `qorus-client.omq-data-tablespace` and `qorus-client.omq-index-tablespace` options in the `options` file |
| `OMQUSER_DB_NAME` | `omquser` database name (see `3` below);  |
| `OMQUSER_DB_TYPE` | database type, one of `pgsql`, `oracle` or `mysql` (see `3` below) |
| `OMQUSER_DB_HOST` | database host, assumed to be `localhost` if omitted (see `3` below) |
| `OMQUSER_DB_USER` | database username (see `3` below) |
| `OMQUSER_DB_PASS` | database password (see `3` below) |
| `OMQUSER_DB_ENC` | database encoding, assumed to be `utf8` if omitted (see `3` below) |
| `OPENAI_API_KEY` | the Open AI API key (Qorus 7+)
| `QORE_TYPESCRIPT_ACTION_SCRIPTS` | A colon-separated list of JavaScript files containing data provider app-action definitions and code; files must use absolute paths from the server's perspective; for example a file in a persistent local location like `user/apps/my_app/index.js`, the path to use in this environment variable would be `/opt/qorus/user/apps/my_app/index.js` (Qorus 7+) |
| `QORUS_ADMIN_PASS` | Qorus admin user password, to which the *admin* account password will be set (see `2` below) |
| `QORUS_DUMB_INIT` | set to `1` to use `dumb-init` instead of `runit` as the init system (Qorus 7.1+) |
| `QORUS_ELASTICSEARCH_URL` | Elasticsearch URL for log shipping, e.g. `http://elasticsearch:9200`; configures all loggers to write to Elasticsearch with date-based index patterns (Qorus 7.1+); see [Elasticsearch logging](#elasticsearch-logging) |
| `QORUS_FORCE_CHECK_SCHEMA` | Force the schema alignment to run; allows for DB downgrades to be performed when starting Qorus
| `QORUS_FORCE_LOG_STDOUT` | Reconfigure all loggers and appenders to output to `stdout`; conflicts with `QORUS_FORCE_RESET_LOGGERS` (requires Qorus 7.0.7+)
| `QORUS_FORCE_RESET_LOGGERS` | Reconfigure all loggers and appenders to output to standard file locations; conflicts with `QORUS_FORCE_LOG_STDOUT` (requires Qorus 7.0.7+)
| `QORUS_GID` | GID under which Qorus will run; auto-detected in rootless mode (Qorus 7.1+) |
| `QORUS_MASTER_PASSWORD` | master password for encryption key derivation; enables volumeless operation by storing keys in the DB (Qorus 7.1+); see [Master Password](#master-password-qorus-71) |
| `QORUS_SYSTEMDB` | system DB connection string, e.g. `pgsql:omq/omq@postgres(utf8)%db-host`; preferred over `OMQ_DB_*` variables (Qorus 7.1+); works on every startup, not just initial setup |
| `QORUS_UID` | UID under which Qorus will run; auto-detected in rootless mode (Qorus 7.1+) |
| `TZ` | The time zone locale for the container (ex: `Europe/Prague`: see https://en.wikipedia.org/wiki/List_of_tz_database_time_zones for more info)

The `OMQ_DB_*` environment variables related to system DB configuration are more suited for just trying out the Qorus Docker image. For production use-cases with Qorus 7.1+, use `QORUS_SYSTEMDB` with `QORUS_MASTER_PASSWORD` for a clean, volumeless deployment. For older versions, consider mounting the `$OMQ_DIR/etc` directory with the `options` file already properly configured.

*NOTES*
1. The DB environment variables (`OMQ_DB_*`) only take effect when Qorus is first initialized; if an `$OMQ_DIR/etc/options` file exists already with a `qorus.systemdb` option, these options are ignored.  In this case, use `QORUS_SYSTEMDB` (Qorus 7.1+) or edit the `$OMQ_DIR/etc/options` file directly and restart the container.
2. Options related to RBAC and users are only supported by the Enterprise Edition; the Community Edition does not support RBAC or users
3. The `omquser` datasource is created with the same connection as the main system schema if no `OMQUSER_DB_*` environment variables are set
