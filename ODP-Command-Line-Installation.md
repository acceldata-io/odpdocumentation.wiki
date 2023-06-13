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

