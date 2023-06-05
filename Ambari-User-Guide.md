
# Getting Ready

Getting Ready This section describes the information and materials you should get ready to install a cluster using Ambari. Ambari provides an end-to-end management and monitoring solution for your cluster. Using the Ambari Web UI and REST APIs, you can deploy, operate, manage configuration changes, and monitor services for all nodes in your cluster from a central point.

## 1.1 Product Interoperability Ambari 2.7.6.0 currently supports only ODP 3.2.2.0.

Below table provide component version and list for the corresponding Ambari release.


Component Name | Apache Version | Distribution Version
-- | -- | --
Ambari | 2.7.6.0 | 2.7.6.0-0
Ambari-Infra-Solr | 2.7.6.0 | 2.7.6.0-0
Ambari-Metrics | 2.7.6.0 | 2.7.6.0-0

Below table provide component version and list for the corresponding ODP release.

Component Name | Apache Version | ODP Version
-- | -- | --
Bigtop-Utils | 1.0.0 | 1.0.0.3.2.2.0-1
Odp-Select | NA | 3.2.2.0-1
Hadoop | 3.2.3 | 3.2.3.3.2.2.0-1
HBase | 2.4.11 | 2.4.11.3.2.20-1
Phoenix | 5.0.0 | 5.0.0.3.2.20-1
Hive | 4.0.0-alpha-1 | 3.1.4.3.2.2.0-1
Kafka | 2.8.1 | 2.8.1.3.2.2.0-1
Livy | 0.7.1 | 0.7.1.3.2.2.0-1
Ranger | 2.3.0 | 2.3.0.3.2.2.0-1
Spark 2 | 2.4.8 | 2.4.8.3.2.2.0-1
Tez | 0.10.1 | 0.10.1.3.2.2.0-1
Sqoop | 1.4.7 | 1.4.7.3.2.2.0-1
Zookeeper | 3.5.10 | 3.5.10.3.2.2.0-1
Zeppelin | 0.10.1 | 0.10.1.3.2.2.0-1

Here are the list of available Ambari-Mpacks and their details supported by this version of Ambari.

Component Name | Apache Version | ODP Version
-- | -- | --
Hue | 4.10.0 | 4.10.0.3.2.2.0-1
Impala | 4.1.0 | 4.1.0.3.2.2.0-1
Spark 3 | 3.2.2 | 3.2.2.3.2.2.0-1
NiFi | 1.19.1 | 1.19.1.3.2.2.0-1

###  1.2 Meet Minimum System Requirements Your system must meet the following minimum requirements:

#### 1.2.1. Software Requirements On each host of the cluster:

* yum and rpm (RHEL/CentOS/Rocky Linux)
* apt (Ubuntu)
* scp, curl, unzip, tar, wget, and gcc*
* OpenSSL (v1.01, build 16 or later)
* Python 2.7.12 (with python-devel)

#### 1.2.2. Memory Requirements The Ambari host should have at least 1 GB RAM, with 500 MB free. To check available memory on any host, run:

`free -m`

**Note**: Use these values as guidelines. Be sure to test them for your specific environment.

#### 1.2.3. Package Size and Inode Count Requirements


Component | Size | INodes
-- | -- | --
Ambari Server | 100MB | 5,000
Ambari Agent | 8MB | 1,000
After Ambari Server Setup | NA | 4,000

Component | Size | INodes
-- | -- | --
After Ambari Server Start | NA | 500
After Ambari Agent Start | NA | 200

**Size and Inode values are approximate values, please tune based on cluster sizes.**

#### 1.2.4. Maximum Open Files Requirements The recommended maximum number of open file descriptors is 10000, or more. To check the current value set for the maximum number of open file descriptors, execute the following shell commands on each host:

`ulimit -Sn`
`ulimit -Hn`

If the output is not greater than 10000, run the following command to set it to a suitable default:

`ulimit -n 10000`

### 1.3. Collect Information Before deploying a cluster, you should collect the following information:

The fully qualified domain name (FQDN) of each host in your system. The Ambari Cluster Install wizard supports using IP addresses. You can use the following command for the same.

`hostname -f`

A list of components you want to set up on each host.

The base directories you want to use as mount points for storing:

NameNode data {Standby Namenode data mount should be same as Namenode Data mount.}

DataNodes data

Secondary NameNode data

Oozie data

YARN data

ZooKeeper data, if you install ZooKeeper

Various log, pid, and db files, depending on your install type

**Important**

You must use base directories that provide persistent storage locations for your components and your Hadoop data. Installing components in locations that may be removed from a host may result in cluster failure or data loss. For example: Do _**Not**_ use _**/tmp**_ in a base directory path.

### 1.4. Prepare the Environment To deploy your Hortonworks stack using Ambari, you need to prepare your deployment environment:

#### 1.4.1. Set Up Password-less SSH About This Task : To have Ambari Server automatically install Ambari Agents on all your cluster hosts, you must set up password-less SSH connections between the Ambari Server host and all other hosts in the cluster. The Ambari Server host uses SSH public key authentication to remotely access and install the Ambari Agent. **Note : ** You can choose to manually install an Ambari Agent on each cluster host and register them with the target Ambari server. In this case, you do not need to generate and distribute SSH keys.

Steps :

1. Generate public and private SSH keys on the Ambari Server host.

`ssh-keygen`

2. Copy the SSH Public Key (id_rsa.pub) to the root account on your target hosts.

`   .ssh/id_rsa`
   `.ssh/id_rsa.pub`

3. Add the SSH Public Key to the authorized keys file on your target hosts.

`cat id_rsa.pub >> authorized_keys`

4. Depending on your version of SSH, you may need to set permissions on the .ssh directory (to 700) and the authorized_keys file in that directory (to 600) on the target hosts.

`   chmod 700 ~/.ssh`
   `chmod 600 ~/.ssh/authorized_keys`

5. From the Ambari Server, make sure you can connect to each host in the cluster using SSH, without having to enter a password.

`ssh root@<remote.target.host>` where `<remote.target.host>` has the value of each host name on the desired cluster.

6. If the following warning message displays during your first connection: 

`Are you sure you want to continue connecting (yes/no)? Enter Yes.`

Retain a copy of the SSH Private Key on the machine from which you will run the web based Ambari Install Wizard.

**Note**: It is possible to use a non-root SSH account, if that account can execute sudo without entering a password.

#### 1.4.2. Set Up Service User Accounts Each service requires a service user account. The Ambari Cluster Install wizard creates new and preserves any existing service user accounts, and uses these accounts when configuring Hadoop services. Service user account creation applies to service user accounts on the local operating system and to LDAP/AD accounts.