# Catalog and runtime interface

The producer publishes this versioned, non-secret contract:

```yaml
apps_catalog:
  version: 1
  apps:
    twenty:
      area: biz
      enabled: true
      role: twenty
      host_group: twenty
      infrastructure: [biz_docker]
      dependencies: []
  dependencies: {}
```

Application and dependency role names identify repository adapters, which call
their maintained collection roles. Each declaration's `host_group` must match a
tag on one or more published containers. Infrastructure references stay in the
producer's contract; the consumer configures hosts already provisioned by OpenTofu.
Dependency adapters receive `apps_current_dependency_id` and
`apps_current_dependency_settings`, sourced from
`apps_dependency_runtime[dependency_id]`. Application adapters receive
`apps_current_id` and `apps_current_settings`, sourced from
`apps_runtime[app_id]`. Runtime maps cannot change catalog roles or scope.
The starter has no managed dependency adapters: PostgreSQL and RustFS are existing
shared services. `biz_docker` is the infrastructure unit ID; its producer root is
`deployments/biz/docker`.

The `twenty` adapter passes each application's runtime settings to
`jacobpevans.twenty.twenty`:

| Runtime setting | Installer input |
| --- | --- |
| `environment` | `twenty_environment` |
| `bind_address` | `twenty_bind_address` |
| `port` | `twenty_port` |
| `external_redis`, default `false` | `twenty_external_redis` |
| `project_name`, default `twenty-<app_id>` | `twenty_project_name` |
| `project_dir`, default `/opt/<project_name>` | `twenty_project_dir` |

PostgreSQL is always external. The runtime environment requires `APP_SECRET`,
`ENCRYPTION_KEY`, `SERVER_URL`, and `PG_DATABASE_URL`. Redis runs locally by default
with persistent append-only storage and `noeviction`; omit `REDIS_URL` in this mode.
Explicit `external_redis: true` requires `REDIS_URL` and a dedicated noeviction
instance with append-only persistence. Encryption keys must contain at least 32
characters. Supply distinct ports and project paths for multiple applications
on one host. The installer owns its pinned image version and Compose behavior.
`SERVER_URL` must use HTTPS for this homelab adapter.

The adapter sets `IS_WORKSPACE_CREATION_LIMITED_TO_SERVER_ADMINS` to the string
`"true"` and rejects attempts to weaken it. After initial setup, Twenty permits
workspace creation only for server administrators and requires an invitation or
approved access domain for sign-up. This restriction does not apply before the
first workspace exists; complete bootstrap before opening application ingress.
These semantics
are documented in the [pinned Twenty configuration source][twenty-config].

[twenty-config]:
  https://github.com/twentyhq/twenty/blob/twenty/v2.70.0/packages/twenty-server/src/engine/core-modules/twenty-config/config-variables.ts

The consumer requires `STORAGE_TYPE=s3` and all `STORAGE_S3_REGION`,
`STORAGE_S3_NAME`, `STORAGE_S3_ENDPOINT`, `STORAGE_S3_ACCESS_KEY_ID`, and
`STORAGE_S3_SECRET_ACCESS_KEY` fields. SMTP requires `EMAIL_DRIVER=smtp`,
`EMAIL_FROM_ADDRESS`, `EMAIL_FROM_NAME`, `EMAIL_SMTP_HOST`, and a numeric
`EMAIL_SMTP_PORT` from 1 through 65535. Supply both `EMAIL_SMTP_USER` and
`EMAIL_SMTP_PASSWORD`, or omit both; a partial credential pair is rejected.
Both fields may also be empty to select unauthenticated relay mode. These
settings are validated on the controller before Docker or dependency roles run.
Use unauthenticated mode only with the existing internal relay restricted by a
private-network source allowlist. It requires no per-application SMTP account;
the relay's source restrictions remain mandatory. Keep TLS enabled.
The storage fields point to the existing RustFS service; this consumer does not
provision PostgreSQL, object storage, or their infrastructure.

Inject runtime values through the existing secret provider or automation job's
in-memory variable interface. Keep credentials out of inventory, catalog files,
command-line values, and repository examples. The adapter forwards the complete
`environment` dictionary, including the installer's supported S3 storage and
SMTP settings, without embedding connection details or secret literals. Secret
retrieval remains outside the installer and consumer adapters. The optional
inventory injector uses the maintained `community.hashi_vault.vault_kv2_get`
lookup when the runner supplies both `APPS_RUNTIME_SECRET_PATH` and
`APPS_RUNTIME_SECRET_MOUNT` through its environment provider. Both coordinates
are optional together; a partial pair fails before inventory resolution or
remote changes. Explicit `apps_runtime_secret_path` and
`apps_runtime_secret_mount` variables override their environment defaults.
The shared runner supplies `BAO_ADDR` and `BAO_TOKEN`;
standard `VAULT_ADDR` and `VAULT_TOKEN` are accepted as fallbacks. The returned
document's `apps_runtime` map becomes the runtime interface. Explicit runtime
extra vars take precedence. No credentials are supplied by this repository.
