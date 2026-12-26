# Ansible network automation lab: Nokia SR Linux on containerlab

A hands-on lab I'm building to learn **network automation with Ansible**, end to end. It starts
with nothing but a laptop and ends with routers configured, verified and health-checked by code.

Two virtual **Nokia SR Linux** routers run as Docker containers, built by
[containerlab](https://containerlab.dev) from a YAML topology file. Ansible, running on my Mac,
will manage them over the SR Linux **JSON-RPC API**.

```
                 macOS  (Ansible control node)
                  │                       │
          localhost:10443          localhost:20443        <- port mappings (management / API)
                  │                       │
            ┌───────────┐                 ┌───────────┐
            │   srl1    │e1-1 ─────── e1-1│   srl2    │   <- virtual cable (data plane)
            │ SR Linux  │                 │ SR Linux  │
            └───────────┘                 └───────────┘
       planned: AS65001                planned: AS65002
             192.168.12.1/30 ── eBGP ── 192.168.12.2/30
```

## Why this lab
- **Infrastructure as code:** the whole network is described in one text file
  (`topology.clab.yml`) and can be rebuilt or torn down in about a minute.
- **Real network OS, no hardware:** SR Linux is Nokia's production data-centre router software,
  free to run as a container image.
- **SRE habits:** read-only discovery before change, dry runs (`--check --diff`), idempotent
  config pushes, and automated post-change health checks.

## Progress
| Stage | What | Status |
|---|---|---|
| 1 | Build the lab: 2 SR Linux routers + 1 link with containerlab | ✅ Done |
| 2 | Ansible inventory: describe the managed nodes and how to connect (`httpapi`) | 🔄 In progress |
| 3 | First playbook: read-only facts (software version) | ⏳ Planned |
| 4 | Configuration playbook: interfaces + eBGP from inventory variables, dry run, idempotency | ⏳ Planned |
| 5 | Health-check playbook: fail if a BGP session is not `established` | ⏳ Planned |

## Key concepts
Terms from the [Ansible network basic concepts](https://docs.ansible.com/ansible/latest/network/getting_started/basic_concepts.html) docs:

| Ansible term | In this lab |
|---|---|
| **Control node**: the machine that runs the Ansible CLI tools | My Mac (Ansible installed with Homebrew) |
| **Managed nodes**: the target devices you manage with Ansible | `srl1` and `srl2` |
| **Inventory**: the list of managed nodes | `inventory.yml` (stage 2) |
| **Collection**: packaged modules and plugins | `nokia.srlinux` and `ansible.netcommon` |
| **Module / task / playbook**: one action, an applied action, an ordered set of them | Stages 3–5 |

Network devices differ from servers. Ansible's network modules run **on the control node** and
talk to the device through an API, here HTTPS/JSON-RPC via `ansible.netcommon.httpapi`, rather
than copying Python onto the device.

## The topology file
[`topology.clab.yml`](topology.clab.yml), following the
[containerlab topology definition](https://containerlab.dev/manual/topo-def-file/):

| Field | Meaning |
|---|---|
| `name: srl-lab` | Lab name; containers become `clab-srl-lab-srl1` / `clab-srl-lab-srl2` |
| `nodes` | The two routers |
| `kind: nokia_srlinux` | Tells containerlab how to boot SR Linux ([kind docs](https://containerlab.dev/manual/kinds/srl/)) |
| `image: ghcr.io/nokia/srlinux:25.3.3` | The SR Linux version, pinned (see notes) |
| `ports: ["10443:443"]` | Publishes the router's JSON-RPC API (port 443) on the Mac as `localhost:10443`; srl2 uses `20443` |
| `links` / `endpoints` | A virtual cable from `srl1:e1-1` to `srl2:e1-1` (`ethernet-1/1` inside SR Linux) |

## How to run it (macOS + Docker Desktop)
containerlab runs on Linux, so on macOS it is started with the official
[container install method](https://containerlab.dev/install/).

**Prerequisites:** Docker Desktop running (4 GB+ memory), and Ansible on the Mac.

1. Start the containerlab container from this folder:
   ```bash
   docker run --rm -it --privileged \
     --network host \
     -v /var/run/docker.sock:/var/run/docker.sock \
     -v /var/run/netns:/var/run/netns \
     -v /var/lib/docker/containers:/var/lib/docker/containers \
     --pid="host" \
     -v $(pwd):$(pwd) \
     -w $(pwd) \
     ghcr.io/srl-labs/clab bash
   ```
2. Deploy the lab, inside that container:
   ```bash
   clab deploy -t topology.clab.yml
   ```
   Expected result: both nodes `running` on `172.20.20.0/24`, and the log line
   `Created link: srl1:e1-1 ▪┄┄▪ srl2:e1-1`.
3. Leave the container with `exit`. The routers keep running.
4. Log in to a router CLI from the Mac:
   ```bash
   docker exec -it clab-srl-lab-srl1 sr_cli
   ```
   Try `show version` and `show interface ethernet-1/1`.
5. Tear down when finished, from inside the containerlab container again:
   ```bash
   clab destroy -t topology.clab.yml
   ```

Default SR Linux lab login: `admin` / `NokiaSrl1!`. This is Nokia's documented default for lab
images; real credentials would live in Ansible Vault.

## Notes and lessons learned
- **SR Linux pinned to 25.3.3.** Newer 26.x images fail to bring up the management network on
  Docker Desktop's LinuxKit kernel.
- **`WARN errors during iptables rules install: not available`** is expected on Docker Desktop and
  harmless.
- **Port mappings are needed on macOS.** Docker Desktop runs containers inside a VM, so the
  `172.20.20.x` management IPs are not reachable from the Mac. `ports` exposes each API on
  `localhost`.
- **YAML is strict.** My first deploy failed with `did not find expected ',' or ']'` because of a
  `"` typed instead of a `:` in `"srl2:e1-1"`. Indentation and quoting errors are the most common
  YAML mistakes, in containerlab and Ansible alike.
- `clab-srl-lab/` is generated by containerlab at deploy time (certificates, generated
  inventories) and is git-ignored.

## References
- Ansible: [Network getting started](https://docs.ansible.com/ansible/latest/network/getting_started/index.html) ·
  [Inventory guide](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html) ·
  [httpapi connection](https://docs.ansible.com/ansible/latest/collections/ansible/netcommon/httpapi_connection.html)
- containerlab: [Install](https://containerlab.dev/install/) ·
  [Topology file](https://containerlab.dev/manual/topo-def-file/) ·
  [SR Linux kind](https://containerlab.dev/manual/kinds/srl/)
- Nokia: [SR Linux Ansible collection](https://learn.srlinux.dev/ansible/collection/)
