See:
- [qorus-ce](qorus-ce) for detailed info about Docker images for the Community Edition
- [qorus-ee](qorus-ee) for detailed info about Docker images for the Enterprise Edition

## Quick Start — Volumeless (Qorus 7.1+)

Qorus 7.1+ supports volumeless operation — no mounted volumes, options files, or key files needed:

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

Logs go to stdout, options are stored in the database, and encryption keys are derived from the master password and stored in the DB. See the [Enterprise Edition README](qorus-ee) for details on volumeless operation, the master password, rootless containers, and the generic `QORUS_*` environment variable convention.

## Quick Start — With Persistent Volumes

```
git clone https://github.com/qoretechnologies/qorus-docker.git
cd qorus-docker/qorus-ce
docker-compose up -d
```

Use `qorus-ee` instead of `qorus-ce` above for the Enterprise Edition (requires a license and support agreement from Qore Technologies for production use).

This will create a PostgreSQL database schema for Qorus, local volumes for persistent data and will start Qorus with an HTTPS listener on port 8011 using a self-signed certificate and with RBAC disabled (Enterprise Edition only; the Community Edition does not support users and permissions in any case).

Point your browser to https://localhost:8011 to connect to Qorus; no authentication is required to connect to Qorus in the default configuration.

See either the `qorus-ce` or `qorus-ee` subdirectories for detailed information on Qorus Docker images for the
Community Edition and the Enterprise Edition, respectively.

Click here for Qore Technologies' [public Docker registry](https://gallery.ecr.aws/qorus).

---
**NOTE**: The Qorus Python remote client has been moved to GitHub: https://github.com/qoretechnologies/qorus-remote
