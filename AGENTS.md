# Homelab application consumer

Follow the organization [agent instructions](https://github.com/jpe-ansible/.github/blob/main/AGENTS.md).
This repository owns native Ansible application selection, inventory resolution,
and orchestration. Reusable application installation belongs in the published
collections declared in `requirements.yml`.

Keep environment-specific inventory and credentials in runtime inputs. Preserve
exact scope selection, fail-closed validation, dependency ordering, and per-app
runtime isolation. Do not add custom helper scripts.

Run the native scenarios documented in `tests/README.md`, site syntax validation,
and `ansible-lint` after orchestration changes. Keep the runtime contracts in CI.

Changes reach `main` through pull requests. Keep exactly one `release.yml`
caller using `JacobPEvans/.github/.github/workflows/_release.yml@v1`, with versions
managed by release-please. Keep collection dependencies on their documented refs.
