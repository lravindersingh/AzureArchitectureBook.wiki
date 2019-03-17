:sparkles: **Working with Azure Virtual Machines** :sparkles:
* how to design VM deployments using Availability Sets, fault domains, and update domains. <br/>
* how to create an Availability Set from the Azure Portal, as well as from Azure PowerShell <br/>
* how to design and manage VM Scale Sets from the Azure Portal. <br/>

## Technical requirements
[Download PowerShell](https://github.com/PowerShell/PowerShell/releases)

## Virtual machine series and sizes
### Available VM series and sizes
|Sizes|	Type| Description|
------| ----| --------------- |
|**General purpose** ||Balanced CPU-to-memory ratio. Ideal for testing and development, small to medium databases, and low to medium traffic web servers.|
|**Compute optimized** | |These VMs have a high CPU-to-memory ratio and are suitable for web servers with ***medium traffic, application servers***, and network appliances for nodes in batch processing.|
|**Memory optimized**| |These VMs have a high memory-to-CPU ratio and are suitable for **relational database servers**, medium to large caches, and in-memory analytics.|
|**Storage optimized**||These VMs have high disk throughput and IO and are suitable for ***big data, SQL, and NoSQL databases***.|
|**GPU**||These VMs are targeted for heavy graphic rendering and ***video editing, deep learning applications, and machine learning*** model training. These VMs are available with single or multiple GPUs. |
|**High-performance compute**|| These are the fastest VMs available. They offer the most **powerful CPU with optional high-throughput network interfaces (RDMA)**.||

* [Windows](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/sizes)
* [Linux](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/sizes?toc=%2fazure%2fvirtual-machines%2flinux%2ftoc.json)

### Availability Sets
* __Unplanned hardware maintenance event__: When hardware is ***about to fail***, Azure fires an unplanned hardware maintenance event. Live migration technology is used, which predicts the failure and then moves the VM, the network connections, memory, and storage to different physical machines without disconnecting the client. When your VM is moved, the performance is reduced for a short time because the VM is paused for 30 seconds. Network connections, memory, and open files are still preserved.
* __Unexpected downtime__: The virtual machine is down when this event occurs because Azure needs to ***heal your VM*** inside the same data center. A hardware or physical infrastructure failure often causes this event to happen. 
* __Planned hardware maintenance event__: This type of event is a ***periodic update*** from Microsoft in Azure to improve the platform. Most of these updates don't have a significant impact on the uptime of VMs, but some of them may require a reboot or restart.

## Fault domains and update domains
Fault domains (3 Racks): ![When spreading your VMs over fault domains, your VMs sit over three different racks in the Azure data center. So, in the case of an event or failure on the underlying platform, only one rack gets affected and the other VMs are still accessible.](https://learning.oreilly.com/library/view/architecting-microsoft-azure/9781788991735/assets/9e1f45dc-0099-4de3-a63a-475bbce23614.jpg)
update domains (5 Update domain): ![Update domains are useful in the case of an OS or host update. When you spread your VMs across multiple update domains, one domain will be updated and rebooted while the others remain accessible. ](https://learning.oreilly.com/library/view/architecting-microsoft-azure/9781788991735/assets/f93ad0fd-5a40-408a-9a98-d035d6457e87.jpg)

## Creating highly available virtual machines
VMs can only be added to an Availability Set by creation. When you want to add existing VMs to an Availability Set, this will result in recreating your VMs. This is something to be aware of when designing your solutions.

## VM Scale Sets
VM Scale Sets are used for deploying multiple VMs at once, where keeping all of your VMs in sync is key.
Azure Load Balancer and Azure Autoscaling is added, along with a virtual network and a public IP

![When creating a scale set, a couple of artifacts are created for you automatically. As well as the number of VMs you have specified being added to the set, an Azure Load Balancer and Azure Autoscaling is added, along with a virtual network and a public IP](https://learning.oreilly.com/library/view/architecting-microsoft-azure/9781788991735/assets/64933d23-99da-41c1-81a5-67c7047b130a.png)
### Creating a VM Scale Set from the Azure Portal
#### Accessing your VM Scale Sets
* Connect to VM instances using RDP or SSH
* Connect to VM instances using a jumpbox:
* Connect to VM instances using NAT rules
* Distribute incoming traffic using load balancing:

### VM Scale Set templates
[Simple deployment of a VM Scale Set of Windows VMs behind a load balancer with NAT rules](https://github.com/Azure/azure-quickstart-templates/tree/master/201-vmss-windows-nat) <br/>
[Simple deployment of a VM Scale Set of Linux VMs behind a load balancer with NAT rules](https://github.com/Azure/azure-quickstart-templates/tree/master/201-vmss-linux-nat)  <br/>
[Simple deployment of a VM Scale Set of Linux VMs with a jumpbox](https://github.com/Azure/azure-quickstart-templates/tree/master/201-vmss-linux-jumpbox)  <br/>
[Windows VM Scale Set with Application Gateway Integration](https://github.com/Azure/azure-quickstart-templates/tree/master/201-vmss-windows-app-gateway)  <br/>

## Disaster recovery
### Backup and recovery
The service can back up files, folders, VMs, applications, workloads, system states, and volumes.
Azure Backup consists of the following backup components:
* Azure Backup (MARS) agent:
* Protection for system center Data Protection Manager (DPM) servers: 
* Azure Backup Server
* Azure IaaS VM backup
The prerequisites for backing up virtual machines are described in detail in the following article: https://docs.microsoft.com/en-us/azure/backup/backup-azure-arm-vms-prepare.

### Replication
