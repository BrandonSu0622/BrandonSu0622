<p align="center">
  <img src="assets/neofetch.svg" alt="Terminal running neofetch, showing the specs of my homelab" />
</p>

I'm Brandon. I work on the phone and cabling infrastructure at UC Berkeley. At home I run a server that my whole network depends on for DNS, so when I break something, I hear about it.

The lab started in June 2026 as an old laptop running five containers. In November the main VM's disk got corrupted and I rebuilt it by hand, which went badly enough that I'm now [moving all of it into Ansible](https://github.com/BrandonSu0622/homelab-iac).

### Stuff that broke

| What I saw | What it actually was |
|---|---|
| VPN connected, nothing on the home network reachable | [IP forwarding was off on the subnet router](https://github.com/BrandonSu0622/homelab/blob/main/docs/lessons-learned.md#5-vpn-connected-but-no-routes-nov-2026) |
| Media folders empty after a reboot | [Docker started before the network share mounted](https://github.com/BrandonSu0622/homelab/blob/main/docs/lessons-learned.md#3-docker-starts-before-the-network-share-nov-2026) |
| Grafana and Prometheus stuck in restart loops | [Data folders owned by the wrong user ID](https://github.com/BrandonSu0622/homelab/blob/main/docs/lessons-learned.md#4-container-restart-loops-from-file-ownership-nov-2026) |
| Downloads going to a path that looked right | [Right path, wrong disk](https://github.com/BrandonSu0622/homelab/blob/main/docs/lessons-learned.md#2-same-path-different-disk-dec-2026) |

### On the bench

| | |
|---|---|
| **Now** | Ansible: a baseline role for every server, tested on a sandbox VM first |
| **Next** | Linting in CI, then VLANs and an OPNsense firewall |
| **After that** | Terraform, a real backup server, Kubernetes |

### The network

[![Homelab topology diagram](https://raw.githubusercontent.com/BrandonSu0622/homelab/main/docs/images/homelab-topology.png)](https://github.com/BrandonSu0622/homelab)

[How it's built](https://github.com/BrandonSu0622/homelab/blob/main/docs/architecture.md) · [Roadmap](https://github.com/BrandonSu0622/homelab/blob/main/docs/future-plans.md) · [LinkedIn](https://www.linkedin.com/in/brandon-su0622)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BrandonSu0622/BrandonSu0622/output/pacman-contribution-graph-dark.svg" />
    <img alt="Pac-Man eating my GitHub contribution graph" src="https://raw.githubusercontent.com/BrandonSu0622/BrandonSu0622/output/pacman-contribution-graph.svg" />
  </picture>
</p>
