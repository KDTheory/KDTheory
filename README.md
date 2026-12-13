<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="KDTheory: homelab tinkerer, automation addict, endlessly curious." src="assets/banner-light.svg" width="100%">
</picture>

Hi, I'm Kevin. I build things at home that nobody asked for, then automate them until they run themselves.

My homelab is a small Kubernetes cluster where everything lives in git. Terraform sets up the network, the DNS and the storage, Ansible takes care of the machines, and Argo CD deploys whatever the repository says. If something can be declared, I declare it. Even at home, every change goes through a merge request.

### The rack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/homelab-dark.svg">
  <img alt="The homelab as a rack: Proxmox for the metal, k3s for the cluster, Longhorn for volumes, Terraform for network, DNS and storage, Ansible for the machines, Argo CD for deployments, GitLab and Renovate for code and updates, Splunk and Uptime Kuma to watch it all." src="assets/homelab-light.svg" width="100%">
</picture>

### On the workbench

- **[terraform-provider-unifidrive](https://github.com/KDTheory/terraform-provider-unifidrive)**: a Terraform provider for UniFi Drive, so the shares on my UniFi NAS live in code like everything else.
- **Kanshi**: one screen that watches the whole homelab. Private for now.
- **Yotori**: a self-hosted budget app in Go and Svelte. Private for now.
- **[DockerUpdateInfo](https://github.com/KDTheory/DockerUpdateInfo)**: an older one. It tells you which running containers have a newer image.

My side projects get Japanese names. It started with one tool and never stopped.
