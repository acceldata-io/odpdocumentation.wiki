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





