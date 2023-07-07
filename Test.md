**Predefined Alerts**

**HDFS alerts**

Descriptions, potential causes and possible rememdies for alerts triggered by HDFS. **Table 3: HDFS service alerts**



|**Alert**|**Alert Type**|**Description**|**Potential Causes**|**Possible Remedies**|
| - | - | - | - | - |
|NameNode Blocks Health|METRIC|This service-level alert is triggered if the number of corrupt or missing blocks exceeds the configured critical threshold.|<p>Some DataNodes are down and the replicas that are missing blocks are only on those DataNodes.</p><p>The corrupt or missing blocks are from files with a replication factor of 1. New replicas cannot be created because the only replica of the block is missing.</p>|<p>For critical data, use a replication factor of 3.</p><p>Bring up the failed DataNodes with missing or corrupt blocks.</p><p>Identify the files associated with the missing or corrupt blocks by running the Hadoop fsck command.</p><p>Delete the corrupt files and recover them from backup, if one exists.</p>|
|NFS Gateway Process|PORT|This host-level alert is triggered if the NFS Gateway process cannot be confirmed as active.|NFS Gateway is down.|Check for a non-operating NFS Gateway in Ambari Web.|
|DataNode Storage|METRIC|<p>This host-level alert is triggered</p><p>if storage capacity is full on the DataNode (90% critical). It checks the DataNode JMX Servlet for</p><p>the Capacity and Remaining properties.</p>|<p>Cluster storage is full.</p><p>If cluster storage is not full, DataNode is full.</p>|<p>If the cluster still has storage, use the load balancer to distribute the data to relatively less-used DataNodes.</p><p>If the cluster is full, delete unnecessary data or add additional storage by adding either more DataNodes or more or larger disks to the DataNodes.</p><p>After adding more storage, run the load balancer.</p>|
|DataNode Process|PORT|This host-level alert is triggered if the individual DataNode processes cannot be established to be up and listening on the network for the configured critical threshold, in seconds.|<p>DataNode process is down or not responding.</p><p>DataNode are not down but is not listening to the correct network port/address.</p>|<p>Check for non-operating DataNodes in Ambari Web.</p><p>Check for any errors in the DataNode logs /var/log/hadoop/ hdfs and restart the DataNode, if necessary.</p><p>Run the netstat-tuplpn command to check if the DataNode process is bound to the correct network port.</p>|
|DataNode Web UI|WEB|This host-level alert is triggered if the DataNode web UI is unreachable.|The DataNode process is not running.|Check whether the DataNode process is running.|
|**Alert**|**Alert Type**|**Description**|**Potential Causes**|**Possible Remedies**|
|NameNode Host CPU Utilization|METRIC|This host-level alert is triggered if CPU utilization of the NameNode exceeds certain thresholds (200% warning, 250% critical). It checks the NameNode JMX Servlet for the SystemCPULoad property. This information is available only if you are running JDK 1.7.|Unusually high CPU utilization might be caused by a very unusual job or query workload, but this is generally the sign of an issue in the daemon.|<p>Use the top command to determine which processes are consuming excess CPU.</p><p>Reset the offending process.</p>|
|NameNode Web UI|WEB|This host-level alert is triggered if the NameNode web UI is unreachable.|The NameNode process is not running.|Check whether the NameNode process is running.|
|Percent DataNodes with Available Space|AGGREGATE|This service-level alert is triggered if the storage is full on a certain percentage of DataNodes (10% warn, 30% critical).|<p>Cluster storage is full.</p><p>If cluster storage is not full, DataNode is full.</p>|<p>If the cluster still has storage, use the load balancer to distribute the data to relatively less-used DataNodes.</p><p>If the cluster is full, delete unnecessary data or increase storage by adding either more DataNodes or more or larger disks to the DataNodes. After adding more storage, run the load balancer.</p>|
|Percent DataNodes Available|AGGREGATE|This alert is triggered if the number of non-operating DataNodes in the cluster is greater than the configured critical threshold. This aggregates the DataNode process alert.|<p>DataNodes are down.</p><p>DataNodes are not down but are not listening to the correct network port/address.</p>|<p>Check for non-operating DataNodes in Ambari Web.</p><p>Check for any errors in the DataNode logs /var/log/hadoop/ hdfs and restart the DataNode hosts/processes.</p><p>Run the netstat-tuplpn command to check if the DataNode process is bound to the correct network port.</p>|
|NameNode RPC Latency|METRIC|This host-level alert is triggered if the NameNode operations RPC latency exceeds the configured critical threshold. Typically an increase in the RPC processing time increases the RPC queue length, causing the average queue wait time to increase for NameNode operations.|A job or an application is performing too many NameNode operations.|Review the job or the application for potential bugs causing it to perform too many NameNode operations.|
|NameNode Last Checkpoint|SCRIPT|This alert will trigger if the last time that the NameNode performed a checkpoint was too long ago or if the number of uncommitted transactions is beyond a certain threshold.|<p>Too much time elapsed since last NameNode checkpoint.</p><p>Uncommitted transactions beyond threshold.</p>|<p>Set NameNode checkpoint.</p><p>Review threshold for uncommitted transactions.</p>|
|Secondary NameNode Process|WEB|If the Secondary NameNode process cannot be confirmed to be up and listening on the network. This alert is not applicable when NameNode HA is configured.|The Secondary NameNode is not running.|Check that the Secondary DataNode process is running.|
|NameNode Directory Status|METRIC|This alert checks if the NameNode NameDirStatus metric reports a failed directory.|One or more of the directories are reporting as not healthy.|Check the NameNode UI for information about unhealthy directories.|
|**Alert**|**Alert Type**|**Description**|**Potential Causes**|**Possible Remedies**|
|HDFS Capacity Utilization|METRIC|This service-level alert is triggered if the HDFS capacity utilization exceeds the configured critical threshold (80% warn, 90% critical). It checks the NameNode JMX Servlet for the CapacityUsed and CapacityRemaining properties.|Cluster storage is full.|<p>Delete unnecessary data. Archive unused data. Add more DataNodes.</p><p>Add more or larger disks to the DataNodes.</p><p>After adding more storage, run the load balancer.</p>|
|DataNode Health Summary|METRIC|This service-level alert is triggered if there are unhealthy DataNodes.|A DataNode is in an unhealthy state.|Check the NameNode UI for the list of non-operating DataNodes.|
|HDFS Pending Deletion Blocks|METRIC|<p>This service-level alert is triggered if the number of blocks pending deletion in HDFS exceeds the configured warning and critical thresholds. It checks the NameNode JMX Servlet</p><p>for the PendingDeletionBlock property.</p>|Large number of blocks are pending deletion.||
|HDFS Upgrade Finalized State|SCRIPT|This service-level alert is triggered if HDFS is not in the finalized state.|The HDFS upgrade is not finalized.|Finalize any upgrade you have in process.|
|DataNode Unmounted Data Dir|SCRIPT|This host-level alert is triggered if one of the data directories on a host was previously on a mount point and became unmounted.|<p>If the mount history file does</p><p>not exist, then report an error if</p><p>a host has one or more mounted data directories as well as one or more unmounted data directories on the root partition. This may indicate that a data directory is writing to the root partition, which is undesirable.</p>|Check the data directories to confirm they are mounted as expected.|
|DataNode Heap Usage|METRIC|<p>This host-level alert is triggered if heap usage goes past thresholds on the DataNode. It checks</p><p>the DataNode JMXServlet</p><p>for the MemHeapUsedM and MemHeapMaxM properties. The threshold values are percentages.</p>|||
|NameNode Client RPC Queue Latency|SCRIPT|<p>This service-level alert is triggered if the deviation of RPC queue latency on client port</p><p>has grown beyond the specified threshold within an given period. This alert will monitor Hourly and Daily periods.</p>|||
|NameNode Client RPC Processing Latency|SCRIPT|This service-level alert is triggered if the deviation of RPC latency on client port has grown beyond the specified threshold within a given period. This alert will monitor Hourly and Daily periods.|||
|NameNode Service RPC Queue Latency|SCRIPT|<p>This service-level alert is triggered if the deviation of RPC latency on the DataNode port</p><p>has grown beyond the specified threshold within a given period. This alert will monitor Hourly and Daily periods.</p>|||
|**Alert**|**Alert Type**|**Description**|**Potential Causes**|**Possible Remedies**|
|NameNode Service RPC Processing Latency|SCRIPT|<p>This service-level alert is triggered if the deviation of RPC latency on the DataNode port</p><p>has grown beyond the specified threshold within a given period. This alert will monitor Hourly and Daily periods.</p>|||
|HDFS Storage Capacity Usage|SCRIPT|This service-level alert is triggered if the increase in storage capacity usage deviation has grown beyond the specified threshold within a given period. This alert will monitor Daily and Weekly periods.|||
|NameNode Heap Usage|SCRIPT|This service-level alert is triggered if the NameNode heap usage deviation has grown beyond the specified threshold within a given period. This alert will monitor Daily and Weekly periods.|||
**HDFS high availability alerts**

Descriptions, potential causes and possible rememdies for alerts related to HDFS high availability.

**Table 4: HDFS HA Alerts**



|**Alert**|**Alert Type**|**Description**|**Potential Causes**|**Possible Remedies**|
| - | - | - | - | - |
|JournalNode Web UI|WEB|<p>This host-level alert is triggered if the individual JournalNode process cannot be established</p><p>to be up and listening on the network for the configured critical threshold, given in seconds.</p>|<p>The JournalNode process is down or not responding.</p><p>The JournalNode is not down but is not listening to the correct network port/address.</p>|Check if the JournalNode process is running.|
|NameNode High Availability Health|SCRIPT|This service-level alert is triggered if either the Active NameNode or Standby NameNode are not running.|The Active, Standby or both NameNode processes are down.|<p>On each host running NameNode, check for any errors in the logs (/ var/log/hadoop/hdfs/) and restart the NameNode host/process using Ambari Web.</p><p>On each host running NameNode, run the netstat-tuplpn command to check if the NameNode process is bound to the correct network port.</p>|
|Percent JournalNodes Available|AGGREGATE|<p>This service-level alert is triggered if the number of down JournalNodes in the cluster</p><p>is greater than the configured critical threshold (33% warn, 50% crit ). It aggregates the results of JournalNode process checks.</p>|<p>JournalNodes are down.</p><p>JournalNodes are not down but are not listening to the correct network port/address.</p>|Check for dead JournalNodes in Ambari Web.|
|ZooKeeper Failover Controller Process|PORT|This alert is triggered if the ZooKeeper Failover Controller process cannot be confirmed to be up and listening on the network.|The ZKFC process is down or not responding.|Check if the ZKFC process is running.|

**NameNode high availability alerts**

Descriptions, potential causes and possible rememdies for alerts related to NameNode high availability. **Table 5: NameNode HA Alerts**



|**Alert**|**Alert Type**|**Description**|**Potential Causes**|**Possible Remedies**|
| - | - | - | - | - |
|JournalNode Process|WEB|<p>This host-level alert is triggered if the individual JournalNode process cannot be established</p><p>to be up and listening on the network for the configured critical threshold, given in seconds.</p>|<p>The JournalNode process is down or not responding.</p><p>The JournalNode is not down but is not listening to the correct network port/address.</p>|Check if the JournalNode process is running.|
|NameNode High Availability Health|SCRIPT|This service-level alert is triggered if either the Active NameNode or Standby NameNode are not running.|The Active, Standby or both NameNode processes are down.|<p>On each host running NameNode, check for any errors in the logs / var/log/hadoop/hdfs/ and restart the NameNode host/process using Ambari Web.</p><p>On each host running NameNode, run the netstat-tuplpn command to check if the NameNode process is bound to the correct network port.</p>|
|Percent JournalNodes Available|AGGREGATE|<p>This service-level alert is triggered if the number of down JournalNodes in the cluster</p><p>is greater than the configured critical threshold (33% warn, 50% crit ). It aggregates the results of JournalNode process checks.</p>|<p>JournalNodes are down.</p><p>JournalNodes are not down but are not listening to the correct network port/address.</p>|Check for non-operating JournalNodes in Ambari Web.|
|ZooKeeper Failover Controller Process|PORT|This alert is triggered if the ZooKeeper Failover Controller process cannot be confirmed to be up and listening on the network.|The ZKFC process is down or not responding.|Check if the ZKFC process is running.|

**YARN alerts**

Descriptions, potential causes and possible remedies for alerts triggered by YARN. **Table 6: YARN Alerts**



|**Alert**|**Alert Type**|**Description**|**Potential Causes**|**Possible Remedies**|
| - | - | - | - | - |
|App Timeline Web UI|WEB|This host-level alert is triggered if the App Timeline Server Web UI is unreachable.|<p>The App Timeline Server is down.</p><p>App Timeline Service is not down but is not listening to the correct network port/address.</p>|Check for non-operating App Timeline Server in Ambari Web.|
|Percent NodeManagers Available|AGGREGATE|<p>This alert is triggered if the number of down NodeManagers in the cluster is greater than the configured critical threshold.</p><p>It aggregates the results of DataNode process alert checks.</p>|<p>NodeManagers are down.</p><p>NodeManagers are not down but are not listening to the correct network port/address.</p>|<p>Check for non-operating NodeManagers.</p><p>Check for any errors in the NodeManager logs /var/log/ hadoop/yarn and restart the NodeManagers hosts/processes, as necessary.</p><p>Run the netstat-tuplpn command to check if the NodeManager process is bound to the correct network port.</p>|
|**Alert**|**Alert Type**|**Description**|**Potential Causes**|**Possible Remedies**|
|ResourceManage Web UI|rWEB|This host-level alert is triggered if the ResourceManager Web UI is unreachable.|The ResourceManager process is not running.|Check if the ResourceManager process is running.|
|ResourceManage RPC Latency|rMETRIC|This host-level alert is triggered if the ResourceManager operations RPC latency exceeds the configured critical threshold. Typically an increase in the RPC processing time increases the RPC queue length, causing the average queue wait time to increase for ResourceManager operations.|<p>A job or an application</p><p>is performing too many ResourceManager operations.</p>|<p>Review the job or the application for potential bugs causing</p><p>it to perform too many ResourceManager operations.</p>|
|ResourceManage CPU Utilization|rMETRIC|<p>This host-level alert is triggered if CPU utilization of the ResourceManager exceeds certain thresholds (200% warning,</p><p>250% critical). It checks the ResourceManager JMX Servlet for the SystemCPULoad property. This information is only available if you are running JDK 1.7.</p>|Unusually high CPU utilization: Can be caused by a very unusual job/query workload, but this is generally the sign of an issue in the daemon.|<p>Use the top command to determine which processes are consuming excess CPU.</p><p>Reset the offending process.</p>|
|NodeManager Web UI|WEB|This host-level alert is triggered if the NodeManager process cannot be established to be up and listening on the network for the configured critical threshold, given in seconds.|<p>NodeManager process is down or not responding.</p><p>NodeManager is not down but is not listening to the correct network port/address.</p>|<p>Check if the NodeManager is running.</p><p>Check for any errors in the NodeManager logs /var/log/ hadoop/yarn and restart the NodeManager, if necessary.</p>|
|NodeManager Health Summary|SCRIPT|<p>This host-level alert checks</p><p>the node health property available from the NodeManager component.</p>|NodeManager Health Check script reports issues or is not configured.|<p>Check in the NodeManager logs /var/log/hadoop/yarn for health check errors and restart the NodeManager, and restart if necessary.</p><p>Check in the ResourceManager UI logs /var/log/hadoop/yarn for health check errors.</p>|
|NodeManager Health|SCRIPT|<p>This host-level alert checks</p><p>the nodeHealthy property available from the NodeManager component.</p>|The NodeManager process is down or not responding.|Check in the NodeManager logs /var/log/hadoop/yarn for health check errors and restart the NodeManager, and restart if necessary.|

**MapReduce2 alerts**

Descriptions, potential causes and possible rememdies for alerts triggered by MapReduce2. **Table 7: MapReduce2 Alerts**



|**Alert**|**Alert Type**|**Description**|**Potential Causes**|**Possible Remedies**|
| - | - | - | - | - |
|History Server Web UI|WEB|This host-level alert is triggered if the HistoryServer Web UI is unreachable.|The HistoryServer process is not running.|Check if the HistoryServer process is running.|
|**Alert**|**Alert Type**|**Description**|**Potential Causes**|**Possible Remedies**|
|History Server RPC latency|METRIC|This host-level alert is triggered if the HistoryServer operations RPC latency exceeds the configured critical threshold. Typically an increase in the RPC processing time increases the RPC queue length, causing the average queue wait time to increase for NameNode operations.|<p>A job or an application</p><p>is performing too many HistoryServer operations.</p>|Review the job or the application for potential bugs causing it to perform too many HistoryServer operations.|
|History Server CPU Utilization|METRIC|This host-level alert is triggered if the percent of CPU utilization on the HistoryServer exceeds the configured critical threshold.|Unusually high CPU utilization: Can be caused by a very unusual job/query workload, but this is generally the sign of an issue in the daemon.|<p>Use the top command to determine which processes are consuming excess CPU.</p><p>Reset the offending process.</p>|
|History Server Process|PORT|This host-level alert is triggered if the HistoryServer process cannot be established to be up and listening on the network for the configured critical threshold, given in seconds.|<p>HistoryServer process is down or not responding.</p><p>HistoryServer is not down but is not listening to the correct network port/address.</p>|<p>Check the HistoryServer is running.</p><p>Check for any errors in the HistoryServer logs /var/log/ hadoop/mapred and restart the HistoryServer, if necessary.</p>|

**HBase service alerts**

Descriptions, potential causes and possible rememdies for alerts triggered by HBase. **Table 8: HBase Service Alerts**



|**Alert**|**Description**|**Potential Causes**|**Possible Remedies**|
| - | - | - | - |
|Percent RegionServers Available|<p>This service-level alert is triggered if the configured percentage of Region Server processes cannot be determined to be up and listening on the network for the configured critical threshold. The default setting is 10% to produce a WARN alert and 30% to produce</p><p>a CRITICAL alert. It aggregates the results of RegionServer process down checks.</p>|<p>Misconfiguration or less-than-ideal configuration caused the RegionServers to crash.</p><p>Cascading failures brought on by some workload caused the RegionServers to crash.</p><p>The RegionServers shut themselves own because there were problems in the dependent services, ZooKeeper or HDFS.</p><p>GC paused the RegionServer for too long and the RegionServers lost contact with ZooKeeper.</p>|<p>Check the dependent services to make sure they are operating correctly.</p><p>Look at the RegionServer log files (usually /var/log/hbase/\*.log) for further information.</p><p>If the failure was associated with a particular workload, try to understand the workload better.</p><p>Restart the RegionServers.</p>|
|HBase Master Process|This alert is triggered if the HBase master processes cannot be confirmed to be up and listening on the network for the configured critical threshold, given in seconds.|<p>The HBase master process is down.</p><p>The HBase master has shut itself down because there were problems in the dependent services, ZooKeeper or HDFS.</p>|<p>Check the dependent services.</p><p>Look at the master log files (usually /var/log/hbase/\*.log) for further information.</p><p>Look at the configuration files /etc/ hbase/conf.</p><p>Restart the master.</p>|
|HBase Master CPU Utilization|<p>This host-level alert is triggered if CPU utilization of the HBase Master exceeds certain thresholds (200% warning, 250% critical). It checks</p><p>the HBase Master JMX Servlet for</p><p>the SystemCPULoad property. This information is only available if you are running JDK 1.7.</p>|Unusually high CPU utilization: Can be caused by a very unusual job/query workload, but this is generally the sign of an issue in the daemon.|<p>Use the top command to determine which processes are consuming excess CPU</p><p>Reset the offending process.</p>|
|**Alert**|**Description**|**Potential Causes**|**Possible Remedies**|
|RegionServers Health Summary|This service-level alert is triggered if there are unhealthy RegionServers.|<p>The RegionServer process is down on the host.</p><p>The RegionServer process is up and running but not listening on the correct network port (default 60030).</p>|Check for dead RegionServer in Ambari Web.|
|HBase RegionServer Process|This host-level alert is triggered if the RegionServer processes cannot be confirmed to be up and listening on the network for the configured critical threshold, given in seconds.|<p>The RegionServer process is down on the host.</p><p>The RegionServer process is up and running but not listening on the correct network port (default 60030).</p>|<p>Check for any errors in the logs /var/ log/hbase/ and restart the RegionServer process using Ambari Web.</p><p>Run the netstat-tuplpn command to check if the RegionServer process is bound to the correct network port.</p>|

**Hive alerts**

Descriptions, potential causes and possible rememdies for alerts triggered by Hive. **Table 9: Hive Alerts**



|**Alert**|**Description**|**Potential Causes**|**Possible Remedies**|
| - | - | - | - |
|HiveServer2 Process|This host-level alert is triggered if the HiveServer cannot be determined to be up and responding to client requests.|HiveServer2 process is not running. HiveServer2 process is not responding.|Using Ambari Web, check status of HiveServer2 component. Stop and then restart.|
|Hive Metastore Process|This host-level alert is triggered if the Hive Metastore process cannot be determined to be up and listening on the network for the configured critical threshold, given in seconds.|<p>The Hive Metastore service is down.</p><p>The database used by the Hive Metastore is down.</p><p>The Hive Metastore host is not reachable over the network.</p>|Using Ambari Web, stop the Hive service and then restart it.|
|WebHCat Server Status|This host-level alert is triggered if the WebHCat server cannot be determined to be up and responding to client requests.|<p>The WebHCat server is down.</p><p>The WebHCat server is hung and not responding.</p><p>The WebHCat server is not reachable over the network.</p>|Restart the WebHCat server using Ambari Web.|

**Oozie alerts**

Descriptions, potential causes and possible rememdies for alerts triggered by Oozie. **Table 10: Oozie Alerts**



|**Alert**|**Description**|**Potential Causes**|**Possible Remedies**|
| - | - | - | - |
|Oozie Server Web UI|This host-level alert is triggered if the Oozie server Web UI is unreachable.|<p>The Oozie server is down.</p><p>Oozie Server is not down but is not listening to the correct network port/ address.</p>|Check for dead Oozie Server in Ambari Web.|
|Oozie Server Status|This host-level alert is triggered if the Oozie server cannot be determined to be up and responding to client requests.|<p>The Oozie server is down.</p><p>The Oozie server is hung and not responding.</p><p>The Oozie server is not reachable over the network.</p>|Restart the Oozie service using Ambari Web.|

**ZooKeeper alerts**

Descriptions, potential causes and possible rememdies for alerts triggered by ZooKeeper. **Table 11: ZooKeeper Alerts**



|**Alert**|**Alert Type**|**Description**|**Potential Causes**|**Possible Remedies**|
| - | - | - | - | - |
|Percent ZooKeeper Servers Available|AGGREGATE|<p>This service-level alert is triggered if the configured percentage of ZooKeeper processes cannot be determined to be up and listening on the network for the configured critical threshold, given in seconds.</p><p>It aggregates the results of ZooKeeper process checks.</p>|The majority of your ZooKeeper servers are down and not responding.|<p>Check the dependent services to make sure they are operating correctly.</p><p>Check the ZooKeeper logs /var/ log/hadoop/zookeeper.log for further information.</p><p>If the failure was associated with a particular workload, try to understand the workload better.</p><p>Restart the ZooKeeper servers from the Ambari UI.</p>|
|ZooKeeper Server Process|PORT|This host-level alert is triggered if the ZooKeeper server process cannot be determined to be up and listening on the network for the configured critical threshold, given in seconds.|<p>The ZooKeeper server process is down on the host.</p><p>The ZooKeeper server process is up and running but not listening on the correct network port (default 2181).</p>|<p>Check for any errors in the ZooKeeper logs /var/log/hbase/ and restart the ZooKeeper process using Ambari Web.</p><p>Run the netstat-tuplpn command to check if the ZooKeeper server process is bound to the correct network port.</p>|

**Ambari alerts**

Descriptions, potential causes and possible rememdies for alerts triggered by Ambari. **Table 12: Ambari Alerts**



|**Alert**|**Alert Type**|**Description**|**Potential Causes**|**Possible Remedies**|
| - | - | - | - | - |
|Host Disk Usage|SCRIPT|This host-level alert is triggered if the amount of disk space used on a host goes above specific thresholds (50% warn, 80% crit ).|The amount of free disk space left is low.|Check host for disk space to free or add more storage.|
|Ambari Agent Heartbeat|SERVER|This alert is triggered if the server has lost contact with an agent.|<p>Ambari Server host is unreachable from Agent host.</p><p>Ambari Agent is not running.</p>|<p>Check connection from Agent host to Ambari Server.</p><p>Check Agent is running.</p>|
|Ambari Server Alerts|SERVER|This alert is triggered if the server detects that there are alerts which have not run in a timely manner.|<p>Agents are not reporting alert status.</p><p>Agents are not running.</p>|Check that all Agents are running and heartbeating.|
|Ambari Server Performance|SERVER|This alert is triggered if the Ambari Server detects that there is a potential performance problem with Ambari.|This type of issue can arise for many reasons, but is typically attributed to slow database queries and host resource exhaustion.|Check your Ambari Server database connection and database activity. Check your Ambari Server host for resource exhaustion such as memory.|

**Ambari metrics alerts**

Descriptions, potential causes and possible rememdies for alerts triggered by Ambari metrics.

**Table 13: Ambari Metrics Alerts**



|**Alert**|**Description**|**Potential Causes**|**Possible Remedies**|
| - | - | - | - |
|Metrics Collector Process|This alert is triggered if the Metrics Collector cannot be confirmed to be up and listening on the configured port for number of seconds equal to threshold.|The Metrics Collector process is not running.|Check the Metrics Collector is running.|
|<p>Metrics Collector</p><p>– ZooKeeper Server Process</p>|This host-level alert is triggered if the Metrics Collector ZooKeeper Server Process cannot be determined to be up and listening on the network.|The Metrics Collector process is not running.|Check the Metrics Collector is running.|
|<p>Metrics Collector</p><p>– HBase Master Process</p>|This alert is triggered if the Metrics Collector HBase Master Processes cannot be confirmed to be up and listening on the network for the configured critical threshold, given in seconds.|The Metrics Collector process is not running.|Check the Metrics Collector is running.|
|<p>Metrics Collector</p><p>– HBase Master CPU Utilization</p>|This host-level alert is triggered if CPU utilization of the Metrics Collector exceeds certain thresholds.|Unusually high CPU utilization generally the sign of an issue in the daemon configuration.|Tune the Ambari Metrics Collector.|
|Metrics Monitor Status|This host-level alert is triggered if the Metrics Monitor process cannot be confirmed to be up and running on the network.|The Metrics Monitor is down.|Check whether the Metrics Monitor is running on the given host.|
|Percent Metrics Monitors Available|This is an AGGREGATE alert of the Metrics Monitor Status.|Metrics Monitors are down.|Check the Metrics Monitors are running.|
|Metrics Collector -Auto-Restart Status|<p>This alert is triggered if the Metrics Collector has been auto-started for number of times equal to start threshold in a 1 hour timeframe. By default if restarted 2 times in an hour, you will receive a Warning alert. If restarted</p><p>4 or more times in an hour, you will receive a Critical alert.</p>|The Metrics Collector is running but is unstable and causing restarts. This could be due to improper tuning.|Tune the Ambari Metrics Collector.|
|Percent Metrics Monitors Available|This is an AGGREGATE alert of the Metrics Monitor Status.|Metrics Monitors are down.|Check the Metrics Monitors.|
|Grafana Web UI|This host-level alert is triggered if the AMS Grafana Web UI is unreachable.|Grafana process is not running.|Check whether the Grafana process is running. Restart if it has gone down.|

**SmartSense alerts**

Descriptions, potential causes and possible rememdies for alerts triggered by SmartSense.

**Table 14: SmartSense Alerts**



|**Alert**|**Description**|**Potential Causes**|**Possible Remedies**|
| - | - | - | - |
|SmartSense Server Process|This alert is triggered if the HST server process cannot be confirmed to be up and listening on the network for the configured critical threshold, given in seconds.|HST server is not running.|Start HST server process. If startup fails, check the hst-server.log.|
|SmartSense Bundle Capture Failure|This alert is triggered if the last triggered SmartSense bundle is failed or timed out.|Some nodes are timed out during capture or fail during data capture. It could also be because upload to Hortonworks fails.|<p>From the **Bundles** page check the status of bundle. Next, check which agents have failed or timed out, and review their logs.</p><p>You can also initiate a new capture.</p>|
|**Alert**|**Description**|**Potential Causes**|**Possible Remedies**|
|SmartSense Long Running Bundle|This alert is triggered if the SmartSense in-progress bundle has possibility of not completing successfully on time.|Service components that are getting collected may not be running. Or some agents may be timing out during data collection/upload.|Restart the services that are not running. Force-complete the bundle and start a new capture.|
|SmartSense Gateway Status|This alert is triggered if the SmartSense Gateway server process is enabled but is unable to reach.|SmartSense Gateway is not running.|Start the gateway. If gateway start fails, review hst-gateway.log