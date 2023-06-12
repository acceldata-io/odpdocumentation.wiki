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

**Note**: It is possible to use a non-root SSH account, if that account can execute sudo without entering a password.

### 1.4.2. Set Up Service User Accounts 
Each service requires a service user account. The Ambari Cluster Install wizard creates new and preserves any existing service user accounts, and uses these accounts when configuring Hadoop services. Service user account creation applies to service user accounts on the local operating system and to LDAP/AD accounts. 
### 1.4.3. Enable NTP on the Cluster and on the Browser Host 
The clocks of all the nodes in your cluster and the machine that runs the browser through which you access the Ambari Web interface must be able to synchronize with each other.

To install the NTP service and ensure it's ensure it's started on boot, run the following commands on each host:

* RHEL/CentOS/Rocky Linux 
 ```yum install -y ntp```<br/>
```systemctl enable ntpd```<br/>
* SLES  
``` zypper install ntp``` 
```chkconfig ntp on ```
* Ubuntu 
```apt-get install ntp``` 
```update-rc.d ntp defaults``` 
* Debian 
```apt-get install ntp``` 
```update-rc.d ntp defaults```

### 1.4.4. Check DNS and NSCD 
All hosts in your system must be configured for both forward and reverse DNS. 
If you are unable to configure DNS in this way, you should edit the /etc/hosts file on every host in your cluster to contain the IP address and Fully Qualified Domain Name of each of your hosts. The following instructions are provided as an overview and cover a basic network setup for generic Linux hosts. Different versions and flavors of Linux might require slightly different commands and procedures. Please refer to the documentation for the operating system(s) deployed in your environment. 

Hadoop relies heavily on DNS, and as such performs many DNS lookups during normal operation. To reduce the load on your DNS infrastructure, it's highly recommended to use the Name Service Caching Daemon (NSCD) on cluster nodes running Linux. This daemon will cache host, user, and group lookups and provide better resolution performance, and reduced load on DNS infrastructure.

#### 1.4.4.1. Edit the Host File 
1. Using a text editor, open the hosts file on every host in your cluster. 

For example: ```vi /etc/hosts ```
2. Add a line for each host in your cluster. The line should consist of the IP address and the FQDN. 

For example: 
```1.2.3.4 <fully.qualified.domain.name> ```
**Important** 
Do not remove the following two lines from your hosts file. Removing or 
editing the following lines may cause various programs that require network functionality to fail. 
```127.0.0.1 localhost.localdomain localhost ```<br/>
```::1 localhost6.localdomain6 localhost6 ```

#### 1.4.4.2. Set the Hostname 
1. Confirm that the hostname is set by running the following command:

```hostname -f```

This should return the <fully.qualified.domain.name> you just set. 

2. Use the "hostname" command to set the hostname on each host in your cluster. For example: 
```hostname <fully.qualified.domain.name>```

#### 1.4.4.3. Edit the Network Configuration File 
1. Using a text editor, open the network configuration file on every host and set the desired network configuration for each host. For example: 
```vi /etc/sysconfig/network ```
2. Modify the HOSTNAME property to set the fully qualified domain name. 
```NETWORKING=yes ```<br/>
```HOSTNAME=<fully.qualified.domain.name>```

### 1.4.5. Configuring iptables 
For Ambari to communicate during setup with the hosts it deploys to and manages, certain ports must be open and available. The easiest way to do this is to temporarily disable iptables, as follows: 

OS | Command |
-- | -- 
RHEL/CentOS/Oracle/Amazon Linux | ```systemctl disable``` <br/>``` firewalld service```<br/> ```firewalld stop```
 Ubuntu   |```sudo ufw disable``` <br/> ```sudo iptables -X```<br/> ```sudo iptables -t nat -F```<br/> ```sudo iptables -t nat -X``` <br/>  ```sudo iptables -t mangle -F ```<br/> ```sudo iptables -t mangle -X``` <br/> ```sudo iptables -P INPUT ACCEPT``` <br/>```sudo iptables -P FORWARD ACCEPT``` <br/>```sudo iptables -P OUTPUT ACCEPT```
Debian | ```sudo iptables -X```<br/> ```sudo iptables -t nat -F```<br/> ```sudo iptables -t nat -X```<br/> ```sudo iptables -t mangle -F```<br/> ```sudo iptables -t mangle -X```<br/> ```sudo iptables -P INPUT ACCEPT```<br/> ```sudo iptables -P FORWARD ACCEPT``` <br/>```sudo iptables -P OUTPUT ACCEPT```

You can restart iptables after setup is complete. If the security protocols in your environment prevent disabling iptables, you can proceed with iptables enabled, if all required ports are open and available.

Ambari checks whether iptables is running during the Ambari Server setup process. If iptables is running, a warning displays, reminding you to check that required ports are open and available. The Host Confirm step in the Cluster Install Wizard also issues a warning for each host that has iptables running. 

**More Information** 
Configuring network port numbers 

### 1.4.6. Disable SELinux and PackageKit and check the umask Value

1. You must disable SELinux for the Ambari setup to function. On each host in your cluster, enter:

```setenforce 0```

**Note** 
To permanently disable SELinux set SELINUX=disabled in ```/etc/selinux/config``` This ensures that SELinux does not turn itself on after you reboot the machine. 

2. On an installation host running RHEL/CentOS with PackageKit installed, open ```/etc/ yum/pluginconf.d/refresh-packagekit.conf``` using a text editor. Make the following change: 

```enabled=0```

**Note** 
PackageKit is not enabled by default on Debian, SLES, or Ubuntu systems. Unless you have specifically enabled PackageKit, you may skip this step for a 
Debian, SLES, or Ubuntu installation host.
 
3. UMASK (User Mask or User file creation MASK) sets the default permissions or base permissions granted when a new file or folder is created on a Linux machine. Most Linux distros set 022 as the default umask value. A umask value of 022 grants read, write, execute permissions of 755 for new files or folders. A umask value of 027 grants read, write, execute permissions of 750 for new files or folders. 

Ambari, ODP, and HDF support umask values of 022 (0022 is functionally equivalent), 027 (0027 is functionally equivalent). These values must be set on all hosts. 
**UMASK Examples: **
* Setting the umask for your current login session: 
```umask 0022 ```
* Checking your current umask: 
```umask```
* Permanently changing the umask for all interactive users: 
```echo umask 0022 >> /etc/profile```

### 1.4.7. Download and set up database connectors 

Components like Druid, Hive, Ranger, Oozie, and Superset require an operational database. During installation, you have the option to use an existing database or have Ambari install a new instance, in the case of Hive. For Ambari to connect to the database of your choice, you must download the necessary database drivers and connectors directly from the database vendor before installing the component. To better prepare for your install or upgrade, set up the database connectors as you set up your environment. 

**More Information** <br/>
Using an existing or installing a default database 

#### 1.4.7.1. Configuring a Database Instance for Ranger 

A MySQL, Oracle, PostgreSQL, or Amazon RDS database instance must be running and available to be used by Ranger. The Ranger installation will create two new users (default names: rangeradmin and rangerlogger) and two new databases (default names: ranger and ranger_audit). 

Choose from the following: 
* Configuring MySQL for Ranger [9] 
* Configuring PostgreSQL for Ranger [10] 
* Configuring Oracle for Ranger [12] 
If you are using Amazon RDS, there are additional requirements: 
* Amazon RDS Requirements [13] 

##### 1.4.7.1.1. Configuring MySQL for Ranger 
**Prerequisites** 

When using MySQL, the storage engine used for the Ranger admin policy store tables MUST support transactions. InnoDB is an example of engine that supports transactions. A storage engine that does not support transactions is not suitable as a policy store. 
**Steps** 

If you are using Amazon RDS, see the Amazon RDS Requirements. 
1. The MySQL database administrator should be used to create the Ranger databases. 
The following series of commands could be used to create the ```rangerdba``` user with password ```rangerdba```. 
   a. Log in as the root user, then use the following commands to create the ```rangerdba``` user and grant it adequate privileges.

```
CREATE USER 'rangerdba'@'localhost' IDENTIFIED BY 'rangerdba'; 
GRANT ALL PRIVILEGES ON *.* TO 'rangerdba'@'localhost'; 
CREATE USER 'rangerdba'@'%' IDENTIFIED BY 'rangerdba'; 
GRANT ALL PRIVILEGES ON *.* TO 'rangerdba'@'%'; 
GRANT ALL PRIVILEGES ON *.* TO 'rangerdba'@'localhost' WITH GRANT OPTION; GRANT ALL PRIVILEGES ON *.* TO 'rangerdba'@'%' WITH GRANT OPTION; FLUSH PRIVILEGES;
```

   b. Use the ```exit``` command to exit MySQL. 
   c. You should now be able to reconnect to the database as rangerdba using the following command: 
      ```mysql -u rangerdba -prangerdba ```
      After testing the ```rangerdba``` login, use the ```exit``` command to exit MySQL.

2. Use the following command to confirm that the mysql-connector-java.jar file is in the Java share directory. This command must be run on the server where Ambari server is installed.

```ls /usr/share/java/mysql-connector-java.jar```

If the file is not in the Java share directory, use the following command to install the MySQL connector .jar file. 

* RHEL/CentOS/Oracle/Aamazon Linux 
```yum install mysql-connector-java* ```
* SLES 
```zypper install mysql-connector-java*```
 
3. Use the following command format to set the ```jdbc/driver/path``` based on the location of the MySQL JDBC driver .jar file.This command must be run on the server where Ambari server is installed. 
```ambari-server setup --jdbc-db={database-type} --jdbc-driver={/jdbc/driver/ path}``` 
For example: 
```ambari-server setup --jdbc-db=mysql --jdbc-driver=/usr/share/java/mysql connector-java.jar```

##### 1.4.7.1.2. Configuring PostgreSQL for Ranger 
If you are using Amazon RDS, see the Amazon RDS Requirements. 

**RHEL/CentOS/Oracle/Aamazon Linux** 
```yum install postgresql-jdbc*``` 
**SLES** 
```zypper install -y postgresql-jdbc```
 
2. Confirm that the .jar file is in the Java share directory. 
```ls /usr/share/java/postgresql-jdbc.jar ```

3. Change the access mode of the .jar file to 644. 
```chmod 644 /usr/share/java/postgresql-jdbc.jar``` 

4. The PostgreSQL database administrator should be used to create the Ranger databases. 
The following series of commands could be used to create the rangerdba user and grant it adequate privileges. 
```
echo "CREATE DATABASE $dbname;" | sudo -u $postgres psql -U postgres echo "CREATE USER $rangerdba WITH PASSWORD '$passwd';" | sudo -u $postgres  psql -U postgres 
echo "GRANT ALL PRIVILEGES ON DATABASE $dbname TO $rangerdba;" | sudo -u  $postgres psql -U postgres 
```
 
Where: 
```
• $postgres is the Postgres user. 
• $dbname is the name of your PostgreSQL database 
```

5. Use the following command format to set the ```jdbc/driver/path``` based on the location of the PostgreSQL JDBC driver .jar file. This command must be run on the server where Ambari server is installed. 
```ambari-server setup --jdbc-db={database-type} --jdbc-driver={/jdbc/driver/ path}``` 
For example: 
```ambari-server setup --jdbc-db=postgres --jdbc-driver=/usr/share/java/ postgresql-jdbc.jar ```
6. Run the following command: 
```export HADOOP_CLASSPATH=${HADOOP_CLASSPATH}:${JAVA_JDBC_LIBS}:/connector jar  path ```

7. Add Allow Access details for Ranger users: 
* change ```listen_addresses='localhost' ``` to ```listen_addresses='*' ('*' = any)``` to listen from all IPs in ```postgresql.conf```. 
* Make the following changes to the Ranger db user and Ranger audit db user in the ```pg_hba.conf``` file.

![unnamed](https://github.com/acceldata-io/odpdocumentation/assets/129827620/b4539b17-9559-4179-8e1f-4df4e086279d)

8. After editing the pg_hba.conf file, run the following command to refresh the PostgreSQL database configuration: 
```sudo -u postgres /usr/bin/pg_ctl -D $PGDATA reload ```

For example, if the ```pg_hba.conf``` file is located in the ```/var/lib/pgsql/data``` directory, the value of ```$PGDATA``` is ```/var/lib/pgsql/data```.

##### 1.4.7.1.3. Configuring Oracle for Ranger 
If you are using Amazon RDS, see the Amazon RDS Requirements. 
1. On the Oracle host, install the appropriate JDBC .jar file. 
* Download the Oracle JDBC (OJDBC) driver from http://www.oracle.com/ technetwork/database/features/jdbc/index-091264.html. 
* For Oracle Database 11g: select Oracle Database 11g Release 2 drivers > ojdbc6.jar. • For Oracle Database 12c: select Oracle Database 12c Release 1 driver > ojdbc7.jar. • Copy the .jar file to the Java share directory. For example: 
```cp ojdbc7.jar /usr/share/java/```

**Note** 
Make sure the .jar file has the appropriate permissions. For example: 
```chmod 644 /usr/share/java/ojdbc7.jar```

2. The Oracle database administrator should be used to create the Ranger databases. 
The following series of commands could be used to create the RANGERDBA user and grant it permissions using SQL*Plus, the Oracle database administration utility: 
```
# sqlplus sys/root as sysdba 
CREATE USER $RANGERDBA IDENTIFIED BY $RANGERDBAPASSWORD; 
GRANT SELECT_CATALOG_ROLE TO $RANGERDBA; 
GRANT CONNECT, RESOURCE TO $RANGERDBA; 
QUIT; 
```

3. Use the following command format to set the jdbc/driver/path based on the location of the Oracle JDBC driver .jar file. This command must be run on the server where Ambari server is installed.
```ambari-server setup --jdbc-db={database-type} --jdbc-driver={/jdbc/driver/ path} ```
For example: 
```ambari-server setup --jdbc-db=oracle --jdbc-driver=/usr/share/java/ojdbc6. jar```

##### 1.4.7.1.4. Amazon RDS Requirements 
Ranger requires a relational database as its policy store. There are additional prerequisites for Amazon RDS-based databases due to how Amazon RDS is set up and managed: 
* MySQL/MariaDB Prerequisite [13] 
* PostgreSQL Prerequisite [13] 
* Oracle Prerequisite [14] 

###### 1.4.7.1.4.1. MySQL/MariaDB Prerequisite 

You must change the variable ```log_bin_trust_function_creators``` to 1 during Ranger installation. 
From RDS Dashboard>Parameter group (on the left side of the page): 

1. Set the MySQL Server variable ```log_bin_trust_function_creators``` to 1. 
2. (Optional) After Ranger installation is complete, reset 
```log_bin_trust_function_creators``` to its original setting. The variable is only required to be set to 1 during Ranger installation. 

For more information, see: 
* Stratalux: Why You Should Always Use a Custom DB Parameter Group When Creating an RDS Instance 
* AWS Documentation>Amazon RDS DB Instance Lifecycle » Working with DB Parameter Groups 
* MySQL 5.7 Reference Manual >Binary Logging of Stored Programs 

###### 1.4.7.1.4.2. PostgreSQL Prerequisite 
The Ranger database user in Amazon RDS PostgreSQL Server should be created before installing Ranger and should be granted an existing role which must have the role CREATEDB. 

1. Using the master user account, log in to the Amazon RDS PostgreSQL Server from the master user account (created during RDS PostgreSQL instance creation) and execute the following commands: 
   a. CREATE USER $rangerdbuser WITH LOGIN PASSWORD 'password'
   b. ```GRANT $rangerdbuser to $postgresroot ```
Where ```$postgresroot``` is the RDS PostgreSQL master user account (for example: postgresroot) and ```$rangerdbuser``` is the Ranger database user name (for example: rangeradmin). 

2. If you are using Ranger KMS, execute the following commands: 
  a. ```CREATE USER $rangerkmsuser WITH LOGIN PASSWORD 'password'``` 
  b. ```GRANT $rangerkmsuser to $postgresroot```
 
     Where ```$postgresroot``` is the RDS PostgreSQL master user account (for example: postgresroot) and $rangerkmsuser is the Ranger KMS user name (for example: rangerkms). 

###### 1.4.7.1.4.3. Oracle Prerequisite 

Due to limitations in Amazon RDS, the Ranger database user and tablespace must be created manually and the required privileges must be manually granted to the Ranger database user. 
1. Log in to the RDS Oracle Server from the master user account (created during RDS Oracle instance creation) and execute following commands: 
```
create user $rangerdbuser identified by “password”; 
GRANT CREATE SESSION,CREATE PROCEDURE,CREATE TABLE,CREATE VIEW,CREATE  SEQUENCE,CREATE PUBLIC SYNONYM,CREATE ANY SYNONYM,CREATE TRIGGER,UNLIMITED  Tablespace TO $rangerdbuser; 
create tablespace $rangerdb datafile size 10M autoextend on; 
alter user $rangerdbuser DEFAULT Tablespace $rangerdb; 
```
Where ```$rangerdb``` is a actual Ranger database name (for example: ranger) and ```$rangerdbuser``` is Ranger database username (for example: rangeradmin). 

2. If you are using Ranger KMS, execute the following commands: 
```
create user $rangerdbuser identified by “password”; 
GRANT CREATE SESSION,CREATE PROCEDURE,CREATE TABLE,CREATE VIEW,CREATE  SEQUENCE,CREATE PUBLIC SYNONYM,CREATE ANY SYNONYM,CREATE TRIGGER,UNLIMITED  Tablespace TO $rangerkmsuser; 
create tablespace $rangerkmsdb datafile size 10M autoextend on; 
alter user $rangerkmsuser DEFAULT Tablespace $rangerkmsdb; 
```
Where ```$rangerkmsdb``` is a actual Ranger database name (for example: rangerkms) and ```$rangerkmsuser``` is Ranger database username (for example: rangerkms). 

#### 1.4.7.2. Install Databases for HDF services 

When installing Schema Registry, SAM, Druid, and Superset, you require a relational data store to store metadata. You can use either MySQL, Postgres, Oracle, or MariaDB. These topics describe how to install MySQL, Postgres, and Oracle and how create a databases for SAM and Schema Registry. If you are installing on an existing ODP cluster by using Superset, you can skip the installation instructions, because MySQL was installed with Druid. In this case, configure the databases.

**Note** 
You should install either Postgres, Oracle or MySQL; both are not necessary. It is recommended that you use MySQL. 
**Warning **
If you are installing Postgres, you must install Postgres 9.5 or later for SAM and Schema Registry. Ambari does not install Postgres 9.5, so you must perform a manual Postgres installation. 

Installing and Configuring MySQL 
* Installing MySQL [15] 
* Configuring SAM and Schema Registry Metadata Stores in MySQL [16] 
* Configuring Druid and Superset Metadata Stores in MySQL [16] 
Installing and Configuring Postgres 
* Install Postgres [17] 
* Configure Postgres to Allow Remote Connections [18] 
* Configure SAM and Schema Registry Metadata Stores in Postgres [18] 
* Configure Druid and Superset Metadata Stores in Postgres [19] 
Using an Oracle Database 
* Section 1.4.7.2.8, “Specifying an Oracle Database to Use with SAM and Schema Registry” [19] 
* Section 1.4.7.2.9, “Switching to an Oracle Database After Installation” [20] 

##### 1.4.7.2.1. Installing MySQL 
About This Task 

You can install MySQL 5.5 or later. 

Before You Begin 

On the Ambari host, install the JDBC driver for MySQL, and then add it to Ambari: 
```
yum install mysql-connector-java* \ 
sudo ambari-server setup --jdbc-db=mysql \ 
--jdbc-driver=/usr/share/java/mysql-connector-java.jar
```
 
**Steps** 
1. Log in to the node on which you want to install the MySQL metastore to use for SAM, Schema Registry, and Druid. 
2. Install MySQL and the MySQL community server, and start the MySQL service:

```yum localinstall \ 
https://dev.mysql.com/get/mysql57-community-release-el7-8.noarch.rpm 
yum install mysql-community-server 
systemctl start mysqld.service 
```
3. Obtain the randomly generated MySQL root password. 
```
grep 'A temporary password is generated for root@localhost' \ 
/var/log/mysqld.log |tail -1
 ```

4. Reset the MySQL root password. Enter the following command. You are prompted for the password you obtained in the previous step. MySQL then asks you to change the password. 
```/usr/bin/mysql_secure_installation ```

##### 1.4.7.2.2. Configuring SAM and Schema Registry Metadata Stores in MySQL Steps 

1. Launch the MySQL monitor: 
```mysql -u root -p ```

2. Create the database for Schema Registry and SAM metastore: 
```
create database registry; 
create database streamline; 
```
3. Create Schema Registry and SAM user accounts, replacing the final IDENTIFIED BY string with your password: 
```
CREATE USER 'registry'@'%' IDENTIFIED BY 'R12$%34qw'; 
CREATE USER 'streamline'@'%' IDENTIFIED BY 'R12$%34qw'; 
```

4. Assign privileges to the user account: 
```
GRANT ALL PRIVILEGES ON registry.* TO 'registry'@'%' WITH GRANT OPTION ; GRANT ALL PRIVILEGES ON streamline.* TO 'streamline'@'%' WITH GRANT OPTION ;
```
 
5. Commit the operation: 
```commit; ```

##### 1.4.7.2.3. Configuring Druid and Superset Metadata Stores in MySQL 

**About This Task**

Druid and Superset require a relational data store to store metadata. To use MySQL for this, install MySQL and create a database for the Druid metastore. 
**Steps**

1. Launch the MySQL monitor:
```mysql -u root -p```

2. Create the database for the Druid and Superset metastore: 
```
CREATE DATABASE druid DEFAULT CHARACTER SET utf8; 
CREATE DATABASE superset DEFAULT CHARACTER SET utf8; 
```

3. Create druid and superset user accounts, replacing the final IDENTIFIED BY string with your password: 
```
CREATE USER 'druid'@'%' IDENTIFIED BY '9oNio)ex1ndL'; 
CREATE USER 'superset'@'%' IDENTIFIED BY '9oNio)ex1ndL'; 
```

4. Assign privileges to the druid account: 
```
GRANT ALL PRIVILEGES ON *.* TO 'druid'@'%' WITH GRANT OPTION; 
GRANT ALL PRIVILEGES ON *.* TO 'superset'@'%' WITH GRANT OPTION; 
```

5. Commit the operation: 
```commit; ```


##### 1.4.7.2.4. Install Postgres 
Before You Begin 
If you have already installed a MySQL database, you may skip these steps. 

**Warning** 
You must install Postgres 9.5 or later for SAM and Schema Registry. Ambari does not install Postgres 9.5, so you must perform a manual Postgres 
installation. 

**Steps **
1. Install Red Hat Package Manager (RPM) according to the requirements of your operating system: 
```yum install https://yum.postgresql.org/9.6/redhat/rhel-7-x86_64/pgdg redhat96-9.6-3.noarch.rpm ```

2. Install Postgres version 9.5 or later: 
```yum install postgresql96-server postgresql96-contrib postgresql96```

3. Initialize the database: 
* For CentOS 7, use the following syntax: 
```/usr/pgsql-9.6/bin/postgresql96-setup initdb ```
* For CentOS 6, use the following syntax: 
```sudo service postgresql initdb ```

4. Start Postgres.

For example, if you are using CentOS 7, use the following syntax: 
```systemctl enable postgresql-9.6.service 
systemctl start postgresql-9.6.service  
```

5. Verify that you can log in: 
```
sudo su postgres 
psql 
```

##### 1.4.7.2.5. Configure Postgres to Allow Remote Connections 

**About This Task**

It is critical that you configure Postgres to allow remote connections before you deploy a cluster. If you do not perform these steps in advance of installing your cluster, the installation fails. 

**Steps**
1. Open ```/var/lib/pgsql/9.6/data/pg_hba.conf``` and update to the following 
```# "local" is for Unix domain socket connections only 
local all all trust 

# IPv4 local connections: 
host all all 0.0.0.0/0 trust 

# IPv6 local connections: 
host all all ::/0 trust 

```

2. Open ```/var/lib//pgsql/9.6/data/postgresql.conf``` and update to the following: 
```listen_addresses = '*' ```

3. Restart Postgres: 
```
systemctl stop postgresql-9.6.service 
systemctl start postgresql-9.6.service
```
 
##### 1.4.7.2.6. Configure SAM and Schema Registry Metadata Stores in Postgres 

**About This Task** 

If you have already installed MySQL and configured SAM and Schema Registry metadata stores using MySQL, you do not need to configure additional metadata stores in Postgres. 

**Steps** 

1. Log in to Postgres: 
```
sudo su postgres 
psql
```

2. Create a database called registry with the password registry: 
```
create database registry; 
CREATE USER registry WITH PASSWORD 'registry'; 
GRANT ALL PRIVILEGES ON DATABASE "registry" to registry; 
```
3. Create a database called streamline with the password streamline: 
```
create database streamline; 
CREATE USER streamline WITH PASSWORD 'streamline'; 
GRANT ALL PRIVILEGES ON DATABASE "streamline" to streamline; 
```
##### 1.4.7.2.7. Configure Druid and Superset Metadata Stores in Postgres

**About This Task**

Druid and Superset require a relational data store to store metadata. To use Postgres for this, install Postgres and create a database for the Druid metastore. If you have already created a data store using MySQL, you do not need to configure additional metadata stores in Postgres. 

**Steps** 

1. Log in to Postgres: 
```
sudo su postgres 
psql 
```

2. Create a database, user, and password, each called druid, and assign database privileges to the user druid: 
```
create database druid; 
CREATE USER druid WITH PASSWORD 'druid'; 
GRANT ALL PRIVILEGES ON DATABASE "druid" to druid; 
```

3. Create a database, user, and password, each called superset, and assign database privileges to the user superset: 
```
create database superset; 
CREATE USER superset WITH PASSWORD 'superset'; 
GRANT ALL PRIVILEGES ON DATABASE "superset" to superset;
```

##### 1.4.7.2.8. Specifying an Oracle Database to Use with SAM and Schema Registry 

**About This Task** 

You may use an Oracle database with SAM and Schema Registry. Oracle databases 12c and 11g Release 2 are supported 

**Prerequisites** 
You have an Oracle database installed and configured. 

**Steps**
1. Register the Oracle JDBC driver jar.
```
sudo ambari-server setup --jdbc-db=oracle --jdbc-driver=/usr/share/java/ ojdbc.jar 
```

2. From the SAM an Schema Registry configuration screen, select Oracle as the database type and provide the necessary Oracle Server JDBC credentials and connection string.

##### 1.4.7.2.9. Switching to an Oracle Database After Installation  

**About This Task** 

If you want to use an Oracle database with SAM or Schema Registry after you have performed your initial HDF installation or upgrade, you can switch to an Oracle database. Oracle databases 12c and 11g Release 2 are supported 

**Prerequisites** 

You have an Oracle database installed and configured. 

**Steps** 

1. Log into Ambari Server and shut down SAM or Schema Registry. 

2. From the configuration screen, select Oracle as the database type and provide Oracle credentials, the JDBC connection string, and click Save. 

3. From the command line where Ambari Server is running, register the Oracle JDBC driver jar: 
```
sudo ambari-server setup --jdbc-db=oracle --jdbc-driver=/usr/share/java/ ojdbc.jar 
```

4. From the host where SAM or Schema Registry are installed, copy the JDBC jar to the following location, depending on which component you are updating. 
```
 cp ojdbc6.jar /usr/hdf/current/registry/bootstrap/lib/. 
 cp ojdbc6.jar /usr/hdf/current/streamline/bootstrap/lib/. 
```
5. From the host where SAM or Schema Registry are installed, run the following command to create the required schemas for SAM or Schema Registry. 
```
export JAVA_HOME=/usr/jdk64/jdk1.8.0_112 ; source /usr/hdf/current/ streamline/conf/streamline-env.sh ; /usr/hdf/current/streamline/bootstrap/ bootstrap-storage.sh create 
export JAVA_HOME=/usr/jdk64/jdk1.8.0_112 ; source /usr/hdf/current/registry/ conf/registry-env.sh ; /usr/hdf/current/registry/bootstrap/bootstrap storage.sh create 
```

**Note** 
You only this command run once, from a single host, to prepare the database. 

6. Confirm that new tables are created in the Oracle database. 

7. From Ambari, restart SAM or Schema Registry.

8. If you are specifying an Oracle database for SAM, run the following command after you have restarted SAM. 
```
export JAVA_HOME=/usr/jdk64/jdk1.8.0_112 ; source /usr/hdf/current/ streamline/conf/streamline-env.sh ; /usr/hdf/current/streamline/bootstrap/ bootstrap.sh 
```

9. Confirm that Sam or Schema Registry are available and turn off maintenance mode.


# 2. Using a Local Repository

If your enterprise clusters have limited outbound Internet access, you should consider using a local repository, which enables you to benefit from more governance and better installation performance. You can also use a local repository for routine post-installation cluster operations such as service start and restart operations. Using a local repository includes obtaining public repositories, setting up the repository using either no internet access or limited internet access, and preparing the Apache Ambari repository configuration file to use your new local repository. 

* Obtain Public Repositories 
* Set up a local repository having: 
* Setting Up a Local Repository with No Internet Access [26] 
* Setting up a Local Repository with Temporary Internet Access [23] 
* Preparing the Ambari Repository Configuration File to Use the Local Repository

## 2.1. Setting Up a Local Repository

Based on your Internet access, choose one of the following options: 
* **No Internet Access **
This option involves downloading the repository tarball, moving the tarball to the selected mirror server in your cluster, and extracting the tarball to create the repository.

* **Temporary Internet Access **
This option involves using your temporary Internet access to synchronize (using reposync) the software packages to your selected mirror server to create the repository. 

Both options proceed in a similar, straightforward way. Setting up for each option presents some key differences, as described in the following sections: 

* Preparing to Set Up a Local Repository [22] 
* Setting Up a Local Repository with No Internet Access [26] 
* Setting up a Local Repository with Temporary Internet Access [23] 

### 2.1.1. Preparing to Set Up a Local Repository 

Before setting up your local repository, you must have met certain requirements. 
* Selected an existing server, in or accessible to the cluster, that runs a supported operating system. 
* Enabled network access from all hosts in your cluster to the mirror server.
* Ensured that the mirror server has a package manager installed such as yum (for RHEL, CentOS, Oracle, or Amazon Linux), zypper (for SLES), or apt-get (for Debian and Ubuntu). 
*** Optional**: If your repository has temporary Internet access, and you are using RHEL, CentOS, Oracle, or Amazon Linux as your OS, installed yum utilities: 
```
yum install yum-utils createrepo 
```

After meeting these requirements, you can take steps to prepare to set up your local repository. 
**Steps** 

1. Create an HTTP server: 
    a. On the mirror server, install an HTTP server (such as Apache httpd) using the instructions provided on the Apache community website. 
    b. Activate the server. 
    c. Ensure that any firewall settings allow inbound HTTP access from your cluster nodes to your mirror server. 

**Note**: If you are using Amazon EC2, make sure that SELinux is disabled. 

2. On your mirror server, create a directory for your web server. 
*  For example, from a shell window, type: 

OS | Command
-- |--
For RHEL/CentOS/Oracle/Amazon Linux | ```mkdir -p /var/www/html/```
For SLES | ```mkdir -p /srv/www/htdocs/rpms```
For Debian/Ubuntu| ```mkdir -p /var/www/html/```

If you are using a symlink, enable the followsymlinks on your web server. 

**Next Steps**
You next must set up your local repository, either with no Internet access or with temporary Internet access. 

**More Information** <br/>
 [https://httpd.apache.org/download.cgi](https://httpd.apache.org/download.cgi)

### 2.1.2. Setting up a Local Repository with Temporary Internet Access 

**Prerequisites**

You must have completed the Getting Started Setting up a Local Repository procedure. - - 

To finish setting up your local repository, complete the following: 

**Steps**

1. Install the repository configuration files for Ambari and the Stack on the host. 
2. Confirm repository availability; 

OS | Command
-- |--
For RHEL/CentOS/Oracle/Amazon Linux | ```yum repolist```
For SLES | ```zypper repos```
For Debian/Ubuntu| ```dpkg-list```

3. Synchronize the repository contents to your mirror server: 
* Browse to the web server directory:
OS | Command
-- |--
For RHEL/CentOS/Oracle/Amazon Linux | ```cd /var/www/html```
For SLES | ```cd /srv/www/htdocs/rpms```
For Debian/Ubuntu| ```cd /var/www/html```

* For Ambari, create the ambari directory and reposync: 
```
mkdir -p ambari/<OS> 
cd ambari/<OS> 
reposync -r Updates-Ambari-2.7.5.0 
```
In this syntax, the value of <OS> is amazonlinux2, centos7, sles12, ubuntu16, ubuntu18, or debian9. 

**Important** 

Due to a known issue in version 1.1.31-2 of the Debian 9 reposync, we advise using reposync version 11.3.1-3 or above when working on a Debian 9 host. 
* For Open source Data Platform (ODP) stack repositories, create the odp directory and reposync: 
```
mkdir -p odp/<OS> 
cd odp/<OS> 
reposync -r ODP-<latest.version> 
reposync -r ODP-UTILS-<version>
```
* For HDF Stack Repositories, create an hdf directory and reposync. 
```
 mkdir -p hdf/<OS> 
cd hdf/<OS> 
reposync -r HDF-<latest.version>
```
4. Generate the repository metadata:

OS | Command
-- |--
For Ambari | ```createrepo <web.server.directory>/ambari/ <OS>/Updates-Ambari-2.7.5.0```
For ODP Stack Repositories | ```createrepo <web.server.directory>/odp/<OS>/ ODP-<latest.version> createrepo <web.server.directory>/odp/<OS>/ ODP-UTILS-<version> ```
For HDF Stack Repositories| ```createrepo <web.server.directory>/hdf/<OS>/ HDF-<latest.version>```

5. Confirm that you can browse to the newly created repository: 

* Ambari Base URL http://<web.server>/ambari/<OS>/Updates-Ambari-2.7.5.0
* HDF Base URL http://<web.server>/hdf/<OS>/HDF-<latest.version> 
* ODP Base URL http://<web.server>/odp/<OS>/ODP-<latest.version> 
* ODP-UTILS Base URL http://<web.server>/odp/<OS>/ODP-UTILS-<version> Where: 
  * <web.server> – The FQDN of the web server host 
  * <version> – The Acceldata stack version number 
  * <OS> – centos7, sles12, ubuntu16, ubuntu 18, or debian9

**Important** 
Be sure to record these Base URLs. You will need them when installing Ambari and the Cluster. 

6. Optional. If you have multiple repositories configured in your environment, deploy the following plug-in on all the nodes in your cluster. 
   a. Install the plug-in. 
   For RHEL/CentOS/Oracle 7: ```yum install yum-plugin-priorities```
   b. Edit the ```/etc/yum/pluginconf.d/priorities.conf``` file to add the following: 
   
      ```enabled=1``` 
      ```gpgcheck=0```

**More Information** <br/>
Obtaining Public Repositories

### 2.1.3. Setting Up a Local Repository with No Internet Access Prerequisites 

You must have completed the Getting Started Setting up a Local Repository procedure. - - 
To finish setting up your local repository, complete the following: 

**Steps**

1. Obtain the compressed tape archive file (tarball) for the repository you want to create. 
2. Copy the repository tarball to the web server directory and uncompress (untar) the archive: 
   a. Browse to the web server directory you created.

OS | Command
-- |--
For RHEL/CentOS/Oracle/Amazon Linux | ```cd /var/www/html/```
For SLES | ```cd /srv/www/htdocs/rpms```
For Debian/Ubuntu| ```cd /var/www/html/```

   b. Untar the repository tarballs and move the files to the following locations, where <web.server>, <web.server.directory>, <OS>, <version>, and 
     <latest.version> represent the name, home directory, operating system type, version, and most recent release version, respectively: 

    * **Ambari Repository**: Untar under <web.server.directory>. 
    * **HDF Stack Repositories**: Create a directory and untar it under <web.server.directory>/hdf. 
    * **ODP Stack Repositories**: Create a directory and untar it under <web.server.directory>/odp. 

3. Confirm that you can browse to the newly created local repositories, where <web.server>, <web.server.directory>, <OS>, <version>, and <latest.version> represent the name, home directory, operating system type, version, and most recent release version, respectively: 

* **Ambari Base URL**: http://<web.server>/Ambari-2.7.5.0/<OS>
* **HDF Base URL**: http://<web.server>/hdf/HDF/<OS>/3.x/updates/ <latest.version> 
* **ODP Base URL**: http://<web.server>/odp/ODP/<OS>/3.x/updates/ <latest.version> 
* **ODP-UTILS Base URL**: http://<web.server>/odp/ODP-UTILS-<version>/repos/<OS> Important 

Be sure to record these Base URLs. You will need them when installing 
Ambari and the cluster. 

4. Optional: If you have multiple repositories configured in your environment, deploy the following plug-in on all the nodes in your cluster. 

   a. For RHEL/CentOS/Oracle 7: ```yum install yum-plugin-priorities``` 
   b. Edit the ```/etc/yum/pluginconf.d/priorities.conf``` file to add the following values: 
```
    [main] 
    enabled=1 
    gpgcheck=0 
```
**More Information** <br/>
Obtaining Public Repositories

## 2.2. Preparing the Ambari Repository Configuration File to Use the Local Repository

**Steps** 

1. Download the ambari.repo file from the public repository: 
```
https://username:password@archive.cloudera.com/p/ambari/<OS>/2.x/updates/2. 7.5.0/ambari.repo 
```
<OS> – centos7, sles12, ubuntu16, ubuntu 18, or debian9 

2. Edit the ```ambari.repo``` file and replace the Ambari Base URL ```baseurl``` obtained when setting up your local repository. 
```
[Updates-Ambari-2.7.5.0] 
name=Ambari-2.7.5.0-Updates 
baseurl=INSERT-BASE-URL 
gpgcheck=1 
gpgkey=https://username:password@archive.cloudera.com/p/ambari/centos7/RPM GPG-KEY/RPM-GPG-KEY-Jenkins
enabled=1 
priority=1
```

**Note**
You can disable the GPG check by setting gpgcheck =0. Alternatively, you can keep the check enabled but replace gpgkey with the URL to GPG-KEY in your local repository. 

**Base URL for a Local Repository** 

* Built with Repository Tarball (No Internet Access) : ```http://<web.server>/ambari/<OS>/Updates Ambari-2.7.5.0```
* Built with Repository File (Temporary Internet Access) : ```http://<web.server>/Ambari-2.7.5.0/<O```


where <web.server> = FQDN of the web server host, and <OS> is amazonlinux2, centos7, sles12, ubuntu16, ubuntu18, or debian9. 

3. Place the ambari.repo file on the host you plan to use for the Ambari server:

OS | Command
-- |--
For RHEL/CentOS/Oracle/Amazon Linux | ```/etc/yum.repos.d/ambari.repo```
For SLES | ```/etc/zypp/repos.d/ambari.repo```
For Debian/Ubuntu| ```/etc/apt/sources.list.d/ambari.list```

4. Edit the ```/etc/yum/pluginconf.d/priorities.conf``` file to add the following values: 
```
[main] 
enabled=1 
gpgcheck=0 
```
**Next Steps** 
Proceed to Installing Ambari to install and setup Ambari Server. 
More Information 
Setting Up a Local Repository with No Internet Access 
Setting Up a Local Repository with Temporary Internet Access

# 3. Accessing Acceldata Repositories

These sections describe how to obtain: 
* Ambari Repositories [29] 
* ODP Stack Repositories [29] 

**Note **
Accessing Ambari repositories requiries authentication. For more information, see Section 4.1, “Accessing Ambari Repositories” [32]

3.1. Ambari Repositories 
Use the link appropriate for your OS family to download a repository file that contains the software for setting up Ambari. 

**Ambari 2.7.5 Repositories**

OS | Format | URL
--|--|--
RedHat 7 | Base URL |https://archive.cloudera.com/p/ambari/centos7/2.x/updates/2.7.5.0
CentOS 7 | Repo File |https://archive.cloudera.com/p/ambari/centos7/2.x/updates/2.7.5.0
Oracle Linux 7 | Tarball md5, asc|https://archive.cloudera.com/p/ambari/centos7/2.x/updates/2.7.5.0
amazonlinux 2 |Base URL |https://archive.cloudera.com/p/ambari/amazonlinux2/2.x/updates/2.7.5.0
amazonlinux 2 | Repo File  | https://archive.cloudera.com/p/ambari/amazonlinux2/2.x/updates/2.7.5.0/ambari.repo
amazonlinux 2 | Tarball md5, asc| https://archive.cloudera.com/p/ambari/amazonlinux2/2.x/updates/2.7.5.0/ ambari-2.7.5.0-amazonlinux2.tar.gz
SLES12 |Base URL |https://archive.cloudera.com/p/ambari/sles12/2.x/updates/2.7.5.
SLES12| Repo File  | https://archive.cloudera.com/p/ambari/sles12/2.x/updates/2.7.5.0/ambari.repo
SLES12 | Tarball md5, asc| https://archive.cloudera.com/p/ambari/sles12/2.x/updates/2.7.5.0/ambari-2.7.5.0- sles12.tar.gz
Ububtu 16 |Base URL |https://archive.cloudera.com/p/ambari/ubuntu16/2.x/updates/2.7.5.0
Ububtu 16| Repo File  | https://archive.cloudera.com/p/ambari/ubuntu16/2.x/updates/2.7.5.0/ambari.list
Ububtu 16 | Tarball md5, asc| https://archive.cloudera.com/p/ambari/ubuntu16/2.x/updates/2.7.5.0/ambari-2.7.5.0- ubuntu16.tar.gz
Ububtu 18 |Base URL |https://archive.cloudera.com/p/ambari/ubuntu18/2.x/updates/2.7.5.0
Ububtu 18| Repo File  | https://archive.cloudera.com/p/ambari/ubuntu18/2.x.updates/2.7.5.0/ambari.list
Ububtu 18 | Tarball md5, asc| https://archive.cloudera.com/p/ambari/ubuntu18/2.x/updates/2.7.5.0/ambari-2.7.5.0- ubuntu18.tar.gz
Debian 9 |Base URL |https://archive.cloudera.com/p/ambari/debian9/2.x/updates/2.7.5.0
Debian 9| Repo File  | https://archive.cloudera.com/p/ambari/debian9/2.x/updates/2.7.5.0/ambari.list
Debian 9 | Tarball md5, asc| https://archive.cloudera.com/p/ambari/debian9/2.x/updates/2.7.5.0/ambari-2.7.5.0- debian9.tar.gz

3.2. ODP Stack Repositories 

## Use the link appropriate for your OS family to download a repository file that contains the software for setting up the Stack.

* ODP 3.1.5 Repositories [30]

### 3.2.1. Accessing ODP Repositories 

Starting with the ODP 3.1.5 release, access to ODP repositories requires authentication. To access the binaries, you must first have the required authentication credentials (username and password). 

Authentication credentials for new customers and partners are provided in an email sent from Acceldata to registered support contacts. Existing users can file a non-technical case within the support portal (https://my.cloudera.com) to obtain credentials. 

Previously, ODP repositories were located on AWS S3. As of ODP 3.1.5 / Ambari 2.7.5, repositories have been moved to https://archive.cloudera.com 

When you obtain your authentication credentials, use them to form the URL where you can access the ODP repository in the ODP archive, as shown below. Insert your username and password at the front of the URL. 

Table 3.1. ODP Repository URLs 

OS | Version Number | Repository Name | Format | URL
--|--|--|--|--
Redhat 7|ODP-3.1.5.6091 |ODP |Base URL|https://archive.cloudera.com/p/ODP/centos7/3.x/updates/3.1.5.6091/
Redhat 7|ODP-3.1.5.6091|ODP|Repo URL|https://archive.cloudera.com/p/ODP/centos7/3.x/updates/3.1.5.6091/odp.rep
Redhat 7|ODP-3.1.5.6091|ODP|Tarball mdc, asc|https://archive.cloudera.com/ p/ODP/centos7/3.x/updates/3.1.5.6091/ODP-3.1.5.6091-centos7-rpm.tar.gz

### 3.2.2. ODP 3.1.5 Repositories

# 4. Installing Ambari 

To install Ambari server on a single host in your cluster, complete the following steps: 

1. Accessing Ambari Repositories [32] 
2. Downloading your Software [32] 
3. Download the Ambari Repository [35] 
4. Install the Ambari Server [41] 
5. Set Up the Ambari Server [47]

## 4.1. Accessing Ambari Repositories 
Starting with the Ambari 2.7.5 release, access to Ambari repositories requires authentication. To access the binaries, you must first have the required authentication credentials (username and password). 

Authentication credentials for new customers and partners are provided in an email sent from Acceldata to registered support contacts. Existing users can file a non-technical case within the support portal (https://my.cloudera.com) to obtain credentials. 

Previously, Ambari repositories were located on AWS S3. As of ODP 3.1.5 / Ambari 2.7.5, repositories have been moved to https://archive.cloudera.com 

When you obtain your authentication credentials, use them to form the URL where you can access the Ambari repository in the Ambari archive, as shown below. Insert your username and password at the front of the URL as shown. 

For example, for Ambari 2.7.5 the complete Ambari repository URL looks

Table 4.1. Ambari Repository URLs

OS | Format | URL
--|--|--
RedHat 7/Cent OS/Oracle linux 7 | Base URL |  https://archive.cloudera.com/p/ambari/centos7/2.x/updates/2.7.5.0
RedHat 7/Cent OS/Oracle linux 7 | Repo URL |  https://archive.cloudera.com/p/ambari/centos7/2.x/updates/2.7.5.0/ambari/repo
RedHat 7/Cent OS/Oracle linux 7 | Tarball md5, asc |  https://archive.cloudera.com/ p/ambari/centos7/2.x/updates/2.7.5.0/ambari-2.7.5.0-centos7.tar.gz

## 4.2. Downloading your Software 
This section describes how to download Ambari software artifacts through the Acceldata Downloads portal. To download Ambari software artifacts, both trial and regular versions, authentication is now required. In order to access your software, you must obtain your login credentials for the Acceldata Downloads portal, select the type of installation experience you want, and specify an operating system.

Access to the Ambari software artifacts for production purposes requires authentication. Prior to starting installation, you must download the Ambari software artifacts from the Acceldata Downloads portal. 

You must first have an active subscription agreement that provides you access to download and use Ambari. You get the credentials from Acceldata sales representatives or from the Ambari account welcome email. The entitlement to Ambari is connected to your MyAcceldata account which you can use to access the Ambari downloads page. 

Make sure that you are logged in to your MyAcceldata account at [https://www.cloudera.com/](https://www.cloudera.com/) or [https://www.cloudera.com/](https://www.cloudera.com/)

1. Go to Acceldata ODP Downloads page.
2. Choose **Automated (With Ambari)** from the **Choose Installation Type** drop-down menu.
3. Click the **LET’S GO! ->** button. 
4. Click **ODP 3.1.5 Automated (With Ambari 2.7.5.0)**. 

## 4.3. Download the Ambari Repository 

Follow the instructions in the section for the operating system that runs your installation host. 
* RHEL/CentOS/Oracle Linux 7 [35] 
* Amazon Linux 2 [36] 
* SLES 12 [37] 
* Ubuntu 16 [38] 
* Debian 9 [40] 

Use a command line editor to perform each instruction. 

### 4.3.1. RHEL/CentOS/Oracle Linux 7 

On a server host that has Internet access, use a command line editor to perform the following 

**Steps** 

1. Log in to your host as root. 
2. Download the Ambari repository file to a directory on your installation host. 
```
wget -nv https://username:password@archive.cloudera.com/p/ambari/centos7/2. x/updates/2.7.5.0/ambari.repo -O /etc/yum.repos.d/ambari.repo 
```
**Important** 
Do not modify the ```ambari.repo``` file name. This file is expected to be 
available on the Ambari Server host during Agent registration. 
3. Confirm that the repository is configured by checking the repo list. 
```yum repolist```
You should see values similar to the following for Ambari repositories in the list.
```
repo id repo name  
 status 
ambari-2.7.5.0-72 ambari Version - ambari-2.7.5.0-72 12 epel/x86_64 Extra Packages for Enterprise Linux 7 - x86_64   11,387 
ol7_UEKR4/x86_64 Latest Unbreakable Enterprise Kernel Release 4  for Oracle Linux 7Server (x86_64) 295 ol7_latest/x86_64 Oracle Linux 7Server Latest (x86_64)  
 18,642 
puppetlabs-deps/x86_64 Puppet Labs Dependencies El 7 - x86_64   17 
puppetlabs-products/x86_64 Puppet Labs Products El 7 - x86_64  
 225 
 repolist: 30,578 
```

Version values vary, depending on the installation. '

**Note** 
When deploying a cluster having limited or no Internet access, you should provide access to the bits using an alternative method. 

Ambari Server by default uses an embedded PostgreSQL database. When you install the Ambari Server, the PostgreSQL packages and dependencies must be available for installation. These packages are typically available as part of your Operating System repositories. Please confirm you have the appropriate repositories available for the postgresql-server packages. 
**Next Step** 
* Install the Ambari Server [41] 
* Set Up the Ambari Server [47] 

**More Information **<br/>
Using a Local Repository

### 4.3.2. Amazon Linux 2 
On a server host that has Internet access, use a command line editor to perform the following 

**Steps**

1. Log in to your host as root. 
2. Download the Ambari repository file to a directory on your installation host. 
```
wget -nv https://username:password@archive.cloudera.com/p/ambari/ 
amazonlinux2/2.x/updates/2.7.5.0/ambari.repo -O /etc/yum.repos.d/ambari.repo 
```
**Important**
Do not modify the ambari.repo file name. This file is expected to be 
available on the Ambari Server host during Agent registration.

3. Confirm that the repository is configured by checking the repo list. 
   ```yum repolist```
You should see values similar to the following for Ambari repositories in the list. 
```
repo id repo name  
 status 
ambari-2.7.5.0-72 ambari Version - ambari-2.7.5.0-72 12 epel/x86_64 Extra Packages for Enterprise Linux 7 - x86_64   11,387 
ol7_UEKR4/x86_64 Latest Unbreakable Enterprise Kernel Release 4  for Amazon Linux 2Server (x86_64) 295 ol7_latest/x86_64 Amazon Linux 2Server Latest (x86_64)  
 18,642 
puppetlabs-deps/x86_64 Puppet Labs Dependencies El 7 - x86_64   17 
puppetlabs-products/x86_64 Puppet Labs Products El 7 - x86_64  
 225 
 repolist: 30,578
```
Version values vary, depending on the installation.

**Note** 

When deploying a cluster having limited or no Internet access, you should provide access to the bits using an alternative method. 

Ambari Server by default uses an embedded PostgreSQL database. When you install the Ambari Server, the PostgreSQL packages and dependencies 
must be available for install. These packages are typically available as part of your Operating System repositories. Please confirm you have the appropriate repositories available for the postgresql-server packages. 

**Next Step** 
* Install the Ambari Server [41] 
* Set Up the Ambari Server [47] 

**More Information** 
Using a Local Repository

### 4.3.3. SLES 12 
On a server host that has Internet access, use a command line editor to perform the following: 

**Steps** 

1. Log in to your host as root. 
2. Download the Ambari repository file to a directory on your installation host. 
```
wget -nv https://username:password@archive.cloudera.com/p/ambari/sles12/2.x/ updates/2.7.5.0/ambari.repo -O /etc/zypp/repos.d/ambari.repo
```

**Important** 

Do not modify the ambari.repo file name. This file is expected to be available on the Ambari Server host during Agent registration.

3. Confirm the downloaded repository is configured by checking the repo list.

```zypper repos```

You should see the Ambari repositories in the list.
```
# | Alias | Name |  Enabled | Refresh 
--+------------------------- +-------------------------------------- +---------+-------- 
1 | ambari-2.7.5.0-72 | ambari Version - ambari-2.7.5.0-72 | Yes |  No 
2 | http-demeter.uni | SUSE-Linux-Enterprise-Software 
 -regensburg.de-c997c8f9 | -Development-Kit-12-SP1 12.1.1-1.57 | Yes   | Yes 
3 | opensuse | OpenSuse | Yes   | Yes 
```
Version values vary, depending on the installation.

**Note** 
When deploying a cluster having limited or no Internet access, you should provide access to the bits using an alternative method. 

Ambari Server by default uses an embedded PostgreSQL database. When you install the Ambari Server, the PostgreSQL packages and dependencies 
must be available for install. These packages are typically available as part of your Operating System repositories. Please confirm you have the appropriate repositories available for the postgresql-server packages.

**Next Step** 
* Install the Ambari Server [41] 
* Set Up the Ambari Server [47] 

**More Information** 
Using a Local Repository

### 4.3.4. Ubuntu 16

On a server host that has Internet access, use a command line editor to perform the following: 

**Steps** 

1. Log in to your host as root.
2. Download the Ambari list file to a directory on your installation host. 
```
wget -O /etc/apt/sources.list.d/ambari.list https://username:password@archive.cloudera.com/p/ambari/ubuntu16/2.x/updates/2.7.5. 0/ambari.list 

apt-key adv --recv-keys --keyserver keyserver.ubuntu.com B9733A7A07513CAD

apt-get update 
```
**Important** 
Do not modify the ambari.list file name. This file is expected to be available on the Ambari Server host during Agent registration. 

3. Confirm that Ambari packages downloaded successfully by checking the package name list. 
```
apt-cache showpkg ambari-server 
apt-cache showpkg ambari-agent 
apt-cache showpkg ambari-metrics-assembly 
```
You should see the Ambari packages in the list.

**Note** 
When deploying a cluster having limited or no Internet access, you should provide access to the bits using an alternative method. 

Ambari Server by default uses an embedded PostgreSQL database. When you install the Ambari Server, the PostgreSQL packages and dependencies 
must be available for install. These packages are typically available as part of your Operating System repositories. Please confirm you have the appropriate repositories available for the postgresql-server packages. 

**Next Step** 
* Install the Ambari Server [41] 
* Set Up the Ambari Server [47] 

**More Information** 
Using a Local Repository 

### 4.3.5. Ubuntu 18 

On a server host that has Internet access, use a command line editor to perform the following: 

**Steps**

1. Log in to your host as root.
2. Download the Ambari list file to a directory on your installation host. 
```
wget -O /etc/apt/sources.list.d/ambari.list https:// 
username:password@archive.cloudera.com/p/ambari/ubuntu18/2.x/updates/2.7.5. 0/ambari.list 
apt-key adv --recv-keys --keyserver keyserver.ubuntu.com B9733A7A07513CAD apt-get update
```
**Important** 
Do not modify the ```ambari.list``` file name. This file is expected to be available on the Ambari Server host during Agent registration.

3. Confirm that Ambari packages downloaded successfully by checking the package name list. 
```
apt-cache showpkg ambari-server 
apt-cache showpkg ambari-agent 
apt-cache showpkg ambari-metrics-assembly
```

You should see the Ambari packages in the list. 

**Note** 
When deploying a cluster having limited or no Internet access, you should provide access to the bits using an alternative method. 

Ambari Server by default uses an embedded PostgreSQL database. When you install the Ambari Server, the PostgreSQL packages and dependencies 
must be available for install. These packages are typically available as part of your Operating System repositories. Please confirm you have the appropriate repositories available for the postgresql-server packages. 

**Next Step** 
* Install the Ambari Server [41] 
* Set Up the Ambari Server [47]

**More Information** 
Using a Local Repository

### 4.3.6. Debian 9 
On a server host that has Internet access, use a command line editor to perform the following: 

**Steps** 

1. Log in to your host as root.
2. Download the Ambari list file to a directory on your installation host. 
```
wget -O /etc/apt/sources.list.d/ambari.list https:// 
username:password@archive.cloudera.com/p/ambari/debian9/2.x/updates/2.7.5.0/ ambari.list 
apt-key adv --recv-keys --keyserver keyserver.ubuntu.com B9733A7A07513CAD apt-get update
```
**Important** 
Do not modify the ambari.list file name. This file is expected to be available on the Ambari Server host during Agent registration.

3. Confirm that Ambari packages downloaded successfully by checking the package name list. 
```
apt-cache showpkg ambari-server 
apt-cache showpkg ambari-agent 
apt-cache showpkg ambari-metrics-assembly
```

You should see the Ambari packages in the list. 

**Note** 
When deploying a cluster having limited or no Internet access, you should provide access to the bits using an alternative method. 

Ambari Server by default uses an embedded PostgreSQL database. When you install the Ambari Server, the PostgreSQL packages and dependencies 
must be available for installation. These packages are typically available as part of your Operating System repositories. Please confirm you have the appropriate repositories available for the postgresql-server packages. 

**Next Step** 
* Install the Ambari Server [41] 
* Set Up the Ambari Server [47] 

**More Information**
Using a Local Repository

## 4.4. Install the Ambari Server 

Follow the instructions in the section for the operating system that runs your installation host. 

* RHEL/CentOS/Oracle Linux 7 [42] 
* SLES 12 [43]
* Ubuntu 16 [44] 
* Ubuntu 18 [45] 
* Debian 9 [46] 

Use a command line editor to perform each instruction.

### 4.4.1. RHEL/CentOS/Oracle Linux 7 

On a server host that has Internet access, use a command line editor to perform the following.
 
**Steps**

1. Before installing Ambari, you must update username and password in the ambari.repo file. Run the following command:  
**vi /etc/yum.repos.d/ambari.repo** 

For example, the output displays the following: 
```
#VERSION_NUMBER=2.7.5.0-72 
[ambari-2.7.5.0] 
#json.url = http://public-repo-1.acceldata.com/ODP/odp_urlinfo.json name=ambari Version - ambari-2.7.5.0 
baseurl=https://username:password@archive.cloudera.com/p/ambari/centos7/2.x/ updates/2.7.5.0 
gpgcheck=1 
gpgkey=https://username:password@archive.cloudera.com/p/ambari/centos7/2.x/ updates/2.7.5.0/RPM-GPG-KEY/RPM-GPG-KEY-Jenkins 
enabled=1 
priority=1 
```

2. Next, install the Ambari bits. This also installs the default PostgreSQL Ambari database. ```yum install ambari-server``` 
3. Enter y when prompted to confirm transaction and dependency checks. 
A successful installation displays output similar to the following: 
```
Installing : postgresql-libs-9.2.18-1.el7.x86_64 1/4 
Installing : postgresql-9.2.18-1.el7.x86_64 2/4 
Installing : postgresql-server-9.2.18-1.el7.x86_64 3/4 
Installing : ambari-server-2.7.5.0-124.x86_64 4/4 
Verifying : ambari-server-2.7.5.0-124.x86_64 1/4 
Verifying : postgresql-9.2.18-1.el7.x86_64 2/4 
Verifying : postgresql-server-9.2.18-1.el7.x86_64 3/4 
Verifying : postgresql-libs-9.2.18-1.el7.x86_64 4/4 
Installed: 
 ambari-server.x86_64 0:2.7.5.0-72 
Dependency Installed: 
 postgresql.x86_64 0:9.2.18-1.el7 
 postgresql-libs.x86_64 0:9.2.18-1.el7 
 postgresql-server.x86_64 0:9.2.18-1.el7 
Complete!
```

**Note**

Accept the warning about trusting the Acceldata GPG Key. That key will be automatically downloaded and used to validate packages from 
Acceldata. You will see the following message: 
_Importing GPG key 0x07513CAD: Userid: "Jenkins (ODP Builds) <jenkin@acceldata.com>" From : gpgkey=https://username:password@archive.cloudera.com/p/ambari/centos7/2.x/updates/2.7.5.0/RPM-GPG-KEY/RPM-GPG-KEY Jenkins_ 

**Note** 
When deploying a cluster having limited or no Internet access, you should provide access to the bits using an alternative method. 

Ambari Server by default uses an embedded PostgreSQL database. When you install the Ambari Server, the PostgreSQL packages and dependencies 
must be available for installation. These packages are typically available as part of your Operating System repositories. Please confirm you have the appropriate repositories available for the postgresql-server packages. 

**Next Step** 
Set Up the Ambari Server [47] 

**More Information** 
Using a Local Repositor

### 4.4.2. SLES 12 
On a server host that has Internet access, use a command line editor to perform the following: 

**Steps** 

1. Before installing Ambari, you must update username and password in the ambari.repo file. Run the following command:  

**vi /etc/zypp/repos.d/ambari.repo** 

For example, the output displays the following: 
```
[ambari-2.7.5.0] 
name=ambari Version - ambari-2.7.5.0 
enabled=1 
autorefresh=0 
username=<username> 
password=<password> 
baseurl=https://archive.cloudera.com/p/ambari/sles12/2.x/updates/2.7.5.0 type=rpm-md 
priority=1
gpgcheck=0 
gpgkey=https://archive.cloudera.com/p/ambari/sles12/2.x/updates/2.7.5.0/RPM GPG-KEY/RPM-GPG-KEY-Jenkins
```

2. Next, install the Ambari bits. This also installs the default PostgreSQL Ambari database. ```zypper install ambari-server```
3. Enter y when prompted to confirm transaction and dependency checks. A successful installation displays output similar to the following:
```
Retrieving package postgresql-libs-8.3.5-1.12.x86_64 (1/4), 172.0 KiB (571.0  KiB unpacked) 
Retrieving: postgresql-libs-8.3.5-1.12.x86_64.rpm [done (47.3 KiB/s)] Installing: postgresql-libs-8.3.5-1.12 [done] 
Retrieving package postgresql-8.3.5-1.12.x86_64 (2/4), 1.0 MiB (4.2 MiB  unpacked) 
Retrieving: postgresql-8.3.5-1.12.x86_64.rpm [done (148.8 KiB/s)] 
Installing: postgresql-8.3.5-1.12 [done] 
Retrieving package postgresql-server-8.3.5-1.12.x86_64 (3/4), 3.0 MiB (12.6  MiB unpacked) 
Retrieving: postgresql-server-8.3.5-1.12.x86_64.rpm [done (452.5 KiB/s)] Installing: postgresql-server-8.3.5-1.12 [done] 
Updating etc/sysconfig/postgresql... 
Retrieving package ambari-server-2.7.4.0-118.noarch (4/4), 99.0 MiB (126.3  MiB unpacked) 
Retrieving: ambari-server-2.7.4.0-118.noarch.rpm [done (3.0 MiB/s)] Installing: ambari-server-2.7.4.0-118 [done] 
ambari-server 0:off 1:off 2:off 3:on 4:off 5:on 6:off
```

**Note** 
When deploying a cluster having limited or no Internet access, you should provide access to the bits using an alternative method. 

Ambari Server by default uses an embedded PostgreSQL database. When you install the Ambari Server, the PostgreSQL packages and dependencies 
must be available for install. These packages are typically available as part of your Operating System repositories. Please confirm you have the appropriate repositories available for the postgresql-server packages.

**Next Step**<br/>
Set Up the Ambari Server [47] 

**More Information**
<br/> 
Using a Local Repository

### 4.4.3. Ubuntu 16 
On a server host that has Internet access, use a command line editor to perform the following: 

Before you install Ambari server, make sure to install the ```apt-transport-https``` package on all hosts as follows:
```
apt-get install apt-transport-https
```
**Next Step** <br/>
Set Up the Ambari Server [47] 

**More Information**<br/>
Using a Local Repository 

### 4.4.4. Ubuntu 18 

On a server host that has Internet access, use a command line editor to perform the following: 

**Steps** 

1. Before installing Ambari, you must update ```username``` and ```password``` in the ```ambari.list``` file. Run the following command:  

**vi /etc/apt/sources.list.d/ambari.list** 

For example, the output displays the following: 

```
#VERSION_NUMBER=2.7.5.0-72
#json.url = https://archive.cloudera.com/p/ambari/2.7.5.0-72//ubuntu18/ODP/ odpdev_urlinfo.json 
deb https://username:password@archive.cloudera.com/p/ambari/2.7.5.0-72/ ubuntu16 Ambari main
```
2. Next, install the Ambari bits. This also installs the default PostgreSQL Ambari database. ```apt-get install ambari-server```

**Note** 
When deploying a cluster having limited or no Internet access, you should provide access to the bits using an alternative method. 

Ambari Server by default uses an embedded PostgreSQL database. When you install the Ambari Server, the PostgreSQL packages and dependencies 
must be available for install. These packages are typically available as part of your Operating System repositories. Please confirm you have the appropriate repositories available for the postgresql-server packages.

**Next Step** 
Set Up the Ambari Server [47] 

**More Information** 
Using a Local Repository 

### 4.4.5. Debian 9

On a server host that has Internet access, use a command line editor to perform the following: 

**Steps** 

1. Before installing Ambari, you must update ```username``` and ```password``` in the ```ambari.list``` file. Run the following command:  

**vi /etc/apt/sources.list.d/ambari.list** 
```
For example, the output displays the following: 
#VERSION_NUMBER=2.7.5.0-72 
#json.url = http://public-repo-1.acceldata.com/ODP/odp_urlinfo.json deb https://username:password@archive.cloudera.com/p/ambari/debian9/2.x/ updates/2.7.5.0 Ambari main  
```

2. Next, install the Ambari bits. This also installs the default PostgreSQL Ambari database. ```apt-get install ambari-server```
  
**Note** 

When deploying a cluster having limited or no Internet access, you should provide access to the bits using an alternative method. 

Ambari Server by default uses an embedded PostgreSQL database. When you install the Ambari Server, the PostgreSQL packages and dependencies 
must be available for install. These packages are typically available as part of your Operating System repositories. Please confirm you have the appropriate repositories available for the postgresql-server packages. 

**Next Step** 
Set Up the Ambari Server [47] 

**More Information** 
Using a Local Repository 

## 4.5. Set Up the Ambari Server 

Before starting the Ambari Server, you must set up the Ambari Server. Setup configures Ambari to talk to the Ambari database, installs the JDK and allows you to customize the user account the Ambari Server daemon will run as. The
 
```ambari-server setup```
 
command manages the setup process. Run the following command on the Ambari server host to start the setup process. You may also append Setup Options to the command. 

```ambari-server setup``` 
Respond to the setup prompt:
 
1. If you have not temporarily disabled SELinux, you may get a warning. Accept the default (y), and continue. 

2. By default, Ambari Server runs under ```root```. Accept the default (n) at the ```Customize user account for ambari-server daemon``` prompt, to proceed as ```root```. If you want to create a different user to run the Ambari Server, or to assign a previously created user, select y at the ```Customize user account for ambari-server daemon``` prompt, then provide a user name.
 
3. If you have not temporarily disabled iptables you may get a warning. Enter y to continue. 

4. Select a JDK version to download. Enter 1 to download Oracle JDK 1.8. 

By default, Ambari Server setup downloads and installs Oracle JDK 1.8 and the accompanying Java Cryptography Extension (JCE) Policy Files. 

5. To proceed with the default installation, accept the Oracle JDK license when prompted. You must accept this license to download the necessary JDK from Oracle. The JDK is installed during the deploy phase. 

Alternatively, you can enter 2 to download a Custom JDK. If you choose Custom JDK, you must manually install the JDK on all hosts and specify the Java Home path.

**Note** 

To install OpenJDK, use the Custom option. Be prepared to provide the valid JAVA_HOME value to Ambari. We strongly recommend that you install the JDK packages consistently on all hosts.

6. Review the GPL license agreement when prompted. To explicitly enable Ambari to download and install LZO data compression libraries, you must answer y. If you enter n, Ambari will not automatically install LZO on any new host in the cluster. In this case, you must ensure LZO is installed and configured appropriately. Without LZO being installed and configured, data compressed with LZO will not be readable. If you do not want Ambari to automatically download and install LZO, you must confirm your choice to proceed. 

7. Select n at ```Enter advanced database configuration``` to use the default, embedded PostgreSQL database for Ambari. The default PostgreSQL database name is ```ambari```. The default user name and password are ```ambari/bigdata```. Otherwise, to use an existing PostgreSQL, MySQL/MariaDB or Oracle database with Ambari, select y. 
* If you are using an existing PostgreSQL, MySQL/MariaDB, or Oracle database instance, use one of the following prompts: 

**Important** 

You must prepare an existing database instance, before running setup and entering advanced database configuration. 

**Important**

Using the Microsoft SQL Server or SQL Anywhere database options are not supported.

* To use an existing Oracle instance, and select your own database name, user name, and password for that database, enter 2. 

Select the database you want to use and provide any information requested at the prompts, including host name, port, Service Name or SID, user name, and password.
 
* To use an existing MySQL/MariaDB database, and select your own database name, user name, and password for that database, enter 3. 

Select the database you want to use and provide any information requested at the prompts, including host name, port, database name, user name, and password. 

* To use an existing PostgreSQL database, and select your own database name, user name, and password for that database, enter 4. 

Select the database you want to use and provide any information requested at the prompts, including host name, port, database name, user name, and password. 

8. At Proceed with configuring remote database connection properties [y/n] choose **y**.

9. Setup completes. 

**Note** 

If your host accesses the Internet through a proxy server, you must configure Ambari Server to use this proxy server. 

**More Information** 
Setup Options 
Configuring Ambari for Non-Root 
Changing your JDK 
Configuring LZO compression 
Using an existing database with Ambari 
Setting up Ambari to use an Internet proxy server 

### 4.5.1. Setup Options

The following options are frequently used for Ambari Server setup. 

Option | Description
--|--
**-j (or --java-home)** | Specifies the JAVA_HOME path to use on the Ambari Server and all hosts in the cluster. By default when you do not specify this option, Ambari Server setup downloads the Oracle JDK 1.8 binary and accompanying Java Cryptography Extension (JCE) Policy Files to /var/ lib/ambari-server/resources. Ambari Server then installs the JDK to /usr/jdk64. <br/><br/> Use this option when you plan to use a JDK other than the default Oracle JDK 1.8. If you are using an alternate JDK, you must manually install the JDK on all hosts and specify the Java Home path during Ambari Server setup. If you plan to use Kerberos, you must also install the JCE on all hosts. <br/><br/>This path must be valid on all hosts. For example: ```ambari-server setup –j /usr/java/default```
**--jdbc-driver** | Should be the path to the JDBC driver JAR file. Use this option to specify the location of the JDBC driver JAR and to make that JAR available to Ambari Server for distribution to cluster hosts during configuration. Use this option with the --jdbc-db option to specify the database type.
**--jdbc-db**|Specifies the database type. Valid values are: [postgres | mysql | oracle] Use this option with the --jdbc-driver option to specify the location of the JDBC driver JAR file.
**-s (or --silent)**|  Setup runs silently. Accepts all the default prompt values, such as: <br/><br/>* User account "root" for the ambari-server <br/><br/>* Oracle 1.8 JDK (which is installed at /usr/jdk64). This can be overridden by adding the -j option and specifying an existing JDK path. <br/><br/>* Embedded PostgreSQL for Ambari DB (with database name "ambari") <br/><br/> **Important** <br/><br/>By choosing the silent setup option and by not overriding the JDK selection, Oracle JDK will be installed and you will be agreeing to the Oracle Binary Code License agreement.<br/><br/> Do not use this option if you do not agree to the license terms.<br/><br/> If the Ambari Server is behind a firewall, you must instruct the ambari-server setup command to use a proxy when downloading a JDK. To do so, define the http_proxy environment variable in the shell before running the setup command. For example: <br/><br/>export http_proxy=http://{username}: {password}@{proxyHost}:{proxyPort} ambari-server setup <br/><br/>where {username} and {password} are optional. <br/><br/>If you do not define the http_proxy environment variable in a firewalled environment, the Oracle JDK download will not succeed. <br/><br/>If you want to run the Ambari Server as non-root, you must run setup in interactive mode. When prompted to customize the ambari-server user account, provide the account information.
**--enable-lzo-under-gpl-license**| Use this option to download and install LZO compression, subject to the General Public License.
**-v (or --verbose)**|Prints verbose info and warning messages to the console during Setup.
**-g (or --debug)**|Prints debug info to the console during Setup.

**More Information** 
JDK Requirements 
Configuring Ambari for Non-Root 
Configuring LZO Compression 
Oracle Java License Terms





 


























          
           
 
           










