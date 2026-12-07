##################Replace cephadmin username accordingly
useradd -m -s /bin/bash cephadmin
passwd cephadmin
echo "cephadmin ALL=(ALL:ALL) NOPASSWD:ALL" >> /etc/sudoers.d/cephadmin
chmod 0440 /etc/sudoers.d/cephadmin

###########Install Docker on Each ceph nodes on  ubuntu ##########################3

sudo apt install apt-transport-https ca-certificates curl software-properties-common -y
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt -y update
sudo apt -y install docker-ce


sudo systemctl enable --now docker


##############Ceph initial deploy on (cephadm) node1    ##############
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

############## bootstrap mon host #####################33

sudo cephadm bootstrap --mon-ip  192.168.122.122 --initial-dashboard-user admin  --initial-dashboard-password admin098! --dashboard-password-noupdate


####################Set public network for our ceph cluster ############333

sudo ceph config set mon public_network 192.168.122.0/24

###################Deploy monitors on a specific set of hosts ###############3
ceph orch host ls

sudo ceph orch apply mon "ceph1"
 
########## ceph add lable ############333
sudo ceph orch host label add ceph1 mon

###############ceph list hosts ##############

sudo ceph osd tree | column -t -s $'\t'

######### add osd host###############3
############################# tell ceph to consume any available and unused devices#####################
ceph orch device ls

################## create osd from a specific device on a specific host ######################################3
vi osd_ceph1.yaml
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
    
ceph orch apply osd -i osd_ceph1.yaml

###############This sets the default replica size for any new pools you create.############

ceph config set global osd_pool_default_size 1
##############check s replica size######################
ceph config get global osd_pool_default_size


######## DEPLOY RGWS service #####################

ceph orch host label add ceph1 rgw
ceph orch apply rgw radosGW '--placement=label:rgw count-per-host:1' --port=8080


################# rgw user list and info  #########3

radosgw-admin user list
radosgw-admin user info --uid=dashboard

############# mgr set up in all node
ceph orch apply mgr --placement=" ceph1 "
ceph balancer on

###################all node install################
 apt install -y chrony && apt install -y s3cmd
 
######################create .s3cfg file############
 vim /root/.s3cfg
Add the below content:

[default]
access_key = B5QKG703VTQO8I7RNMEJ
secret_key = rt8sdZNJTLmfIY9gIhTNsDCjeoBBeSsHgF9EV1QL

host_base = http://192.168.122.122:8080
host_bucket = http://192.168.122.122:8080
use_https = False

##########################################
To verify key and other functionality of s3cmd

To create bucket
         s3cmd mb s3://rah010
	
output:
Bucket 's3://rah010/' created

	To list the bucket:
	    s3cmd ls
	
output:
root@swift-upgrade:~# s3cmd ls
-02-03 16:45  s3://rah01
2009-02-03 16:45  s3://rah010S

