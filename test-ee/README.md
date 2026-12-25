# test-ee

TEST EE

## What's included

### Ansible collections

| Collection | Version | Source |
|---|---|---|
| ansible.posix | 2.2.2 | Private Automation Hub (rh-certified) |
| community.general | 14.1.0 | Private Automation Hub (community) |



## Details

- **Tags:** `execution-environment`

- **Image registry:** `ghcr.io/makochu/test-ee:1.0`

## Use this execution environment

If your EE uses collections from private sources (Automation Hub, private automation hub), update the token settings in `ansible.cfg` before building.


Log in to the registry and pull the image:

```bash
podman login ghcr.io
podman pull ghcr.io/makochu/test-ee:1.0
```

If the registry uses a self-signed certificate, you may need to append `--tls-verify=false` to each `podman` command.

To use it in Ansible Automation Platform:

1. Go to **Automation Execution** > **Infrastructure** > **Execution Environments**.
2. Click **Create execution environment** and enter the image URL: `ghcr.io/makochu/test-ee:1.0`
3. Select this execution environment in your job templates.

## Build details

- **Base image:** `registry.redhat.io/ansible-automation-platform/ee-minimal-rhel8:2.18`
- **Definition file:** `test-ee.yml`
- **Template file:** `test-ee-template.yml` - import this into Ansible automation portal to let others create EEs from the same starting point.

To make changes, use this EE's template in Ansible automation portal or rebuild manually with `ansible-builder` and the definition file.
