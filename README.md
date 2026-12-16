# MCTE Model A — Shared Red vs Blue CDX

CyberRangeCZ **sandbox definition** for Simulanis MCTE **Model A**:

- **One sandbox** = one arena for a Red + Blue pair  
- **Blue (up to 4 players)** share the Blue enclave (Guacamole/SSH)  
- **Red (up to 4 players)** share the Red/C2 hosts  

Adapted from the public [library-demo-training](https://github.com/cyberrangecz/library-demo-training) layout, wired for MCTE Wazuh labels and Simulanis golden images.

## Topology

```
                    wan
                     |
                   [edge]
          /----------|----------\
     blue-dmz     blue-lan     red-lan
        |             |           |
   web-portal       siem       attacker
                    analyst       c2
```

| Host | Side | Image (Glance) | Role |
|------|------|----------------|------|
| `web-portal` | Blue | `Ubuntu-Linux-Workstation` | DMZ target (telnet lab; Wazuh baked) |
| `siem` | Blue | `Ubuntu-SecurityMonitoring-Server` | Monitoring (Wazuh baked) |
| `analyst` | Blue | `Ubuntu-Linux-Workstation` | Defender workstation (Wazuh baked) |
| `attacker` | Red | `Ubuntu-Linux-Workstation` | Shared attack box (+ nmap/hydra) |
| `c2` | Red | `Ubuntu-Linux-Workstation` | Shared C2 / tooling |
| `edge` | — | `debian-12-x86_64` | Router |

> Images are matched to the CRCZP LAN cloud catalog. Swap in `Kali-Linux-RedTeam-Workstation` / larger flavors when quotas allow.

Console login after provisioning: `user` / `Password123` (via `user-access` role).

## Model A ops (brief)

1. **CRCZP** — Add SB definition  
   - URL: this repository  
   - Revision: `main`  
2. Create a **pool with size = 1** (one concurrent exercise) and **Allocate**.  
3. **Portal (Simulanis Uno)** — Create Event → attach exercise with  
   - Blue team limit **4**  
   - Red team limit **4**  
   (see `portal/exercise-teams.json`)  
4. Assign 4 Blue users + 4 Red users to that event.  
5. Every Blue seat opens Guacamole/SSH to **the same** blue hosts; every Red seat to **the same** red hosts.

Do **not** set pool size to 8 — that would create eight separate arenas (Model B).

## MCTE tags (playbook)

| Group | `mcte_team` | Shared ids |
|-------|-------------|------------|
| `blue-linux` | `Blue` | same `arena_id` / `sandbox_id` / `exercise_id` |
| `red-linux` | `Red` | same ids |

Override `wazuh_manager_address` and `mcte_*` vars for your site before production use.

## Directory layout

```
.
├── topology.yml
├── variables.yml
├── portal/exercise-teams.json
└── provisioning/
    ├── playbook.yml
    ├── requirements.yml
    └── roles/          # MCTE Wazuh + blue-target + red-tools
```

## Flavors / images

All hosts use `standard.small` by default; raise SIEM flavor if you need more RAM.  
Image names must match Glance (same catalog as `openstack-wazuh-agent-images`).

## License

MIT (includes upstream demo-training heritage). Demo training authors credited in upstream project.
