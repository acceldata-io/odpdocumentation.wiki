Introducing Ambari operations.............................................................................. Contents
Apache Ambari collects a wide range of information from cluster nodes and services and displays that information in
an easy-to-use, centralized interface known as Ambari Web.
Hadoop is a large-scale, distributed data storage and processing infrastructure using clusters of commodity hosts
networked together. Monitoring and managing such complex distributed systems is not simple. To help you manage
the complexity, Ambari server, agent and infrastructure components provide you operating control of hosts in the
cluster as well as administrative control of cluster access.
Ambari Web displays information such as service-specific summaries, graphs, and alerts. You create and manage
your cluster using Ambari Web to perform basic operational tasks, such as starting and stopping services, adding
hosts to your cluster, and updating service configurations. You also can use Ambari Web to perform administrative
tasks for your cluster, such as enabling Kerberos security and performing Stack upgrades. Any user can view Ambari
Web features. Users with administrator-level roles can access more options than those users with operator-level or
view-only roles. For example, an Ambari administrator can manage cluster security, an operator user can monitor the
cluster, but a view-only user can only access features to which an administrator grants required permissions.
Related Information
Understanding cluster roles and access
Understanding Ambari architecture......................................................................................................................
Simple overview of the Ambari Server, Agents and Web architecture.
The Ambari Server collects data from across your cluster. Each host has a copy of the Ambari Agent, which allows
the Ambari Server to control each host.
Ambari Introducing Ambari operations

Ambari Web is a client-side, JavaScript application that calls the Ambari REST API (accessible from the Ambari
Server) to access cluster information and perform cluster operations. After authenticating to Ambari Web,
the application authenticates to the Ambari Server. Communication between the browser and server occurs
asynchronously using the REST API.
For more information, see Ambari REST API.
For more information on the built-in Swagger REST API docs, use http://<ambari_hostname>:8080/api-docs. Port is
8443 for an SSL/TLS secured Ambari instance. However, the Swagger REST API's cannot be used for Client Code
Generation.
The Ambari Web UI periodically accesses the Ambari REST API, which resets the session timeout. Therefore,
Ambari Web sessions do not timeout automatically by default. You can configure Ambari to timeout after a period of
inactivity.
Access Ambari......................................................................................................................................................
Access an Ambari Server using a web browser and your default credentials.
Before you begin
Install, set up and start Ambari using a command line editor.
About this task
After installing and starting Ambari Server from the command line, you access Ambari using a web browser directed
to the Ambari Server host's fully qualified domain name (FQDN).
Procedure
Open a supported web browser.
Enter the Ambari Web URL in the browser address bar.
[http://[YOUR_AMBARI_SERVER_FQDN]:](http://[your_ambari_server_fqdn]/)
The Ambari Web Sign In page displays in your browser.
Ambari Introducing Ambari operations

Type your user name and password in the Sign In page.
If you are an Ambari administrator accessing the Ambari Web UI for the first time, use the default Ambari
administrator credentials.
admin/admin
Click Sign In.
If Ambari Server is stopped, you can restart it using a command line editor.
If necessary, start Ambari Server on the Ambari Server host machine.
ambari-server start
Typically, you start the Ambari Server and Ambari Web as part of the installation process.
Related Information
Installing, configuring, and deploying a cluster
Access Ambari Admin page.................................................................................................................................
As an Ambari administrator, you use the Admin page to perform tasks that require Ambari-level permissions.
About this task
Only an Ambari administrator can access the Ambari Admin page from Ambari Web. The Ambari Admin page
supports tasks such as creating a cluster, managing users, groups, roles, and permissions, and managing stack
versions.
Ambari Working with the cluster dashboard

Procedure
From the user menu, click the Manage Ambari option.
The user menu displays the user name of the current user. The Manage Ambari option appears only for users
assigned Ambari Administrator access to the cluster.
If Ambari Server is stopped, you can restart it using a command line editor.
If necessary, start Ambari Server on the Ambari Server host machine.
ambari-server start
Typically, you start the Ambari Server and Ambari Web as part of the installation process.
Working with the cluster dashboard......................................................................
Use Dashboard to view metrics and configuration history for your cluster.
You monitor your Hadoop cluster using Ambari Web. Dashboard provides Metrics and Heatmaps visualizations and
cluster configuration history options. You access the cluster dashboard by clicking Dashboard at the top left of the
Ambari Web UI main window.
Ambari Working with the cluster dashboard

Open the cluster dashboard..................................................................................................................................
Use the Ambari Web Dashboard to monitor operating status of your cluster.
About this task
Ambari Web displays the Dashboard page as the home page.
Procedure
In Ambari Web, click Dashboard to view the operating status of your cluster.
Dashboard includes three options:
Metrics
Heatmaps
Config History
The Metrics option displays by default. On the Metrics page, multiple widgets represent operating status
information of services in your cluster. Most widgets display a single metric; for example, HDFS Disk Usage
represented by a load chart and a percentage figure:
Example
Example
Metrics Widgets and Descriptions:
HDFS metrics
Ambari Working with the cluster dashboard

HDFS Disk Usage The percentage of distributed file system (DFS) used,
which is a combination of DFS and non-DFS used
Data Nodes Live The number of DataNodes operating, as reported from
the NameNode
NameNode Heap The percentage of NameNode Java Virtual Machine
(JVM) heap memory used
NameNode RPC The average RPC queue latency
NameNode CPU WIO The percentage of CPU wait I/O
NameNode Uptime The NameNode uptime calculation
YARN metrics (HDP 2.1 or later stacks)
ResourceManager Heap The percentage of ResourceManager JVM heap memory
used
ResourceManager Uptime The ResourceManager uptime calculation
NodeManagers Live The number of DataNodes operating, as reported from
the ResourceManager
YARN Memory The percentage of available YARN memory (used
versus. total available)
HBase metrics
HBase Master Heap The percentage of NameNode JVM heap memory used
HBase Ave Load The average load on the HBase server
HBase Master Uptime The HBase master uptime calculation
Region in Transition The number of HBase regions in transition
Storm metrics (HDP 2.1 or later stacks)
Supervisors Live The number of supervisors operating as reported by the
Nimbus server
Scan operating status..........................................................................................................................................
Expand Services > to see top-level metrics about service operating status.
About this task
Services v on the left side of Ambari Web lists all of the Apache component services that are currently installed and
monitored.
Ambari Working with the cluster dashboard

The icon shape, color, and action to the left of each item indicates the operating status of that service.
Table 1: Status Indicators
Color Status
no icon All masters are running.
blinking green Starting up
solid red At least one master is down.
blinking red Stopping
Procedure
Use these icons to scan current operating status for the cluster.
Hover your cursor over the restart indicator to scan the status of stale components.
Click Services v to collapse Ambari Web > Services.
Ambari Working with the cluster dashboard

Monitor service metrics......................................................................................................................................
Use the widgets on Dashboard Metrics to monitor cluster-wide metrics.
About this task
On the Metrics page, multiple widgets represent operating status information of your cluster. Most widgets display a
single metric, such as HDFS Disk Usage:
Procedure
Hover your cursor over a Metrics widget.
A pop up window displays more details, if available.
Click the edit widget icon
to export, modify or remove a widget from the Metrics page.
For cluster-wide metrics, such as Memory, Network or CPU Usage, click Save as CSV or Save as JSON to
export metrics data.
Click Edit to modify the display of information in a widget.
Click Delete to remove the widget from the Dashboard.
View cluster health.............................................................................................................................................
Filter Dashboard > Metrics to see only metrics that reflect overll cluster health.
Ambari Working with the cluster dashboard

About this task
From Dashboard > Metrics, you can filter the dashboard to display only cluster-wide metrics. For example, you can
customize the dashboard to hide all except the following widgets:
Additional options include:
Procedure
From a widget legend, click Delete to remove the widget from Metrics.
Deleting a widget from Metrics hides the widget from view. To replace it, add the widget, using Metric Actions.
For cluster-wide metrics, hover the cursor over the chart, then click the magnifying glass icon to zoom in.
Hover your cursor over a widget to magnify the chart or itemize the widget display.
A larger version of the widget displays in a separate window. You can use the larger view in the same ways that
you use the dashboard.
Click OK to close the larger view.
Example
Ambari Working with the cluster dashboard

Example
Cluster-wide metrics include:
Memory usage Cluster-wide memory used, including memory that is
cached, swapped, used, and shared
Network usage The cluster-wide network utilization, including in-and-
out
CPU Usage Cluster-wide CPU information, including system, user
and wait IO
Cluster Load Cluster-wide Load information, including total number
of nodes. total number of CPUs, number of running
processes and 1-min Load
View cluster heatmaps........................................................................................................................................
The Ambari Web Heatmaps page provides a graphical representation of your overall cluster utilization, using simple
color coding known as a heatmap.
About this task
A colored block represents each host in your cluster. Colors displayed in the block represent usage in a unit
appropriate for the selected set of metrics.
Procedure
Hovering over a block that represents a host displays more detailed information about that specific host.
A separate window displays metrics about components installed on that host.
Example
Example
If any data necessary to determine usage is not available, the block displays Invalid data.
Ambari Working with the cluster dashboard

Example
You can select a different heatmap, using the Select Metric menu.
Example
Heatmaps supports the following metrics:
Host/Disk Space Used % disk.disk_free and disk.disk_total
Host/Memory Used % memory.mem_free and memory.mem_total
Host/CPU Wait I/O % cpu.cpu_wio
HDFS/Bytes Read dfs.datanode.bytes_read
HDFS/Bytes Written dfs.datanode.bytes_written
HDFS/Garbage Collection Time jvm.gcTimeMillis
HDFS/JVM Heap MemoryUsed jvm.memHeapUsedM
YARN/Garbage Collection Time jvm.gcTimeMillis
YARN / JVM Heap Memory Used jvm.memHeapUsedM
YARN / Memory used % UsedMemoryMB and AvailableMemoryMB
HBase/RegionServer read request count hbase.regionserver.readRequestsCount
HBase/RegionServer write request count hbase.regionserver.writeRequestsCount
HBase/RegionServer compaction queue size hbase.regionserver.compactionQueueSize
HBase/RegionServer regions hbase.regionserver.regions
HBase/RegionServer memstore sizes hbase.regionserver.memstoreSizeMB
Finding current stack and versions information................................................................................................
Use the Stack and Versions tabs add services to the stack, and register new version information before performing an
upgrade.
Ambari Working with the cluster dashboard

About this task
The Stack tab includes information about the services installed and available in the cluster stack. The Versions tab
includes information about which versions of software are currently installed and running in the cluster.
Procedure
In Ambari Web, browse to Cluster Admin > Stack and Versions
Click Stack to browse all services installed in your current stack.
As an Ambari administrator you can click Add Service to start the wizard that installs each service into your
cluster.
Ambari Working with the cluster dashboard

Click Versions to see specific version information about each service.
As an Ambari administrator, click register version to initiate an automated cluster upgrade from theVersions page.
Ambari Working with the cluster dashboard

Viewing service account user names.................................................................................................................
As a cluster administrator, you can view the list of Service Users and Group accounts used by the cluster services.
Procedure
In Ambari Web > Cluster Admin, click Service Accounts.
Ambari Working with the cluster dashboard

Example
Ambari Modifying the cluster dashboard

Modifying the cluster dashboard..........................................................................
You can modify the content of the Ambari Cluster dashboard in the following ways:
Replace a removed widget.................................................................................................................................
Replace metrics widgets not currently displayed on the Metrics page using Metrics Actions > +Add.
About this task
You can remove and replace metrics widgets on the Metrics page. Metrics widgets that have been removed from the
Metrics page appear in a list you can acceess from the Metrics Actions menu, using the +Add option.
Procedure
On the Metrics page, click Metrics Actions > +Add.
Click the checkbox next to metics that you want to appear on the Metrics page.
For example, click Region in Transition.
Click Add.
The Region in Transition widget appears on the Metrics page.
Reset the dashboard............................................................................................................................................
Reset the Metrics page to its default settings, using Metrics Actions > Edit.
About this task
If you have customized the Metrics page by removing widgets or changing display settings, you may reset the default
display settings.
Procedure
On the Metrics page, click Metrics Actions > Edit.
Click Reset all widgets to default.
The Metrics page resets to its default settings.
Ambari Managing Hosts

Customize metrics display..................................................................................................................................
Change the way in which a widget displays metrics information, using the Edit icon, if available.
About this task
Although not all widgets can be edited, you can customize the way that some of them display metrics by using the
Edit icon, if one is displayed.
Procedure
On the Metrics page, click the edit widget icon
to customize or remove a widget from the Metrics page.
Click Edit.
The Customize Widget window appears.
Follow the instructions in Customize Widget to customize widget appearance.
In this example, you can adjust the thresholds at which the HDFS Capacity bar chart changes color, from green to
orange to red.
To save your changes and close the editor, click Apply.
To close the editor without saving any changes, click Cancel.
Managing Hosts.......................................................................................................
Mange one or multiple hosts in your cluster from the Hosts page in Ambari Web.
About this task
As a cluster administrator or cluster operator, you need to react when the operating status of a hostind indicates issues
that require action. You can use the Ambari Web Hosts page to manage multiple components, such as DataNodes,
NameNodes, NodeManagers, and RegionServers, running on hosts throughout your cluster. For example, you can
restart all DataNode components, optionally controlling that task with rolling restarts. Ambari Hosts enables you to
filter your selection of host components to manage host health based on operating status and defined host groupings.
The Hosts tab enables you to perform the following tasks:
View host status..................................................................................................................................................
You can view the individual hosts in your cluster on Ambari Web > Hosts.
Ambari Managing Hosts

About this task
Hosts lists cluster hosts by fully qualified domain name (FDQN) and accompanied by a colored icon that indicates
the host's operating status.
Procedure
Observe the icon beside each listed host name.
Example
Red Triangle At least one master component on that host is down. You
can hover your cursor over the host name to see a tooltip
that lists affected components.
Orange At least one slave component on that host is down.
Hover to see a tooltip that lists affected components.
Yellow Ambari Server has not received a heartbeat from that
host for more than 3 minutes.
Green Normal running state.
Maintenace Mode Black, medical-bag icon indicates a host in maintenance
mode.
Alert Red square with white number indicates the number of
alerts generated on a host.
Example
A red icon overrides an orange icon, which overrides a yellow icon. In other words, a host that has a master
component down is accompanied by a red icon, even though it might have slave component or connection issues as
well. Hosts in maintenance mode or are experiencing alerts, are accompanied by an icon to the right of the host name.
The following example Hosts page shows three hosts, one having a master component down, one having a slave
component down, one running normally, and two with alerts:

Find a host in the cluster...................................................................................................................................
Use a filtered search to find only those hosts in the cluster that match specific criteria.
About this task
The Hosts page lists all hosts in the cluster. You can search the full list of hosts, filtering your search by host name,
component attribute, and component operating status. You can also search by keyword, simply by typing a word in
the search box. The filtered search tool appears left of the Actions menu on the Hosts page.
Procedure
On Ambari Web > Hosts, click the search icon.
Ambari Managing Hosts

A filtered search field appears above the listed hosts.
Click the filtered search field.
Available search types appear, including:
Search by Host Attribute Search by host name, IP, host status, and other
attributes, including:
Search by Service Find hosts that are hosting a component from a given
service.
Search by Component Find hosts that are hosting a components in a given
state, such as started, stopped, maintenance mode, and
so on.
Search by keyword Type any word that describes what you are looking for
in the search box. This becomes a text filter.
Click a Search type.
A list of available options appears, depending on your first selection. For example, if you click Service, current
services appear:
Ambari Managing Hosts

Click one or multiple options.
In this example, Service: YARN, then Host Status: Master Down.
The list of hosts that match your current search criteria display on the Hosts page.
You can click more options or type keywords to further refine your search.
Example
Examples of searches that you can perform, based on specific criteria, and which interface controls to use:
Find all hosts with a DataNode
Find all the hosts with a DataNode that are stopped
Find all the hosts with an HDFS component
Find all the hosts with an HDFS or HBase component
Perform host level actions..................................................................................................................................
Use Hosts > Actions options to start bulk operations across multiple hosts in your cluster.
Ambari Managing Hosts

About this task
Use the Actions UI control to act on hosts in your cluster. Actions that you perform that comprise more than one
operation, possibly on multiple hosts, are also known as bulk operations. The Actions control comprises a workflow
that uses a sequence of three menus to refine your search: a hosts menu, a menu of objects based on your host choice,
and a menu of actions based on your object choice. For example, if you want to restart the RegionServers on any host
in your cluster on which a RegionServer exists:
Procedure
In the Hosts page, select or search for hosts running a RegionServer:
Using the Actions control, click Filtered Hosts > RegionServers > Restart >
Click OK to start the selected operation.
What to do next
Optionally, monitor background operations to follow, diagnose, or troubleshoot the restart operation.
Related Information
Monitor background operations
Add a host to a cluster.......................................................................................................................................
Use the +Add New Hosts wizard to add new host machines to your cluster.
Procedure
Browse to the Hosts page and select Actions > +Add New Hosts.
The Add Host wizard provides a sequence of prompts similar to those in the Ambari Cluster Install wizard.
Follow the prompts, providing information similar to that provided to define the first set of hosts in your cluster:
Ambari Managing Hosts

What to do next
Review and confirm all recommended configuration changes.
Note: If you are adding a new host to your cluster, then you must know that the previous HDP and Ambari
components are not added to the new host of your cluster.
Related Information
Review and confirm recommended configuration changes
Install options
Manage components on a host...........................................................................................................................
Click a host FQDN on the Hosts page to manage components running on that host.
Procedure
Click one of the FQDNs listed on the Hosts page.
For example, if you click c7402.ambari.apache.org, that host's page appears.
Click Summary.
Components lists all components installed on that host.
Ambari Managing Hosts

To manage all of the components on a single host, you can use the Host Actions control at the top right of the
display to start, stop, restart, delete, or turn on maintenance mode for all components installed on the selected host.
Alternatively, you can manage components individually, by using the Action drop-down menu shown next to an
individual component in the Components pane. Each component's menu is labeled with the component's current
operating status. Opening the menu displays your available management options, based on that status.
For example, you can decommission, restart, stop, or put in maintenance mode the standby NameNode component
for HDFS.
Ambari Managing Hosts

Decommission a host..........................................................................................................................................
Decommissioning is a process that supports removing components and their hosts from the cluster.
You must decommission a master or slave running on a host before removing it or its host from service.
Decommissioning helps you to prevent potential loss of data or disruption of service. Decommissioning is available
for the following component types:
DataNodes
NodeManagers
RegionServers
Decommissioning executes the following tasks:
For DataNodes Safely replicates the HDFS data to other DataNodes in
the cluster
For NodeManagers Stops accepting new job requests from the masters and
stops the component
For RegionServers Turns on drain mode and stops the component
Decommission a NodeManager..........................................................................................................................
Use Ambari Web > Hosts > Actions to decommission a NodeManager component.
Procedure
Using Ambari Web, browse the Hosts page.
Find and click the FQDN of the host on which the NodeManager component resides.
Using the Actions menu, click Selected Hosts > NodeManagers > Decommission.
Ambari Managing Hosts

The UI shows Decommissioning status while in process.
Results
When this NodeManager decommissioning process is finished, the Action option shows Recommission.
Decommission a RegionServer..........................................................................................................................
Use Ambari Web > Hosts > Actions to decommission a RegionServer component.
Procedure
Using Ambari Web, browse the Hosts page.
Find and click the FQDN of the host on which the RegionServer component resides.
Using the Actions menu, click Selected Hosts > RegionServers > Decommission.
Ambari Managing Hosts

The UI shows Decommissioning status while in process.
Results
When this RegionServer decommissioning process is finished, the Action option shows Recommission.
Decommission a DataNode................................................................................................................................
Use Ambari Web > Hosts > Actions to decommission a DataNode component.
Procedure
Using Ambari Web, browse the Hosts page.
Find and click the FQDN of the host on which the DataNode component resides.
Using the Actions control, click Selected Hosts > DataNodes > Decommission.
Ambari Managing Hosts

The UI shows Decommissioning status while in process.
Results
When this DataNode decommissioning process is finished, the Action option shows Recommission.
Delete a component............................................................................................................................................
Use Component > Actionto delete a decommissioned component:
Before you begin
Decommision the component that you intend to delete.
Procedure
Using Ambari Web, browse the Hosts page.
Find and click the FQDN of the host on which the component resides.
In Components, find a decommissioned component.
If the component status is Started, stop it.
A decommissioned slave component may restart in the decommissioned state.
Click Delete from the Action drop-down menu.
Ambari Managing Hosts

Deleting a slave component, such as a DataNode does not automatically inform a master component, such as a
NameNode, to remove the slave component from its exclusion list.
Adding a deleted slave component back into the cluster presents the following issue: The added slave remains
decommissioned from the master's perspective. Restart the master component, as a work-around.
Restart services.
Results
Ambari recognizes and monitors only the remaining components.
Delete a host from a cluster...............................................................................................................................
Use Host Actions > Delete Host to remove a host from the cluster.
About this task
Deleting a host removes the host from the cluster.
Before you begin
Before deleting a host, you must:
Stop all components running on the host.
Decommission any DataNodes running on the host.
Move from the host any master components, such as NameNode or ResourceManager, running on the host.
Turn off host Maintenance Mode, if it is on.
Procedure
Using Ambari Web, browse the hosts page to find and click the FQDN of the host that you want to delete.
On the Host page, click Host Actions.
Click Delete Host.
The host is removed from the cluster.
Ambari Managing Hosts

Bulk add or delete hosts.....................................................................................................................................
Use the Hosts > Actions > Delete Hosts option to delete multiple hosts in your cluster.
Before you begin
Decommission and stop all components on the target hosts. There are guardrails in place to prevent the accidental
deletion of hosts containing singleton master instances. To delete such hosts, first move all the masters to a different
host.
About this task
Use the Actions UI control to act on hosts in your cluster. Actions that you perform that comprise more than one
operation, possibly on multiple hosts, are also known as bulk operations. After you request that Ambari perform
a bulk operation, Ambari validates whether or not it can successfully perform the action. There are two possible
scenarios where the operation cannot be performed:
The state of the component makes it impossible to perform the operation. For example, asking to delete service
components not in the stopped state. Expand each host to see the details on why the operation cannot be
performed.
Number of components remaining after the operation completes is less than the minimum number of components
required by the stack. For example, asking to delete all the nodemanagers, where the minimum number of
nodemanagers required by the service is 1.
Procedure
In the Hosts page, select or search for multiple hosts.
Using the Actions control, click Selected Hosts > Hosts > Delete Hosts.
Ambari Managing Hosts

Click OK to confirm the bulk operation.
What to do next
Optionally, monitor background operations to follow, diagnose, or troubleshoot the bulk operation.
Related Information
Review and confirm recommended configuration changes
Setting Maintenance Mode.................................................................................................................................
Set Maintenance Mode to supppress alerts when performing hardware or software maintenance, changing
configuration settings, troubleshooting, decommissioning, or removing cluster nodes.
Setting Maintenance Mode enables you to suppress alerts and omit bulk operations for specific services, components,
and hosts in an Ambari-managed cluster. Explicitly setting Maintenance Mode for a service implicitly sets
Maintenance Mode for components and hosts that run the service. While Maintenance Mode prevents bulk operations
being performed on the service, component, or host, you may explicitly start and stop a service, component, or host
while in Maintenance Mode.
Four common instances in which you might want to set Maintenance Mode are; to perform maintenance, to test a
configuration change, to delete a service completely, and to address alerts. Specific use-case examples:
You want to perform hardware, firmware, or OS
maintenance on a host.
While performing maintenance, you want to be able to
do the following:
Prevent alerts generated by all components on this
host.
Be able to stop, start, and restart each component on
the host.
Prevent host-level or service-level bulk operations
from starting, stopping, or restarting components on
this host.
To achieve these goals, explicitly set Maintenance
Mode for the host. Putting a host in Maintenance
Mode implicitly puts all components on that host in
Maintenance Mode.
You want to test a service configuration change. To text configuration changes,you want to ensure the
following conditions:
Ambari Managing Hosts

No alerts are generated by any components in this
service.
No host-level or service-level bulk operations start,
stop, or restart components in this service.
To achieve these goals, explicitly set Maintenance
Mode for the service. Putting a service in Maintenance
Mode implicitly turns on Maintenance Mode for all
components in the service.
You will stop, start, and restart the service using a rolling
restart to test whether restarting activates the change.
You want to stop a service. To stop a service completely, you want to ensure the
following conditions:
No warnings are generated by the service.
No components start, stop, or restart due to host-level
actions or bulk operations.
To achieve these goals, explicitly set Maintenance
Mode for the service. Putting a service in Maintenance
Mode implicitly turns on Maintenance Mode for all
components in the service.
You want to stop a host component from generating
alerts.
To stop a host component from generating alerts, you
must be able to do the following:
Check the component.
Assess warnings and alerts generated for the
component.
Prevent alerts generated by the component while you
check its condition.
Set Maintenance Mode for a host......................................................................................................................
How to set Maintenance Mode for a host and what happens when you do.
About this task
This task provides examples of how to use Maintenance Mode in a three-node, Ambari-managed cluster installed
using default options and having one data node, on host c7403. The example describes how to explicitly turn on
Maintenance Mode for the HDFS service, alternative procedures for explicitly turning on Maintenance Mode for a
host, and the implicit effects of turning on Maintenance Mode for a service, a component, and a host.
Procedure
On the Hosts page, select a host FQDN.
c7401.ambari.apache.org
In Host Actions, click Turn On Maintenance Mode.
Click OK to confirm.
Notice, on Components, that Maintenance Mode turns on for all components.
To set Maintanence Mode for a muliple hosts, using the Actions control.
Using Hosts, click c7401.ambari.apache.org and c7403.ambari.apache.org.
In Actions > Selected Hosts > Hosts, click Turn On Maintenance Mode.
Ambari Managing Hosts

Choose OK.
Results
Your list of hosts shows that Maintenance Mode is set for hosts c7401 and c7403:
Example
If you hover your cursor over each Maintenance Mode icon that appears in the hosts list, you see the following
information:
Hosts c7401 and c7403 are in Maintenance Mode.
On host c7401, HBaseMaster, HDFS client, NameNode, and ZooKeeper Server are also in Maintenance Mode.
On host c7403, 15 components are in Maintenance Mode.
On host c7402, HDFS client and Secondary NameNode are in Maintenance Mode, even though the host is not.
Notice also how the DataNode is affected by setting Maintenance Mode on this host:
Alerts are suppressed for the DataNode.
DataNode is omitted from HDFS Start/Stop/Restart All, Rolling Restart.
DataNode is omitted from all Bulk Operations except Turn Maintenance Mode ON/OFF.
DataNode is omitted from Start All and / Stop All components.
DataNode is omitted from a host-level restart/restart all/stop all/start.
Set Maintenance Mode for a service.................................................................................................................
How to set Maintenance Mode for a service and what happens when you do.
About this task
Setting Maintenance Mode enables you to suppress alerts and omit bulk operations for specific services, components,
and hosts in an Ambari-managed cluster. Explicitly setting Maintenance Mode for a service implicitly sets
Ambari Establishing Rack Awareness

Maintenance Mode for components and hosts that run the service. While Maintenance Mode prevents bulk operations
being performed on the service, component, or host, you may explicitly start and stop a service, component, or host
while in Maintenance Mode.
Procedure
Using Services, click a service name.
For example, HDFS.
Click Actions, then click Turn On Maintenance Mode.
Click OK to confirm.
Notice, on Services Summary that Maintenance Mode turns on for the NameNode and SNameNode components.
Establishing Rack Awareness................................................................................
The term Rack Awareness means defining the physical rack on which a cluster host resides. Establishing Rack
awareness can increase availability of data blocks and improve cluster performance. Co-locating data replication
blocks on one physical rack speeds replication operations. The HDFS balancer and DataNode decommissioning are
rack-aware operations. Rack awareness is not established by default, when a cluster is deployed or a new host is
added, using Ambari. Instead the entire cluster is assigned to one, default rack.
You can establish rack awareness in two ways. Either you can set the rack ID using Ambari or you can set the rack ID
using a custom topology script.
Set the rack id for Ambari.................................................................................................................................
About this task
By setting the Rack ID, you can enable Ambari to manage rack information for hosts, including displaying the hosts
in heatmaps by Rack ID, enabling users to filter and find hosts on the Hosts page, using that Rack ID. If HDFS is
installed in your cluster, Ambari passes this Rack ID information to HDFS using a topology script. Ambari generates
a topology script at /etc/hadoop/conf/topology.py and sets the net.topology.script.file.name property in core-site
automatically. This topology script reads a mappings file /etc/hadoop/conf/topology_mappings.data that Ambari
automatically generates. When you make changes to Rack ID assignment using Ambari, this mappings file will be
updated when you push out the HDFS configuration. HDFS uses this topology script to obtain Rack information
about the DataNode hosts.
Procedure
You can set the Rack ID using Ambari Web in two ways.
Make multiple hosts aware of a rack simultaneously, using Actions.
Make each host aware of a rack individually, using Host Actions.
To set the Rack ID for multiple hosts, from the Hosts page, click Actions, then click Selected Hosts, Filtered
Hosts, or All Hosts.
Expand the menu, and click Hosts.
Then, expand the menu and click Set Rack.
Ambari Establishing Rack Awareness

Alteratively, for a specific host, from the Hosts page, click Host Actions > Set Rack.
In Set Rack, type the rack name, then click OK.
What to do next
Browse to Ambari Web > Dashboard, and restart any services that display the Restart Required icon.
Set the rack id on a host....................................................................................................................................
Procedure
In Ambari Web, browse to the Hosts page.
Click Host Actions.
Click Set Rack.
Ambari Managing Services

What to do next
Verify rack awareness.
Set the rack id using a custom topology script.................................................................................................
About this task
If you do not want to have Ambari manage the rack information for hosts, you can use a custom topology script. To
do this, you must create your own topology script and manage distributing the script to all hosts.
Note: Ambari Web will not display heatmaps by rack, because Ambari will have no access to host rack
information.
Procedure
Browse to Services > HDFS > Configs.
Modify net.topology.script.file.name to your own custom topology script.
For example: /etc/hadoop/conf/topology.sh.
Distribute that topology script to your hosts.
What to do next
You can now manage the rack mapping information for your script outside of Ambari.
Managing Services..................................................................................................
You use Ambari Web > Services to monitor and manage selected services running in your Hadoop cluster.
Ambari Managing Services

All services installed in your cluster are listed in the leftmost panel:
View service summary.......................................................................................................................................
Use Services > Summary to view the status of service components and metrics.
About this task
In Ambari Web, the Services > Summary pane displays basic information about the operational status of that
service, including any current alerts.
Procedure
In Ambari Web, click a service name from the list of displayed services.
In Summary, basic information about the operational status of that service, including any alerts displays.
Ambari Managing Services

In Ambari Web, click a different service name from the list of displayed services.
Summary refreshes to display information about the different service.
What to do next
click one of the View Host links.
to view components and the host FQDN on which the selected service is running.
Find quick links to service information.............................................................................................................
Use Services > [SERVICE_NAME] > Summary > Quick Links to find more information for each service.
Ambari Managing Services

About this task
The Summary tab for each service lists Quick Links to more information, such as thread stacks, logs, and native
component UIs. For example, you can link to NameNode UI, NameNode Logs, NameNode JMX and Thread Stacks
for HDFS.
Procedure
Browse the Quick Links listed at the right side of Summary to select from the list of links available for each
service.
Example
Link to the native user interface........................................................................................................................ Ambari | Contents | iii
Select Quick Links options to access additional sources of information about a selected service.
About this task
Some services provide a native user interface. For most services, Ambari Web provides links to the native UI and to
other information such as component log files and thread stacks.
Procedure
For a service, browse to Services > Summary > Quick Links.
Quick Links are not available for every service.
On Quick Links, click a native user interface name.
Example
For example, HDFS Quick Links options include the following:
Ambari Managing Services

Add or remove a service widget........................................................................................................................
Use options on Ambari Web > Services > Metrics to manage the metrics visible for a specific service.
About this task
The Ambari Web > Services > Metrics tab displays metrics information using
multiple widgets. You can add and remove widgets from the Metrics tab. HDP core
services currently support this functionality, including HDFS, Hive, HBase, and YARN
services.
Ambari Managing Services

Procedure
On the Metrics tab, either click + to launch the Widget Browser, or click Actions > Browse Widgets.
The Widget Browser displays service widgets available to add to your Services tab, widgets already added to
your dashboard, shared widgets, and widgets you have created. Widgets that are shared are identified by the
Shared icon.
In the Widget Browser, click the Show only my widgets check box.
Only the widgets you have created display on the Metrics tab.
In the Widget Browser, click a green, ADDED checkmark for any widget that displays one.
The widget disappears from the the Metrics tab and no longer shows a green, ADDED checkmark in the Widget
Browser.
In the Widget Browser, for any availble widget not already added to your Metrics tab, click Add.
The widget appears on the the Metries tab and shows a green, ADDED checkmark in the Widget Browser.
What to do next
To remove a widget from the Metries tab, click the edit widget icon
,
then click Delete.

Create a service widget......................................................................................................................................
Use the Widget Browser and the Create Widget wizard to create new widgets that display metrics for a service.
About this task
The Widget Browser displays the widgets available to add to your Services tab, widgets already added to your
dashboard, shared widgets, and widgets you have created. Widgets that are shared are identified by the Shared icon.
The Widget Browser also supports creating and deleting new service widgets.
Ambari Managing Services

Procedure
On the Services tab, either click + to launch the Widget Browser, or click Metrics > Actions menu > Create
Widget.
If the Widget browser is open, click + Create Widget.
a) In the Create Widget wizard, select a widget type.
b) Select metrics and operators to create an expression that defines the metrics to be displayed in the widget.
A preview of the widget is displayed as you build the expression.
c) Enter a name and description for the widget.
d) Optionally, click Share to share the widget.
Sharing the widget makes the widget available to all Ambari users for this cluster. After a widget is shared,
other Ambari Admins or Cluster Operators can modify or delete the widget.
Note: Share cannot be undone.
Delete a service widget......................................................................................................................................
Use the Widget Browser or the edit widget icon options to delete service widgets from a service Metircs tab.
About this task
The Widget Browser displays the widgets available to add to your Metircs tab, widgets already added to your
dashboard, shared widgets, and widgets you have created. Multiple users can view widgets identified by the Shared
icon. The Widget Browser also supports creating and deleting new service widgets.
Procedure
On the Metrics tab, either click + to launch the Widget Browser, or click Metrics > Actions > Create Widget.
Ambari Managing Services

The Widget Browser displays all current service widgets.
In the Widget Browser, click a green, Added checkmark for any widget that displays one.
This removes the widget from the Metrics tab. This does not delete the widget from the Widget Browser.
The widget disappears from the the Metrics tab and no longer shows a green, Added checkmark in the Widget
Browser.
Only for a widget that you created, you can click More... > Delete.
For a shared widget, only an Ambari Admin or Cluster Operator has the Delete option. Deleting a shared widget
removes the widget from all users. Deleting a shared widget cannot be undone.
The widget disappears from the Widget Browser.
What to do next
To remove a widget from the Metries tab, click the edit widget icon
,
then click Delete.
Export widget graph data...................................................................................................................................
Use export options on the Metrics widget dashboard to save service metrics data locally.
About this task
Many of the service metrics widgets support exporting the data represented on the widget graph.You can export the
metrics data from those widget graphs using the Export option.
Ambari Managing Services

Procedure
For a widget on Service > Metrics, click the Edit Widget icon
,
or click the magnify icon,
if displayed.
If the Export icon appears, click it.
Click either Save as CSV or Save as JSON.
A file of the selcted format containing metrics data downloads to your local drive.
Set display timezone...........................................................................................................................................
Each user can set a locale in User Settings.
About this task
You can set a locale that defines the time zone used for displaying metrics data in widget graphs.
Procedure
In the Ambari Web operator menu, click your user name, then click Settings.
In Locale > Timezone, click a time zone option.
Click Save.
Results
The Ambari Web UI reloads. Graphs display the timezone you have saved.
Modify the service metrics dashboard...............................................................................................................
Use [SERVICE_NAME] > Metrics to scan metrics data for services that display metrics.
Depending on the service, the Metrics tab includes widgets populated by default with important service metrics
information to monitor:
Ambari Managing Services

If you have Ambari Metrics service (AMS) installed and are using Apache HDFS, Apache Hive, Apache HBase,
or Apache YARN, you can view a Metrics dashboard for that service. You can add and remove widgets from the
Metrics dashboard, and you can create new widgets and delete widgets. Widgets can be private to you and your
dashboard, or they can be shared in a Widget Browser library. You must have AMS installed to view Metrics for
AMS service.
Related Information
Understanding Ambari Metrics Service
Performing service actions.................................................................................................................................
Use Service > Actions to manage service operations on your cluster.
About this task
Manage a selected service on your cluster by performing service actions.
Procedure
In the Services tab, click Actions.
In Actions, click an option.
Available options depend on the service you have selected
For example, HDFS service action options include:
Ambari Managing Services

Clicking Turn On Maintenance Mode suppresses alerts and status indicator changes generated by the service,
while allowing you to start, stop, restart, move, or perform maintenance tasks on the service.
Start all services..................................................................................................................................................
Use Ambari Web > Services > Start All to start all services at once.
About this task
In Ambari Web > Services you can start, stop, and restart all listed services simultaneously.
Procedure
In Services, click ... and then click Start All.
Ambari Managing Services

All installed services start.
Stop all services..................................................................................................................................................
Use Ambari Web > Services > Stop All to stop all services at once.
About this task
In Ambari Web > Services you can start, stop, and restart all listed services simultaneously.
Procedure
In Services, click ... and then click Stop All.
Ambari Managing Services

All installed services stop.
Add a service......................................................................................................................................................
Use Add Service to deploy additional services in your cluster without interrupting operations.
About this task
The Ambari installation wizard installs all available Hadoop services by default. You can choose to deploy only
some services initially, and then add other services as you need them. For example, many customers deploy only core
Hadoop services initially. The Add Service option enables you to deploy additional services without interrupting
operations in your Hadoop cluster. When you have deployed all available services, the Add Service control display
dims, indicating that it is unavailable. To add a service, follow the steps shown in this example.
Procedure
In Services, click ... > +Add Service.
The Add Service wizard opens.
In the Add Service wizard, click Choose Services.
The Choose Services pane lists those services already added in a shaded background and with checked boxes.
Ambari Managing Services

In Choose Services, click the empty check box next to the service that you want to add. Then, click Next.
Notice that you can also select all services listed by clicking the checkbox next to the Service table column
heading.
The Add Services Wizard indicates hosts on which the master components for a chosen service will be installed.
A service chosen for addition shows a grey check mark.
In Assign Masters, confirm the default host assignment. Alternatively, use the drop-down menu to choose a
different host machine to which master components for your selected service will be added. Then, click Next.
Ambari Managing Services

If you are adding a service that requires slaves and clients, in Assign Slaves and Clients, accept the default
assignment of slave and client components to hosts. Alternatively, select hosts on which you want to install slave
and client components (at least one host for the slave of each service being added). Then, click Next.
Ambari Managing Services

Table 2: Host Roles Required for Added Services
Service Added Host Role Required
YARN NodeManager
HBase RegionServer
In Customize Services, accept the default configuration properties. If necessary, edit any property values
indicated.
a) If necessary, click Override to create a configuration group for this service.
b) Make sure all configurations have been addressed.
Ambari Managing Services

Then, click Next.
In Review, verify that the configuration settings match your intentions. Then, click Deploy.
Monitor the progress of installing, starting, and testing the service. When that finishes successfully, click Next.
Ambari Managing Services

Review the summary display of installation results. Then, click Complete.
10.Review and confirm recommended configuration changes.
What to do next
Restart any other components that have stale configurations as a result of adding services.
Related Information
Review and confirm recommended configuration changes
Restart multiple components..............................................................................................................................
Use a rolling restart to restart multiple components.
About this task
When you restart multiple components, use rolling restarts to distribute the task. A rolling restart stops and then starts
multiple running slave components, such as DataNodes, NodeManagers, RegionServers, or Supervisors, using a batch
sequence. You set rolling restart parameter values to control the number, time between, tolerance for failures, and
limits for restarts of many components across large clusters.
Ambari Managing Services

Important: Rolling restarts of DataNodes should be performed only during cluster maintenance.
Procedure
In Services, click a service name.
In Summary, click a link, such as DataNodes or RegionServers, of any components that you want to restart.
The Hosts page lists any host names in your cluster on which that component resides.
Using the host-level Actions menu, click the name of a slave component option. Then, click Restart.
Review and set values for Rolling Restart Parameters.
Optionally, reset the flag to restart only components with changed configurations.
Click Trigger Rolling Restart.
What to do next
Monitor the progress of the background operations.
Related Information
Monitor background operations
Set rolling restart parameters.............................................................................................................................
You can adjust the default parameter values before starting a rolling restart operation.
About this task
When you choose to restart slave components, you should use parameters to control how restarts of components roll.
Parameter values based on ten percent of the total number of components in your cluster are set as default values. For
example, default settings for a rolling restart of components in a three-node cluster restarts one component at a time,
waits two minutes between restarts, proceeds if only one failure occurs, and restarts all existing components that run
this service.
Before you begin
Initiate a rolling restart.
Ambari Managing Services

Procedure
In the Restart dialog, enter integer, non-zero values for all parameters.
Restart (Batch Size) Number of components to include in each restart batch.
Wait (Time) Time (in seconds) to wait between queuing each batch
of components.
Tolerate up to x failures Total number of restart failures to tolerate, across all
batches, before halting the restarts and not queuing
batches.
If you trigger a rolling restart of components, the default value of Only restart components with stale configs is
true.
If you trigger a rolling restart of services, the default value of Only restart services with stale configs is false.
Change the default value of Only restart components with stale configs, if necessary.
What to do next
Click Trigger Rolling Restart.
Monitor background operations..........................................................................................................................
Use Background Operations to monitor tasks during execution and examime log details, post-completion.
About this task
You can use the Background Operations window to monitor progress and completion of a task that comprises
multiple operations, such as a rolling restart of components. The Background Operations window opens by default
when you run such a task. This topic shows monitoring the progress of a rolling restart as an example.
Procedure
In Background Operations, click the text that describes each operation to show restart operation progress on
each host.
Ambari Managing Services

After operations complete, you can click an operation name link to view log files and any error messages
generated on the selected host.
Optionally, click a host name link to view tasks on that host.
Optionally,click a task name link to view the task log generated during the operation.
You can use the Copy, Open, or Host Logs icons located at the upper-right of the [HOST_NAME] dialog to
copy, open, or view log information generated during the operation.
Ambari Managing Services

This example demonstrates the task log that contains error and output information for the restart NodeManagers
task run on host c7403.ambari.apache.org.
What to do next
You can also select the check box at the bottom of the Background Operations window to hide the Background
Operations dialog during future operations.
Abort a rolling restart.........................................................................................................................................
Use the Abort Operation option to prevent future operations in a batch from running.
About this task
In-progress batch operations display an Abort Operation option when you hover the cursor over the operation
displayed in Background Operations.
Procedure
In the active Background Operations dialog, hover your cursor over a task in-progress.
For example, the in-progress rolling restart batch operation shades blue and displays the Abort operation option
when you hover the cursor over it.
Click Abort operation to stop any future operations in the batch from occurring.
Ambari Managing Services

Click OK to confirm that you want to stop future operations.
Enable Service Auto Start from Ambari Web...................................................................................................
Use Cluster Admin > Service Auto Start to control whether components in a stopped state re-start automatically.
About this task
As a Cluster Administrator or Cluster Operator, you can enable each service in your stack to re-start automatically.
Enabling auto-start for a service causes the ambari-agent to attempt re-starting service components in a stopped state
without manual effort by a user. As a first step, you should enable auto-start for the worker nodes in the core Hadoop
services, the DataNode and NameNode components in YARN and HDFS, for example. You should also enable auto-
start for all components in the SmartSense service. After enabling auto-start, monitor the operating status of your
services on the Ambari Web dashboard. Auto-start attempts do not display as background operations. To manage the
auto-start status for components in a service:
Procedure
In Ambari Web > Cluster Admin, click Service Auto Start.
Auto-Start Settings is enabled by default, but only the Ambari Metrics Collector component is set to auto-start by
default.
To toggle auto-start settings from Enabled to Disabled and back, click the Auto-Start settings button.
To set a componet to restart automatically, click the Auto-Start checkbox for a component.
To set all components to auto-start, click the Auto Start checkbox.
Ambari Managing Services

To clear all pending status changes before saving them, click Cancel.
When you complete changes to your auto-start settings, click Save.
What to do next
To diagnose issues with service components that fail to start, check the ambari agent logs, located at: /var/log/ambari-
agent.log on the component host.
Disable service auto start settings from Ambari Web.......................................................................................
Disable Auto Start Settings to prevent components in a stopped state in your cluster from re-starting automatically.
About this task
As a Cluster Administrator or Cluster Operator, you can enable each component in your cluster to re-start
automatically. Enabling auto-start for a service causes the ambari-agent to attempt re-starting service components in a
stopped state without manual effort by a user. Auto-start attempts do not display as background operations. To disable
Auto-Start Services:
Procedure
In Ambari Web > Cluster Admin, click Service Auto Start.
Ambari Managing Services

Auto-Start Settings is enabled by default, but only the Ambari Metrics Collector component is set to auto-start by
default.
In Auto-Start Settings, click the green Enabled button.
The Auto Start settings button toggles to Disabled.
To clear all pending status changes before saving them, click Cancel.
When you complete changes to your auto-start settings, click Save.
Ambari Managing Services

Remove a service................................................................................................................................................
Use Services > Actions > Delete Service to remove a service from your cluster.
About this task
Important: Removing a service is not reversible and all configuration history will be lost.
Procedure
In Ambari Web, click a service name listed in Services.
Click Actions > Delete Service.
Remove any dependent services, as prompted.
Stop all components for the service, as prompted.
Confirm the removal.
After the service is stopped, you must confirm the removal to proceed.
Bulk add or delete service components.............................................................................................................
Use the Hosts > Actions > [COMPONENT_NAME] > Delete option to delete multiple components in your cluster.
Before you begin
Before adding new components, make sure all hosts have sufficient memory and disk space.
Before deleting service components, you must stop them. Services that support decommissioning should be first
decommissioned, then stopped, then deleted.
Note:
Warning!!Bulk-deleting services that store data, such as datanodes, regionservers, without decommissioning
them first may result in data loss. Deleting more datanodes than the configured dfs.replication.factor, without
first decommissioning them completely, will result in permanent data loss.
About this task
Use the Actions UI control to act on hosts in your cluster. Actions that you perform that comprise more than one
operation, possibly on multiple hosts, are also known as bulk operations. The bulk component management behavior
is similar to individual service component management, so usual best practices apply.
Procedure
In the Hosts page, select or search for multiple hosts.
Using the Actions control, click Selected Hosts > [COMPONENT_NAME] > Delete.
Ambari Managing Services

Click OK to confirm the bulk operation.
What to do next
After adding components, consider adjusting the resource allocations of other components on the same hosts to
accommodate the new component.
Read audit log files............................................................................................................................................
Read the audit logs to assess details of Ambari-managed operations and configuration changes.
About this task
When you use Ambari to perform an operation, such as user login or logout, stopping or starting a service, and adding
or removing a service, Ambari creates an entry in an audit log. By reading the audit logs, you can determine who
performed the operation, when the operation occurred, and other, operation-specific information. When you change
configuration for a service, Ambari creates an entry in the audit log, and creates a specific log file.
Procedure
Fnd the Ambari audit log on your Ambari server host, at:
/var/log/ambari-server/ambari-audit.log
Fnd the Ambari config changes log on your Ambari server host, at:
ambari-config-changes.log
By reading the configuration change log, you can find out even more information about each change. For
example:
2016-05-25 18:31:26,242 INFO - Cluster 'MyCluster' changed by: 'admin';
service_name='HDFS' config_group='default' config_group_id='-1'
version='2'
Enable the Oozie UI...........................................................................................................................................
You must manually create an Ooze UI when using the latest versions of Ambari and HDP.
Ambari Managing Services

About this task
Ext JS is GPL licensed software and is no longer included in builds of HDP 2.6 and higher. Because of this, the
Oozie WAR file is not built to include the Ext JS-based user interface unless Ext JS is manually installed on the
Oozie server. If you add Oozie using Ambari 2.6.1.0 to an HDP 2.6.4 or greater stack, no Oozie UI will be available
by default. If you want an Oozie UI, you must manually install Ext JS on the Oozie server host, then restart Oozie.
During the restart operation, Ambari re-builds the Oozie WAR file and will include the Ext JS-based Oozie UI.
Procedure
Log in to the Oozie Server host.
Download and install the Ext JS package.
CentOS RHEL Oracle Linux 6:
wget http://public-
repo-1.hortonworks.com/HDP-UTILS-
GPL-1.1.0.22/repos/centos6/extjs/
extjs-2.2-1.noarch.rpm
rpm -ivh extjs-2.2-1.noarch.rpm
CentOS RHEL Oracle Linux 7:
wget http://public-
repo-1.hortonworks.com/HDP-UTILS-
GPL-1.1.0.22/repos/centos7/extjs/
extjs-2.2-1.noarch.rpm
rpm -ivh extjs-2.2-1.noarch.rpm
CentOS RHEL Oracle Linux 7 (PPC):
wget http://public-
repo-1.hortonworks.com/HDP-UTILS-
GPL-1.1.0.22/repos/centos7-ppc/
extjs/extjs-2.2-1.noarch.rpm
rpm -ivh extjs-2.2-1.noarch.rpm
SUSE11SP3:
wget http://public-
repo-1.hortonworks.com/HDP-UTILS-
GPL-1.1.0.22/repos/suse11sp3/extjs/
extjs-2.2-1.noarch.rpm
rpm -ivh extjs-2.2-1.noarch.rpm
SUSE11SP4:
wget http://public-
repo-1.hortonworks.com/HDP-UTILS-
GPL-1.1.0.22/repos/suse11sp4/extjs/
extjs-2.2-1.noarch.rpm
rpm -ivh extjs-2.2-1.noarch.rpm
SLES12:
wget http://public-
repo-1.hortonworks.com/HDP-UTILS-
GPL-1.1.0.22/repos/sles12/extjs/
extjs-2.2-1.noarch.rpm
rpm -ivh extjs-2.2-1.noarch.rpm
Ubuntu12:
wget http://public-
repo-1.hortonworks.com/HDP-UTILS-
Ambari Managing Services

GPL-1.1.0.22/repos/ubuntu12/pool/
main/e/extjs/extjs_2.2-2_all.deb
dpkg -i extjs_2.2-2_all.deb
Ubuntu14:
wget http://public-
repo-1.hortonworks.com/HDP-UTILS-
GPL-1.1.0.22/repos/ubuntu14/pool/
main/e/extjs/extjs_2.2-2_all.deb
dpkg -i extjs_2.2-2_all.deb
Ubuntu16:
wget http://public-
repo-1.hortonworks.com/HDP-UTILS-
GPL-1.1.0.22/repos/ubuntu16/pool/
main/e/extjs/extjs_2.2-2_all.deb
dpkg -i extjs_2.2-2_all.deb
Debian6:
wget http://public-
repo-1.hortonworks.com/HDP-UTILS-
GPL-1.1.0.22/repos/debian6/pool/
main/e/extjs/extjs_2.2-2_all.deb
dpkg -i extjs_2.2-2_all.deb
Debian7:
wget http://public-
repo-1.hortonworks.com/HDP-UTILS-
GPL-1.1.0.22/repos/debian7/pool/
main/e/extjs/extjs_2.2-2_all.deb
dpkg -i extjs_2.2-2_all.deb
Debian9:
wget http://public-
repo-1.hortonworks.com/HDP-UTILS-
GPL-1.1.0.22/repos/debian9/pool/
main/e/extjs/extjs_2.2-2_all.deb
dpkg -i extjs_2.2-2_all.deb
Remove the .war file prep file.
rm /usr/hdp/current/oozie-server/.prepare_war_cmd
Restart Oozie Server from the Ambari UI.
Ambari rebuilds the Oozie WAR file.
Enable the Oozie UI on CentOS RHEL Oracle Linux 7 PPC...............................................................
You must manually create an Ooze UI when using the latest versions of Ambari and HDP.
About this task
Ext JS is GPL licensed software and is no longer included in builds of HDP 2.6. Because of this, the Oozie WAR file
is not built to include the Ext JS-based user interface unless Ext JS is manually installed on the Oozie server. If you
add Oozie using Ambari 2.6.1.0 to an HDP 2.6.4 or greater stack, no Oozie UI will be available by default. If you
want an Oozie UI, you must manually install Ext JS on the Oozie server host, then restart Oozie. During the restart
operation, Ambari re-builds the Oozie WAR file and will include the Ext JS-based Oozie UI.
Procedure
Log in to the Oozie Server host.
Ambari Managing Services

Download and install the Ext JS package.
wget http://public-repo-1.hortonworks.com/HDP-UTILS-GPL-1.1.0.22/repos/
centos7-ppc/extjs/extjs-2.2-1.noarch.rpm
rpm -ivh extjs-2.2-1.noarch.rpm
Remove the following file:
rm /usr/hdp/current/oozie-server/.prepare_war_cmd
Restart Oozie Server from Ambari Web.
Ambari rebuilds the Oozie WAR file.
Enable the Oozie UI on CentOS RHEL Oracle Linux 7.......................................................................
You must manually create an Ooze UI when using the latest versions of Ambari and HDP.
About this task
Ext JS is GPL licensed software and is no longer included in builds of HDP 2.6. Because of this, the Oozie WAR file
is not built to include the Ext JS-based user interface unless Ext JS is manually installed on the Oozie server. If you
add Oozie using Ambari 2.6.1.0 to an HDP 2.6.4 or greater stack, no Oozie UI will be available by default. If you
want an Oozie UI, you must manually install Ext JS on the Oozie server host, then restart Oozie. During the restart
operation, Ambari re-builds the Oozie WAR file and will include the Ext JS-based Oozie UI.
Procedure
Log in to the Oozie Server host.
Download and install the Ext JS package.
wget http://public-repo-1.hortonworks.com/HDP-UTILS-GPL-1.1.0.22/repos/
centos7/extjs/extjs-2.2-1.noarch.rpm
rpm -ivh extjs-2.2-1.noarch.rpm
Remove the following file:
rm /usr/hdp/current/oozie-server/.prepare_war_cmd
Restart Oozie Server from Ambari Web.
Ambari rebuilds the Oozie WAR file.
Enable the Oozie UI on Suse11 sp4......................................................................................................
You must manually create an Ooze UI when using the latest versions of Ambari and HDP.
About this task
Ext JS is GPL licensed software and is no longer included in builds of HDP 2.6. Because of this, the Oozie WAR file
is not built to include the Ext JS-based user interface unless Ext JS is manually installed on the Oozie server. If you
add Oozie using Ambari 2.6.1.0 to an HDP 2.6.4 or greater stack, no Oozie UI will be available by default. If you
want an Oozie UI, you must manually install Ext JS on the Oozie server host, then restart Oozie. During the restart
operation, Ambari re-builds the Oozie WAR file and will include the Ext JS-based Oozie UI.
Procedure
Log in to the Oozie Server host.
Download and install the Ext JS package.
wget http://public-repo-1.hortonworks.com/HDP-UTILS-GPL-1.1.0.22/repos/
suse11sp4/extjs/extjs-2.2-1.noarch.rpm
rpm -ivh extjs-2.2-1.noarch.rpm
Remove the following file:
rm /usr/hdp/current/oozie-server/.prepare_war_cmd
Ambari Managing Services

Restart Oozie Server from Ambari Web.
Ambari rebuilds the Oozie WAR file.
Enable the Oozie UI on Suse 11 sp3.....................................................................................................
You must manually create an Ooze UI when using the latest versions of Ambari and HDP.
About this task
Ext JS is GPL licensed software and is no longer included in builds of HDP 2.6. Because of this, the Oozie WAR file
is not built to include the Ext JS-based user interface unless Ext JS is manually installed on the Oozie server. If you
add Oozie using Ambari 2.6.1.0 to an HDP 2.6.4 or greater stack, no Oozie UI will be available by default. If you
want an Oozie UI, you must manually install Ext JS on the Oozie server host, then restart Oozie. During the restart
operation, Ambari re-builds the Oozie WAR file and will include the Ext JS-based Oozie UI.
Procedure
Log in to the Oozie Server host.
Download and install the Ext JS package.
wget http://public-repo-1.hortonworks.com/HDP-UTILS-GPL-1.1.0.22/repos/
suse11sp3/extjs/extjs-2.2-1.noarch.rpm
rpm -ivh extjs-2.2-1.noarch.rpm
Remove the following file:
rm /usr/hdp/current/oozie-server/.prepare_war_cmd
Restart Oozie Server from Ambari Web.
Ambari rebuilds the Oozie WAR file.
Enable the Oozie UI on SLES 12..........................................................................................................
You must manually create an Ooze UI when using the latest versions of Ambari and HDP.
About this task
Ext JS is GPL licensed software and is no longer included in builds of HDP 2.6. Because of this, the Oozie WAR file
is not built to include the Ext JS-based user interface unless Ext JS is manually installed on the Oozie server. If you
add Oozie using Ambari 2.6.1.0 to an HDP 2.6.4 or greater stack, no Oozie UI will be available by default. If you
want an Oozie UI, you must manually install Ext JS on the Oozie server host, then restart Oozie. During the restart
operation, Ambari re-builds the Oozie WAR file and will include the Ext JS-based Oozie UI.
Procedure
Log in to the Oozie Server host.
Download and install the Ext JS package.
wget http://public-repo-1.hortonworks.com/HDP-UTILS-GPL-1.1.0.22/repos/
sles12/extjs/extjs-2.2-1.noarch.rpm
rpm -ivh extjs-2.2-1.noarch.rpm
Remove the following file:
rm /usr/hdp/current/oozie-server/.prepare_war_cmd
Restart Oozie Server from Ambari Web.
Ambari rebuilds the Oozie WAR file.
Enable the Oozie UI on Ubuntu 14.......................................................................................................
You must manually create an Ooze UI when using the latest versions of Ambari and HDP.
Ambari Managing Services

About this task
Ext JS is GPL licensed software and is no longer included in builds of HDP 2.6. Because of this, the Oozie WAR file
is not built to include the Ext JS-based user interface unless Ext JS is manually installed on the Oozie server. If you
add Oozie using Ambari 2.6.1.0 to an HDP 2.6.4 or greater stack, no Oozie UI will be available by default. If you
want an Oozie UI, you must manually install Ext JS on the Oozie server host, then restart Oozie. During the restart
operation, Ambari re-builds the Oozie WAR file and will include the Ext JS-based Oozie UI.
Procedure
Log in to the Oozie Server host.
Download and install the Ext JS package.
wget http://public-repo-1.hortonworks.com/HDP-UTILS-GPL-1.1.0.22/repos/
ubuntu14/pool/main/e/extjs/extjs_2.2-2_all.deb
dpkg -i extjs_2.2-2_all.deb
Remove the following file:
rm /usr/hdp/current/oozie-server/.prepare_war_cmd
Restart Oozie Server from Ambari Web.
Ambari rebuilds the Oozie WAR file.
Enable the Oozie UI on Ubuntu 16.......................................................................................................
You must manually create an Ooze UI when using the latest versions of Ambari and HDP.
About this task
Ext JS is GPL licensed software and is no longer included in builds of HDP 2.6. Because of this, the Oozie WAR file
is not built to include the Ext JS-based user interface unless Ext JS is manually installed on the Oozie server. If you
add Oozie using Ambari 2.6.1.0 to an HDP 2.6.4 or greater stack, no Oozie UI will be available by default. If you
want an Oozie UI, you must manually install Ext JS on the Oozie server host, then restart Oozie. During the restart
operation, Ambari re-builds the Oozie WAR file and will include the Ext JS-based Oozie UI.
Procedure
Log in to the Oozie Server host.
Download and install the Ext JS package.
wget http://public-repo-1.hortonworks.com/HDP-UTILS-GPL-1.1.0.22/repos/
ubuntu16/pool/main/e/extjs/extjs_2.2-2_all.deb
dpkg -i extjs_2.2-2_all.deb
Remove the following file:
rm /usr/hdp/current/oozie-server/.prepare_war_cmd
Restart Oozie Server from Ambari Web.
Ambari rebuilds the Oozie WAR file.
Enable the Oozie UI on Debian 9..........................................................................................................
You must manually create an Ooze UI when using the latest versions of Ambari and HDP.
About this task
Ext JS is GPL licensed software and is no longer included in builds of HDP 2.6. Because of this, the Oozie WAR file
is not built to include the Ext JS-based user interface unless Ext JS is manually installed on the Oozie server. If you
add Oozie using Ambari 2.6.1.0 to an HDP 2.6.4 or greater stack, no Oozie UI will be available by default. If you
want an Oozie UI, you must manually install Ext JS on the Oozie server host, then restart Oozie. During the restart
operation, Ambari re-builds the Oozie WAR file and will include the Ext JS-based Oozie UI.
Ambari Managing Services

Procedure
Log in to the Oozie Server host.
Download and install the Ext JS package.
wget http://public-repo-1.hortonworks.com/HDP-UTILS-GPL-1.1.0.22/repos/
debian9/pool/main/e/extjs/extjs_2.2-2_all.deb
dpkg -i extjs_2.2-2_all.deb
Remove the following file:
rm /usr/hdp/current/oozie-server/.prepare_war_cmd
Restart Oozie Server from Ambari Web.
Ambari rebuilds the Oozie WAR file.

