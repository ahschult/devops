Homelab DevOps Setup Checklist
Phase 1: TrueNAS Storage Foundation (COMPLETED)
1.1. User and Group Setup

     Create devops group.
     Create devops user with devops as the primary group.
     Disable password for the devops user (service account).

1.2. Dataset Structure Creation

     Create parent dataset /devops.
     Create /devops/applications with Applications preset.
     Create /devops/backups with Generic preset.
     Create /devops/development with Generic preset.
     Create /devops/ml-ai with Generic preset.
     Create /devops/cloud with Generic preset.
     Create all required sub-datasets (e.g., gitea, registry, datasets, etc.).

1.3. Dataset Configuration and Permissions

     Set recursive ownership of /devops to devops user and devops group.
     Configure specific properties on parent datasets:
         /devops/applications: Mode 770, ACLs ON.
         /devops/backups: Mode 750, Compression LZ4.
         /devops/development: Mode 775.
         /devops/ml-ai: Mode 770, Compression OFF, Atime OFF.
         /devops/cloud: Mode 700, Atime OFF.

Phase 2: Network Storage Exposure (NEXT STEP)
2.1. Create NFS Shares

     Create NFS share for /devops/applications.
     Create NFS share for /devops/ml-ai.
     Create NFS share for /devops/backups.
     Create NFS share for /devops/development.
     Configure each share with correct permissions (allow Proxmox/Talos node IPs).
     Test connectivity from Proxmox and Talos nodes.

2.2. Configure Kubernetes Storage

     Install TrueNAS CSI driver in the Talos cluster.
     Create Kubernetes StorageClasses that map to the TrueNAS NFS shares.
     Test PersistentVolumeClaim (PVC) creation and mounting in a pod.

Future Phases (Planned)
Phase 3: Application and CI/CD Deployment

     Deploy Reverse Proxy (Traefik/Nginx).
     Deploy Container Registry (Harbor).
     Configure CI/CD Runners (GitLab/Jenkins) in Kubernetes.
     Set up Ingress rules for services.

Phase 4: Development and ML/AI Environment

     Deploy development tools (IDE servers, databases).
     Set up ML/AI platform (JupyterHub, Kubeflow).
     Configure GPU support in Kubernetes.

Phase 5: Cloud Integration and Observability

     Set up Terraform for AWS IaC.
     Configure AWS authentication and networking.
     Deploy monitoring stack (Prometheus/Grafana).
     Implement logging and security policies.