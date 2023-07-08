**Cluster Maintenance**

You can decommission slave nodes, manually add slave nodes to a cluster, and use DistCp to copy files between clusters.

<a name="_page3_x56.69_y159.53"></a>**Decommissioning slave nodes**

Hadoop provides the decommission feature to retire a set of existing slave nodes (DataNodes, NodeManagers, or HBase RegionServers) in order to prevent data loss.

Slaves nodes are frequently decommissioned for maintenance. As a Hadoop administrator, you will decommission the slave nodes periodically in order to either reduce the cluster size or to gracefully remove dying nodes.

<a name="_page3_x56.69_y247.01"></a>**Prerequisites to decommission slave nodes**

Make sure the appropriate properties are defined in the hdfs-site.xml file and yarn-site.xml files.

- Ensure that the following property is defined in your hdfs-site.xml file.

<property> ![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.003.png)

` `<name>dfs.hosts.exclude</name> 

` `<value><HADOOP\_CONF\_DIR>/dfs.exclude</value>  <final>true</final> 

` `</property> 

where <HADOOP\_CONF\_DIR> is the directory for storing the Hadoop configuration files. For example, /etc/ hadoop/conf.

- Ensure that the following property is defined in your yarn-site.xml file.

<property> ![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.003.png)

` `<name>yarn.resourcemanager.nodes.exclude-path</name>  <value><HADOOP\_CONF\_DIR>/yarn.exclude</value>

` `<final>true</final> 

</property>

where <HADOOP\_CONF\_DIR> is the directory for storing the Hadoop configuration files. For example, /etc/ hadoop/conf.

<a name="_page3_x56.69_y525.41"></a>**Decommission DataNodes or NodeManagers**

Nodes normally run both a DataNode and a NodeManager, and both are typically commissioned or decommissioned together.

With the replication level set to three, HDFS is resilient to individual DataNodes failures. However, there is a high chance of data loss when you terminate DataNodes without decommissioning them first. Nodes must be decommissioned on a schedule that permits replication of blocks being decommissioned.

On the other hand, if a NodeManager is shut down, the ResourceManager will reschedule the tasks on other

nodes in the cluster. However, decommissioning a NodeManager may be required in situations where you want a NodeManager to stop to accepting new tasks, or when the tasks take time to execute but you still want to be agile in your cluster management.

<a name="_page3_x56.69_y673.81"></a>**Decommission DataNodes**

Edit the configuration files and execute commands on the NameNode host machine.

**4![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Cluster Maintenance![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

**About this task**

Use the following instructions to decommission DataNodes in your cluster:

**Procedure**

1. On the NameNode host machine, edit the <HADOOP\_CONF\_DIR>/dfs.exclude file and add the list of DataNodes hostnames (separated by a newline character).

where <HADOOP\_CONF\_DIR> is the directory for storing the Hadoop configuration files. For example, /etc/ hadoop/conf.

2. Update the NameNode with the new set of excluded DataNodes. On the NameNode host machine, execute the following command:

su <HDFS\_USER> ![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.005.png)

hdfs dfsadmin -refreshNodes

where <HDFS\_USER> is the user owning the HDFS services. For example, hdfs.

3. Open the NameNode web UI (http://<NameNode\_FQDN>:50070) and navigate to the DataNodes page. Check to see whether the state has changed to Decommission In Progress for the DataNodes being decommissioned.
3. When all the DataNodes report their state as Decommissioned (on the DataNodes page, or on the Decommissioned Nodes page at http://<NameNode\_FQDN>:8088/cluster/ nodes/decommissioned), all of the blocks have been replicated. You can then shut down the decommissioned nodes.
3. If your cluster utilizes a dfs.include file, remove the decommissioned nodes from the <HADOOP\_CONF\_DIR>/ dfs.include file on the NameNode host machine, then execute the following command:

su <HDFS\_USER> ![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.006.png)

hdfs dfsadmin -refreshNodes

**Note:![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.007.png)**

If no dfs.include file is specified, all DataNodes are considered to be included in the cluster (unless excluded in the dfs.exclude file). The dfs.hosts and dfs.hosts.exclude properties in hdfs-site.xml are used to specify the dfs.include and dfs.exclude files.

<a name="_page4_x56.69_y453.01"></a>**Decommission NodeManagers**

Edit the configuration files on the ResourceManager host machine and add the details of the new set of NodeManagers.

**About this task**

Use the following instructions to decommission NodeManagers in your cluster:

**Procedure**

1. On the ResourceManager host machine, edit the <HADOOP\_CONF\_DIR>/yarn.exclude file and add the list of NodeManager hostnames (separated by a newline character).

where <HADOOP\_CONF\_DIR> is the directory for storing the Hadoop configuration files. For example, /etc/ hadoop/conf.

2. If your cluster utilizes a yarn.include file, remove the decommissioned nodes from the <HADOOP\_CONF\_DIR>/ yarn.include file on the ResourceManager host machine.

**Note:![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.007.png)**

If no yarn.include file is specified, all NodeManagers are considered to be included in the cluster

(unless excluded in the yarn.exclude file). The yarn.resourcemanager.nodes.include-path and yarn.resourcemanager.nodes.exclude-path properties in yarn-site.xml are used to specify the yarn.include and yarn.exclude files.

**5![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Cluster Maintenance![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

3. Update the ResourceManager with the new set of NodeManagers. On the ResourceManager host machine, execute the following command:

su <YARN\_USER>![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.005.png)

yarn rmadmin -refreshNodes

where <YARN\_USER> is the user who owns the YARN services, for example, yarn. <a name="_page5_x56.69_y146.81"></a>**Decommission HBase RegionServers**

Run the decommission commands on the RegionServer.

**About this task**

Use the following instruction to decommission HBase RegionServers in your cluster.

At the RegionServer that you want to decommission, run the following command:

su <HBASE\_USER> /usr/hdp/current/hbase-client/bin/hbase-daemon.sh stop![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.008.png)

where <HBASE\_USER> is the user who owns the HBase Services. For example, hbase. RegionServer closes all the regions, then shuts down.

<a name="_page5_x56.69_y331.73"></a>**Manually add slave nodes to an HDP cluster**

You can add slave nodes as well as the HBase RegionServer. In this section:

- Slave node prerequisites
- Add slave nodes
- Add HBase RegionServer

<a name="_page5_x56.69_y440.21"></a>**Prerequisites to manually add slave nodes**

Make sure the ports are available, the database is deployed, and the correct JDK version is installed on all the nodes in the cluster.

Ensure that the new slave nodes meet the following prerequisites:

- The following operating systems are supported:
  - 64-bit Red Hat Enterprise Linux (RHEL) 5 or 6
  - 64-bit CentOS 5 or 6
  - 64-bit SUSE Linux Enterprise Server (SLES) 11, SP1
- At each of your hosts:
  - yum (RHEL)
  - zypper (SLES)
  - rpm
  - scp
  - curl
  - wget
  - unzip
  - tar
  - pdsh
- Ensure that all of the ports are available.

**6![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Cluster Maintenance![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

- To install Hive metastore or to use an external database for Oozie metastore, ensure that you deploy either a MySQL or an Oracle database in your cluster. For instructions, see "Meet Minimum System Requirements" in the Installing HDP Manually guide.
- Your system must have the correct JDK installed on all of the nodes in the cluster. For more information, see "Meet Minimum System Requirements" in the Installing HDP Manually guide.

<a name="_page6_x56.69_y127.11"></a>**Add slave nodes**

Configure the remote repository, install HDFS, compression libraries, and copy the Hadoop configurations to the new slave nodes.

**About this task**

Use the following instructions to manually add a slave node:

**Procedure**

1. On each new slave node, configure the remote repository.
1. On each new slave node, install HDFS.
1. On each new slave node, install compression libraries.
1. On each new slave node, create the DataNode and YARN NodeManager local directories.
1. Copy the Hadoop configurations to the new slave nodes and set appropriate permissions.
- Option I: Copy Hadoop config files from an existing slave node.
  - On an existing slave node, make a copy of the current configurations:

tar zcvf hadoop\_conf.tgz /etc/hadoop/conf ![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.009.png)

- Copy this file to each of the new nodes:

rm -rf /etc/hadoop/conf![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.010.png)

cd /

tar zxvf $location\_of\_copied\_conf\_tar\_file/hadoop\_conf.tgz chmod -R 755 /etc/hadoop/conf a

6. On each of the new slave nodes, start the NodeManager:

su -l yarn -c "/usr/hdp/current/hadoop-yarn-nodemanager/sbin/yarn- daemon.sh start nodemanager"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.011.png)

7. Optional - If you use a HDFS or YARN/ResourceManager .include file in your cluster, add the new slave nodes to the .include file, then run the applicable refreshNodes command.
- To add new DataNodes to the dfs.include file:
  - On the NameNode host machine, edit the /etc/hadoop/conf/dfs.include file and add the list of the new slave node host names (separated by newline character).

**Note:![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.007.png)**

If no dfs.include file is specified, all DataNodes are considered to be included in the cluster (unless excluded in the dfs.exclude file). The dfs.hosts and dfs.hosts.exlude properties in hdfs-site.xml are used to specify the dfs.include and dfs.exclude files.

- On the NameNode host machine, execute the following command:

su -l hdfs -c "hdfs dfsadmin -refreshNodes"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.012.png)

- To add new NodeManagers to the yarn.include file:
  - On the ResourceManager host machine, edit the /etc/hadoop/conf/yarn.include  file and add the list of the slave node host names (separated by newline character).

**7![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Cluster Maintenance![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

**Note:![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.007.png)**

If no yarn.include file is specified, all NodeManagers are considered to be included in the cluster (unless excluded in the yarn.exclude file). The yarn.resourcemanager.nodes.include-path and yarn.resourcemanager.nodes.exclude-path properties in yarn-site.xml are used to specify the yarn.include and yarn.exclude files.

- On the ResourceManager host machine, execute the following command: su -l yarn -c "yarn rmadmin -refreshNodes"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.013.png)

<a name="_page7_x56.69_y173.71"></a>**Add HBase RegionServer**

Install HBase, ZooKeeper, add the HDP repository, and copy the HBase configurations to the new slave nodes.

**About this task**

Use the following instructions to manually add HBase RegionServer hosts:

**Procedure**

1. On each of the new slave nodes, install HBase and ZooKeeper.
- For RHEL/CentOS/Oracle Linux:

yum install zookeeper hbase ![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.014.png)

- For SLES:

zypper install zookeeper hbase ![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.015.png)

2. On each of the new slave nodes, add the HDP repository to yum:
- RHEL/CentOS/Oracle Linux 6.x:

wget -nv http://public-repo-1.hortonworks.com/HDP/centos6/2.x/ updates/2.3.0.0/hdp.repo -O /etc/yum.repos.d/hdp.repo ![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.016.png)

- RHEL/CentOS/Oracle Linux 7.x:

wget -nv http://public-repo-1.hortonworks.com/HDP/centos7/2.x/ updates/2.3.0.0/hdp.repo -O /etc/yum.repos.d/hdp.repo ![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.017.png)

- SLES SP3/SP4:

wget -nv http://public-repo-1.hortonworks.com/HDP/suse11sp3/2.x/ updates/2.3.0.0/hdp.repo -O /etc/zypp/repos.d/hdp.repo ![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.018.png)

3. Copy the HBase configurations to the new slave nodes and set appropriate permissions.
- Option I: Copy HBase config files from an existing slave node.
  - On any existing slave node, make a copy of the current configurations:

tar zcvf hbase\_conf.tgz /etc/hbase/conf ![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.019.png)

tar zcvf zookeeper\_conf.tgz /etc/zookeeper/conf 

- Copy these files to each of the new nodes:

rm -rf /etc/hbase/conf![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.020.png)

mkdir -p /etc/hbase/conf

cd /

tar zxvf $location\_of\_copied\_conf\_tar\_file/hbase\_conf.tgz

**8![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Cluster Maintenance![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

chmod -R 755 /etc/hbase/conf![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.021.png)

rm -rf /etc/zookeeper/conf![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.022.png)

mkdir -p /etc/zookeeper/conf

cd /

tar zxvf $location\_of\_copied\_conf\_tar\_file/zookeeper\_conf.tgz chmod -R 755 /etc/zookeeper/conf

- Option II: Manually add Hadoop configuration files.
4. On all of the new slave nodes, create the configuration directory, copy all of the configuration files, and set the permissions:

rm -r $HBASE\_CONF\_DIR ; mkdir -p $HBASE\_CONF\_DIR ;![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.023.png)

Copy all of the configuration files to $HBASE\_CONF\_DIR

chmod a+x $HBASE\_CONF\_DIR/;![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.024.png)

chown -R $HBASE\_USER:$HADOOP\_GROUP $HBASE\_CONF\_DIR/../ ; chmod -R 755 $HBASE\_CONF\_DIR/../

rm -r $ZOOKEEPER\_CONF\_DIR ; mkdir -p $ZOOKEEPER\_CONF\_DIR ;![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.023.png)

Copy all of the configuration files to $ZOOKEEPER\_CONF\_DIR

chmod a+x $ZOOKEEPER\_CONF\_DIR/;![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.024.png)

chown -R $ZOOKEEPER\_USER:$HADOOP\_GROUP $ZOOKEEPER\_CONF\_DIR/../ ; chmod -R 755 $ZOOKEEPER\_CONF\_DIR/../

where:

- $HBASE\_CONF\_DIR is the directory to store the HBase configuration files. For example, /etc/hbase/conf.
- $HBASE\_USER is the user owning the HBase services. For example, hbase.
- $HADOOP\_GROUP is a common group shared by services. For example, hadoop.
- $ZOOKEEPER\_CONF\_DIR is the directory to store the ZooKeeper configuration files. For example, /etc/ zookeeper/conf
- $ZOOKEEPER\_USER is the user owning the ZooKeeper services. For example, zookeeper.
5. Start HBase RegionServer node:

<login as $HBASE\_USER>![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.025.png)

/usr/lib/hbase/bin/hbase-daemon.sh --config $HBASE\_CONF\_DIR start  regionserver

6. On the HBase Master host machine, edit the /usr/lib/hbase/conf file and add the list of slave nodes' hostnames. The hostnames must be separated by a newline character.

<a name="_page8_x56.69_y618.33"></a>**Using DistCp to Copy Files**

Hadoop DistCp (distributed copy) can be used to copy data between Hadoop clusters (and also within a Hadoop cluster).

DistCp uses MapReduce to implement its distribution, error handling, and reporting. It expands a list of files and directories into map tasks, each of which copies a partition of the files specified in the source list.

**9![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Cluster Maintenance![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

<a name="_page9_x56.69_y53.61"></a>**Using DistCp**

Use DistCp to copy files between various clusters.

The most common use of DistCp is an inter-cluster copy:

hadoop distcp hdfs://nn1:8020/source hdfs://nn2:8020/destination ![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.026.png)

Where hdfs://nn1:8020/source is the data source, and hdfs://nn2:8020/ destination is the destination. This will expand the name space under /source on NameNode "nn1" into a temporary file, partition its contents among a set of map tasks, and start copying from "nn1" to "nn2". Note that DistCp requires absolute paths.

You can also specify multiple source directories:

hadoop distcp hdfs://nn1:8020/source/a hdfs://nn1:8020/source/b hdfs://  nn2:8020/destination![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.027.png)

Or specify multiple source directories from a file with the -f option:

hadoop distcp -f hdfs://nn1:8020/srclist hdfs://nn2:8020/destination ![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.028.png)Where srclist contains:

hdfs://nn1:8020/source/a hdfs://nn1:8020/source/b![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.029.png)

DistCp from HDP-1.3.x to HDP-2.x

When using DistCp to copy from a HDP-1.3.x cluster to a HDP-2.x cluster, the format is:

hadoop distcp hftp://<hdp 1.3.x namenode host>:50070/<folder path of source>  hdfs://<hdp 2.x namenode host>/<folder path of target>![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.027.png)

Here is an example of a DistCp copy from HDP 1.3.0 to HDP-2.0:

hadoop distcp hftp://namenodehdp130.test.com:50070/apps/hive/warehouse/db/  hdfs://namenodehdp20.test.com/data/raw/![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.030.png)

When copying from multiple sources, DistCp will abort the copy with an error message if two sources collide, but collisions at the destination are resolved based on the options specified. By default, files already existing at the destination are skipped (i.e. not replaced by the source file). A count of skipped files is reported at the end of each job, but it may be inaccurate if a copier failed for some subset of its files, but succeeded on a later attempt.

It is important that each NodeManager is able to communicate with both the source and destination file systems. For HDFS, both the source and destination must be running the same version of the protocol, or use a backwards- compatible protocol; see "Copying Between Versions".

After a copy, you should generate and cross-check a listing of the source and destination to verify that the copy was truly successful. Since DistCp employs both Map/Reduce and the FileSystem API, issues in or between any of these three could adversely and silently affect the copy. Some have had success running with -update enabled to perform a second pass, but users should be acquainted with its semantics before attempting this.

It is also worth noting that if another client is still writing to a source file, the copy will likely fail. Attempting to overwrite a file being written at the destination should also fail on HDFS. If a source file is (re)moved before it is copied, the copy will fail with a FileNotFound exception.

<a name="_page9_x56.69_y668.01"></a>**Command Line Options**

You can use command line operations to perform DistCp copying.

For a description of DistCp command line options, see DistCp Command Line Options.

**10![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Cluster Maintenance![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

**Related Information** Command Line Options

<a name="_page10_x56.69_y91.61"></a>**Update and Overwrite**

Use the -update option to copy files from a source when they do not exist at the target. Use the -overwrite function to overwrite the target files even if the content is the same.

The DistCp -update option is used to copy files from a source that does not exist at the target, or that has different contents. The DistCp -overwrite option overwrites target files even if they exist at the source, or if they have the same contents.

The -update and -overwrite options warrant further discussion, since their handling of source-paths varies from the defaults in a very subtle manner.

Consider a copy from /source/first/ and /source/second/ to /target/, where the source paths have the following contents:

hdfs://nn1:8020/source/first/1 hdfs://nn1:8020/source/first/2 hdfs://nn1:8020/source/second/10 hdfs://nn1:8020/source/second/20![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.031.png)

When DistCp is invoked without -update or -overwrite, the DistCp defaults would create directories first/ and second/, under /target. Thus:

distcp hdfs://nn1:8020/source/first hdfs://nn1:8020/source/second hdfs:// nn2:8020/target![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.029.png)

would yield the following contents in /target:

hdfs://nn2:8020/target/first/1 hdfs://nn2:8020/target/first/2 hdfs://nn2:8020/target/second/10 hdfs://nn2:8020/target/second/20![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.032.png)

When either -update or -overwrite is specified, the contents of the source directories are copied to the target, and not the source directories themselves. Thus:

distcp -update hdfs://nn1:8020/source/first hdfs://nn1:8020/source/second  hdfs://nn2:8020/target![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.033.png)

would yield the following contents in /target:

hdfs://nn2:8020/target/1 hdfs://nn2:8020/target/2 hdfs://nn2:8020/target/10 hdfs://nn2:8020/target/20![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.034.png)

By extension, if both source folders contained a file with the same name ("0", for example), then both sources would map an entry to /target/0 at the destination. Rather than permit this conflict, DistCp will abort.

Now, consider the following copy operation:

distcp hdfs://nn1:8020/source/first hdfs://nn1:8020/source/second hdfs:// nn2:8020/target![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.027.png)

With sources/sizes:

hdfs://nn1:8020/source/first/1 32 hdfs://nn1:8020/source/first/2 32![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.035.png)

**11![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Cluster Maintenance![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

hdfs://nn1:8020/source/second/10 64 hdfs://nn1:8020/source/second/20 32![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.036.png)

And destination/sizes:

hdfs://nn2:8020/target/1 32 hdfs://nn2:8020/target/10 32 hdfs://nn2:8020/target/20 64![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.037.png)

Will effect:

hdfs://nn2:8020/target/1 32 hdfs://nn2:8020/target/2 32 hdfs://nn2:8020/target/10 64 hdfs://nn2:8020/target/20 32![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.032.png)

1 is skipped because the file-length and contents match. 2 is copied because it does not exist at the target. 10 and 20 are overwritten because the contents don’t match the source.

If the -update option is used, 1 is overwritten as well.

**DistCp and Security Settings**

Security settings dictate whether DistCp should be run on the source cluster or the destination cluster.

<a name="_page11_x56.69_y287.01"></a>The general rule-of-thumb is that if one cluster is secure and the other is not secure, DistCp should be run from the secure cluster -- otherwise there may be security- related issues.

When copying data from a secure cluster to an non-secure cluster, the following configuration setting is required for the DistCp client:

<property>![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.038.png)

` `<name>ipc.client.fallback-to-simple-auth-allowed</name>  <value>true</value>

</property>

When copying data from a secure cluster to a secure cluster, the following configuration setting is required in the core-site.xml file:

<property>![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.039.png)

`    `<name>hadoop.security.auth\_to\_local</name>

`    `<value></value>

`    `<description>Maps kerberos principals to local user names</description> </property> 

<a name="_page11_x56.69_y548.81"></a>**Secure-to-Secure: Kerberos Principal Name**

Assign the same principle name to applicable NameNodes in the source and destination clusters.

distcp hdfs://hdp-2.0-secure hdfs://hdp-2.0-secure One issue here is that the SASL RPC client requires that the remote server’s Kerberos principal must match the server principal in its own configuration. Therefore, the same principal name must be assigned to the applicable NameNodes in the source and the destination cluster. For example, if the Kerberos principal name of the NameNode in the source cluster is nn/host1@realm, the Kerberos principal name of the NameNode in destination cluster must be nn/host2@realm, rather than nn2/host2@realm, for example.

<a name="_page11_x56.69_y655.21"></a>**Secure-to-Secure: ResourceManager mapping rules**

When copying between two HDP2 secure clusters, or from HDP1 secure to HDP2 secure, further ResourceManager (RM) configuration is required if the two clusters have different realms.

In order for DistCP to succeed, the same RM mapping rule must be used in both clusters.

**12![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Cluster Maintenance![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

For example, if secure Cluster 1 has the following RM mapping rule:

<property>![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.040.png)

`    `<name>hadoop.security.auth\_to\_local</name>

`    `<value>

`      `RULE:[2:$1@$0](rm@.\*SEC1.SUP1.COM)s/.\*/yarn/       DEFAULT

`    `</value>

</property>

And secure Cluster 2 has the following RM mapping rule:

<property>![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.041.png)

`    `<name>hadoop.security.auth\_to\_local</name>

`    `<value>

`      `RULE:[2:$1@$0](rm@.\*BA.YISEC3.COM)s/.\*/yarn/       DEFAULT

`    `</value>

</property>

The DistCp job from Cluster 1 to Cluster 2 will fail because Cluster 2 cannot resolve the RM principle of Cluster 1 correctly to the yarn user, because the RM mapping rule in Cluster 2 is different than the RM mapping rule in Cluster 1.

The solution is to use the same RM mapping rule in both Cluster 1 and Cluster 2:

<property>![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.042.png)

`    `<name>hadoop.security.auth\_to\_local</name>

`    `<value>

`      `RULE:[2:$1@$0](rm@.\*SEC1.SUP1.COM)s/.\*/yarn/       RULE:[2:$1@$0](rm@.\*BA.YISEC3.COM)s/.\*/yarn/       DEFAULT

`   `</value>

` `</property>

<a name="_page12_x56.69_y442.81"></a>**DistCp between HA clusters**

To copy data between HA clusters, use the dfs.internal.nameservices property in the hdfs-site.xml file to explicitly specify the name services belonging to the local cluster, while continuing to use the dfs.nameservices property to specify all of the name services in the local and remote clusters.

**About this task**

Use the following steps to copy data between HA clusters:

Modify the following properties in the hdfs-site.xml file for both cluster A and cluster B:

**Procedure**

1. Add both name services to dfs.nameservices = HAA, HAB
1. Add the dfs.internal.nameservices property:
- In cluster A: dfs.internal.nameservices = HAA
- In cluster B:

dfs.internal.nameservices = HAB

3. Add dfs.ha.namenodes.<nameservice> to both clusters:
- In cluster A

**13![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Cluster Maintenance![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

dfs.ha.namenodes.HAB = nn1,nn2

- In cluster B

dfs.ha.namenodes.HAA = nn1,nn2

4. Add the dfs.namenode.rpc-address.<cluster>.<nn> property:
- In Cluster A: dfs.namenode.rpc-address.HAB.nn1 = <NN1\_fqdn>:8020 dfs.namenode.rpc-address.HAB.nn2 = <NN2\_fqdn>:8020
- In Cluster B:

dfs.namenode.rpc-address.HAA.nn1 = <NN1\_fqdn>:8020 dfs.namenode.rpc-address.HAA.nn2 = <NN2\_fqdn>:8020

5. Add the following properties to enable distcp over WebHDFS and secure WebHDFS:
- In Cluster A:

dfs.namenode.http-address.HAB.nn1 = <NN1\_fqdn>:50070 dfs.namenode.http-address.HAB.nn2 = <NN2\_fqdn>:50070 dfs.namenode.https-address.HAB.nn1 = <NN1\_fqdn>:50470

dfs.namenode.https-address.HAB.nn2 = <NN2\_fqdn>:50470

- In Cluster B:

dfs.namenode.http-address.HAA.nn1 = <NN1\_fqdn>:50070 dfs.namenode.http-address.HAA.nn2 = <NN2\_fqdn>:50070

dfs.namenode.https-address.HAA.nn1 = <NN1\_fqdn>:50470 dfs.namenode.https-address.HAA.nn2 = <NN2\_fqdn>:50470

6. Add the dfs.client.failover.proxy.provider.<cluster> property:
- In cluster A:

dfs.client.failover.proxy.provider. HAB = org.apache.hadoop.hdfs.server.namenode.ha.ConfiguredFailoverProxyProvider

- In cluster B:

dfs.client.failover.proxy.provider. HAA = org.apache.hadoop.hdfs.server.namenode.ha.ConfiguredFailoverProxyProvider

7. Restart the HDFS service, then run the distcp command using the NameService. For example: hadoop distcp hdfs://HAA/tmp/testDistcp hdfs://HAB/tmp/

<a name="_page13_x56.69_y554.61"></a>**DistCp and HDP version**

The HDP version of the source and destination clusters can determine which type of file systems should be used to read the source cluster and write to the destination cluster.

For example, when copying data from a 1.x cluster to a 2.x cluster, it is impossible to use “hdfs” for both the source and the destination, because HDP 1.x and 2.x have different RPC versions, and the client cannot understand both

at the same time. In this case the WebHdfsFilesystem (webhdfs://) can be used in both the source and destination clusters, or the HftpFilesystem (hftp://) can be used to read data from the source cluster.

<a name="_page13_x56.69_y661.01"></a>**DistCp data copy matrix**

To copy data from different versions of HDP clusters using DistCp, you must configure and make changes to the settings of the source and destination clusters.

**14![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Cluster Maintenance![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

The following table provides a summary of configuration, settings and results when using DistCp to copy data between different versions of HDP clusters:



|**From**|**To**|**Source Configuration**|**Destination Configuration**|**DistCp Should be Result Run on...**||
| - | - | :- | :- | :- | :- |
|HDP 1.3|HDP 2.x|insecure + hdfs|insecure + webhdfs|HDP 1.3 (source)|success|
|HDP 1.3|HDP 2.x|secure + hdfs|secure + webhdfs|HDP 1.3 (source)|success|
|HDP 1.3|HDP 2.x|secure + hftp|secure + hdfs|HDP 2.x (destination)|success|
|HDP 1.3|HDP 2.1|secure + hftp|secure + swebhdfs|HDP 2.1 (destination)|success|
|HDP 1.3|HDP 2.x|secure + hdfs|insecure + webhdfs|HDP 1.3 (source)|Possible issues|
|HDP 2.x|HDP 2.x|secure + hdfs|insecure + hdfs|secure HDP 2.x (source)|success|
|HDP 2.x|HDP 2.x|secure + hdfs|secure + hdfs|either HDP 2.x (source or destination)|success|
|HDP 2.x|HDP 2.x|secure + hdfs|secure + webhdfs|HDP 2.x (source)|success|
|HDP 2.x|HDP 2.x|secure + hftp|secure + hdfs|HDP 2.x (destination)|success|
|HDP 3.0.x|HDP 2.6.5|secure + hdfs|secure + hdfs|HDP 3.0.x (Source)|success|
|HDP 3.0.x|HDP 2.6.5|secure + webhdfs|secure + webhdfs|HDP 3.0.x (Source)|success|

For the specified table:

- The term "secure" means that Kerberos security is set up.
- HDP 2.x means HDP 2.0 or later.

**Related Information**

Possible 1.3 to 2.x Copy Issues

<a name="_page14_x56.69_y472.91"></a>**Copying Data from HDP-2.x to HDP-1.x Clusters**

Copying Data from HDP-1.x to HDP-2.x Clusters is also supported, however, HDP-1.x is not aware of a new checksum introduced in HDP-2.x.

To copy data from HDP-2.x to HDP-1.x: Skip the checksum check during source 2.x --> 1.x. -or-

Ensure that the file to be copied is in CRC32 before distcp 2.x --> 1.x.

<a name="_page14_x56.69_y579.31"></a>**DistCp Architecture**

DistCp comprises of the DistCp driver, copy-listing generator, and InputFormats and MapReduce components.

**DistCp Driver**

The DistCp driver parses the arguments passed to the DistCp command on the command line.

The DistCp Driver components are responsible for:

- Parsing the arguments passed to the DistCp command on the command-line, via:
- OptionsParser
- DistCpOptionsSwitch

**15![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Cluster Maintenance![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

Assembling the command arguments into an appropriate DistCpOptions object, and initializing DistCp. These arguments include:

- Source-paths
- Target location
- Copy options (e.g. whether to update-copy, overwrite, which file attributes to preserve, etc.)

Orchestrating the copy operation by:

- Invoking the copy-listing generator to create the list of files to be copied.
- Setting up and launching the Hadoop MapReduce job to carry out the copy.
- Based on the options, either returning a handle to the Hadoop MapReduce job immediately, or waiting until completion.

The parser elements are executed only from the command-line (or if DistCp::run() is invoked). The DistCp class may also be used programmatically, by constructing the DistCpOptions object and initializing a DistCp object appropriately.

**Copy-listing Generator**

The copy-listing generator classes are responsible for creating the list of files/directories to be copied from source.

They examine the contents of the source paths (files/directories, including wildcards), and record all paths that need copying into a SequenceFile for consumption by the DistCp Hadoop Job. The main classes in this module include:

- CopyListing: The interface that should be implemented by any copy-listing generator implementation. Also provides the factory method by which the concrete CopyListing implementation is chosen.
- SimpleCopyListing: An implementation of CopyListing that accepts multiple source paths (files/directories), and recursively lists all of the individual files and directories under each for copy.
- GlobbedCopyListing: Another implementation of CopyListing that expands wildcards in the source paths.
- FileBasedCopyListing: An implementation of CopyListing that reads the source path list from a specified file.

Based on whether a source file list is specified in the DistCpOptions, the source listing is generated in one of the following ways:

- If there is no source file list, the GlobbedCopyListing is used. All wildcards are expanded, and all of the expansions are forwarded to the SimpleCopyListing, which in turn constructs the listing (via recursive descent of each path).
- If a source file list is specified, the FileBasedCopyListing is used. Source paths are read from the specified file, and then forwarded to the GlobbedCopyListing. The listing is then constructed as described above.

You can customize the method by which the copy-listing is constructed by providing a custom implementation of the CopyListing interface. The behaviour of DistCp differs here from the legacy DistCp, in how paths are considered for copy.

The legacy implementation only lists those paths that must definitely be copied on to the target. For example, if a file already exists at the target (and -overwrite is not specified), the file is not even considered in the MapReduce copy job. Determining this during setup (before the MapReduce Job) involves file size and checksum comparisons that are potentially time consuming.

DistCp postpones such checks until the MapReduce job, thus reducing setup time. Performance is enhanced further since these checks are parallelized across multiple maps.

**InputFormats and MapReduce Components**

The InputFormats and MapReduce components are responsible for the actual copying of files and directories from the source to the destination path.

The listing file created during copy-listing generation is consumed at this point, when the copy is carried out. The classes of interest here include:

- UniformSizeInputFormat: This implementation of org.apache.hadoop.mapreduce.InputFormat provides equivalence with Legacy DistCp in balancing load across maps. The aim of the UniformSizeInputFormat is to make each map copy roughly the same number of bytes. Therefore, the listing file is split into groups of paths,

**16![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Cluster Maintenance![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

such that the sum of file sizes in each InputSplit is nearly equal to every other map. The splitting is not always perfect, but its trivial implementation keeps the setup time low.

- DynamicInputFormat and DynamicRecordReader: The DynamicInputFormat implements org.apache.hadoop.mapreduce.InputFormat, and is new to DistCp. The listing file is split into several “chunk files”, the exact number of chunk files being a multiple of the number of maps requested for in the Hadoop Job. Each map task is “assigned” one of the chunk files (by renaming the chunk to the task’s id), before the Job is launched. Paths are read from each chunk using the DynamicRecordReader, and processed in the CopyMapper. After all of the paths in a chunk are processed, the current chunk is deleted and a new chunk is acquired. The process continues until no more chunks are available. This “dynamic” approach allows faster map tasks to consume more paths than slower ones, thus speeding up the DistCp job overall.
- CopyMapper: This class implements the physical file copy. The input paths are checked against the input options (specified in the job configuration), to determine whether a file needs to be copied. A file will be copied only if at least one of the following is true:
  - A file with the same name does not exist at target.
  - A file with the same name exists at target, but has a different file size.
  - A file with the same name exists at target, but has a different checksum, and -skipcrccheck is not mentioned.
  - A file with the same name exists at target, but -overwrite is specified.
  - A file with the same name exists at target, but differs in block-size (and block-size needs to be preserved).
- CopyCommitter: This class is responsible for the commit phase of the DistCp job, including:
  - Preservation of directory permissions (if specified in the options)
  - Clean up of temporary files, work directories, etc.

<a name="_page16_x56.69_y350.61"></a>**DistCp Frequently Asked Questions**

There are differences between DistCp latest version and the legacy DistCp versions.

- Why does -update not create the parent source directory under a pre-existing target directory? The behavior of - update and -overwrite is described in detail in the Using DistCp section of this document. In short, if either option is used with a pre-existing destination directory, the contents of each source directory are copied over, rather than the source directory itself. This behavior is consistent with the legacy DistCp implementation.
- How does the new DistCp (version 2) differ in semantics from the legacy DistCp?
  - Files that are skipped during copy previously also had their file-attributes (permissions, owner/group info, etc.) unchanged, when copied with Legacy DistCp. These are now updated, even if the file copy is skipped.
  - In Legacy DistCp, empty root directories among the source path inputs were not created at the target. These are now created.
- Why does the new DistCp (version 2) use more maps than legacy DistCp? Legacy DistCp works by figuring out what files need to be actually copied to target before the copy job is launched, and then launching as many maps as required for copy. So if a majority of the files need to be skipped (because they already exist, for example), fewer maps will be needed. As a consequence, the time spent in setup (i.e. before the MapReduce job) is higher. The new DistCp calculates only the contents of the source paths. It does not try to filter out what files can be skipped. That decision is put off until the MapReduce job runs. This is much faster (vis-a-vis execution-time), but the number of maps launched will be as specified in the -m option, or 20 (the default) if unspecified.
- Why does DistCp not run faster when more maps are specified? At present, the smallest unit of work for DistCp is a file. i.e., a file is processed by only one map. Increasing the number of maps to a value exceeding the number of files would yield no performance benefit. The number of maps launched would equal the number of files.
- Why does DistCp run out of memory? If the number of individual files/directories being copied from the source path(s) is extremely large (e.g. 1,000,000 paths), DistCp might run out of memory while determining the list of paths for copy. This is not unique to the new DistCp implementation. To get around this, consider changing the - Xmx JVM heap- size parameters, as follows:

bash$ export HADOOP\_CLIENT\_OPTS="-Xms64m -Xmx1024m"  bash$ hadoop distcp /source /target![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.043.png)

**17![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Cluster Maintenance![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

<a name="_page17_x56.69_y53.61"></a>**DistCp additional considerations**

DistCp also provides a strategy to “dynamically” size maps, allowing faster DataNodes to copy more bytes than slower nodes.

Map Sizing

By default, DistCp makes an attempt to size each map comparably so that each copies roughly the same number of bytes. Note that files are the finest level of granularity, so increasing the number of simultaneous copiers (i.e. maps) may not always increase the number of simultaneous copies nor the overall throughput.

Using the dynamic strategy (explained in the Architecture), rather than assigning a fixed set of source files to each map task, files are instead split into several sets. The number of sets exceeds the number of maps, usually by a factor of 2-3. Each map picks up and c opies all files listed in a chunk. When a chunk is exhausted, a new chunk is acquired and processed, until no more chunks remain.

By not assigning a source path to a fixed map, faster map tasks (i.e. DataNodes) are able to consume more chunks -- and thus copy more data -- than slower nodes. While this distribution is not uniform, it is fair with regard to each mapper’s capacity.

The dynamic strategy is implemented by the DynamicInputFormat. It provides superior performance under most conditions.

Tuning the number of maps to the size of the source and destination clusters, the size of the copy, and the available bandwidth is recommended for long-running and regularly run jobs.

Copying Between Versions of HDFS

For copying between two different versions of Hadoop, you will usually use HftpFileSystem. This is a read-only FileSystem, so DistCp must be run on the destination cluster (more specifically, on NodeManagers that can write to the destination cluster). Each source is specified as hftp://<dfs.http.address>/<path> (the default dfs.http.address is <namenode>:50070 ).

MapReduce and Other Side-Effects

As mentioned previously, should a map fail to copy one of its inputs, there will be several side-effects.

- Unless -overwrite is specified, files successfully copied by a previous map will be marked as “skipped” on a re- execution.
- If a map fails mapreduce.map.maxattempts times, the remaining map tasks will be killed (unless -i is set).
- If mapreduce.map.speculative is set final and true, the result of the copy is undefined.

SSL Configurations for HSFTP Sources

To use an HSFTP source (i.e. using the HSFTP protocol), a SSL configuration file needs to be specified (via the - mapredSslConf option). This must specify 3 parameters:

- ssl.client.truststore.location: The local file system location of the trust-store file, containing the certificate for the NameNode.
- ssl.client.truststore.type: (Optional) The format of the trust-store file.
- ssl.client.truststore.password: (Optional) Password for the trust-store file.

The following is an example of the contents of a SSL Configuration file:

<configuration>![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.044.png)

` `<property>

`    `<name>ssl.client.truststore.location</name>

`    `<value>/work/keystore.jks</value>

`    `<description>Truststore to be used by clients like distcp. Must be  specified.</description>

` `</property>

` `<property>

`    `<name>ssl.client.truststore.password</name>     <value>changeme</value>

**18![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Ports and Services Reference![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

`    `<description>Optional. Default value is "".</description>  </property>![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.045.png)

` `<property>

`    `<name>ssl.client.truststore.type</name>

`    `<value>jks</value>

`    `<description>Optional. Default value is "jks".</description>  </property>

</configuration>

The SSL configuration file must be in the classpath of the DistCp program.

<a name="_page18_x56.69_y194.96"></a>**Ports and Services Reference**

Configure ports of various HDP services and control HDP services manually. <a name="_page18_x56.69_y272.93"></a>**Configuring ports**

Make sure the appropriate ports are open before you install HDP.

Tables in this section specify which ports must be opened for an ecosystem component or service to communicate with other components and services.

<a name="_page18_x56.69_y348.41"></a>**Accumulo service ports**

Note the default ports used by the various Accumulo services.

The following table lists the default ports used by the various Accumulo services. (Note: None of these services are used in a standard HDP installation.)

**Table 1: Accumulo Service Ports**



|**Service**|**Servers**|**Default Ports Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | :- | - |
|Master|Master nodes (Active master and any standby)|9999|N/A|The Master thrift server|Yes (client API needs)|master.port.client in accumulo-site.xml|
|TabletServer|Slave nodes|9997|N/A|The TabletServer thrift server|Yes (client API needs)|tserver.port.client in accumulo-site.xml|
|Garbage Collector|GC nodes (Active GC and any standby)|50091|N/A|The GarbageCollector thrift server|No|gc.port.client in accumulo-site.xml|
|Monitor|Monitor nodes (Active Monitor and any standby)|50095|HTTP(S)|Metrics/Monitoring of an Accumulo instance|Yes|monitor.port.client in accumulo-site.xml|
|Monitor log aggregation|Monitor nodes (Active Monitor and any standby)|4560|N/A|<p>Log4j socket</p><p>which accepts logs forwarded from other Accumulo services</p>|No|monitor.port.log4j in accumulo-site.xml|
|Tracer|Tracer nodes|12234|N/A|The Tracer thrift server|Yes (if enabled)|trace.port.client in accumulo-site.xml|

**19![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Ports and Services Reference![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)



|**Service**|**Servers**|**Default Ports Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | :- | - |
|Thrift Proxy (optional)|Proxy nodes|42424|N/A|The Thrift Proxy server|Yes (if enabled)|port in proxy.properties|
|TabletServer Replication Service|Slave nodes|10002|N/A|TabletServer Thrift service supporting multi-instance Accumulo replication|No|<p>replication.receipt.service.port in accumulo- site.xml</p><p>**Note:**  Hive and Accumulo installed on the same host might result in a potential port conflict because hive.server2.webui.port in hive-site.xml also uses port 10002. To avoid this port conflict, consider installing Hive and Accumulo on different hosts of your cluster.![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.046.png)</p>|
|Master Replication Service|Master nodes (Active master and any standby)|10001|N/A|Master Thrift service supporting multi- instance Accumulo replication|No|master.replication.coordinator.port in accumulo-site.xml|

<a name="_page19_x56.69_y294.01"></a>**Atlas service ports**

Note the default ports use by Apache Atlas.

The following table lists the default ports used by Apache Atlas.

**Table 2: Atlas Service Ports**



|**Service**|**Servers**|**Default Ports Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | :- | - |
|Atlas Admin|Atlas Admin Nodes|21000|HTTP|Port for Atlas Admin web UI|Yes|atlas.server.http.port|
|Atlas|Atlas Admin Nodes|21443|HTTPS|Port for Atlas Admin web UI (with SSL)|Yes|atlas.server.https.port|

<a name="_page19_x56.69_y463.01"></a>**Druid service ports**

Note the default ports used by Druid. **Master Server**

- 1527 (Derby metadata storage; unnecessary if using other RDBMS)
- 2181 (ZooKeeper; omit if using a separate ZooKeeper cluster)
- 8081 (Coordinator)
- 8090 (Overlord)

**Data Server**

- 8083 (Historical)
- 8091, 8100–8199 (Druid Middle Manager; use a higher than port number, depending on high druid.worker.capacity)

**Query Server**

- 8082 (Broker)
- 8088 (Router, if used)

**20![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Ports and Services Reference![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

<a name="_page20_x56.69_y53.61"></a>**Flume service ports**

Note the default ports used by various Flume services.

The following table lists the default ports used by the various Flume services. (Note: Neither of these services are used in a standard HDP installation.)

**Table 3: Flume Service Ports**



|**Service**|**Servers**|**Default Ports Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | :- | - |
|Flume|Flume Agent|41414|TCP|Flume performance metrics in JSON format|Yes (client API needs)|master.port.client in accumulo-site.xml|
|Flume|HDFS Sink|8020|TCP|Communication from Flume into the Hadoop cluster's NameNode|Yes (client API needs)|tserver.port.client in accumulo-site.xml|
|Flume|HDFS Sink|9000|TCP|Communication from Flume into the Hadoop cluster's NameNode|No|gc.port.client in accumulo-site.xml|
|Flume|HDFS Sink|50010|TCP|Communication from Flume into the Hadoop cluster's HDFS DataNode|No||
|Flume|HDFS Sink|50020|TCP|Communication from Flume into the Hadoop cluster's HDFS DataNode|No||
|Flume|HDFS Sink|2181|TCP|Communication from Flume into the Hadoop cluster's ZooKeeper|No||
|Flume|HDFS Sink|16020|TCP|Communication from Flume into the Hadoop cluster's HBase Regionserver|No||
|Flume|All Other Sources and Sinks|Variable|Variable|Ports and protocols used by Flume sources and sinks|No|<p>Refer to the flume configuration file(s)</p><p>for ports actually in use. Ports in use are specificed using the port keyword in the Flume configuration file. By default Flume configuration files are located in /etc/flume/ conf on Linux and c:\hdp\flume-1.4.0.x.y.z</p><p>\conf on Windows</p>|

<a name="_page20_x56.69_y552.01"></a>**HBase service ports**

Note the default ports used by various HBase services.

The following table lists the default ports used by the various HBase services.

**Table 4: HBase Service Ports**



|**Service**|**Servers**|**Default Ports Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | :- | - |
|HMaster|Master Nodes (HBase Master Node and any back- up HBase Master node)|16000|TCP|The port used by HBase client to connect to the HBase Master.|Yes|hbase.master.port|

**21![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Ports and Services Reference![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)



|**Service**|**Servers**|**Default Ports Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | :- | - |
|HMaster Info Web UI|Master Nodes (HBase master Node and back up HBase Master node if any)|16010|HTTP|The port for the HBaseMaster web UI. Set to -1 if you do not want the info server to run.|Yes|hbase.master.info.port|
|RegionServer|All Slave Nodes|16020|TCP|<p>The port used by HBase client to connect</p><p>to the HBase RegionServer.</p>|Yes (Typically admins, dev/support teams)|hbase.regionserver.port|
|RegionServer|All Slave Nodes|16030|HTTP|<p>The port used by HBase client to connect</p><p>to the HBase RegionServer.</p>|Yes (Typically admins, dev/support teams)|hbase.regionserver.info.port|
|HBase REST Server (optional)|All REST Servers|8080|HTTP|<p>The port used</p><p>by HBase Rest Servers. REST servers are optional, and not installed by default</p>|Yes|hbase.rest.port|
|HBase REST Server Web UI (optional)|All REST Servers|8085|HTTP|The port used by HBase Rest Servers web UI. REST servers are optional, and not installed by default|Yes (Typically admins, dev/support teams)|hbase.rest.info.port|
|HBase Thrift Server (optional)|All Thrift Servers|9090|TCP|<p>The port used</p><p>by HBase Thrift Servers. Thrift servers are optional, and not installed by default</p>|Yes|N/A|
|HBase Thrift Server Web UI (optional)|All Thrift Servers|9095|TCP|<p>The port used</p><p>by HBase Thrift Servers web UI. Thrift servers are optional, and not installed by default</p>|Yes (Typically admins, dev/support teams)|hbase.thrift.info.port|

<a name="_page21_x56.69_y534.41"></a>**HDFS service ports**

Note the default ports used by various HDFS services.

The following table lists the default ports used by the various HDFS services. (Note: Neither of these services are used in a standard HDP installation.)

**22![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Ports and Services Reference![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

**Table 5: HDFS Service Ports**



|**Service**|**Servers**|**Default Ports Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | :- | - |
|NameNode WebUI|Master Nodes (NameNode and any back-up NameNodes)|50070|http|Web UI to look at current status of HDFS, explore file system|Yes (Typically admins, Dev/ Support teams, as well as extra- cluster users who require webhdfs/ hftp access, for example, to use distcp)|dfs.http.address|
|||50470|https|Secure http service||dfs.https.address|
|NameNode metadata service||8020/ 9000|IPC|File system metadata operations|Yes (All clients who directly need to interact with the HDFS)|Embedded in URI specified by fs.defaultFS|
|DataNode|All Slave Nodes|50075|http|DataNode WebUI to access the status, logs, etc, and file data operations when using webhdfs or hftp|Yes (Typically admins, Dev/ Support teams, as well as extra- cluster users who require webhdfs/ hftp access, for example, to use distcp)|dfs.datanode.http.address|
|||50475|https|Secure http service||dfs.datanode.https.address|
|||<p>50010</p><p>SASL based IPC (non- privilege port)</p>|IPC|Secure data transfer||dfs.datanode.address|
|||<p>1019</p><p>Privilege IPC port</p>|IPC|Secure data transfer||dfs.datanode.address|
|||50020|IPC|Metadata operations|No|dfs.datanode.ipc.address|
|||1022|https|Customer HTTP port for Secure DataNode deployment|Yes|dfs.datanode.http.address|
|Secondary NameNode|Secondary NameNode and any backup Secondanry NameNode|50090|http|Checkpoint for NameNode metadata|No|dfs.secondary.http.address|
|ZooKeeper Failover Controller (ZKFC)||8019|IPC|RPC port for Zookeeper Failover Controller|No|dfs.ha.zkfc.port|

**23![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Ports and Services Reference![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

<a name="_page23_x56.69_y53.61"></a>**Hive service ports**

Note the default ports used by various Hive services.

The following table lists the default ports used by the various Hive services. (Note: Neither of these services are used in a standard HDP installation.)

**Table 6: Hive Service Ports**



|**Service**|**Servers**|**Default Ports Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | - | - |
|Hive Server|<p>Hive Server machine (Usually</p><p>a utility machine)</p>|10000|tcp or http|Service for programatically (Thrift/ JDBC) connecting to Hive|<p>Yes</p><p>(Clients who need to connect to Hive either programatically or through UI SQL tools that use JDBC)</p>|ENV Variable HIVE\_PORT|
|Hive Web UI|<p>Hive Server machine (Usually</p><p>a utility machine)</p>|9999|http|Web UI to explore Hive schemas|Yes|hive.hwi.listen.port|
|Hive Metastore||9083|http||Yes (Clients that run Hive, Pig and potentially M/R jobs that use HCatalog)|hive.metastore.uris|

<a name="_page23_x56.69_y353.81"></a>**Hue service port**

Note the default port used by the Hue web listener.

The following table lists the default port used by the Hue web listener.



|**Service**|**Servers**|**Default Port Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | :- | :- |
|Hue|Node that is running Hue|8888|http|Port used by the Hue web listener to server web pages for Hue|Yes|http\_port property in the /etc/hue/ conf/hue.ini file|

<a name="_page23_x56.69_y489.81"></a>**Kafka service ports**

Note the default port used by Kafka.

The following table lists the default ports used by Kafka.

**Table 7: Kafka Service Ports**



|**Service**|**Servers**|**Default Port**|**Default Ambari Port**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | - | :- | - | - | :- | :- |
|Kafka|Kafka Server|9092|6667|TCP|The port for Kafka server.|||
<a name="_page23_x56.69_y632.61"></a>**Kerberos service ports**

Note the default port used by the designated Kerberos KDC.

The following table lists the default port used by the designated Kerberos KDC.

**24![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Ports and Services Reference![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

**Table 8: Kerberos Service Ports**



|**Service**|**Servers**|**Default Ports Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | :- | :- |
|KDC|Kerberos KDC server|88||Port used by the designated KDC|||
<a name="_page24_x56.69_y140.01"></a>**Knox service ports**

Note the default port used by Knox.

The following table lists the default port used by Knox.

**Table 9: Knox Service Ports**



|**Service**|**Servers**|**Default Ports Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | :- | :- |
|Knox|Knox server|8443||Port used by Knox|||
<a name="_page24_x56.69_y273.21"></a>**MapReduce service ports**

Note the default port used by the various MapReduce services.

The following table lists the default ports used by the various MapReduce services.

**Table 10: MapReduce Service Ports**



|**Service**|**Servers**|**Default Ports Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | :- | - |
|MapReduce||10020|http|MapReduce JobHistory server address||mapreduce.jobhistory.address|
|MapReduce||19888|http|MapReduce JobHistory webapp address||mapreduce.jobhistory.webapp.address|
|MapReduce||13562|http|MapReduce Shuffle Port||mapreduce.shuffle.port|
|MapReduce||19890|https|MapReduce JobHistory webapp HTTPS address||mapreduce.jobhistory.webapp.https.address|

<a name="_page24_x56.69_y571.41"></a>**MySQL service ports**

Note the default ports used by the various MySQL services.

The following table lists the default ports used by the various MySQL services.

**Table 11: MySQL Service Ports**



|**Service**|**Servers**|**Default Ports Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | :- | :- |
|MySQL|MySQL database server|3306|||||

**25![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Ports and Services Reference![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

<a name="_page25_x56.69_y53.61"></a>**Oozie service ports**

Note the default ports used by Oozie.

The following table lists the default ports used by Oozie.

**Table 12: Oozie Service Ports**



|**Service**|**Servers**|**Default Ports Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | :- | - |
|Oozie|Oozie Server|11000|TCP|The port Oozie server runs.|Yes|OOZIE\_HTTP\_PORT in oozie\_env.sh|
|Oozie|Oozie Server|11001|TCP|The admin port Oozie server runs.|No|OOZIE\_ADMIN\_PORT in oozie\_env.sh|
|Oozie|Oozie Server|11443|TCP|The port Oozie server runs when using HTTPS.|Yes|OOZIE\_HTTPS\_PORT in oozie\_env.sh|

<a name="_page25_x56.69_y287.21"></a>**Ranger service ports**

Note the default ports used by Ranger.

The following table lists the default ports used by Ranger.

**Table 13: Ranger Service Ports**



|**Service**|**Servers**|**Default Ports Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | :- | - |
|Ranger Admin|Ranger Admin Nodes|6080|HTTP|Port for Ranger Admin web UI.|Yes|ranger.service.http.port (in ranger-admin-site.xml)|
|Ranger Admin|Ranger Admin Nodes|6182|HTTPS|Port for Ranger Admin web UI (with SSL).|Yes|ranger.service.https.port (in ranger-admin- site.xml)|
|UNIX Auth Service|Ranger Usersync Node|5151|SSL/TCP|Port for UNIX Auth service.|No|ranger.usersync.port (in ranger-ugsync-site.xml)|
|Ranger KMS|Ranger KMS Nodes|9292|HTTP|Port for Ranger KMS.|No|ranger.service.http.port (in kms-site.xml)|
|Ranger KMS|Ranger KMS Nodes|9293|HTTPS|Port for Ranger KMS.|No|ranger.service.https.port(in kms-site.xml)|
|Solr used by Ranger|Solr|6083,6183|HTTP|Ports for auditing to Solr.|Yes|ranger-admin and all plug-ins|

<a name="_page25_x56.69_y589.81"></a>**Sqoop service ports**

Note the default ports used by Sqoop.

The following table lists the default ports used by Sqoop.

**26![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Ports and Services Reference![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

**Table 14: Sqoop Service Ports**



|**Service**|**Servers**|**Default Ports Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | - | - | - | :- | - |
|Sqoop|Metastore|16000|TCP|Connection between Sqoop and the metastore|No|sqoop.metastore.server.port|
|Sqoop|JDBC Listener|Varies, depends on target database. For example, if moving data from MySQL, TCP port 3306 must be open.|TCP|Outbound port from the Hadoop cluster to the database. Varies depending on Database|No||
<a name="_page26_x56.69_y233.41"></a>**Storm service ports**

Note the default ports used by Storm.

The following table lists the default ports used by Storm.

**Table 15: Storm Service Ports**



|**Service**|**Servers**|**Default Port**|**Default Ambari Port**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | - | :- | - |
|ZooKeeper Port||2181|||Port used by localhost to talk to ZooKeeper.||storm.zookeeper.port|
|DRPC Port||3772|||||drpc.port|
|DRPC Invocations Port||3773|||||drpc.invocations.port|
|Nimbus Thrift Port||6627|||||nimbus.thrift.port|
|Supervisor Slots Ports||6700, 6701, 6702, 6703|||<p>Defines the amount</p><p>of workers that can be run on this machine. Each worker is assigned a port to use for communication.</p>||supervisor.slots.ports|
|Logviewer Port||8000|||||logviewer.port|
|UI Port||8080|8744||||ui.port|

<a name="_page26_x56.69_y576.61"></a>**Tez ports**

Note the default ports used by the various Tez services.

The following table lists the default ports used by the various Tez services.

**27![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Ports and Services Reference![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

**Table 16: Tez Ports**



|**Service**|**Servers**|**Default Ports Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | :- | - |
|Tez AM, Tez Service||12999||Port to use for AMPoolService status|Yes (Clients who need to submit Hive queries or jobs to Tez AM or Tez Service) Yes|tez.ampool.ws.port|
|||10030|http|Address on which to run the ClientRMProtocol proxy||tez.ampool.address|

<a name="_page27_x56.69_y227.41"></a>**YARN service ports**

Note the default ports used by the various YARN services.

The following table lists the default ports used by the various YARN services.

**Table 17: YARN Service Ports**



|**Service**|**Servers**|**Default Ports Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | :- | - |
|Resource Manager WebUI|<p>Master Nodes (Resource Manager and any back-</p><p>up Resource Manager node)</p>|8088|http|Web UI for Resource Manager|Yes|yarn.resourcemanager.webapp.address|
|Resource Manager Hostname|Master Nodes (Resource Manager Node)|8090|https|Resource Manager HTTPS Address|Yes|yarn.resourcemanager.webapp.https.address|
|Resource Manager|Master Nodes (Resource Manager Node)|8050|IPC|For application submissions|<p>Yes (All clients</p><p>who need to submit the YARN applications including Hive, Hive server, Pig)</p>|Embedded in URI specified by yarn.resourcemanager.address|
|Resource Manager|Master Nodes (Resource Manager Node)|8025|http|For application submissions|<p>Yes (All clients</p><p>who need to submit the YARN applications including Hive, Hive server, Pig)</p>|yarn.resourcemanager.resource-tracker.address|
|Scheduler|Master Nodes (Resource Manager Node)|8030|http|Scheduler Address|Yes (Typically admins, Dev/ Support teams)|yarn.resourcemanager.scheduler.address|

**28![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Ports and Services Reference![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)



|**Service**|**Servers**|**Default Ports Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | :- | - |
|Resource Manager|Master Nodes (Resource Manager Node)|8141|http|Scheduler Address|Yes (Typically admins, Dev/ Support teams)|yarn.resourcemanager.admin.address|
|NodeManager|Slave Nodes running NodeManager|45454|http|NodeManager Address|Yes (Typically admins, Dev/ Support teams)|yarn.nodemanager.address|
|NodeManager|Slave Nodes running NodeManager|8042|http|NodeManager Webapp Address|Yes (Typically admins, Dev/ Support teams)|yarn.nodemanager.webapp.address|
|Timeline Server|Master Nodes|10200|http|Timeline Server Address|Yes (Typically admins, Dev/ Support teams)|yarn.timeline-service.address|
|Timeline Server|Master Nodes|8188|http|Timeline Server Webapp Address|Yes (Typically admins, Dev/ Support teams)|yarn.timeline-service.webapp.address|
|Timeline Server|Master Nodes|8190|https|Timeline Server Webapp https Address|Yes (Typically admins, Dev/ Support teams)|yarn.timeline-service.webapp.https.address|
|Job History Service|Master Nodes|19888|https|Job History Service|Yes (Typically admins, Dev/ Support teams)|yarn.log.server.url|

<a name="_page28_x56.69_y486.41"></a>**Zeppelin service port**

Note the default port used by Zeppelin.

The following table lists the default port used by Zeppelin.

**Table 18: Zeppelin Service Ports**



|**Service**|**Servers**|**Default Port**|**Default Ambari Port**|**Protocol**|**Description**|
| - | - | - | - | - | - |
|Zeppelin|UI port|9995||TCP|The port for the Zeppelin web UI.|

<a name="_page28_x56.69_y619.61"></a>**ZooKeeper service ports**

Note the default ports used by Zookeeper service.

**29![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Ports and Services Reference![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

**Table 19: ZooKeeper Service Ports**



|**Service**|**Servers**|**Default Ports Used**|**Protocol**|**Description**|**Need End User Access?**|**Configuration Parameters**|
| - | - | :- | - | - | :- | - |
|ZooKeeper Server|All ZooKeeper Nodes|2888|N/A|Port used by ZooKeeper peers to talk to each other.|No|X in server.N =host:X:Y|
|ZooKeeper Server|All ZooKeeper Nodes|3888|N/A|Port used by ZooKeeper peers to talk to each other.|No|X in server.N =host:X:Y|
|ZooKeeper Server|All ZooKeeper Nodes|2181|N/A|Property from ZooKeeper's config zoo.cfg. The port at which the clients connect.|Yes|X in server.N =host:X:Y|

**Related Information**

Ports used by ZooKeeper Peers

<a name="_page29_x56.69_y317.53"></a>**Controlling HDP services manually**

You must follow the precise order while starting and stopping the various HDP services.

<a name="_page29_x56.69_y363.01"></a>**Starting HDP services**

Make sure to start the Hadoop services in the prescribed order. **About this task**

- Ranger
- Knox
- ZooKeeper
- HDFS
- YARN
- HBase
- Hive Metastore
- HiveServer2
- WebHCat
- Oozie
- Hue
- Storm
- Kafka
- Atlas

**Procedure**

1. Start Ranger. Execute the following commands on the Ranger host machine:

sudo service ranger-admin start sudo service ranger-usersync start![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.047.png)

**30![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Ports and Services Reference![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

2. Start Knox. When starting the gateway with the script below, the process runs in the background. The log output is written to /var/log/knox and a PID (process ID) is written to /var/run/knox. Execute this command on the Knox host machine.

su -l knox -c "/usr/hdp/current/knox-server/bin/gateway.sh start" ![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.048.png)**Note:![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.007.png)**

If Knox has been stopped without using gateway.sh stop, you must start the service using gateway.sh clean. The clean option removes all log files in /var/log/knox.

3. Start ZooKeeper. Execute this command on the ZooKeeper host machine(s):

su - zookeeper -c "export ZOOCFGDIR=/usr/hdp/current/zookeeper-server/ conf ; export ZOOCFG=zoo.cfg; source /usr/hdp/current/zookeeper-server/ conf/zookeeper-env.sh ; /usr/hdp/current/zookeeper-server/bin/zkServer.sh  start"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.049.png)

4. Start HDFS
- If you are running NameNode HA (High Availability), start the JournalNodes by executing these commands on the JournalNode host machines:

su -l hdfs -c "/usr/hdp/current/hadoop-hdfs-journalnode/../hadoop/sbin/ hadoop-daemon.sh start journalnode"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.050.png)

where $HDFS\_USER is the HDFS user. For example, hdfs.

- Execute this command on the NameNode host machine(s):

su -l hdfs -c "/usr/hdp/current/hadoop-hdfs-namenode/../hadoop/sbin/![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.051.png)

hadoop-daemon.sh start namenode"

- If you are running NameNode HA, start the ZooKeeper Failover Controller (ZKFC) by executing the following command on all NameNode machines. The starting sequence of the ZKFCs determines which NameNode will become Active.

su -l hdfs -c "/usr/hdp/current/hadoop-hdfs-namenode/../hadoop/sbin/ hadoop-daemon.sh start zkfc"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.052.png)

- If you are not running NameNode HA, execute the following command on the Secondary NameNode host machine. If you are running NameNode HA, the Standby NameNode takes on the role of the Secondary NameNode.

su -l hdfs -c "/usr/hdp/current/hadoop-hdfs-namenode/../hadoop/sbin/ hadoop-daemon.sh start secondarynamenode"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.053.png)

- Execute these commands on all DataNodes:

su -l hdfs -c "/usr/hdp/current/hadoop-hdfs-datanode/../hadoop/sbin/ hadoop-daemon.sh start datanode"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.054.png)

5. Start YARN
- Execute this command on the ResourceManager host machine(s):

su -l yarn -c "/usr/hdp/current/hadoop-yarn-resourcemanager/sbin/yarn- daemon.sh start resourcemanager"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.050.png)

- Execute this command on the History Server host machine:

su -l mapred -c "/usr/hdp/current/hadoop-mapreduce-historyserver/sbin/ mr-jobhistory-daemon.sh start historyserver"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.051.png)

**31![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Ports and Services Reference![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

- Execute this command on the timeline server:

su -l yarn -c "/usr/hdp/current/hadoop-yarn-timelineserver/sbin/yarn- daemon.sh start timelineserver"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.050.png)

- Execute this command on all NodeManagers:

su -l yarn -c "/usr/hdp/current/hadoop-yarn-nodemanager/sbin/yarn- daemon.sh start nodemanager"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.051.png)

6. Start HBase
- Execute this command on the HBase Master host machine:

su -l hbase -c "/usr/hdp/current/hbase-master/bin/hbase-daemon.sh start  master; sleep 25"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.017.png)

- Execute this command on all RegionServers:

su -l hbase -c "/usr/hdp/current/hbase-regionserver/bin/hbase-daemon.sh![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.018.png)

` `start regionserver"

7. Start the Hive Metastore. On the Hive Metastore host machine, execute the following commands:

su $HIVE\_USER ![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.024.png)

nohup /usr/hdp/current/hive-metastore/bin/hive --service metastore>/var/ log/hive/hive.out 2>/var/log/hive/hive.log &

Where $HIVE\_USER is the Hive user. For example,hive.

8. Start HiveServer2. On the Hive Server2 host machine, execute the following commands:

su $HIVE\_USER ![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.025.png)

nohup /usr/hdp/current/hive-server2/bin/hiveserver2 -hiveconf

` `hive.metastore.uris=/tmp/hiveserver2HD.out 2 /tmp/hiveserver2HD.log

Where $HIVE\_USER is the Hive user. For example,hive.

9. Start Oozie. Execute the following command on the Oozie host machine:

su -l oozie -c "/usr/hdp/current/oozie-server/bin/oozied.sh start" ![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.055.png)**10.**As a root user, execute the following command on the Hue Server:

/etc/init.d/hue start![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.048.png)

This command starts several subprocesses corresponding to the different Hue components. Even though the root user is the one calls the init.d script, the actual process runs with the Hue user.

**11.**Start Storm services using a process controller, such as supervisord. For example, to start the storm-nimbus

service:

sudo /usr/bin/supervisorctl ![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.056.png)

storm-drpc RUNNING pid 9801, uptime 0:05:05 storm-nimbus STOPPED Dec 01 06:18 PM storm-ui RUNNING pid 9800, uptime 0:05:05 supervisor> start storm-nimbus

storm-nimbus: started

where $STORM\_USER is the operating system user that installed Storm. For example, storm.

**32![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Ports and Services Reference![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

**12.**Start Kafka with the following commands:

su $KAFKA\_USER /usr/hdp/current/kafka-broker/bin/kafka start![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.005.png)

where $KAFKA\_USER is the operating system user that installed Kafka. For example, kafka. **13.**Start the Atlas server with the following commands:

/usr/hdp/<hdp-version>/atlas/bin/atlas\_start.py –port 21000![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.057.png)

<a name="_page32_x56.69_y178.41"></a>**Stopping HDP services**

Before performing any upgrades or uninstalling software, stop all of the Hadoop services in the prescribed order. **About this task**

- Ranger
- Knox
- Oozie
- WebHCat
- HiveServer2
- Hive Metastore
- HBase
- YARN
- HDFS
- ZooKeeper
- Hue
- Storm
- Kafka
- Atlas

**Procedure**

1. Stop Ranger. Execute the following commands on the Ranger host machine:

sudo service ranger-admin stop sudo service ranger-usersync stop![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.058.png)

2. Stop Knox. Execute the following command on the Knox host machine. su -l knox -c "/usr/hdp/current/knox-server/bin/gateway.sh stop"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.059.png)
2. Stop Oozie. Execute the following command on the Oozie host machine.

su -l oozie -c "/usr/hdp/current/oozie-server/bin/oozied.sh stop"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.060.png)

4. Stop WebHCat. On the WebHCat host machine, execute the following command:

su -l hcat -c "/usr/hdp/current/hive-webhcat/sbin/webhcat\_server.sh stop"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.061.png)

5. Stop Hive. Execute this command on the Hive Metastore and Hive Server2 host machine.

ps aux | awk '{print $1,$2}' | grep hive | awk '{print $2}' | xargs kill  >/dev/null 2>&1![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.058.png)

6. Stop HBase

**33![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Ports and Services Reference![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

- Execute this command on all RegionServers:

su -l hbase -c "/usr/hdp/current/hbase-regionserver/bin/hbase-daemon.sh  stop regionserver"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.050.png)

- Execute this command on the HBase Master host machine:

su -l hbase -c "/usr/hdp/current/hbase-master/bin/hbase-daemon.sh stop  master"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.051.png)

7. Stop YARN
- Execute this command on all NodeManagers:

su -l yarn -c "/usr/hdp/current/hadoop-yarn-nodemanager/sbin/yarn- daemon.sh stop nodemanager"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.017.png)

- Execute this command on the History Server host machine:

su -l mapred -c "/usr/hdp/current/hadoop-mapreduce-historyserver/sbin/ mr-jobhistory-daemon.sh stop historyserver"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.018.png)

- Execute this command on the timeline server host machine(s):

su -l yarn -c "/usr/hdp/current/hadoop-yarn-timelineserver/sbin/yarn- daemon.sh stop timelineserver"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.062.png)

- Execute this command on the ResourceManager host machine(s):

su -l yarn -c "/usr/hdp/current/hadoop-yarn-resourcemanager/sbin/yarn- daemon.sh stop resourcemanager"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.050.png)

8. Stop HDFS
- Execute this command on all DataNodes:

su -l hdfs -c "/usr/hdp/current/hadoop-hdfs-datanode/../hadoop/sbin/ hadoop-daemon.sh stop datanode"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.016.png)

- If you are not running NameNode HA (High Availability), stop the Secondary NameNode by executing this command on the Secondary NameNode host machine:

su -l hdfs -c "/usr/hdp/current/hadoop-hdfs-namenode/../hadoop/sbin/ hadoop-daemon.sh stop secondarynamenode"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.017.png)

- Execute this command on the NameNode host machine(s):

su -l hdfs -c "/usr/hdp/current/hadoop-hdfs-namenode/../hadoop/sbin/![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.018.png)

hadoop-daemon.sh stop namenode"

- If you are running NameNode HA, stop the ZooKeeper Failover Controllers (ZKFC) by executing this command on the NameNode host machines:

su -l hdfs -c "/usr/hdp/current/hadoop-hdfs-namenode/../hadoop/sbin/ hadoop-daemon.sh stop zkfc"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.062.png)

- If you are running NameNode HA, stop the JournalNodes by executing these commands on the JournalNode host machines:

su -l hdfs -c "/usr/hdp/current/hadoop-hdfs-journalnode/../hadoop/sbin/ hadoop-daemon.sh stop journalnode"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.050.png)

where $HDFS\_USER is the HDFS user. For example, hdfs.

**34![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.004.png)**
Administering HDFS Ports and Services Reference![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.002.png)

9. Stop ZooKeeper. Execute this command on the ZooKeeper host machine(s):

su - zookeeper -c "export ZOOCFGDIR=/usr/hdp/current/zookeeper-server/ conf ; export ZOOCFG=zoo.cfg; source /usr/hdp/current/zookeeper-server/ conf/zookeeper-env.sh ; /usr/hdp/current/zookeeper-server/bin/zkServer.sh  stop"![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.063.png)

**10.**Stop Hue. Execute the following command:

/etc/init.d/hue stop![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.055.png)

**11.**Start Storm services using a process controller, such as supervisor. For example, to stop the storm-nimbus service:

sudo /usr/bin/supervisorctl![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.064.png)

storm-drpc RUNNING pid 9801, uptime 0:03:20 storm-nimbus RUNNING pid 9802, uptime 0:03:20 storm-ui RUNNING pid 9800, uptime 0:03:20 supervisor> stop storm-nimbus

storm-nimbus: stopped

where $STORM\_USER is the operating system user that installed Storm. For example, storm. **12.**Stop Kafka. Execute this command on the Kafka host machine(s):

su $KAFKA\_USER /usr/hdp/current/kafka-broker/bin/kafka stop![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.023.png)

where$KAFKA\_USER is the operating system user that installed Kafka. For example,kafka. **13.**Stop Atlas. Execute the following command.

su $ATLAS\_USER![](Aspose.Words.11b98d47-15c1-468c-a28f-bcefb0eb1627.065.png)

python /usr/hdp/current/atlas-server/bin/atlas\_stop.py