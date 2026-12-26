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

The `twenty` adapter derives each application's settings from the published
inventory: the guest tagged with the catalog `host_group`, its first storage mount,
its ingress route, its database consumer, and the OpenBao secrets its
`secret_paths` reference. The guest's `storage_mounts` and `secret_paths` follow the
producer contract in `deployments/biz/docker/CONTRACT.md` of `jpe-opentofu/tf-homelab-apps`.
Its `password_secret` reference must resolve, through `dryvist.homelab.secret_path`, to the
catalog consumer's `password_secret`. `apps_runtime[app_id]` overrides any derived value. It
passes the result to `jacobpevans.twenty.twenty`:

| Runtime setting, derived default | Installer input |
| --- | --- |
| `environment`: `SERVER_URL` from the ingress hostname, `APP_SECRET` and `PG_DATABASE_URL` from the referenced secrets | `twenty_environment` |
| `bind_address`, `0.0.0.0` | `twenty_bind_address` |
| `port`, the ingress route port | `twenty_port` |
| `database_host`, `<consumer cluster>.<inventory domain>` | host in `PG_DATABASE_URL` |
| `external_redis`, default `false` | `twenty_external_redis` |
| `project_name`, default `twenty-<app_id>` | `twenty_project_name` |
| `project_dir`, default `/opt/<project_name>` | `twenty_project_dir` |
| `data_dir`, the guest's first mount path | `twenty_local_storage_path` (`<data_dir>/storage`), `twenty_redis_data_path` (`<data_dir>/redis`) |

PostgreSQL is always external. The runtime environment requires `APP_SECRET`,
`SERVER_URL`, and `PG_DATABASE_URL`; Twenty encrypts at rest with `APP_SECRET`
unless `ENCRYPTION_KEY` is supplied. Redis runs locally by default
with persistent append-only storage and `noeviction`; omit `REDIS_URL` in this mode.
Explicit `external_redis: true` requires `REDIS_URL` and a dedicated noeviction
instance with append-only persistence. Secrets must contain at least 32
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

Twenty keeps uploaded files in its default local storage, bind-mounted from
`<data_dir>/storage`; local Redis data lives in `<data_dir>/redis`. Point
`data_dir` at the application's persistent, backed-up data mount. Twenty sends no
mail: the consumer sets `STORAGE_TYPE=local` and
`EMAIL_DRIVER=logger` and rejects any other value. These settings are validated
on the controller before Docker or dependency roles run. This consumer does not
provision PostgreSQL or its infrastructure.

The `ai_trader` adapter takes the address, port and data directory from the published
inventory as well, and requires one enabled ingress route that is private and behind SSO.
The route is named `ai-trader`: route names take hyphens where application ids take underscores.
The rest also comes from the published inventory:

| Inventory field | Installer input |
| --- | --- |
| Guest secret `own_database_password`, at least 24 letters and digits | `ai_trader_database_password` |
| Guest secrets named `agent_<name>` | `ai_trader_agents`, one trading account each |
| Catalog `build_host`: `address`, `user` and public `ssh_host_key` of a guest with Docker and Buildx | `ai_trader_build_host` |
| Catalog `build_host.args`, optional | `ai_trader_build_args` |

Inject runtime values through the existing secret provider or automation job's
in-memory variable interface. Keep credentials out of inventory, catalog files,
command-line values, and repository examples. The adapter forwards the complete
`environment` dictionary without embedding connection details or secret literals. Secret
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

## docs_index

`docs_index` has no web page or ingress route. Normal runs do not fetch
documentation; `docs_index_scrape` opts into indexing and refresh.

Its catalog entry uses `area: biz`, `enabled: true`, `role: docs_index`,
`host_group: docs_index`, `infrastructure: [biz_docker]`, and `dependencies: []`.
Tag its guest `docs_index`. `apps_runtime.docs_index` holds its private settings:
`products`, in the form of `docs_index_docker_products`, and `vpn_secret`, the
`mount` and `path` of the stored WireGuard login with the fields `private_key`,
`address`, `peer_public_key` and `peer_endpoint`. Never list that login in the
guest's `secret_paths`: the guest stack generates a password into every entry there.
