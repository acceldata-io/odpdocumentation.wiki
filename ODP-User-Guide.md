# Open source Data Platform: Apache Ambari Installation

The Open source Data Platform, powered by Apache Hadoop, is a massively scalable and 100% open source platform for storing, processing and analyzing large volumes of data. It is designed to deal with data from many sources and formats in a very quick, easy and cost-effective manner. The Open source Data Platform consists of the essential set of Apache Hadoop projects including MapReduce, Hadoop Distributed File System (HDFS), HCatalog, Hive, HBase, ZooKeeper and Ambari. These projects have been integrated and tested as part of the Open source Data Platform release process and installation and configuration tools have also been included. 

# 1. Getting Ready 
This section describes the information and materials you should get ready to install a cluster using Ambari. Ambari provides an end-to-end management and monitoring solution for your cluster. Using the Ambari Web UI and REST APIs, you can deploy, operate, manage configuration changes, and monitor services for all nodes in your cluster from a central point. 

## 1.1 Product Interoperability 
Ambari 2.7.6 supports only ODP-3.2.2.0-1
The Support Matrix tool provides information about: 
• Operating Systems 
• Databases 
• Browsers 
• JDK 

## 1.2 Meet Minimum System Requirements 

Your system must meet the following minimum requirements: 
• Software Requirements [1] 
• Memory Requirements [2] 
• Package Size and Inode Count Requirements [2] 
• Maximum Open Files Requirements [3] 

### 1.2.1. Software Requirements

On each of your hosts: 
* ```yum``` and ```rpm``` (RHEL/CentOS/Rocky Linux)

Open source Data Platform
* apt (Debian/Ubuntu) 
* scp, curl, unzip, tar, wget, and gcc* 
* OpenSSL (v1.01, build 16 or later) 
* Python 2.7.12 (with python-devel) 

### 1.2.2. Memory Requirements 

The Ambari host should have at least 1 GB RAM, with 500 MB free. 

To check the available memory on any host, run the following command. 

```free -m```
**Note**: Use these values as guidelines. Be sure to test them for your specific 
environment.

### 1.2.3. Package Size and Inode Count Requirements

Server | Size | Inodes
-- | -- | --
Ambari Server | 100 MB | 5,000
Ambari Agent | 8 MB | 4,000
After Ambari Server Setup | N/A | 1,000

Server | Size | Inodes
-- | -- |--
After Ambari Server Start | N/A | 500
After Ambari Server Start | N/A | 200

**Note**: Size and Inode values are approximate.

### 1.2.4. Maximum Open Files Requirements

The recommended maximum number of open file descriptors is 10000, or more. To check the current value set for the maximum number of open file descriptors, execute the following shell commands on each host: 

```ulimit -Sn```<br/>
```ulimit -Hn```

If the output is not greater than 10000, run the following command to set it to a suitable default: 

```ulimit -n 10000```

## 1.3. Collect Information

Before deploying a cluster, you should collect the following information: 

* The fully qualified domain name (FQDN) of each host in your system. The Ambari Cluster Install wizard supports using IP addresses. You can use

```hostname -f``` 

to check or verify the FQDN of a host.

* A list of components you want to set up on each host.
* The base directories you want to use as mount points for storing: 

  * NameNode data 
  * DataNodes data 
  * Secondary NameNode data 
  * Oozie data 
  * YARN data 
  * ZooKeeper data, if you install ZooKeeper
  * Various log, pid, and db files, depending on your install type 

**Important**:  You must use base directories that provide persistent storage locations for your components and your Hadoop data. Installing components in locations that may be removed from a host may result in cluster failure or data loss. For example: Do Not use ```/tmp``` in a base directory path. 

## 1.4. Prepare the Environment 

To deploy your Acceldata stack using Ambari, you need to prepare your deployment environment:

### 1.4.1. Set Up Password-less SSH 

**About This Task** 
To have Ambari Server automatically install Ambari Agents on all your cluster hosts, you must set up password-less SSH connections between the Ambari Server host and all other hosts in the cluster. The Ambari Server host uses SSH public key authentication to remotely access and install the Ambari Agent. 

**Note** 
You can choose to manually install an Ambari Agent on each cluster host and register them with the target ambari server. In this case, you do not need to generate and distribute SSH keys. 

**Steps**

1. Generate public and private SSH keys on the Ambari Server host. <br/>
```ssh-keygen```
2. Copy the SSH Public Key (id_rsa.pub) to the root account on your target hosts. <br/>
```.ssh/id_rsa```<br/> 
```.ssh/id_rsa.pub ```
3. Add the SSH Public Key to the authorized_keys file on your target hosts. 
cat id_rsa.pub >> authorized_keys 
4. Depending on your version of SSH, you may need to set permissions on the .ssh directory (to 700) and the authorized_keys file in that directory (to 600) on the target hosts. 
```chmod 700 ~/.ssh ```<br/>
```chmod 600 ~/.ssh/authorized_keys ```
5. From the Ambari Server, make sure you can connect to each host in the cluster using SSH, without having to enter a password. 
```ssh root@<remote.target.host> ```
where ```<remote.target.host>``` has the value of each host name in your cluster. 
6. If the following warning message displays during your first connection: ```Are you sure you want to continue connecting (yes/no)?``` Enter **Yes**. 
7. Retain a copy of the SSH Private Key on the machine from which you will run the web based Ambari Install Wizard.

**Note** : It is possible to use a non-root SSH account, if that account can execute sudo without entering a password.






