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

## 2. SSH Fundamentals and Installation

### 2.1 What is SSH?

SSH (Secure Shell) is a cryptographic network protocol that allows users to securely access, control, and transfer files between remote machines over an unsecured network.

It provides an encrypted communication channel, protecting the exchanged information from being easily intercepted or read by unauthorized parties.

SSH is commonly used for remotely managing Linux servers without requiring direct physical access.

### 2.2 SSH Client vs. SSH Server

SSH communication involves two roles:

- **SSH Client:** The machine initiating the connection to access another remote machine.
- **SSH Server:** The machine receiving the incoming SSH connection and providing remote access.

In this lab:

- When VM1 connects to VM2, VM1 acts as the SSH client and VM2 acts as the SSH server.
- When VM2 connects to VM1, their roles are reversed.

Therefore, both virtual machines need to support both roles.

### 2.3 Installing OpenSSH Server

To allow a machine to receive incoming SSH connections, the OpenSSH server package must be installed.

The following command was executed on both VMs:

```bash
sudo apt update
sudo apt install openssh-server -y
```

Installing the package provides the SSH server functionality required to accept remote connections.

### 2.4 Starting and Enabling the SSH Service

After installation, the SSH service was started and enabled using:

```bash
sudo systemctl enable --now ssh
```

This command performs two operations:

- `start`: Starts the SSH service immediately.
- `enable`: Configures the service to start automatically when the system boots.

The `--now` option combines both operations into one command.

To verify that the service is running:

```bash
sudo systemctl status ssh
```

### 2.5 Understanding Port 22

SSH uses TCP port **22** by default.

The SSH server listens for incoming connections on this port, while the SSH client connects to it when establishing a connection.

For example:

```bash
ssh username@192.168.217.130
```

By default, the client attempts to connect to port 22 on the specified IP address.

**Note:** Port 22 is the default SSH port, but it can be changed through the SSH server configuration.
## 3. First SSH Connection and Key-Based Authentication

### 3.1 Establishing an SSH Connection

To connect to a remote machine, the following command is used:

```bash
ssh username@server_ip
```

For example, connecting from the host machine to VM1:

```bash
ssh haya@192.168.217.129
```

This initiates an SSH connection to the specified machine using its IP address and username.
### 3.2 Password-Based vs. Key-Based Authentication

SSH supports different authentication methods. Two common methods are:

- **Password-based authentication:** The user provides the remote account's password to authenticate.
- **Public-key authentication:** The client uses its private key to prove its identity, while the server checks the corresponding public key stored in the user's `~/.ssh/authorized_keys` file.

Although password authentication is still supported, public-key authentication is commonly preferred for server administration because:

- It avoids repeatedly entering account passwords.
- The private key remains on the client and is never sent to the server.
- It can provide stronger authentication, especially when the private key is protected with a passphrase.
- It is more suitable for automated workflows and managing access across multiple servers.

**In this lab, we use SSH public-key authentication to establish connections between the machines.**
### 3.3 Understanding known_hosts

When connecting to a server for the first time, SSH displays a message asking the client to verify the server's identity through its host key fingerprint.

After accepting the fingerprint, SSH stores the server's host key in the client's `~/.ssh/known_hosts` file.

During future connections, SSH uses this file to recognize previously trusted servers and detect unexpected changes to their host keys.

**Purpose:** `known_hosts` helps the client verify the identity of the server it is connecting to.

### 3.4 Generating SSH Key Pairs

Instead of relying on account-password authentication, SSH supports public-key authentication using asymmetric cryptography.

In this lab, an Ed25519 key pair was generated using:

```bash
ssh-keygen -t ed25519
```

This generates two files:

- `id_ed25519`: The private key, which must remain securely stored on the client machine.
- `id_ed25519.pub`: The public key, which can be shared with the remote server.

### 3.5 Understanding authorized_keys

To authorize a client to connect using its key pair, its public key must be added to the remote user's `~/.ssh/authorized_keys` file.

The process involves:

1. Generating a key pair on the client machine.
2. Displaying the public key using `cat ~/.ssh/id_ed25519.pub`.
3. Copying the public key to the remote server.
4. Adding it to the server's `authorized_keys` file.

The server uses this file to determine which public keys are authorized to authenticate to that user account.

**Purpose:** `authorized_keys` defines which clients are allowed to access the account through public-key authentication.

### 3.6 How Public-Key Authentication Works

When a client initiates an SSH connection:

1. The server checks whether the client's public key is listed in `authorized_keys`.
2. The client proves possession of the corresponding private key through a cryptographic signature.
3. The server verifies this proof using the public key.
4. If verification succeeds, the client is authenticated.

This allows the client to authenticate without entering the remote account password.

### 3.7 Difference Between known_hosts and authorized_keys

Although both files are related to SSH authentication and trust, they serve different purposes:

| File | Location | Purpose |
|---|---|---|
| `known_hosts` | Client | Stores trusted server host keys. |
| `authorized_keys` | Server | Stores public keys of clients authorized to access the account. |

In short:

- `known_hosts`: The client verifies the server.
- `authorized_keys`: The server authorizes the client.

## 4. Configuring Bidirectional SSH Key-Based Authentication

The objective of this section is to configure both virtual machines to communicate with each other using SSH public-key authentication.

Each machine will have its own key pair, and its public key will be added to the receiving machine's `authorized_keys` file.

### 4.1 Configuring VM1 → VM2

**Step 1: Generate an SSH key pair on VM1**

```bash
ssh-keygen -t ed25519
```

The command generates a private key (`id_ed25519`) and a public key (`id_ed25519.pub`).

**Step 2: Display the public key**

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the entire public key output.

**Step 3: Add the public key to VM2**

Open VM2 through the VMware console and execute:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
```

Paste VM1's public key into the file, then save and exit using `Ctrl + O`, Enter, and `Ctrl + X`.

Set the file permissions:

```bash
chmod 600 ~/.ssh/authorized_keys
```

**Step 4: Test the connection**

From VM1, execute:

```bash
ssh haya2@192.168.217.130
```

If configured correctly, VM1 should connect to VM2 without requiring VM2's account password.

**VM1 → VM2 Connection**

![Successful SSH connection from VM1 to VM2](screenshots/03-vm1-to-vm2.png)

### 4.2 Configuring VM2 → VM1

To establish the reverse connection, the same process is repeated in the opposite direction.

**Step 1: Generate an SSH key pair on VM2**

```bash
ssh-keygen -t ed25519
```

**Step 2: Display VM2's public key**

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the entire public key output.

**Step 3: Add the public key to VM1**

Open VM1 through the VMware console and execute:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
```

Paste VM2's public key on a new line, preserving VM1's existing authorized keys.

Save and exit, then set the file permissions:

```bash
chmod 600 ~/.ssh/authorized_keys
```

**Step 4: Test the reverse connection**

From VM2, execute:

```bash
ssh haya@192.168.217.129
```

If configured correctly, VM2 should connect to VM1 without requiring VM1's account password.

**VM2 → VM1 Connection**

![Successful SSH connection from VM2 to VM1](screenshots/04-vm2-to-vm1.png)

### 4.3 Understanding Bidirectional Authentication

Each machine maintains its own private key and authorizes the other machine's public key.

| Connection | Public key location |
|---|---|
| VM1 → VM2 | VM2's `authorized_keys` |
| VM2 → VM1 | VM1's `authorized_keys` |

This configuration establishes bidirectional SSH access using independent key pairs, without requiring interactive account-password authentication for either connection.