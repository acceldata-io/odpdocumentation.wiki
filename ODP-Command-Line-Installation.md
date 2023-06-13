# 1. Preparing to Manually Install ODP 

This chapter describes how to prepare to install Open source Data Platform (ODP) manually. You must complete the following tasks before you deploy Hadoop cluster using ODP: 

1. Meeting Minimum System Requirements [1] 
2. Configuring Remote Repositories [16] 
3. Deciding on a Deployment Type [17] 
4. Collect Information [17] 
5. Prepare the Environment [17] 
6. Download Companion Files [20] 
7. Define Environment Parameters [20] 
8. [Optional] Create System Users and Groups 
9. Determining ODP Memory Configuration Settings [27] 
10.Allocating Adequate Log Space for ODP [33] 

**Important**

See the ODP Release Notes for the ODP 2.6.0.0 repo information.

## 1.1. Meeting Minimum System Requirements

To run Open Source Data Platform, your system must meet minimum requirements.

### 1.1.1. Hardware Recommendations

Although there is no single hardware requirement for installing ODP, there are some basic guidelines. A complete installation of ODP 2.6.0 consumes about 6.5 GB of disk space. For more information about ODP hardware recommendations, see the _ODP Cluster Planning Guide_.

### 1.1.2. Operating System Requirements

Refer to the Acceldata Support Matrix for information regarding supported operating systems.

### 1.1.3. Software Requirements 

You must install the following software on each of your hosts: 

* ```apt-get``` (for Ubuntu and Debian) 
* ```chkconfig``` (Ubuntu and Debian)
* ```curl``` 
* ```php_curl``` (for SLES) 
* ```reposync``` (might not be installed by default on all SLES hosts) 
* ```rpm``` (for RHEL, CentOS, or SLES) 
* ```scp``` 
* ```tar``` 
* ```unzip``` 
* ```wget``` 
* ```yum``` (for RHEL or CentOS) 
* ```zypper``` (for SLES) 

In addition, if you are creating local mirror repositories as part of the installation process and you are using RHEL, CentOS, or SLES, you need the following utilities on the mirror repo server:

* ```createrepo``` 
* ```reposync``` 
* ```yum-utils```

See Deploying ODP in Production Data Centers with Firewalls. 

### 1.1.4. JDK Requirements 

Your system must have the correct Java Development Kit (JDK) installed on all cluster nodes. 

Refer to the Support Matrix for information regarding supported JDKs. 

**Important** 

Before enabling Kerberos in the cluster, you must deploy the Java Cryptography Extension (JCE) security policy files on all hosts in the cluster. See Installing the JCE for more information. 

The following sections describe how to install and configure the JDK.

#### 1.1.4.1. Manually Installing Oracle JDK 1.7 or 1.8

Use the following instructions to manually install JDK 1.7 or JDK 1.8: 

1. If you do not have a ```/usr/java``` directory, create one:
 
```mkdir /usr/java``` 

2. Download the Oracle 64-bit JDK (```jdk-7u67-linux-x64.tar.gz``` or ```jdk-8u51- linux-x64.tar.gz```) from the Oracle download site.

3. Open a web browser and navigate to [https://www.oracle.com/java/technologies/javase/javase7-archive-downloads.html](https://www.oracle.com/java/technologies/javase/javase7-archive-downloads.html) or [http://www.oracle.com/ technetwork/java/javase/downloads/jdk8-downloads-2133151.html](http://www.oracle.com/ technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

4. Copy the downloaded ```jdk.tar.gz``` file to the ```/usr/java``` directory.

5. Navigate to the ```/usr/java``` directory and extract the ```jdk.tar.gz``` file: 
   ```cd /usr/java && tar zxvf jdk-7u67-linux-x64.tar.gz``` 
    or 
   ```cd /usr/java tar zxvf jdk-8u51-linux-x64.tar.gz```

The JDK files are extracted into a ```/usr/java/jdk1.7.0_67``` directory or a ```/usr/ java/jdk1.8.0_51``` directory.

6. Create a symbolic link (symlink) to the JDK: 
   ```ln -s /usr/java/jdk1.7.0_67 /usr/java/default``` 
    or 
   ```ln -s /usr/java/jdk1.8.0_51 /usr/java/default```

7. Set the ```JAVA_HOME``` and ```PATH``` environment variables: 
```
   export JAVA_HOME=/usr/java/default 
   export PATH=$JAVA_HOME/bin:$PATH 
```

8. Verify that Java is installed in your environment: 

```java -version```
 
You should see output similar to the following: 

```
java version "1.7.0_67" 
Java(TM) SE Runtime Environment (build 1.7.0_67-b01) 
Java HotSpot(TM) 64-Bit Server VM (build 24.67-b01, mixed mode)
```
#### 1.1.4.2. Manually Installing OpenJDK 1.7 

OpenJDK7 on ODP 2.6.0 does not work if you are using SLES as your OS. Use the following instructions to manually install OpenJDK 1.7 on a Linux OS other than SLES: 

1. Check your currently installed version from a terminal window: 

```java -version```

2. If the JDK version is earlier than 7, uninstall it, as in the following example using Centos:

``` rpm -qa | grep java ```
```yum remove {java-1.*}```

3. If you followed Step 2, verify that Java is uninstalled: 

```which java```

4. (Optional) Download OpenJDK 1.7 RPMs from the appropriate command line: RedHat, CentOS, or Oracle Linux: 

```yum install java-1.7.0-openjdk java-1.7.0-openjdk-devel ```

Ubuntu or Debian: 

```apt-get install openjdk-7-jdk```
 
5. (Optional) Create symbolic links (symlinks) to the JDK: 

```mkdir /usr/java```
 
```ln -s /usr/odp/current/jvm/java-1.7.0-openjdk-1.7.0.51.x86_64 / usr/java/default ```

```ln -s /usr/java/default/bin/java /usr/bin/java```
 
6. (Optional) Set your environment to define JAVA_HOME to put the Java Virtual Machine and the Java compiler on your path:
``` 
export JAVA_HOME=/usr/java/default 
export PATH=$JAVA_HOME/bin:$PATH 
```

7. (Optional) Verify that Java is installed in your environment by running the following command from the command-line console: 

```java -version```
 
You should see output similar to the following: 
```
openjdk version "1.7.0" 
OpenJDK Runtime Environment (build 1.7.0) 
OpenJDK Client VM (build 20.6-b01, mixed mode)
```
#### 1.1.4.3. Manually Installing the JCE 

Unless you are using OpenJDK with unlimited-strength JCE, you must manually install the Java Cryptography Extension (JCE) security policy files on all hosts in the cluster: 

1. Obtain the JCE policy file appropriate for the JDK version in your cluster: 

* Oracle JDK 1.8 

[https://www.oracle.com/java/technologies/javase-jce8-downloads.html](https://www.oracle.com/java/technologies/javase-jce8-downloads.html) 

• Oracle JDK 1.7 

[https://www.oracle.com/java/technologies/javase-jce8-downloads.html](https://www.oracle.com/java/technologies/javase-jce8-downloads.html)

2. Save the policy file archive in a temporary location. 

3. On each host in the cluster, add the unlimited security policy JCE jars to ```$JAVA_HOME/ jre/lib/security/```.

For example, run the following command to extract the policy jars into the JDK installed on your host: 

```unzip -o -j -q jce_policy-8.zip -d ```<br/>
```/usr/jdk64/jdk1.8.0_60/jre/lib/security/```

### 1.1.5. Metastore Database Requirements
