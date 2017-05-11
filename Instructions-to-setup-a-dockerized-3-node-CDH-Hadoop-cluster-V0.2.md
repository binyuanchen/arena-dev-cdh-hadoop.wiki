This is the V0.2 documentation for arena-dev-cdh-hadoop, it uses V0.2 release of docker images and deployer.

### Major changes in V0.2:

* Added Kerberos protected cluster: in V0.2, new deployer options are introduced to create Kerberos protected CDH Hadoop cluster.
* Added Java client examples for HBase, Pig and Spark. These examples demonstrates minimal way of configuring your Java client applications to access different services of Hadoop cluster. See [blog](https://binyuanchen.github.io/posts/update/2017/04/01/introduction-to-arena-dev-cdh-hadoop.html).
* Removed the --privileged requirement for creating cmserver and cmagent containers, for non-kerberos-protected CDH Hadoop cluster. This is mostly due to the following effort.
* haveged is 'externalized': this means haveged no longer runs as a service inside cmserver and cmagent containers, but runs outside (though still on the same host) as an individual [harbur/docker-haveged](https://github.com/harbur/docker-haveged) container. There are 2 reasons behind this, (1) the --privileged requirement for creating containers is not a nice ask to users who have little control on granting linux kernel [capabilities](https://docs.docker.com/engine/security/security/#linux-kernel-capabilities) to containers. Running haveged as part of containers is one of the major factors that causes the --privileged requirements. This change, together with some other changes, allow us to run cmserver and cmagent containers without --privileged for non-kerberos-protected cluster. (2) the haveged service (externalized one or not) is normally not a concern for us to deploy the cmserver and cmagent containers. Why? haveged is a way to keep the system entropy level high, just like rngd4, it is useful for running containers on fresh deployed docker-machine host (such as with Virtualbox) because such host started with low entropy. But when the cmserver and cmagent containers are deployed to real cloud service provider, the entropy is normally provided already by some hardware RNG service.
* Added support to create cluster on Mac, Ubuntu and CentOs (CentOs support is in-progress)

### Initiative

This blog is for developers who work on application code that accesses CDH Hadoop system. Here we talk about how to create a three-node (yes, only 3, no more and no less) CDH Hadoop cluster running on your local Mac machine, using open source project [arena-dev-cdh-hadoop](https://github.com/binyuanchen/arena-dev-cdh-hadoop).

Some highlight of such a cluster,

* it runs on your local Mac or Linux (Ubuntu),
* it is a cluster with more than one node, all nodes are running as docker containers,
* if you screw the cluster, you can quickly setup a new one using deployer script (python),
* the cluster is generic enough in the sense that once you verified your application code works well with the cluster, it doesn't take much effort to make it work with your production cluster,
* both simple (non-kerberos protected) and kerberos protected cluster are supported,
* the cluster is not for performance or production use.

With such a cluster, you no longer worry about confusions caused when your application code writes into a Jenkins or automation testing Hadoop cluster which is shared by automation tests.

### System and Software Requirements

* Mac OS X (Yosemite and above) or Linux (Ubuntu 14.04 and above)
* 20GB+ memory (other than your regular usage)

> Tips: I managed to create a three-node cluster with 12GB memory. But for any practical use, I recommend to have at lease 20GB memory dedicated for creating a three-node cluster.

* 120GB+ disk space (other than your regular usage)
* Python 2.7+
* docker engine and docker-machine (for example, you can install ['Docker For Mac'](https://docs.docker.com/docker-for-mac/) or ['Docker for Ubuntu'](https://docs.docker.com/engine/installation/linux/ubuntu/))
* virtualbox (See https://www.virtualbox.org/wiki/Downloads for downloading for OSX or Linux hosts)
* install [easy_install](http://peak.telecommunity.com/DevCenter/EasyInstall#installing-easy-install) which is required for python-pip using the command __sudo easy_install pip__ or refer [pip](https://pip.pypa.io/en/stable/installing/) installation guidelines for Mac or Linux
* install [paramiko](http://www.paramiko.org/installing.html): __pip install paramiko --user__ (the --user option is only if you want to install paramiko for your current user)
* `git clone https://github.com/binyuanchen/arena-dev-cdh-hadoop.git` (later we will refer to the absolute path to the root directory of this cloned project as \<ARENA-SRC-ROOT\>)

### IMPORTANT: 
In the document below, if any step or sub-section is marked with __[KRB-ONLY]__, it means that step or sub-section is only required if you are setting up a kerberos protected Hadoop cluster. The config json file for a kerberos protected cluster is differentiated from that of a simple (non-kerberos protected) cluster in the naming: for example, config_3.json is for a simple cluster, config_3k.json is for a kerberos protected cluster.

## Part 1: Prepare the infrastructure

### <a name="Step11">Step 1.1</a>

open a terminal window and create 4 tabs in it and name the tabs as __mh-keystore__, __mgr1__, __mgr2__ and __mgr3__, later I will refer to these tabs as __tab mgr1__ or alike, when we will execute some commands against docker hosts.

An illustration of the four tabs is,

![fourtabs](https://github.com/binyuanchen/binyuanchen.github.io/blob/master/images/fourtabs.png)

### <a name="Step12">Step 1.2</a>

in tab mgr1, execute below four commands, sequentially,

```bash
docker-machine create -d virtualbox --virtualbox-hostonly-cidr "192.168.98.1/24" --virtualbox-disk-size "10240" --virtualbox-memory "8192" mh-keystore
echo "ifconfig eth1 192.168.99.50 netmask 255.255.255.0 broadcast 192.168.99.255 up" | docker-machine ssh mh-keystore sudo tee /var/lib/boot2docker/bootsync.sh > /dev/null
docker-machine restart mh-keystore

docker-machine create -d virtualbox --virtualbox-hostonly-cidr "192.168.97.1/24" --virtualbox-disk-size "61440" --virtualbox-memory "8192" mgr1
echo "ifconfig eth1 192.168.99.51 netmask 255.255.255.0 broadcast 192.168.99.255 up" | docker-machine ssh mgr1 sudo tee /var/lib/boot2docker/bootsync.sh > /dev/null
docker-machine restart mgr1

docker-machine create -d virtualbox --virtualbox-hostonly-cidr "192.168.96.1/24" --virtualbox-disk-size "30720" --virtualbox-memory "4096" mgr2
echo "ifconfig eth1 192.168.99.52 netmask 255.255.255.0 broadcast 192.168.99.255 up" | docker-machine ssh mgr2 sudo tee /var/lib/boot2docker/bootsync.sh > /dev/null
docker-machine restart mgr2

docker-machine create -d virtualbox --virtualbox-hostonly-cidr "192.168.95.1/24" --virtualbox-disk-size "30720" --virtualbox-memory "4096" mgr3
echo "ifconfig eth1 192.168.99.53 netmask 255.255.255.0 broadcast 192.168.99.255 up" | docker-machine ssh mgr3 sudo tee /var/lib/boot2docker/bootsync.sh > /dev/null
docker-machine restart mgr3
```

> This four commands create four docker hosts, with names mh-keystore, mgr1, mgr2 and mgr3. mgr1 is configured to have 40GB of disk and 8GB of memory, mgr2 and mgr3 have the same disk, but with 6GB of memory each. 

> You may also noticed that I configured different CIRD ranges for different hosts. This allows each host to get a fixed ip ending with '.100' in its own range, so concurrent restarting of hosts wont cause ip changes.

After these four hosts are created successfully, collect the ip addresses assigned to these hosts,

```bash
docker-machine ip mh-keystore
```
192.168.98.100
```bash
docker-machine ip mgr1
```
192.168.97.100
```bash
docker-machine ip mgr2
```
192.168.96.100
```bash
docker-machine ip mgr3
```
192.168.95.100

> Tips: remember the mappings between the docker host names and their assigned ips, as we will directly use these ips below without mentioning which hosts they belong to.

### <a name="Step13">Step 1.3</a>

In tab mh-keystore, execute,
```bash
eval $(docker-machine env mh-keystore)
```

In tab mgr1, execute,
```bash
eval $(docker-machine env mgr1)
```

In tab mgr2, execute,
```bash
eval $(docker-machine env mgr2)
```

In tab mgr3, execute,
```bash
eval $(docker-machine env mgr3)
```

### <a name="Step14">Step 1.4</a>

In tab mh-keystore, execute,
```bash
docker run -d -p 8500:8500 -h consul --name consul progrium/consul -server -bootstrap
```
> This creates and runs the consul store. We use this container to support the creation of cross hosts overlay network.

### <a name="Step15">Step 1.5</a>

In tab mgr1, ssh into host mgr1, via
```bash
docker-machine ssh mgr1
```
, then inside host mgr1, modify boot2docker profile to point to the consul store and specify this host's advertise ip.

So suppose before modify, the profile on mgr1 looks like this,
```bash
docker@mgr1:~$ cat /var/lib/boot2docker/profile

EXTRA_ARGS='
--label provider=virtualbox

'
CACERT=/var/lib/boot2docker/ca.pem
DOCKER_HOST='-H tcp://0.0.0.0:2376'
DOCKER_STORAGE=aufs
DOCKER_TLS=auto
SERVERKEY=/var/lib/boot2docker/server-key.pem
SERVERCERT=/var/lib/boot2docker/server.pem
```
, then you will modify the profile so it will look like this,

```bash
docker@mgr1:~$ cat /var/lib/boot2docker/profile

EXTRA_ARGS='
--label provider=virtualbox
--cluster-store=consul://192.168.98.100:8500/network
--cluster-advertise=192.168.97.100:2376
'
CACERT=/var/lib/boot2docker/ca.pem
DOCKER_HOST='-H tcp://0.0.0.0:2376'
DOCKER_STORAGE=aufs
DOCKER_TLS=auto
SERVERKEY=/var/lib/boot2docker/server-key.pem
SERVERCERT=/var/lib/boot2docker/server.pem
```
Note the added 2 lines in the EXTRA_ARGS,

```bash
--cluster-store=consul://192.168.98.100:8500/network
--cluster-advertise=192.168.97.100:2376
```

Exit the ssh session from mgr1 after changing the profile.

Similarly, modify the profile of host mgr2 (in tab mgr2) and host mgr3 (in tab mgr3), so the profile looks like these:

```bash
docker@mgr2:~$ cat /var/lib/boot2docker/profile

EXTRA_ARGS='
--label provider=virtualbox
--cluster-store=consul://192.168.98.100:8500/network
--cluster-advertise=192.168.96.100:2376
'
CACERT=/var/lib/boot2docker/ca.pem
DOCKER_HOST='-H tcp://0.0.0.0:2376'
DOCKER_STORAGE=aufs
DOCKER_TLS=auto
SERVERKEY=/var/lib/boot2docker/server-key.pem
SERVERCERT=/var/lib/boot2docker/server.pem
```

, and modify the profile of host mgr3 in tab mgr3, so the

```bash
docker@mgr3:~$ cat /var/lib/boot2docker/profile

EXTRA_ARGS='
--label provider=virtualbox
--cluster-store=consul://192.168.98.100:8500/network
--cluster-advertise=192.168.95.100:2376
'
CACERT=/var/lib/boot2docker/ca.pem
DOCKER_HOST='-H tcp://0.0.0.0:2376'
DOCKER_STORAGE=aufs
DOCKER_TLS=auto
SERVERKEY=/var/lib/boot2docker/server-key.pem
SERVERCERT=/var/lib/boot2docker/server.pem
```

### <a name="Step16">Step 1.6</a>

Restart hosts to pick up the changes in previous step.

In any tab, execute,

```bash
docker-machine restart mgr1 mgr2 mgr3
```

Verify after the restart of each host that its assigned ip has not changed. (The ips should not change!)

At this point, you can verify that all three mgr hosts has successfully connected to the consul store, by browsing to url,
```http
http://192.168.98.100:8500/ui/#/dc1/nodes/consul
```
See an example of the UI results with 3 connected hosts below,

![consul_ui_connected_hosts](https://github.com/binyuanchen/binyuanchen.github.io/blob/master/images/consul_ui_1.png)

### <a name="Step17">Step 1.7</a>

Create an overlay network, named 'net1', all arena hadoop containers created later will communicate over this network.

In tab mgr1, execute,

```bash
docker network create -d overlay --subnet=10.10.10.0/24 net1
```

Verify host mgr can see this network by issuing command in tab mgr2,

```bash
docker network ls

NETWORK ID          NAME                DRIVER              SCOPE
c9d16a6905e4        bridge              bridge              local
75e69974c0b5        host                host                local
38dc5073c233        net1                overlay             global
5eedde5747b1        none                null                local
```

### <a name="Step18">Step 1.8</a>

In tab mgr1, execute,
```bash
docker run --privileged -d harbur/haveged:1.7c-1
```
, this will run a [haveged container](https://github.com/harbur/docker-haveged) on host mgr1. This container will continuously gathering entropy when it drops. After running this container, login to host mgr1 using
```bash
docker-machine ssh mgr1
```
, and check the entropy value by executing
```bash
cat /proc/sys/kernel/random/entropy_avail 
1570
```
, you should the see the resulting entropy value higher than 1000. (In my case above, it is 1570).

Similarly run the haveged container on host mgr2 and mgr3 and check the entropy values on each host is higher than 1000.

> Tips: it is key to run the haveged container before you run other containers such as cmserver, cmagent, cmproxy and kdc (if you are deploying a Kerberos protected cluster).

### <a name="Step19">Step 1.9</a> [KRB-ONLY]

If you are creating a kerberos protected cluster, a kdc server is needed. Here we will create it on host mgr3. In tab mgr3, execute,

```bash
docker run -d --net net1 -h kdc.net1 --name kdc -p 88:88 -p 749:749 binyuanchen/kdc:0.2
```

## Part 2: Deploying cm containers: cmserver, cmagent, cmproxy

All arena hadoop docker container images are available at [docker hub](https://hub.docker.com/r/binyuanchen/).

### <a name="Step21">Step 2.1</a> Create and run cmserver node, and its proxy

#### create a cmserver container named cmc1 on host mgr1

> Depending on whether your are creating a kerberos protected cluster or not, the command is different.

If you are creating a non-kerberos protected cluster, in tab mgr1, execute,

```bash
docker run -d \
--net net1 \
--name cmc1 \
-h cmc1.net1 \
binyuanchen/cmserver:0.2.0
```
> note that no --privileged=true or --cap-add=ALL is required.

, otherwise __[KRB-ONLY]__, if you are creating a kerberos protected cluster, in tab mgr1, execute, 
```bash
docker run -d \
--net net1 \
--cap-add=ALL \
--name cmc1 \
-h cmc1.net1 \
binyuanchen/cmserver:0.2.0
```

#### Create a cmproxy container named proxy1 on host mgr1 

This container forwards all requests (http or stream) originated from outside of the host to cmc1.

In tab mgr1, execute,

```bash
docker run \
--name proxy1 \
--net net1 \
-p 2222:2222 \
-p 80:80 \
-p 1004:1004 \
-p 2181:2181 \
-p 7180:7180 \
-p 8020:8020 \
-p 8021:8021 \
-p 8030:8030 \
-p 8031:8031 \
-p 8032:8032 \
-p 8033:8033 \
-p 8042:8042 \
-p 8088:8088 \
-p 8085:8085 \
-p 8888:8888 \
-p 9001:9001 \
-p 9095:9095 \
-p 11000:11000 \
-p 19888:19888 \
-p 10002:10002 \
-p 18088:18088 \
-p 50010:50010 \
-p 50060:50060 \
-p 50030:50030 \
-p 50070:50070 \
-p 50075:50075 \
-p 60000:60000 \
-p 60010:60010 \
-p 60020:60020 \
-p 60030:60030 \
-e PROXIED_SERVER=cmc1 -e OVERLAY_NET=net1 \
-d binyuanchen/cmproxy:0.2.0
```

> One question I got from the user feedbacks from V0.1 is: why is this proxy needed? Here are the reasons: (1) so I can easily expose new ports of cmserver or cmagent containers in an already deployed cluster (2) some Hadoop service listens only on eth0 interface (which is on the overlay network net1), in this case, client connecting from outside of the host normally fails. Proxy helps to solve the above issues.

To (wait and) verify cmserver is up (the cloudera manager running on it is ready), tail the docker log of container cmc1, in tab mgr1,

```bash
docker logs -f cmc1
```

until below message is seen, which indicates cmc1 is ready,

```bash
[16:24:51][DEPLOYER] Waiting for CM to be started on port 7180
[16:24:56][DEPLOYER] Waiting for CM to be started on port 7180
[16:25:01][DEPLOYER] waitcm - DONE
2017-03-29 16:25:01,610 INFO exited: cmlauncher (exit status 0; expected)
```

### <a name="Step22">Step 2.2</a> Create and run two cmagent nodes, and their proxies

#### Create a cmagent container named cmc2 on host mgr2

If you are creating a non-kerberos protected cluster, in tab mgr2, execute,

```bash
docker run -d \
--net net1 \
--name cmc2 \
-h cmc2.net1 \
binyuanchen/cmagent:0.2.0
```
, otherwise (__[KRB-ONLY]__) if you are creating a kerberos protected cluster, in tab mgr2, execute,
```bash
docker run -d \
--net net1 \
--cap-add=ALL \
--name cmc2 \
-h cmc2.net1 \
binyuanchen/cmagent:0.2.0
```

#### Create a cmproxy container named proxy2 on host mgr2

This proxy2 forwards all requests (http or stream) from outside of the host to container cmc2.

In tab mgr2, execute,

```bash
docker run \
--name proxy2 \
--net net1 \
-p 2222:2222 \
-p 80:80 \
-p 1004:1004 \
-p 2181:2181 \
-p 7180:7180 \
-p 8020:8020 \
-p 8021:8021 \
-p 8030:8030 \
-p 8031:8031 \
-p 8032:8032 \
-p 8033:8033 \
-p 8042:8042 \
-p 8088:8088 \
-p 8085:8085 \
-p 8888:8888 \
-p 9001:9001 \
-p 9095:9095 \
-p 11000:11000 \
-p 19888:19888 \
-p 10002:10002 \
-p 18088:18088 \
-p 50010:50010 \
-p 50060:50060 \
-p 50030:50030 \
-p 50070:50070 \
-p 50075:50075 \
-p 60000:60000 \
-p 60010:60010 \
-p 60020:60020 \
-p 60030:60030 \
-e PROXIED_SERVER=cmc2 -e OVERLAY_NET=net1 \
-d binyuanchen/cmproxy:0.2.0
```

#### Create a cmagent container named cmc3 on host mgr3

If you are creating a non-kerberos protected cluster, in tab mgr3, execute,

```bash
docker run -d \
--net net1 \
--name cmc3 \
-h cmc3.net1 \
binyuanchen/cmagent:0.2.0
```
, otherwise (__[KRB-ONLY]__) if you are creating a kerberos protected cluster, in tab mgr3, execute,
```bash
docker run -d \
--net net1 \
--cap-add=ALL \
--name cmc3 \
-h cmc3.net1 \
binyuanchen/cmagent:0.2.0
```

#### Create a cmproxy container named proxy3 on host mgr3

This proxy3 forwards all requests (http or stream) from outside of the host to container cmc3.

In tab mgr3, execute,

```bash
docker run \
--name proxy3 \
--net net1 \
-p 2222:2222 \
-p 80:80 \
-p 1004:1004 \
-p 2181:2181 \
-p 7180:7180 \
-p 8020:8020 \
-p 8021:8021 \
-p 8030:8030 \
-p 8031:8031 \
-p 8032:8032 \
-p 8033:8033 \
-p 8042:8042 \
-p 8088:8088 \
-p 8085:8085 \
-p 8888:8888 \
-p 9001:9001 \
-p 9095:9095 \
-p 11000:11000 \
-p 19888:19888 \
-p 10002:10002 \
-p 18088:18088 \
-p 50010:50010 \
-p 50060:50060 \
-p 50030:50030 \
-p 50070:50070 \
-p 50075:50075 \
-p 60000:60000 \
-p 60010:60010 \
-p 60020:60020 \
-p 60030:60030 \
-e PROXIED_SERVER=cmc3 -e OVERLAY_NET=net1 \
-d binyuanchen/cmproxy:0.2.0
```

At this point, you can verify the connectivity between the docker containers running on different hosts:

First, in tab mgr1, login to container cmc1,

```bash
docker exec -it cmc1 bash
```
, then ssh into container cmc2,

```bash
ssh root@cmc2
```
> The ssh login password is 'root' (excluding the single quote on either end).

If the ssh login succeeds, the communication over the overlay network 'net1' between container cmc1 and cmc2 on two different hosts works.

### <a name="Step23">Step 2.3</a> Modify /etc/hosts on your Mac.

Adding these entries below to /etc/hosts on your Mac to allow applications run on your Mac can access the arena Hadoop containers via their names.

```bash
192.168.99.101	cmc1.net1 cmc1
192.168.99.102  cmc2.net1 cmc2
192.168.99.103  cmc3.net1 cmc3
```

__[KRB-ONLY]__ If you are creating a kerberos protected cluster, you also need to add this line to /etc/hosts on your Mac:

```bash
192.168.99.103	kdc.net1 kdc
```

## Part 3: pick a cluster config and deploy Hadoop cluster

Arena-dev-cdh-hadoop provides a deployer script to create a three-node CDH Hadoop clusters with different configurations. The cluster configurations are specified in (json) config files. Here is a summary of how the cluster is configured per config file. All config files are under \<ARENA-SRC-ROOT\>/deploy/ directory.

|  Scenario/Config   |  Cluster Spec                    | to deploy,      |
|-----------------|----------------------------------|-----------------|
| config_1.json  |Simple AuthN,<br>Zookeeper,<br>HDFS (NN, SN, DN),<br> HBASE(MASTER, RS) | [Follow](#Step31S1)      |
| config_2.json  |Simple AuthN,<br>Zookeeper,<br>HDFS(NN, DN, JN, HA/Nameservice),<br>* Nameservice id: nameservice1<br>* namenode1: active on cmc1<br>* namenode2: standby on cmc2<br>HBASE(Master, RS),<br>Pig,<br>MR1 (mapreduce 0.20),<br>* JobTracler HA, and two FCs | [Follow](#Step31S2)    |
| config_3.json  |Simple AuthN,<br>Zookeeper,<br>HDFS(NN, DN, JN, HA/Nameservice),<br>* Nameservice id: nameservice1<br>* namenode1: active on cmc1<br>* namenode2: standby on cmc2<br>HBASE(Master, RS),<br>Pig,<br>MR1 (mapreduce 0.20),<br>* JobTracler HA, and two FCs <br>Yarn,<br>Spark |  [Follow](#Step31S3)   |
| config_3k.json  |__[KRB-ONLY]__,<br>Same as config_3.json, but the cluster is kerberos protected | [Follow](#Step31S3K)      |

### <a name="Step31">Step 3.1</a> deploy cluster using deployer, depending on which config you pick

You will deploy your Hadoop cluster by picking any one of below scenarios.

<a name="Step31S1">__Scenario-1__</a> __If you are deploying cluster with config_1.json__

In tab mgr1,

```bash
cd <ARENA-SRC-ROOT>/deploy/
```
, then execute,

```bash
python deployer.py \
--cm_user admin \
--cm_pass admin \
--cm_api_entrypoint cmc1.net1:7180 \
--cluster_name Cluster1 \
--cm_api_version v12 \
--cmserver cmc1.net1 \
--cmagents cmc2.net1,cmc3.net1 \
--ssh_user root \
--ssh_pass root \
--ext_ssh_port 2222 \
--cdh_parcel 5.7.1-1.cdh5.7.1.p0.11 \
--cdh_version CDH5 \
--cdh_full_version 5.7.1 \
--cm_repo_url "http://archive.cloudera.com/cm5/redhat/7/x86_64/cm/5.7.1" \
--gpg_key_custom_url "http://archive.cloudera.com/cm5/redhat/7/x86_64/cm/RPM-GPG-KEY-cloudera" \
--config_file_location ./config_1.json \
--substitution_file_location ./substitution.json \
--app_superuser appadmin
```

<a name="Step31S2">__Scenario-2__</a> __If you are deploying cluster with config_2.json__

In tab mgr1,

```bash
cd <ARENA-SRC-ROOT>/deploy/
```
, then execute,

```bash
python deployer.py \
--cm_user admin \
--cm_pass admin \
--cm_api_entrypoint cmc1.net1:7180 \
--cluster_name Cluster1 \
--cm_api_version v12 \
--cmserver cmc1.net1 \
--cmagents cmc2.net1,cmc3.net1 \
--ssh_user root \
--ssh_pass root \
--ext_ssh_port 2222 \
--cdh_parcel 5.7.1-1.cdh5.7.1.p0.11 \
--cdh_version CDH5 \
--cdh_full_version 5.7.1 \
--cm_repo_url "http://archive.cloudera.com/cm5/redhat/7/x86_64/cm/5.7.1" \
--gpg_key_custom_url "http://archive.cloudera.com/cm5/redhat/7/x86_64/cm/RPM-GPG-KEY-cloudera" \
--config_file_location ./config_2.json \
--substitution_file_location ./substitution.json \
--app_superuser appadmin
```

<a name="Step31S3">__Scenario-3__</a> __If you are deploying cluster with config_3.json__

In tab mgr1,

```bash
cd <ARENA-SRC-ROOT>/deploy/
```
, then execute,

```bash
python deployer.py \
--cm_user admin \
--cm_pass admin \
--cm_api_entrypoint cmc1.net1:7180 \
--cluster_name Cluster1 \
--cm_api_version v12 \
--cmserver cmc1.net1 \
--cmagents cmc2.net1,cmc3.net1 \
--ssh_user root \
--ssh_pass root \
--ext_ssh_port 2222 \
--cdh_parcel 5.7.1-1.cdh5.7.1.p0.11 \
--cdh_version CDH5 \
--cdh_full_version 5.7.1 \
--cm_repo_url "http://archive.cloudera.com/cm5/redhat/7/x86_64/cm/5.7.1" \
--gpg_key_custom_url "http://archive.cloudera.com/cm5/redhat/7/x86_64/cm/RPM-GPG-KEY-cloudera" \
--config_file_location ./config_3.json \
--substitution_file_location ./substitution.json \
--app_superuser appadmin
```

<a name="Step31S3K">__Scenario-3k__</a> __If you are deploying cluster with config_3k.json__

__[KRB-ONLY]__

In tab mgr1,

```bash
cd <ARENA-SRC-ROOT>/deploy/
```
, then execute,

```bash
python deployer.py \
--cm_user admin \
--cm_pass admin \
--cm_api_entrypoint cmc1.net1:7180 \
--cluster_name Cluster1 \
--cm_api_version v12 \
--cmserver cmc1.net1 \
--cmagents cmc2.net1,cmc3.net1 \
--ssh_user root \
--ssh_pass root \
--ext_ssh_port 2222 \
--cdh_parcel 5.7.1-1.cdh5.7.1.p0.11 \
--cdh_version CDH5 \
--cdh_full_version 5.7.1 \
--cm_repo_url "http://archive.cloudera.com/cm5/redhat/7/x86_64/cm/5.7.1" \
--gpg_key_custom_url "http://archive.cloudera.com/cm5/redhat/7/x86_64/cm/RPM-GPG-KEY-cloudera" \
--config_file_location ./config_3k.json \
--substitution_file_location ./substitution.json \
--app_superuser appadmin \
--authnz kerberos \
--kdc_host kdc.net1 \
--kadmin_username cloudera-scm/admin@EXAMPLE.COM \
--kadmin_password 123456
```

The deployment roughly takes 10-15 minutes. If the deployment succeeds, you will see the a 'DONE' message.

## Deployment fails?

If for some reason the deployment fails, you can clean up the arena Hadoop docker containers,

In tab mgr1, execute,

```bash
docker stop cmc1 proxy1; docker rm -v cmc1 proxy1
```

In tab mgr2, execute,

```bash
docker stop cmc2 proxy2; docker rm -v cmc2 proxy2
```

In tab mgr3, execute,

```bash
docker stop cmc3 proxy3; docker rm -v cmc3 proxy3
```

__[KRB-ONLY]__ If the cluster you attempted to create was a kerberos protected cluster, you need clean the kdc container too, in tab mgr3, execute,

```bash
docker stop kdc; docker rm -v kdc
```

> of course, this means any keytab files you generated using this kdc before are invalid too.

, then go back to [step](#Step21) and start from there.

### <a name="Step32">Step 3.2</a> Login to Cloudera Manager UI (running on cmc1) to check cluster status

On your Mac, open a browser and access this URL, login with admin:admin.

```bash
http://cmc1.net1:7180/cmf/login
```

If above steps are completed without issues, you should see the admin UI similar to this (assuming you are deploying with config_3.json):

![cmui_config_3](https://github.com/binyuanchen/binyuanchen.github.io/blob/master/images/cmui.png)

At this point, your deployment is done and your have the cluster.

## Manual changes after cluster deployment

You may need to do one (or several) of the below manual changes after cluster deployment.

### <a name="manual1">[MANUAL-1]</a> grant everyone full access to /data

You very likely need to do this if your application is submitting map-reduce jobs to MR2, or running spark jobs.

In tab mgr1,

```bash
docker exec -it cmc1 bash
```
, then execute,

```bash
chmod 777 -R /data/
```

Do the same for mgr2 and mgr3.

### <a name="manual2">[MANUAL-2]</a> generate a keytab for user appadmin
__[KRB-ONLY]__
If you are creating a kerberos protected cluster, to access the services inside the Hadoop cluster using user appadmin, this users needs its keytab.

In tab mgr3, login to container kdc, 
```bash
docker exec -it kdc sh
```
, inside container kdc, execute,
```bash
kadmin.local
```
, inside kadmin shell, execute,
```bash
addprinc -randkey appadmin
xst -k /appadmin.keytab appadmin
quit
```

The keytab file is generated under the current directory.

```bash
ls -l /appadmin.keytab 
-rw-------    1 root     root           142 May  6 00:18 /appadmin.keytab
```

Now exit from container kdc, so you are on your Mac. You may want to copy the keytab somewhere to your Mac for your client application to use later from Mac. For example, in tab mgr3,
```bash
docker cp kdc:/appadmin.keytab /tmp
chmod 644 /tmp/appadmin.keytab
```

> Tips: you may noticed that the generated appadmin.keytab file by default has file permission 600, and is owned by root. This will not be sufficient when your application start to use it while running as different users such as appadmin. So changing its permission using chmod (or you can change owner if you like) is important.

### <a name="manual3">[MANUAL-3]</a> granting user appadmin ADMIN permissions in whole HBase namespaces.

You may need this if your application is access HBase.

In tab mgr1, login to container cmc1,
```bash
docker exec -it cmc1 bash
```
, in cmc1, execute (as root),
```bash
hbase shell
```
, in hbase shell,
```bash
grant 'appadmin', 'RWXCA'
```

Note, above procedure works for non-kerberos protected cluster. For a kerberos protected cluster, after logging into container cmc1,
```bash
ls -rtl /var/run/cloudera-scm-agent/process/ | grep "hbase-MASTER"
drwxr-x--x 3 hbase        hbase        400 May  6 00:12 40-hbase-MASTER
```
, then,
```bash
ls -rtl /var/run/cloudera-scm-agent/process/40-hbase-MASTER/hbase.keytab 
-rw------- 1 hbase hbase 158 May  6 00:12 /var/run/cloudera-scm-agent/process/40-hbase-MASTER/hbase.keytab
```
, then
```bash
klist -kt /var/run/cloudera-scm-agent/process/40-hbase-MASTER/hbase.keytab
Keytab name: FILE:/var/run/cloudera-scm-agent/process/40-hbase-MASTER/hbase.keytab
KVNO Timestamp           Principal
---- ------------------- ------------------------------------------------------
   2 05/06/2017 00:07:57 hbase/cmc1.net1@EXAMPLE.COM
   2 05/06/2017 00:07:57 hbase/cmc1.net1@EXAMPLE.COM
```
, then
```bash
kinit -kt /var/run/cloudera-scm-agent/process/40-hbase-MASTER/hbase.keytab hbase/cmc1.net1@EXAMPLE.COM
```
, then
```bash
hbase shell
```
, in hbase shell,
```bash
grant 'appadmin', 'RWXCA'
exit
```
, then in cmc1,
```bash
kdestroy
```

How to use this cluster?
------------------------------
This blog ["Just enough configurations for Hadoop applications"](https://binyuanchen.github.io/posts/update/2017/04/01/introduction-to-arena-dev-cdh-hadoop.html) describes in details a series of examples of how Java client applications access a Hadoop cluster.

Keep in mind also that with the default login user 'root' to the cmserver and cmagent containers, you can not do much useful stuff. The deployer script creates an user 'appadmin' during deployment, you can use this user (__su - appadmin__) to do everything you want on this cluster.

Limitations and known issues
------------------------------
[TODO]


[arena-dev-cdh-hadoop-github]: https://github.com/binyuanchen/arena-dev-cdh-hadoop