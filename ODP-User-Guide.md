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

**About This Task **

Druid and Superset require a relational data store to store metadata. To use MySQL for this, install MySQL and create a database for the Druid metastore. 
**Steps **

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

**About This Task **

It is critical that you configure Postgres to allow remote connections before you deploy a cluster. If you do not perform these steps in advance of installing your cluster, the installation fails. 

**Steps **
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














          
           
 
           










