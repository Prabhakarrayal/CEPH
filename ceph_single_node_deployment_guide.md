# Ceph Single-Node Cluster Deployment Guide (Ubuntu + Docker + `cephadm`)

> **Mental Model (The Warehouse Analogy):** Think of deploying Ceph like setting up a self-managing **storage warehouse** on a single server (`ceph1`):
> * **Docker** = The isolated rooms (containers) where every Ceph worker runs.
> * **`cephadm`** = **The Contractor** who deploys and manages those containers automatically.
> * **`ceph-common`** = **The Walkie-Talkie** installed on Ubuntu so you can type `ceph` commands directly without entering a container shell.
> * **MON (Monitor)** = **The Referee / Supreme Court** that holds the authoritative map of the cluster.
> * **MGR (Manager)** = **The Foreman & Dashboard** that runs the web UI, metrics, and orchestrator.
> * **OSD (Object Storage Daemon)** = **The Storage Shelves** (your actual disks, `/dev/vdb` and `/dev/vdc`).
> * **RGW (RADOS Gateway)** = **The S3 Storefront** where clients create buckets and store objects.

---

## Step 1: Create the `cephadmin` User

💡 **What this does:** Creates a dedicated admin user (`cephadmin`) with passwordless `sudo` access so administrative tasks don't rely solely on the default `root` account. *(Replace the `cephadmin` username accordingly if your environment uses a different name.)*

```bash
useradd -m -s /bin/bash cephadmin
passwd cephadmin
echo "cephadmin ALL=(ALL:ALL) NOPASSWD:ALL" >> /etc/sudoers.d/cephadmin
chmod 0440 /etc/sudoers.d/cephadmin
```

---

## Step 2: Install Docker on the Ceph Node (Ubuntu)

💡 **What this does:** Installs the official Docker Engine (`docker-ce`) and enables it on boot. Because `cephadm` runs every Ceph daemon (MON, MGR, OSD, RGW) inside containers, Docker is the foundation layer.

```bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common -y
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt -y update
sudo apt -y install docker-ce


sudo systemctl enable --now docker
```

---

## Step 3: Install `cephadm` and `ceph-common` (Node 1)

💡 **What this does:** Adds the Ceph Reef (`18.2.4`) repository, downloads and installs **`cephadm`** (the Contractor), and runs `cephadm install ceph-common` (the Walkie-Talkie) so you can run `ceph` commands straight from the Ubuntu terminal.

```bash
curl -fsSL https://download.ceph.com/keys/release.asc | sudo gpg --dearmor -o /usr/share/keyrings/ceph-release.gpg
echo "deb [signed-by=/usr/share/keyrings/ceph-release.gpg] https://download.ceph.com/debian-reef/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/ceph.list
sudo apt-get update
apt-cache policy ceph
curl --silent --remote-name --location https://github.com/ceph/ceph/raw/18.2.4/src/cephadm/cephadm

chmod +x cephadm
apt -y update && apt -y upgrade
apt -y install cephadm
cephadm version

cephadm add-repo --release reef 
sudo cephadm install

sudo cephadm install ceph-common 
```

---

## Step 4: Bootstrap the Monitor Host (Build the Cluster Brain)

💡 **What this does:** Starts the brand-new Ceph cluster on `192.168.122.122`, creates its unique cluster ID (FSID), launches the first **MON** (Referee) and **MGR** (Foreman) containers, and sets up the initial Ceph Web Dashboard login.

```bash
sudo cephadm bootstrap --mon-ip  192.168.122.122 --initial-dashboard-user admin  --initial-dashboard-password admin098! --dashboard-password-noupdate
```

### Set the Public Network

💡 **What this does:** Tells the Monitor which network subnet (`192.168.122.0/24`) clients and services will use to communicate with the Ceph cluster.

```bash
sudo ceph config set mon public_network 192.168.122.0/24
```

---

## Step 5: Configure Monitor Placement & Host Labels

💡 **What this does:** Lists registered hosts, explicitly applies the Monitor service to `ceph1`, tags `ceph1` with the `mon` label, and inspects the initial OSD tree hierarchy.

```bash
ceph orch host ls

sudo ceph orch apply mon "ceph1"
```

### Add the `mon` Label

```bash
sudo ceph orch host label add ceph1 mon
```

### List Hosts / OSD Tree

```bash
sudo ceph osd tree | column -t -s $'\t'
```

---

## Step 6: Provision OSDs (Add Storage Shelves)

### 6.1 List Available Devices

💡 **What this does:** Asks the Contractor (`ceph orch`) to scan `ceph1` and show which raw, unused disks are available to be turned into OSDs.

```bash
ceph orch device ls
```

### 6.2 Create an OSD Specification for Specific Devices

💡 **What this does:** Instead of formatting disks manually, you write a short declarative YAML blueprint telling `cephadm` to turn `/dev/vdb` and `/dev/vdc` on `ceph1` into OSDs.

```bash
vi osd_ceph1.yaml
```

Add the following content to `osd_ceph1.yaml`:

```yaml
service_type: osd
service_id: ceph1_osd
service_name: osd.ceph1_osd
placement:
  host_pattern: 'ceph1'
spec:
  data_devices:
    paths:
    - /dev/vdb
    - /dev/vdc
```

### 6.3 Apply the OSD Specification

```bash
ceph orch apply osd -i osd_ceph1.yaml
```

---

## Step 7: Set Default Pool Replica Size (Single-Node Lab Setting)

💡 **What this does:** Sets the default number of data copies to `1` for any new pools created on this single-node lab (since a 1-node VM cannot store 3 replicas across 3 separate hosts). *(Note: Production multi-node clusters keep the default replica size of `3`.)*

```bash
ceph config set global osd_pool_default_size 1
```

### Verify the Replica Size

```bash
ceph config get global osd_pool_default_size
```

---

## Step 8: Deploy the RGW (S3 Storefront) Service

💡 **What this does:** Tags `ceph1` with the `rgw` label and deploys the S3-compatible RADOS Gateway container listening on port `8080`, then inspects the RGW users.

```bash
ceph orch host label add ceph1 rgw
ceph orch apply rgw radosGW '--placement=label:rgw count-per-host:1' --port=8080
```

### Check RGW Users and Info

```bash
radosgw-admin user list
radosgw-admin user info --uid=dashboard
```

---

## Step 9: Configure Manager Placement & Enable the Balancer

💡 **What this does:** Pins the **MGR** (Foreman) service to `ceph1` and turns on Ceph's built-in **balancer** so data spreads evenly across your OSD disks automatically.

```bash
ceph orch apply mgr --placement=" ceph1 "
ceph balancer on
```

---

## Step 10: Install Time Sync (`chrony`) & S3 Client (`s3cmd`)

💡 **What this does:** Installs **`chrony`** (accurate clock sync is critical for Ceph Monitors) and **`s3cmd`** (a CLI client to test creating buckets and uploading files to your new RGW storefront).

```bash
apt install -y chrony && apt install -y s3cmd
```

### Create the `/root/.s3cfg` Configuration File

```bash
vim /root/.s3cfg
```

Add the following content:

```ini
[default]
access_key = B5QKG703VTQO8I7RNMEJ
secret_key = rt8sdZNJTLmfIY9gIhTNsDCjeoBBeSsHgF9EV1QL

host_base = http://192.168.122.122:8080
host_bucket = http://192.168.122.122:8080
use_https = False
```

---

## Step 11: Verify RGW / S3 Functionality with `s3cmd`

💡 **What this does:** Confirms your RGW storefront and `.s3cfg` credentials work end-to-end by creating a test S3 bucket (`rah010`) and listing buckets.

### Create a Bucket

```bash
s3cmd mb s3://rah010
```

**Expected Output:**

```text
Bucket 's3://rah010/' created
```

### List Buckets

```bash
s3cmd ls
```

**Expected Output:**

```text
root@swift-upgrade:~# s3cmd ls
-02-03 16:45  s3://rah01
2009-02-03 16:45  s3://rah010S
```