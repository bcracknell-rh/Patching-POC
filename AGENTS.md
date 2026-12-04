# Patching POC implementation context

Snapshot: 2026-12-04. Inspect `git status --short`, then read only relevant source files. Code takes precedence over documentation. Discover deployment status and infrastructure addresses locally; they are not recorded here.

## Goal and architecture

Reusable Ansible asset for RHEL 10.2 patching with Satellite 6.19, containerized AAP 2.7, and local Red Hat Lightspeed services. Target outcome: different content in Dev/QA/Prod, environment-scoped patching and validation, approval gates, and repeatable deployments preserving installed state.

- Configurable AWS defaults: `ap-southeast-2`, VPC `10.0.0.0/16`, connected subnet `10.0.1.0/24`, private subnet `10.0.2.0/24`.
- Connected Satellite: RHEL 9, public subnet, Red Hat content ingress and SSH bastion. Provides bootstrap content for the downstream Satellite.
- Disconnected Satellite: RHEL 9, private subnet, ISS Network Sync from upstream, Lightspeed/IOP containers, and Gitea. Owns workload Content Views and lifecycle environments.
- AAP: RHEL 10.2, private subnet, rootless container installation from an offline bundle. Gitea supplies its playbook project; Private Automation Hub and execution environments supply collections.
- Managed VMs: `rhel10-dev`, `rhel10-qa`, `rhel10-prod`, registered to the disconnected Satellite using environment-specific activation keys.

“Disconnected” means VPC-only routing without internet/NAT, not a physical air gap. Private systems must not depend on direct Red Hat CDN, container registry, Galaxy, or GitHub access. The downstream Satellite's own OS registers to upstream; AAP and managed VMs register downstream.

## Deployment map

Numbered entry points are under `playbooks/`. Run from the repository root.

| Playbook | Responsibility |
| --- | --- |
| `01-provision-networking.yml` | VPC, subnets, gateway, route tables; supports existing infrastructure inputs. |
| `02-deploy-satellite.yml` | Connected EC2 instance; `roles/satellite_deploy`. |
| `03-configure-satellite.yml` | Upstream repositories and `RHEL9-Satellite` bootstrap CV, `Downstream` LCE, `ak-downstream-sat`; `roles/satellite_configure`. |
| `04-deploy-disconnected-satellite.yml` | Downstream EC2/Satellite, ISS, RHEL/AAP content sync, `ak-aap`, IOP images, Gitea; `roles/satellite_disconnected_deploy`. |
| `05-configure-disconnected-content.yml` | Downstream `RHEL10` CV, dated versions, Dev/QA/Prod LCEs, activation keys, host groups; opens its own API tunnel. |
| `06-sync-lightspeed-data.yml` | Download and transfer CVE map through temporary controller storage for downstream IOP. |
| `07-deploy-aap.yml` | Check local bundle/rsync, provision private AAP instance; `roles/aap_bootstrap`. |
| `08-provision-vms.yml` | Check REX key, provision/register three VMs using phase 05 keys, configure repositories and SSH authorization. |
| `09-configure-aap-workflow.yml` | Refresh all three infrastructure instances by saved ID; check SSH/Gitea, open managed AAP API tunnel; sync runtime playbooks and create AAP credentials, Satellite inventory, scoped job/workflow templates, approvals, weekly schedule. |

There is no master playbook. No EC2 stop/start is required between phases. `import_playbook` can chain phases, but Gitea's first-time GUI setup deliberately stops 04. Rerun 04 normally afterward: `--start-at-task` skips required in-memory inventory construction.

## Configuration and implementation locations

- `playbooks/vars/aws.yml`: network/security defaults, AWS key pair, `aws_ssh_private_key_file` (default `./{{ aws_key_name }}.pem`).
- `inventory/group_vars/all.yml`: hostnames/domain. Component files `satellite.yml`, `disconnected_satellite.yml`, `aap.yml`: sizing, repositories, registration. Additional settings live in role defaults.
- `playbooks/vars/disconnected_content.yml`: workload CV repositories, date cutoffs, LCEs, activation keys, host groups. Change lifecycle policy here.
- `roles/aap_bootstrap/{tasks/main.yml,templates/inventory.j2}`: offline bundle preparation and installation.
- `playbooks/tasks/publish_promote_downstream.yml`: canonical helper included by 05. The similarly named `playbooks/publish_promote_downstream.yml` is not the helper 05 uses.
- `credentials.yml.example`: input schema. Actual `credentials.yml`, PEM keys, manifests and downloaded bundles are private inputs; do not embed their contents in documentation or logs.
- `playbooks/vars/{aws,satellite,disconnected_satellite,aap}_resources.yml`: generated deployment state. `playbooks/.ssh_config_disconnected`: generated per-host SSH blocks. Some generated files remain tracked; inspect diffs before committing.
- `inventory/aws_ec2.yml`: AWS inventory groups use `role_`/`env_` prefixes and currently compose public addresses. Private provisioning instead uses `add_host` with explicit private addresses and bastion arguments. AAP's Satellite inventory is separate.

## Operational conventions to preserve

- Ansible local modules start in `playbooks/`; commands using project-relative files need `chdir: "{{ playbook_dir }}/.."`.
- SSH user is normally `ec2-user`; use `IdentitiesOnly=yes`, batch mode, and connection timeouts on both target and nested bastion SSH. Generated configuration references root-relative keys, never a developer's absolute home path.
- EC2 public IPs change after stop/start. Phases 04, 06, 07, 08 refresh upstream state using its saved instance ID. Phase 09 refreshes upstream, downstream, and AAP state, requiring all three running. Do not assume unrelated entry points refresh automatically.
- Explicitly set `ansible_connection: ssh` for remote delegates added during a local play. For locally delegated transfers, read destination connection variables from `hostvars[inventory_hostname]`.
- AAP uses direct `rsync`/`argv`, root `chdir`, `.rsync-partial`, and passwordless remote sudo. Keep the repo tidy: no wrapper script. Controller rsync is checked; target rsync is installed. Healthy AAP skips installer preparation/execution. Bundle paths support root-relative, absolute, and `~/` forms.
- AAP inventory sets `bundle_install=true`; omit registry credentials even when shared credentials contain them for connected-side image pulls. Run `ansible.containerized_installer.install` as the installation user.
- Controller defaults job-container networking to `slirp4netns:enable_ipv6=true`, whose `10.0.2.0/24` subnet overlaps the AWS private subnet. Configure `aap_ee_network_cidr` (default `192.168.250.0/24`) in `inventory/group_vars/aap.yml` outside routed networks. The installer inventory sets `controller_extra_settings` accordingly. `roles/aap_bootstrap/tasks/configure-ee-network.yml` repairs existing persistent Controller settings in phases 07/09, preserving SELinux/security options and restarting Controller task/web user services only when changed. Phase 09 explicitly retries project synchronization after the network preflight.
- Private host setup enables RHSM repository management, disables RHUI without relying on `dnf config-manager`, and uses downstream repositories. Managed VMs enable RHEL 10 BaseOS/AppStream.
- Preserve Gitea `/etc/gitea/app.ini` on reruns (`force: false`). Setup requires group write (`0660`); after setup, use `0640` and directory `0750`. Its service runs as `git`.
- Gitea's browser-created account has its own password. Set `gitea_admin_user` and `gitea_admin_password` in `credentials.yml` to match it; phases 04/09 default to `gitea-admin` and `satellite_admin_password` only when omitted. Credentials changes do not reset Gitea's stored password. Phase 09 reports a safe, explicit authentication error on HTTP 401 while keeping the authenticated response hidden.
- UI ports: Satellite/AAP HTTPS `443`, Gitea HTTP `3000`. Local tunnels: downstream Satellite `14443` (opened by 05), AAP `8443`, Gitea `3000`. Use current resource values; tunnels may remain open across reruns. TLS/SSH verification is relaxed in this POC.
- 09 manages its AAP tunnel via `/tmp/patching-poc-aap-<instance-id>-<port>`, reopening it on reruns. Override `aap_tunnel_local_port` or supply `aap_tunnel_url` for an existing endpoint. It copies only the four runtime `patch-*.yml` files from the controller into a temporary downstream Gitea clone, commits changes without force-push, and always removes staging. Gitea authentication uses environment-provided Git headers with `no_log`.
- AAP Satellite inventory uses the built-in `Red Hat Satellite 6` credential separately from runtime extra-var injection. Source variables build `lce_Dev`/`lce_QA`/`lce_Prod` groups from content attributes and compose private addresses. Apply and validation templates share each environment's limit; validation receives the downstream URL via the runtime credential. Approval nodes use `unified_job_template.type: workflow_approval`.

## Content policy and runtime patching

LCE chain: `Library → Dev → QA → Prod`. One downstream `RHEL10` CV includes BaseOS/AppStream, original packages without errata, and issued-date inclusion rules for security, bugfix, enhancement errata.

Cutoffs constrain errata issue dates, not every RPM's build date.

Current fixed cutoffs in `disconnected_content.yml`: June 30, 2026 → Dev/QA/Prod; July 31 → Dev/QA; August 31 → Dev. Final intended state is Prod=June, QA=July, Dev=August. Dates do not advance automatically. Satellite assigns actual version numbers; descriptions are labels and the helper's existence check. A matching description skips both publishing and promotion, so a rerun does not repair an interrupted promotion automatically.

05 loops the helper per CV version; promotion loops over that version's LCEs. Keep task headings static when loop variables are unavailable at banner rendering.

Intended AAP cadence: downstream sync/publish → Dev promote/apply/validate → approval → QA promote/apply/validate → approval → Prod promote/apply/validate. Runtime entry points under `playbooks/`: `patch-publish-cv.yml` (sync/publish), `patch-promote.yml` (preceding LCE promotion), `patch-apply.yml` (serial updates/reboot/profile upload), `patch-validate.yml` (OS, errata, services, disk, Satellite).

RPMs cross the boundary via ISS. IOP images currently cross via Podman export to upstream `/pub/iop-images.tar`, private HTTPS download, then Podman load (README's controller-transfer description is stale). 06 explicitly downloads `cvemap.xml` from Red Hat on upstream, transfers it through controller temporary storage, and writes `/var/lib/foreman/cvemap.xml` downstream; no refresh API call is needed. CDN sync and artifact ingress belong on the connected side, not disconnected AAP jobs.

## Follow-up areas before claiming a complete working cadence

- 09's instance discovery, SSH/tunnel, repository staging, credential types, inventory grouping, environment limits and approval schema have received an alignment review. Full AAP configuration and workflow execution still need live validation.
- 09 does not provision a custom execution environment. Verify runtime collections, especially `redhat.satellite`, are available offline; installing controller-side requirements does not populate AAP execution environments.
- `patch-apply.yml` assumes `needs-restarting` and `katello-package-upload` exist; 08 does not explicitly install them.
- Publishing a new patch CV does not advance the fixed errata cutoff. Decide how operational patch windows update the filter before expecting newer errata.
- In `roles/satellite_configure/tasks/main.yml`, explicit RHEL10/EUS/AAP sync blocks are commented out; a later product loop still syncs RHEL and Satellite. Verify EUS/AAP availability before downstream sync.
- 09 schedules the full workflow for Tuesdays 06:00 UTC, including Prod approval. The recurrence rule includes the explicit `INTERVAL=1` required by AAP; schedule creation was verified against the live API. Its existing “Dev/QA” schedule name is retained to avoid creating a duplicate on upgrades; its description explains the scope. README MCP names, container counts and costs are not implementation guarantees.

## Validation and fresh chat use

Prerequisites: Ansible Core 2.16+, required AWS Python SDKs/authentication, SSH key, controller rsync, Red Hat subscriptions/manifests, offline AAP bundle, and collections installed with `ansible-galaxy collection install -r requirements.yml` (some require authenticated Automation Hub).

For syntax-only review without querying default AWS inventory:

```sh
ANSIBLE_INVENTORY_ENABLED=host_list ansible-playbook -i 'localhost,' playbooks/08-provision-vms.yml --syntax-check
git diff --check
```

Prior checks covered syntax, AWS/SSH/REX preflights, small resumed rsync transfers/checksums, and repository/key/hostname fixtures. Phase 09 additionally passed offline checks for address persistence, failed instance preflights, SSH key path resolution, actual Satellite inventory plugin grouping/private addresses with both report and host API fixtures, and repeatable Git sync preserving history. The execution-environment subnet fix passed local overlap-rejection, idempotence, security-option-preservation and installer-inventory fixtures, plus a live AAP project sync after repairing the overlapping network. Syntax checks passed for 07, 09 and `patch-validate.yml` with Ansible Core 2.19.15. These do not certify full AAP installation, VM provisioning, or the complete cadence. Temporary diagnostic scripts are not project dependencies.

Fresh-chat prompt: “Read PROJECT_CONTEXT.md, inspect git status, then implement <task>. Read only relevant source files.” Update this file when design, entry points or known gaps change.
