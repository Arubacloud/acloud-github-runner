# Changelog

All notable changes to this project will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

## [1.1.0] - 2026-12-14

### Security
- The action installs a pinned `acloud-cli` version (new input `acloud_cli_version`, default `1.0.1`) and verifies the archive against the release `checksums.txt`, instead of downloading the latest release unverified. A pre-installed `acloud` is no longer used (#26).
- `runner-install.sh` verifies the GitHub Actions Runner tarball against the SHA-256 published for the release (asset digest, or the value in the release notes for older releases) and refuses to install it on mismatch (#26).
- The runner registration token is masked in the job log (#26).
- Temporary files (registration token, rendered cloud-init, API responses) and the `acloud` configuration live in a private directory under `RUNNER_TEMP`, removed when the step ends: nothing is left on persistent self-hosted machines, and an existing `acloud` configuration of the machine's user is no longer overwritten (#26).
- Workflows: actions pinned to commit SHAs; `pages: write` and `id-token: write` only for the docs deploy job, `contents: write` only for the release job (#26).
- Docs site: Docusaurus 3.10.2, React 19, local search 0.55, and npm `overrides` for vulnerable transitive build dependencies; `npm audit` reports 0 vulnerabilities (was 56). Building the docs requires Node.js 20.19 or later. Dependabot now also watches the docs-site npm dependencies, and groups its updates (#26).

### Fixed
- ShellCheck SC2337 warning (`echo | grep -q` under `pipefail`) reported by ShellCheck 0.12 (#26).

## [1.0.0] - 2026-07-29

### Added
- `action.yml`: composite GitHub Action with full input/output definitions; auto-installs `acloud-cli`
- `action.sh`: create and delete modes with server provisioning via `acloud-cli`, polling, and cleanup on failure
- `runner-install.sh`: downloads and installs the GitHub Actions runner binary (x86_64 / ARM64)
- `cloud-init.yml.tpl`: cloud-init template for ephemeral runner self-registration on first boot
- `README.md`: quickstart workflow, input/output reference, flavor table, OS image table, regions, troubleshooting
- CI: `shellcheck` linting workflow and Dependabot for Actions version updates
- Integration test workflow (`workflow_dispatch`)

### Breaking changes (requires acloud-cli v1.0.0+)
- Inputs `vpc_uri`, `subnet_uri`, `security_group_uri`, `keypair_uri` renamed to `vpc_id`, `subnet_id`, `security_group_id`, `keypair_id` to match the new acloud-cli flag names
- `keypair_id` is now optional (was required in the previous release)
- Authentication: `--client-secret` flag removed from `acloud config set`; pass the secret via the `ACLOUD_CLIENT_SECRET` environment variable instead (handled internally — no action input change required)
- `acloud-cli` config is now stored at `~/.config/acloud/config.yaml` (XDG Base Directory)
- GitHub Actions secrets for the integration test workflow renamed: `ACLOUD_VPC_URI→ACLOUD_VPC_ID`, `ACLOUD_SUBNET_URI→ACLOUD_SUBNET_ID`, `ACLOUD_SECURITY_GROUP_URI→ACLOUD_SECURITY_GROUP_ID`, `ACLOUD_KEYPAIR_URI→ACLOUD_KEYPAIR_ID`
