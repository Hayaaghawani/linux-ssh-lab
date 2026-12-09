# linux-ssh-lab
Hands-on Linux SSH configuration and key-based authentication lab.

## 1. Lab Environment

### 1.1 Host Machine

The host machine is the physical computer running the native operating system. It provides the hardware resources required to run virtual machines.

In this lab, VMware Workstation is used as the hypervisor to create and manage virtual machines on top of the host operating system.

### 1.2 Virtual Machines

Two virtual machines (VMs) were created using Ubuntu 24. Each VM runs as an independent system with its own operating system, network configuration, and allocated hardware resources.

The resources allocated to each VM are:

| Resource | VM1 | VM2 |
|---|---:|---:|
| Operating System | Ubuntu 24 | Ubuntu 24 |
| Disk Storage | 20 GB | 20 GB |
| RAM | 4 GB | 4 GB |
| CPU Cores | 2 | 4 |

### 1.3 Lab Objective

The purpose of creating two virtual machines is to simulate communication between two independent Linux servers.

The main objective of this lab is to establish SSH communication between the two machines, configure key-based authentication, and enable passwordless SSH access in both directions:

- VM1 → VM2
- VM2 → VM1

This setup provides a practical introduction to remote server access and SSH authentication.

### 1.4 Identifying the Machines and Their IP Addresses

The following Linux commands were used on each virtual machine:

```bash
hostname
ip addr
```

- `hostname`: Displays the hostname of the current machine.
- `ip addr`: Displays the network interfaces and their assigned IP addresses.

The IP addresses are required to establish SSH connections between the virtual machines.

**VM1 Network Configuration**

![VM1 hostname and network interfaces](screenshots/image1.png)

**VM2 Network Configuration**

![VM2 hostname and network interfaces](screenshots/image2.png)