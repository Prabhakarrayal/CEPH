# Ceph Multi-Node Cluster Deployment Guide (Ubuntu + Docker + `cephadm`)

> **Mental Model (The 3-Building Warehouse Analogy):** Think of a 3-node Ceph cluster (`ceph1`, `ceph2`, `ceph3`) like a **3-building storage warehouse** working together as one team:
> * **Docker** = The isolated rooms (containers) on every server where each Ceph worker runs.
> * **`cephadm`** = **The Contractor** downloaded onto Node 1 (`./cephadm`) that reaches out over SSH to build and manage containers across all 3 servers.
> * **`ceph-common`** = **The Walkie-Talkie** installed on Ubuntu so you can run `ceph` commands directly as `root` without entering a container shell.
> * **MON (Monitor)** = **The 3 Referees (Quorum)**—having 3 Monitors means if 1 server goes down, the remaining 2 still form a majority and keep the cluster running.
> * **MGR (Manager)** = **The Foreman & Dashboard**—1 active Foreman with 2 standbys ready to take over automatically.
> * **`_admin` Label** = **The Admin Desk**—tells `cephadm` to automatically copy `/etc/ceph/ceph.conf` and the admin keyring onto that host.
> * **OSD (Object Storage Daemon)** = **The Storage Shelves** (your physical disks holding replicated data across all 3 nodes).
> * **RGW (RADOS Gateway)** = **The S3 Storefront** for object storage buckets.

---

## Step 1: Initial VM & OS Preparation

💡 **What this does:** Prepares the base Ubuntu server before cloning it into 3 nodes—attaching storage disks, disabling `cloud-init` so network/hostname settings don't reset on reboot, installing **`chrony`** (accurate clock sync is mandatory for Ceph Monitor quorum), and mapping node names in `/etc/hosts`.

1. Create a VM and add the required storage disk(s).
2. Disable the `cloud-init` file.
3. Install `chrony`:

```bash
apt install chrony -y 
```

4. Configure `/etc/hosts` on each node:

```text
192.168.122.123 ceph1
192.168.122.124 ceph2
192.168.122.125 ceph3
```

5. Set the hostname on each node.
6. Enable `root` login.

---

## Step 2: Create the `cephadmin` User

💡 **What this does:** Creates a dedicated admin user (`cephadmin`) with passwordless `sudo` privileges and refreshes the Ubuntu package index. *(Replace the `cephadmin` username accordingly if needed.)*

```bash
useradd -m -s /bin/bash cephadmin
passwd cephadmin
echo "cephadmin ALL=(ALL:ALL) NOPASSWD:ALL" >> /etc/sudoers.d/cephadmin
chmod 0440 /etc/sudoers.d/cephadmin
sudo apt -y update
```

---

## Step 3: Install Docker on Each Ceph Node (Ubuntu)

💡 **What this does:** Installs and enables Docker (`docker-ce`) so `cephadm` can run all Ceph daemons (MON, MGR, OSD, RGW) inside containers.

```bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt -y update
sudo apt -y install docker-ce


sudo systemctl enable --now docker
```

> **VM Cloning Step:** Shut off the prepared VM and clone 2 VMs (`ceph2` and `ceph3`).

---

## Step 4: Download `cephadm` & Install `ceph-common` (Node 1)

💡 **What this does:** Downloads the standalone **`cephadm`** Contractor script for **Ceph Squid (`19.2.3`)** into the current directory (`./cephadm`) and installs **`ceph-common`** (the Walkie-Talkie) on Node 1 so you can run `ceph` commands directly from the host shell.

```bash
CEPH_RELEASE=19.2.3
curl --silent --remote-name --location https://download.ceph.com/rpm-${CEPH_RELEASE}/el9/noarch/cephadm

chmod +x cephadm
sudo ./cephadm install ceph-common 
```

---

## Step 5: Bootstrap the Monitor Host (Build the Cluster Brain)

💡 **What this does:** Initializes the brand-new Ceph cluster on Node 1 (`192.168.122.51`), launches the first **MON** (Referee) and **MGR** (Foreman) containers, configures the Ceph Web Dashboard login, and defines the internal `--cluster-network` used for OSD-to-OSD data replication.

```bash
sudo ./cephadm bootstrap --mon-ip 192.168.122.51 --initial-dashboard-user Admin  --initial-dashboard-password Admin098! --dashboard-password-noupdate --cluster-network 192.168.122.0/24
```

---

## Step 6: Copy SSH Keys & Register All 3 Nodes

### 6.1 Copy the Ceph Public Key to `root` on All Nodes

💡 **What this does:** Gives the Contractor (`cephadm` inside `ceph-mgr`) passwordless `root` SSH access to `ceph1`, `ceph2`, and `ceph3` so it can deploy and manage Docker containers remotely across all 3 servers.

```bash
chmod 0600 /etc/ceph/ceph.pub


ssh-copy-id -f -i /etc/ceph/ceph.pub root@ceph1
ssh-copy-id -f -i /etc/ceph/ceph.pub root@ceph2
ssh-copy-id -f -i /etc/ceph/ceph.pub root@ceph3
```

### 6.2 Add Nodes via the Ceph Orchestrator (`ceph orch`)

💡 **What this does:** Officially registers all 3 servers into the Ceph Orchestrator's inventory.

```bash
sudo ceph orch host add ceph1 192.168.122.51
sudo ceph orch host add ceph2 192.168.122.52
sudo ceph orch host add ceph3 192.168.122.53
```

---

## Step 7: Add Labels & Deploy MON and MGR Daemons

### 7.1 Label Hosts for `mon` and Deploy Monitors

💡 **What this does:** Tags all 3 nodes with the `mon` label and tells `cephadm` to automatically place a Monitor container on every `mon`-labeled host—creating a 3-node quorum.

```bash
sudo ceph orch host label add ceph1 mon
sudo ceph orch host label add ceph2 mon
sudo ceph orch host label add ceph3 mon
ceph orch apply mon '--placement=label:mon'
```

### 7.2 Label Hosts for `mgr` and `_admin`, and Deploy Managers

💡 **What this does:** Lists the registered hosts, tags all 3 nodes with `mgr` (1 active Foreman + 2 standbys) and `_admin` (Admin Desk keyring/config sync), and deploys the Manager containers across all 3 hosts.

```bash
ceph orch host ls


sudo ceph orch host label add ceph1 mgr
sudo ceph orch host label add ceph2 mgr
sudo ceph orch host label add ceph3 mgr


sudo ceph orch host label add ceph1 _admin
sudo ceph orch host label add ceph2 _admin
sudo ceph orch host label add ceph3 _admin
ceph orch apply mgr '--placement=label:mgr'
```

---

## Step 8: Provision OSDs (Add Storage Shelves)

### 8.1 Inspect Available Unused Disks

💡 **What this does:** Scans all registered hosts to list raw, unused disks eligible to be turned into Ceph OSDs.

```bash
ceph orch device ls
```

### 8.2 Create Declarative OSD YAML Specifications

💡 **What this does:** Defines declarative YAML blueprints telling `cephadm` which exact disk paths on each host should be provisioned as OSDs—the exact same workflow used when expanding OSDs in production.

#### `node1.yml`

```bash
cat node1.yml
```

```yaml
service_type: osd	
service_id: ceph1-osd1
placement:
  hosts:
    - cehp11
spec:
  data_devices:
    paths:
    - /dev/vdb
    - /dev/vdc
```

#### `cephbkp-osd2.yml`

```bash
cat cephbkp-osd2.yml
```

```yaml
service_type: osd
service_id: cephbkp-osd2
placement:
  hosts:
    - cephbkp2
spec:
  data_devices:
    paths:
    - /dev/sdb
```

### 8.3 Apply the OSD Specifications

```bash
ceph orch apply -i node1.yml
ceph orch apply -i cephbkp-osd2.yml
```

---

## Step 9: Deploy the RGW (S3 Storefront) Service

💡 **What this does:** Tags all 3 nodes with the `rgw` label and deploys the S3-compatible RADOS Gateway service (`radosGW`) on port `8080`.

```bash
ceph orch host label add ceph1 rgw
ceph orch host label add ceph2 rgw
ceph orch host label add ceph3 rgw

ceph orch apply rgw radosGW --placement='ceph1' --port 8080
```