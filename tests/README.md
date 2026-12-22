# Native Ansible validation

The fixtures generate 100 enabled business apps, 1 enabled app in another area,
and 1 disabled app with native Jinja. No service credentials or target machines
are required. Run from the repository root with the declared collections
installed:

```sh
ANSIBLE_ROLES_PATH=roles:tests/roles ansible-playbook tests/selection.yml
ansible-playbook tests/inventory.yml
ansible-playbook tests/twenty_preflight.yml
ansible-playbook tests/ai_trader.yml
ansible-playbook tests/cli_failures.yml
ansible-playbook tests/cli.yml --tags area_biz -e expected_apps=100 -e expected_dependencies=2
ansible-playbook tests/cli.yml --tags app_biz_app_one -e expected_apps=1 -e expected_dependencies=2
ansible-playbook tests/cli.yml -e apps_scope=all -e expected_apps=101 -e expected_dependencies=3
ansible-playbook tests/cli.yml -e @tests/vars/shared_all.yml
ansible-playbook tests/cli.yml -e @tests/vars/shared_area.yml
ansible-playbook tests/cli.yml -e @tests/vars/shared_app.yml
ansible-playbook playbooks/site.yml --syntax-check
ansible-lint
```

The selection scenario asserts exact app and dependency counts, fails closed on
invalid and conflicting scopes, rejects a missing group, and dispatches 2 apps
to the same host while asserting that their runtime variables remain distinct.
Expected failures use Ansible blocks and rescue and must match the intended
assertion message. The CLI scenarios exercise Ansible's actual tag filtering.
The inventory scenario runs the production resolver against a generated local
publication and asserts exact groups, scoped hosts, and container transport.
Twenty preflight accepts a synthetic complete environment and rejects missing
encryption, database, or Redis inputs, S3 storage, and the SMTP email driver.
These are orchestration tests;
they do not claim a live application deployment.

The shared scope cases use `tests/fixtures/apps_catalog.json`, an unchanged copy
of the synthetic `examples/apps_catalog.json` owned by
[`jpe-ansible/homelab-contracts`](https://github.com/jpe-ansible/homelab-contracts/pull/497).
Update that fixture in its owning repository, then synchronize its exact bytes
here and in the OpenTofu launcher tests. These cases assert exact application
and dependency IDs for all, area, and app scopes. The separate generated
100-app scenarios retain the scale and shared-host checks.

For the cross-repository starter integration, first obtain the producer's native
synthetic `ansible_inventory` output, then run the same limit and scope used by
Semaphore:

```sh
ansible-playbook tests/producer.yml --limit all -e apps_scope=app/biz/twenty -e apps_producer_inventory_path=/path/to/synthetic-inventory.json
```

This imports the production inventory loader, applies the Twenty preflight with
synthetic runtime inputs, and asserts `biz_docker`, zero managed dependencies,
and preservation of every published container transport field. It does not
connect to managed hosts. The default local Redis scenario omits `REDIS_URL`;
the external Redis scenario sets `external_redis: true` and requires a URL.
The CLI failure suite also exercises absent and partial runtime environment
coordinates and verifies that explicit variables retain precedence without
performing a credential lookup. Twenty preflight rejects attempts to disable
restricted workspace creation.
