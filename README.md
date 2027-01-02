# Homelab application consumer

Native Ansible orchestration for the managed application inventory published by
`jpe-opentofu/tf-homelab-apps`. The catalog selects roles and host groups; runtime
settings belong to each application ID, so applications can share a Docker host.

Install the versioned collections with `ansible-galaxy collection install -r
requirements.yml`. Supply `TOFU_INVENTORY_PATH` or an explicit
`TOFU_INVENTORY_S3_URI` for the dedicated application artifact, along with the
shared resolver's runtime object storage configuration when needed, then run:

```sh
ansible-playbook playbooks/site.yml -e apps_scope=all
ansible-playbook playbooks/site.yml -e apps_scope=area/biz
ansible-playbook playbooks/site.yml -e apps_scope=app/biz/twenty
ansible-playbook playbooks/site.yml --tags area_biz
ansible-playbook playbooks/site.yml --tags app_biz_twenty
```

Use exactly one scope or tag. Matching scope and tag arguments are accepted;
conflicting arguments, multiple tags, skipped tags, unknown scopes, explicit
disabled applications, and empty target groups fail before remote changes.
`all` selects enabled applications only. An area selects its enabled applications.
Application IDs, areas, dependency IDs, adapter roles, and host groups match
`^[a-z_][a-z0-9_]*$`. Tags match exact strings constructed from the catalog.
If underscores make a tag match multiple scopes, use the explicit slash-separated
`apps_scope`; ambiguous tags fail without selecting a union.

The shared `dryvist.homelab.inventory_resolve` role reads `apps_catalog`,
`containers`, `nodes`, and `domain`. The consumer creates managed host groups
from catalog group names present in container tags. It uses the published
Proxmox container connection and `PROXMOX_SSH_KEY_PATH` for the parent connection.
Static inventory contains only the controller.
The resolver cache is isolated by application source under
`~/.cache/inventory_resolve/apps/`, so an unavailable application object cannot
fall back to a different inventory's cached publication.

The catalog is trusted deployment configuration. Role names come only from its
app and dependency declarations. Dependency lists are flat, deduplicated, and
restricted to selected applications; they are not a recursive dependency graph.
The Docker baseline uses `jacobpevans.platform.docker_engine`. All selected
prerequisites complete before application dispatch begins. A failed dependency
halts convergence.

Every selected guest, including dependency hosts, first switches its Debian
package sources to HTTPS, then receives `node_exporter` on
port 9100, bound to its default IPv4 address when available, and forwards
journald logs over UDP through `jacobpevans.observability.syslog_forwarder`, using the resolved
inventory and runtime environment for its target. Docker hosts configure the
daemon to use journald for container logs, pull Docker Hub images through the
registry caches in the inventory's `cache_proxy_urls.registry`, and run cAdvisor
on port 8080.

The starter catalog selects Twenty on `biz_docker` with no managed dependency
roles. PostgreSQL and RustFS are existing shared services supplied through runtime
settings. Twenty's installer runs persistent local Redis with `noeviction` by
default; external Redis requires an explicit runtime setting.
Semaphore can supply `APPS_RUNTIME_SECRET_PATH` and `APPS_RUNTIME_SECRET_MOUNT`
through its environment provider. Set both or neither; explicit Ansible runtime
variables retain precedence. The repository contains no runtime secret values.

See [the contract and runtime interface](docs/catalog.md) and
[local validation](tests/README.md).
