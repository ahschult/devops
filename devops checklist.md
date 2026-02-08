# Homelab DevOps Setup Checklist v2

## Infrastructure Overview
- **Compute:** Single R730 (196GB RAM) running Proxmox
- **Cluster:** Talos Kubernetes (1 CP + 2 Worker VMs)
- **Storage:** TrueNAS (separate system)
- **GPU/AI:** Separate server with AMD MI50s
- **Network:** Flat network (VLANs planned for future)
- **Usage:** Single user homelab environment

---

## Phase 1: TrueNAS Storage Foundation (COMPLETED ✓)

### 1.1. User and Group Setup
- [x] Create devops group
- [x] Create devops user with devops as the primary group
- [x] Disable password for the devops user (service account)

### 1.2. Dataset Structure Creation
- [x] Create parent dataset /devops
- [x] Create /devops/applications with Applications preset
- [x] Create /devops/backups with Generic preset
- [x] Create /devops/development with Generic preset
- [x] Create /devops/ml-ai with Generic preset
- [x] Create /devops/cloud with Generic preset
- [x] Create all required sub-datasets (e.g., gitea, registry, datasets, etc.)

**Recommended Additions:**
- [ ] Create /devops/monitoring (Generic preset, Mode 770)
- [ ] Create /devops/logs (Generic preset, Mode 770, Compression LZ4)
- [ ] Create /devops/secrets (Generic preset, Mode 700)
- [ ] Create /devops/backups/proxmox (for VM backups)
- [ ] Create /devops/backups/etcd (for Talos control plane backups)
- [ ] Create /devops/backups/application-data (for app-specific backups)

### 1.3. Dataset Configuration and Permissions
- [x] Set recursive ownership of /devops to devops user and devops group
- [x] Configure /devops/applications: Mode 770, ACLs ON
- [x] Configure /devops/backups: Mode 750, Compression LZ4
- [x] Configure /devops/development: Mode 775
- [x] Configure /devops/ml-ai: Mode 770, Compression OFF, Atime OFF
- [x] Configure /devops/cloud: Mode 700, Atime OFF

**Recommended Property Tuning:**
- [ ] Set /devops/ml-ai: recordsize=1M (optimized for large files)
- [ ] Set /devops/applications: recordsize=128K (database friendly)
- [ ] Set /devops/backups: recordsize=1M (large backup files)
- [ ] Review /devops/cloud mode (consider 770 if services run as devops group)

### 1.4. Backup and Snapshot Configuration (NEW - DO NOW)
- [ ] Configure automated snapshots for all datasets:
  - [ ] /devops/applications: hourly (keep 24), daily (keep 7), weekly (keep 4)
  - [ ] /devops/backups: daily (keep 30), weekly (keep 12), monthly (keep 12)
  - [ ] /devops/development: daily (keep 7)
  - [ ] /devops/ml-ai: daily (keep 7), weekly (keep 4)
  - [ ] /devops/cloud: daily (keep 7)
  - [ ] /devops/secrets: hourly (keep 24), daily (keep 30)
- [ ] Document snapshot retention policies in wiki/docs
- [ ] Enable periodic scrub tasks (monthly recommended)
- [ ] Configure SMART tests for all drives (short weekly, long monthly)
- [ ] Set up email alerts for drive failures and scrub results
- [ ] Test snapshot rollback on /devops/development (practice recovery)

### 1.5. TrueNAS System Hardening
- [ ] Document current TrueNAS version and update schedule
- [ ] Enable TLS for TrueNAS web interface
- [ ] Restrict TrueNAS management access to specific IPs
- [ ] Configure TrueNAS firewall rules (if not handled by separate firewall)
- [ ] Set up TrueNAS config backup to /devops/backups

---

## Phase 2: Proxmox and Cluster Foundation (NEW PHASE - DO BEFORE NETWORK STORAGE)

### 2.1. Proxmox VM Backup Strategy
- [ ] Configure Proxmox Backup Server (PBS) or backup to TrueNAS
  - [ ] Option A: Mount /devops/backups/proxmox via NFS on Proxmox
  - [ ] Option B: Set up PBS VM on Proxmox with dedicated storage
- [ ] Configure automated VM backups (all Talos nodes + GPU server if VM)
  - [ ] Schedule: Daily incremental, weekly full
  - [ ] Retention: Keep 7 daily, 4 weekly
- [ ] Document VM restore procedure
- [ ] Test restore of one worker node

### 2.2. Talos Control Plane Considerations
**Decision Point: Current (1 CP) vs HA (3 CP)**

*Current State (1 CP + 2 Worker):*
- [ ] Document that single R730 host = single point of failure
- [ ] Control plane HA less critical since host failure takes down entire cluster
- [ ] Focus on backup/restore rather than runtime HA

*Future State (3 CP + 2 Worker) - Optional:*
- [ ] Plan to add 2 more CP nodes when ready to practice HA procedures
- [ ] Resource allocation: 3x (4 vCPU, 8GB RAM), 2x (8 vCPU, 32GB RAM)
- [ ] Total: ~88GB RAM usage, leaving ~100GB for other services
- [ ] Benefits: Practice HA, rolling updates, etcd quorum
- [ ] Enables testing cluster operations/maintenance procedures

**Recommendation:** Stick with 1 CP now, add HA later when you want to practice those scenarios.

### 2.3. Talos etcd Backup Automation (CRITICAL)
- [ ] Create backup script for etcd snapshots
- [ ] Configure automated etcd backups to /devops/backups/etcd
  - [ ] Frequency: Every 6 hours minimum, daily at minimum
  - [ ] Retention: Keep 7 days of backups
- [ ] Document etcd restore procedure for Talos
- [ ] Test etcd restore in development cluster or snapshot before testing
- [ ] Add etcd backup verification (check backup integrity)
- [ ] Set up alerts if etcd backup fails

### 2.4. Cluster Configuration Backup
- [ ] Backup Talos machine configs to /devops/backups/talos-configs
- [ ] Backup kubeconfig files
- [ ] Document cluster bootstrap procedure from scratch
- [ ] Version control critical configs (git repository)

---

## Phase 3: Network Storage Exposure

### 3.1. Create NFS Shares
- [ ] Create NFS share for /devops/applications
- [ ] Create NFS share for /devops/ml-ai
- [ ] Create NFS share for /devops/backups
- [ ] Create NFS share for /devops/development
- [ ] Create NFS share for /devops/monitoring
- [ ] Create NFS share for /devops/logs

### 3.2. Configure NFS Security (Important even for flat network)
- [ ] Decide: NFSv3 vs NFSv4 (recommend v4 for better security)
- [ ] Configure allowed IP addresses/subnets for each share:
  - [ ] Proxmox host IP
  - [ ] Talos cluster node IPs (or entire subnet)
  - [ ] GPU/AI server IP
- [ ] Configure root_squash for shares (except where root access needed)
- [ ] Document which shares need root access and why
- [ ] Configure firewall rules on TrueNAS:
  - [ ] Allow NFS ports (2049, 111, mountd) from specific IPs only
  - [ ] Deny all other NFS traffic
- [ ] Test connectivity from Proxmox host
- [ ] Test connectivity from each Talos node
- [ ] Test connectivity from GPU server

### 3.3. Performance Testing
- [ ] Test NFS read/write performance from Talos worker nodes
- [ ] Test large file transfers to /devops/ml-ai (dataset simulation)
- [ ] Verify network bandwidth is not bottleneck
- [ ] Document baseline performance metrics

---

## Phase 4: Kubernetes Storage Integration

### 4.1. Install TrueNAS CSI Driver
- [ ] Deploy democratic-csi or TrueNAS CSI driver in Talos cluster
- [ ] Configure CSI driver with TrueNAS API credentials
- [ ] Create secret for TrueNAS authentication
- [ ] Verify CSI driver pods are running

### 4.2. Create StorageClasses
- [ ] Create StorageClass "truenas-nfs-retain" (reclaimPolicy: Retain)
  - [ ] For production workloads and databases
  - [ ] Maps to /devops/applications
- [ ] Create StorageClass "truenas-nfs-delete" (reclaimPolicy: Delete)
  - [ ] For development and testing
  - [ ] Maps to /devops/development
- [ ] Create StorageClass "truenas-ml" (specialized for ML workloads)
  - [ ] Maps to /devops/ml-ai
  - [ ] Optimized mount options if needed
- [ ] Set one StorageClass as default (recommend: truenas-nfs-retain)

### 4.3. Storage Validation and Testing
- [ ] Create test PVC using "truenas-nfs-retain" StorageClass
- [ ] Create test PVC using "truenas-nfs-delete" StorageClass
- [ ] Deploy test pod and mount both PVCs
- [ ] Write test data to mounted volumes
- [ ] Verify data persists after pod deletion
- [ ] Delete pod, recreate, verify data still accessible
- [ ] Test PVC deletion behavior for both StorageClasses
- [ ] Test snapshot/restore functionality (if CSI supports it)
- [ ] Document PVC creation examples for users

### 4.4. Monitoring and Capacity Planning
- [ ] Set up basic PVC monitoring (size, usage)
- [ ] Configure alerts for storage capacity (>80% full)
- [ ] Document capacity monitoring approach
- [ ] Plan for storage expansion procedures

---

## Phase 5: GPU/AI Server Integration

### 5.1. GPU Server Storage Configuration
- [ ] Mount NFS share /devops/ml-ai on GPU server
  - [ ] Configure /etc/fstab for persistent mount
  - [ ] Test read/write performance
- [ ] Mount /devops/development for code/notebooks (optional)
- [ ] Verify network connectivity between GPU server and Talos cluster
- [ ] Test data transfer speeds for large datasets (>10GB test file)

### 5.2. GPU Server Environment Setup
**Architecture Decision:**
- [ ] **Recommended:** Run containers directly on GPU server (Docker/Podman)
  - [ ] Reason: AMD MI50 + Kubernetes integration is immature
  - [ ] Simpler to manage, better ROCm support
  - [ ] Use NFS for data sharing with k8s cluster
- [ ] Alternative: Attempt to join GPU server to Talos as worker node
  - [ ] Complex: Talos + AMD GPU requires significant customization
  - [ ] Only pursue if you want the challenge

**GPU Server Configuration:**
- [ ] Install ROCm drivers for AMD MI50
- [ ] Verify GPU detection: `rocm-smi`
- [ ] Install Docker or Podman
- [ ] Test GPU in containerized workload (ROCm PyTorch container)
- [ ] Configure shared storage access (/devops/ml-ai mounted)

### 5.3. ML/AI Application Deployment
- [ ] Deploy JupyterHub or JupyterLab on GPU server
  - [ ] Configure notebook storage persistence to /devops/ml-ai/notebooks
  - [ ] Enable GPU access in Jupyter containers
  - [ ] Test GPU from notebook (PyTorch/TensorFlow with ROCm)
- [ ] Set up remote access and authentication
  - [ ] Configure reverse proxy (can run in k8s cluster)
  - [ ] Set up SSL/TLS certificates
  - [ ] Configure authentication (local or integrate with future SSO)
- [ ] Document GPU server usage and access procedures

### 5.4. Dataset Management
- [ ] Create dataset directory structure in /devops/ml-ai:
  - [ ] /devops/ml-ai/datasets/raw
  - [ ] /devops/ml-ai/datasets/processed
  - [ ] /devops/ml-ai/models
  - [ ] /devops/ml-ai/notebooks
  - [ ] /devops/ml-ai/experiments
- [ ] Configure data versioning approach (DVC, git-lfs, or simple versioning)
- [ ] Set up dataset backup schedule (daily snapshots minimum)
- [ ] Document dataset organization standards

---

## Phase 6: Application and CI/CD Deployment

### 6.1. Core Infrastructure Services
- [ ] Deploy internal DNS (if needed beyond CoreDNS)
  - [ ] Consider: external-dns for automated DNS updates
  - [ ] Or: manual DNS entries for services
- [ ] Deploy certificate management
  - [ ] Option A: cert-manager with Let's Encrypt (if externally accessible)
  - [ ] Option B: self-signed CA for internal services
  - [ ] Create wildcard certificate for *.homelab.local (or your domain)

### 6.2. Reverse Proxy and Ingress
- [ ] Deploy Ingress Controller
  - [ ] Option A: Traefik (easier, built-in dashboard)
  - [ ] Option B: Nginx Ingress (more mature, widely documented)
- [ ] Configure Ingress for TLS termination
- [ ] Set up basic authentication for services (until SSO is ready)
- [ ] Test Ingress with a simple hello-world service

### 6.3. Container Registry
- [ ] Deploy private container registry
  - [ ] Option A: Harbor (full-featured, includes security scanning)
  - [ ] Option B: Docker Registry (simpler, lightweight)
- [ ] Configure persistent storage (PVC from truenas-nfs-retain)
- [ ] Set up authentication and access control
- [ ] Configure Ingress for registry access
- [ ] Test push/pull from local development machine
- [ ] Configure Talos nodes to use private registry (if needed)

### 6.4. CI/CD Infrastructure
- [ ] Choose and deploy CI/CD platform
  - [ ] Option A: Gitea + Gitea Actions (lightweight, GitHub-like)
  - [ ] Option B: GitLab CE (full-featured, heavier)
  - [ ] Option C: Jenkins (traditional, very flexible)
- [ ] Configure persistent storage for git repositories and build artifacts
- [ ] Set up CI/CD runners in Kubernetes (or on separate VMs)
- [ ] Configure integration with container registry
- [ ] Create sample pipeline (build -> test -> push to registry)
- [ ] Test end-to-end CI/CD workflow

### 6.5. Service Routing and Access
- [ ] Set up Ingress rules for all deployed services
- [ ] Configure DNS entries (internal or external)
- [ ] Document all service URLs and access methods
- [ ] Set up bookmarks/dashboard for easy access (Homer, Heimdall, etc.)

---

## Phase 7: Observability and Monitoring

### 7.1. Metrics Collection
- [ ] Deploy Prometheus for metrics collection
  - [ ] Configure persistent storage for metrics (PVC)
  - [ ] Set retention period (30 days recommended for homelab)
- [ ] Deploy kube-state-metrics (Kubernetes metrics)
- [ ] Deploy node-exporter (host metrics) on all nodes
- [ ] Configure Prometheus to scrape:
  - [ ] Kubernetes API metrics
  - [ ] Application metrics (via ServiceMonitors)
  - [ ] TrueNAS metrics (if exporter available)
  - [ ] GPU server metrics (if accessible)

### 7.2. Visualization
- [ ] Deploy Grafana for visualization
  - [ ] Configure persistent storage for dashboards
  - [ ] Add Prometheus as data source
- [ ] Import standard dashboards:
  - [ ] Kubernetes cluster monitoring
  - [ ] Node metrics
  - [ ] Storage/PVC usage
  - [ ] Application-specific dashboards
- [ ] Create custom dashboards as needed
- [ ] Configure Grafana authentication

### 7.3. Logging
- [ ] Choose logging solution:
  - [ ] Option A: Loki + Promtail (lightweight, Grafana-native)
  - [ ] Option B: ELK stack (heavy but powerful)
  - [ ] Option C: Simple Fluent Bit to filesystem
- [ ] Deploy log aggregation components
- [ ] Configure log collection from:
  - [ ] All Kubernetes pods
  - [ ] System logs from Talos nodes
  - [ ] GPU server logs (if possible)
- [ ] Configure log storage (/devops/logs or PVC)
- [ ] Set log retention policies (30-90 days)
- [ ] Create log dashboards in Grafana

### 7.4. Alerting
- [ ] Deploy Alertmanager (comes with Prometheus)
- [ ] Configure alert routing (email, Slack, Discord, etc.)
- [ ] Create critical alerts:
  - [ ] Node down
  - [ ] Pod crash looping
  - [ ] Storage capacity >80%
  - [ ] etcd backup failures
  - [ ] High memory/CPU usage
  - [ ] Certificate expiration warnings
- [ ] Test alert delivery
- [ ] Document alert response procedures

### 7.5. TrueNAS Monitoring Integration
- [ ] Explore TrueNAS metrics export options
- [ ] Configure SNMP or API-based monitoring if available
- [ ] Add TrueNAS dashboards to Grafana
- [ ] Monitor: storage usage, pool health, drive status, network performance

---

## Phase 8: Security Hardening

### 8.1. Secrets Management
- [ ] Choose secrets management solution:
  - [ ] Option A: Sealed Secrets (simple, GitOps-friendly)
  - [ ] Option B: External Secrets Operator (if using external vault)
  - [ ] Option C: HashiCorp Vault (full-featured, complex)
- [ ] Deploy chosen solution
- [ ] Migrate existing secrets to secrets manager
- [ ] Configure application access to secrets
- [ ] Document secret creation and rotation procedures

### 8.2. Authentication and Authorization
- [ ] Plan SSO/Authentication strategy:
  - [ ] Option A: Authelia (lightweight, LDAP/OIDC)
  - [ ] Option B: Keycloak (full-featured, heavier)
  - [ ] Option C: Dex (OIDC provider)
- [ ] Deploy authentication provider (Phase 8+ when needed)
- [ ] Configure OIDC for Kubernetes dashboard
- [ ] Configure SSO for Grafana, Harbor, GitLab/Gitea
- [ ] Set up MFA for critical services

### 8.3. Network Security (Current Flat Network)
- [ ] Document current network topology and IP allocation
- [ ] Configure firewall rules on TrueNAS (restrict NFS access)
- [ ] Configure firewall on Proxmox host (if not using separate firewall)
- [ ] Restrict Talos API access to specific IPs
- [ ] Limit Kubernetes API server access
- [ ] Document security boundaries and trust zones

### 8.4. Kubernetes Security Policies
- [ ] Enable Pod Security Standards (PSS) in Talos
  - [ ] Set namespace-level security policies
  - [ ] Start with baseline, move to restricted for production
- [ ] Implement NetworkPolicies:
  - [ ] Default deny all traffic
  - [ ] Explicit allow rules for required communication
  - [ ] Isolate namespaces
- [ ] Configure RBAC (Role-Based Access Control)
  - [ ] Create service accounts with minimal permissions
  - [ ] Avoid using default service accounts
  - [ ] Regular RBAC audit

### 8.5. Backup Encryption and Verification
- [ ] Enable encryption for sensitive backups
  - [ ] etcd backups
  - [ ] Application secrets/database backups
  - [ ] /devops/secrets dataset
- [ ] Document encryption keys storage (secure location!)
- [ ] Regular backup restore testing (quarterly)
- [ ] Create backup verification checklist

---

## Phase 9: Cloud Integration and IaC

### 9.1. Terraform Infrastructure Setup
- [ ] Install Terraform on development machine or dedicated VM
- [ ] Set up Terraform state backend
  - [ ] Option A: Terraform Cloud (free tier)
  - [ ] Option B: S3 backend (AWS)
  - [ ] Option C: Local backend in /devops/cloud (less ideal)
- [ ] Configure AWS authentication
  - [ ] Create AWS IAM user for Terraform
  - [ ] Store credentials in secrets manager
  - [ ] Enable MFA for AWS account

### 9.2. AWS Infrastructure as Code
- [ ] Create Terraform modules for common resources
  - [ ] VPC and networking
  - [ ] EC2 instances
  - [ ] RDS databases
  - [ ] S3 buckets
- [ ] Implement Terraform best practices
  - [ ] Use variables and outputs
  - [ ] Separate environments (dev/staging/prod)
  - [ ] Version control all Terraform code
- [ ] Set up Terraform CI/CD pipeline
  - [ ] Automated plan on PR
  - [ ] Require approval for apply
  - [ ] State locking

### 9.3. Hybrid Cloud Networking
- [ ] Plan connectivity between homelab and AWS
  - [ ] VPN setup (WireGuard, OpenVPN, or AWS VPN)
  - [ ] Or: public endpoints with security groups
- [ ] Configure DNS for hybrid resources
- [ ] Document network topology and routing

### 9.4. Cloud Resource Management
- [ ] Set up AWS cost monitoring and budgets
- [ ] Configure cloud resource tagging strategy
- [ ] Implement automated resource cleanup (dev/test resources)
- [ ] Document cloud backup strategy (what gets backed up where)

---

## Phase 10: Future Infrastructure Upgrades

### 10.1. Hardware Upgrade Preparation
*For when acquired hardware is ready to install*

- [ ] Document current hardware inventory
- [ ] Plan new hardware integration:
  - [ ] Additional compute nodes (more R730s or similar)?
  - [ ] Network upgrades (10GbE, managed switches)?
  - [ ] Storage expansion (additional drives, new TrueNAS)?
- [ ] Create hardware upgrade checklist
- [ ] Plan maintenance windows and migration strategy

### 10.2. Network Segmentation (VLANs)
**Recommended VLAN Structure:**
- [ ] VLAN 10: Management (Proxmox, TrueNAS, iDRAC, switches)
- [ ] VLAN 20: Storage Network (NFS, iSCSI)
- [ ] VLAN 30: Kubernetes Cluster (Talos nodes)
- [ ] VLAN 40: Services/Applications (user-facing apps)
- [ ] VLAN 50: IoT/Isolated (if applicable)
- [ ] VLAN 99: DMZ (externally accessible services)

**Implementation Plan:**
- [ ] Design IP addressing scheme for each VLAN
- [ ] Configure managed switch for VLANs
- [ ] Configure Proxmox for VLAN-aware bridges
- [ ] Migrate one service at a time to new VLANs
- [ ] Update firewall rules for inter-VLAN routing
- [ ] Test connectivity after each migration
- [ ] Document VLAN topology and routing rules

### 10.3. High Availability Improvements
- [ ] Add physical separation for control plane nodes
  - [ ] Deploy CP nodes on different physical hosts
  - [ ] Configure anti-affinity to prevent all CPs on one host
- [ ] Implement shared storage HA
  - [ ] Second TrueNAS node for replication
  - [ ] Or: Ceph/Longhorn for distributed k8s storage
- [ ] Set up external load balancer for Kubernetes API
- [ ] Configure multi-master etcd for real HA
- [ ] Document and test failover procedures

### 10.4. Disaster Recovery Planning
- [ ] Create full disaster recovery documentation
  - [ ] Recovery Time Objective (RTO) for each service
  - [ ] Recovery Point Objective (RPO) for each dataset
  - [ ] Step-by-step recovery procedures
- [ ] Plan off-site backup strategy
  - [ ] Cloud backup (AWS S3, Backblaze B2)
  - [ ] Or: physical backup rotation to off-site location
- [ ] Test full disaster recovery scenario
  - [ ] Simulate total infrastructure loss
  - [ ] Practice rebuilding from backups
  - [ ] Document lessons learned

---

## Continuous Improvement Tasks

### Regular Maintenance (Ongoing)
- [ ] Monthly: Review and update documentation
- [ ] Monthly: Check TrueNAS scrub reports
- [ ] Monthly: Review storage capacity and forecast
- [ ] Quarterly: Test backup restore procedures
- [ ] Quarterly: Review and update security configurations
- [ ] Quarterly: Update all software/containers to latest versions
- [ ] Quarterly: Review and clean up unused resources
- [ ] Annually: Full disaster recovery test
- [ ] Annually: Review and update infrastructure roadmap

### Knowledge Base and Documentation
- [ ] Set up internal wiki or documentation system
  - [ ] Option: Wiki.js, BookStack, Outline, or simple Git repo
- [ ] Document all services and their URLs
- [ ] Create runbooks for common operations
- [ ] Document troubleshooting procedures
- [ ] Keep architecture diagrams up to date
- [ ] Document all passwords/secrets locations (not the secrets themselves!)

### Learning and Experimentation
- [ ] Set up dedicated "playground" namespace in Kubernetes
- [ ] Reserve storage for experimental projects
- [ ] Keep a "lessons learned" journal
- [ ] Contribute findings back to homelab community
- [ ] Share your setup (blog, GitHub, Reddit r/homelab)

---

## Quick Reference: Priority Order

**Do Immediately (Before Phase 3):**
1. Phase 1.4: Set up TrueNAS snapshots and scrubs
2. Phase 1.5: Basic TrueNAS hardening
3. Phase 2.3: Implement etcd backups
4. Phase 2.1: Configure Proxmox VM backups

**Critical Path:**
1. Phase 3: Network Storage (blocks everything)
2. Phase 4: K8s Storage Integration (blocks apps)
3. Phase 6: Core services (ingress, registry)
4. Phase 5: GPU server (parallel with Phase 6 if needed)
5. Phase 7: Observability (should be early, helps debug)

**Lower Priority (When Needed):**
- Phase 8: Security (implement gradually)
- Phase 9: Cloud (when you need cloud resources)
- Phase 10: Hardware upgrades (when ready)

---

## Notes and Decisions Log

### Key Decisions Made:
- **Control Plane:** Staying with 1 CP for now (HA less critical on single physical host)
- **GPU Integration:** Direct container deployment on GPU server (AMD MI50 + k8s is immature)
- **Backup Strategy:** TrueNAS snapshots + Proxmox VM backups (no off-site yet)
- **Network:** Flat network for now, VLANs planned for future hardware upgrade

### Open Questions/Decisions Needed:
- [ ] Ingress Controller: Traefik vs Nginx?
- [ ] CI/CD Platform: Gitea vs GitLab vs Jenkins?
- [ ] Registry: Harbor vs Docker Registry?
- [ ] Logging: Loki vs ELK vs simple Fluent Bit?
- [ ] SSO: Authelia vs Keycloak vs Dex?
- [ ] Off-site backup: Cloud (AWS S3, B2) vs physical rotation?

### Future Considerations:
- When to add 2 more control plane nodes (practice HA)?
- Timeline for VLAN implementation?
- Budget for off-site backup storage?
- When to implement proper SSO?

---

**Version:** 2.0  
**Last Updated:** 2026-02-08  
**Next Review:** After Phase 4 completion
