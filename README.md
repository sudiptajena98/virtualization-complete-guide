# Virtualization – Notes and Practical Guide

These are my learning notes on virtualization. I have covered the basic concepts, types of virtualization, virtual machines, hypervisors and practical server setup using VirtualBox and Ubuntu Server.

## Topics Covered

1. What is Virtualization?
2. Physical Computer vs Virtual Computer
3. Types of Virtualization
4. What is a Virtual Machine?
5. What is a Hypervisor?
6. Type 1 vs Type 2 Hypervisor
7. Host OS vs Guest OS
8. CPU, RAM and Storage Allocation
9. VirtualBox Installation
10. Server Virtualization – Practical Setup
11. Important Virtualization Terms
12. Advantages and Disadvantages

---

## 1. What is Virtualization?

**Virtualization is a technology that allows us to create multiple virtual computers using one physical computer.**

### Simple Example

Suppose I have one Windows laptop. Using virtualization, I can create multiple virtual machines on that same laptop.

- VM 1 – Windows
- VM 2 – Ubuntu Linux
- VM 3 – Ubuntu Server

This means I can use different operating systems without buying separate computers.

**Remember:** One Physical Computer → Multiple Virtual Computers.

### Why do we use Virtualization?

- To save money on hardware.
- To run multiple operating systems on one computer.
- To test applications in different environments.
- To create virtual servers.
- To use hardware resources efficiently.
- To keep testing environments separate.

---

## 2. Physical Computer vs Virtual Computer

### Physical Computer

A physical computer is a real computer that we can see and touch.

Examples:
- Laptop
- Desktop
- Physical Server

### Virtual Computer

A virtual computer is created using software. It works like a real computer but runs inside another physical computer.

Examples:
- Ubuntu VM
- Windows VM
- Linux VM

| Physical Computer | Virtual Computer |
|---|---|
| Real computer | Created using software |
| Has physical hardware | Uses virtual hardware |
| Has its own CPU and RAM | Uses resources from the physical computer |
| Needs physical space | Runs inside a physical computer |
| Example: Laptop | Example: Ubuntu VM |

---

## 3. Types of Virtualization

There are different types of virtualization used in IT.

| Type | Meaning | Example |
|---|---|---|
| Hardware Virtualization | Creates virtual computers using hardware resources | VirtualBox |
| Server Virtualization | Runs multiple virtual servers on one physical server | VMware ESXi |
| Desktop Virtualization | Allows users to access virtual desktops | VDI |
| Operating System Virtualization | Runs isolated containers using the same OS kernel | Docker |
| Storage Virtualization | Combines multiple storage devices into one logical storage system | Storage Pools |
| Network Virtualization | Creates virtual networks using software | VLAN, Virtual Switch |
| Application Virtualization | Runs applications in isolated environments | Microsoft App-V |

### 3.1 Hardware Virtualization

It allows us to create virtual machines using the resources of a physical computer.

**Example:** Creating an Ubuntu virtual machine using VirtualBox.

### 3.2 Server Virtualization

It allows us to run multiple virtual servers on a single physical server.

**Example:**

One physical server can run:
- Web Server
- Database Server
- Application Server

### 3.3 Desktop Virtualization

It allows users to access their desktop environment remotely.

**Example:** Employees accessing their office desktop from another computer.

### 3.4 Operating System Virtualization

It allows multiple isolated containers to run using the same operating system kernel.

**Example:** Docker containers.

### 3.5 Storage Virtualization

It combines storage from multiple physical devices and makes it available as one logical storage system.

### 3.6 Network Virtualization

It allows us to create and manage virtual networks using software.

### 3.7 Application Virtualization

It allows applications to run in an isolated environment without traditional installation directly into the host OS.

---

## 4. What is a Virtual Machine (VM)?

**A Virtual Machine is a computer created using software that behaves like a real computer.**

A VM has its own:
- CPU (Virtual Processor)
- RAM (Virtual Memory)
- Hard Disk (Virtual Storage)
- Network Adapter
- Operating System

### Example

My laptop runs Windows 11.

I install VirtualBox and create a virtual machine. Inside that VM, I install Ubuntu Linux.

Now I can use both Windows and Ubuntu on the same laptop.

---

## 5. What is a Hypervisor?

**A Hypervisor is software that creates and manages virtual machines.**

It manages and distributes the physical computer's resources among different virtual machines.

### Examples

- Oracle VirtualBox
- VMware ESXi
- Microsoft Hyper-V
- KVM

**Easy to remember:** Hypervisor = Software that manages Virtual Machines.

---

## 6. Type 1 vs Type 2 Hypervisor

There are two main types of hypervisors.

### Type 1 – Bare Metal Hypervisor

A Type 1 hypervisor runs directly on physical hardware.

Examples:
- VMware ESXi
- Microsoft Hyper-V
- KVM

Architecture:

```text
Physical Hardware
       |
       v
   Hypervisor
       |
   -----------
   |    |    |
  VM1  VM2  VM3
```

### Type 2 – Hosted Hypervisor

A Type 2 hypervisor runs as software inside an existing operating system.

Examples:
- Oracle VirtualBox
- VMware Workstation

Architecture:

```text
Physical Hardware
       |
       v
    Host OS
       |
       v
   Hypervisor
       |
   -----------
   |    |    |
  VM1  VM2  VM3
```

### Difference

| Type 1 | Type 2 |
|---|---|
| Runs directly on hardware | Runs inside an existing OS |
| Also called Bare Metal | Also called Hosted |
| Common in server environments | Common on personal computers |
| Example: VMware ESXi | Example: VirtualBox |
| Example: KVM | Example: VMware Workstation |

---

## 7. Host OS vs Guest OS

### Host OS

The operating system installed on the actual physical computer is called the Host OS.

**Example:** Windows 11 on my laptop.

### Guest OS

The operating system installed inside a virtual machine is called the Guest OS.

**Example:** Ubuntu Linux inside VirtualBox.

### Difference

| Host OS | Guest OS |
|---|---|
| Runs on the physical computer | Runs inside a virtual machine |
| Manages the physical computer | Runs using virtual hardware |
| Example: Windows 11 | Example: Ubuntu |
| Installed on physical storage | Installed on a virtual disk |

### Real-Life Example

My laptop runs Windows 11.

I install VirtualBox and create an Ubuntu VM.

- Windows 11 = Host OS
- Ubuntu = Guest OS

---

## 8. CPU, RAM and Storage Allocation

When creating a virtual machine, we need to assign some resources from our physical computer.

| Resource | Meaning | Example |
|---|---|---|
| CPU | Processing power | 2 Virtual CPUs |
| RAM | Temporary memory | 4 GB |
| Storage | Space for OS and files | 25 GB |

### Example

Suppose my laptop has:

- CPU: 8 cores
- RAM: 16 GB
- Storage: 512 GB

I create one virtual machine with:

- CPU: 2 cores
- RAM: 4 GB
- Storage: 25 GB

The VM uses these resources from my physical laptop.

**Note:** Do not allocate all your CPU and RAM to virtual machines. Keep enough resources available for your main operating system.

---

# 9. VirtualBox Practical Installation

## What is VirtualBox?

Oracle VirtualBox is free and open-source software that allows us to create and run virtual machines on our computers.

### Step 1: Check Laptop Requirements

For this learning setup, these are recommended:

- RAM: 8 GB or more.
- Free Storage: At least 30 GB.
- CPU: Intel VT-x or AMD-V support.
- OS: Windows 10/11 (64-bit).

Make sure virtualization is enabled in BIOS/UEFI if required.

### Step 2: Download VirtualBox

1. Open the official website:

   https://www.virtualbox.org/wiki/Downloads

2. Select Windows Hosts.
3. Download the installer.
4. Run the installer.
5. Complete the installation.

### Step 3: Download Ubuntu Server

1. Open:

   https://ubuntu.com/download/server

2. Download the Ubuntu Server ISO file.
3. Save it on your computer.

**What is an ISO file?**

An ISO file contains the installation image of an operating system. We use it to install Ubuntu inside a virtual machine.

### Step 4: Create a Virtual Machine

1. Open VirtualBox.
2. Click New.
3. Enter the VM name: `Ubuntu-Server`.
4. Select the Ubuntu Server ISO file.
5. Select Linux as the OS type if prompted.
6. Assign RAM: 2–4 GB.
7. Assign CPU: 2 cores.
8. Create a virtual hard disk: 25 GB.
9. Click Finish.

### Step 5: Install Ubuntu Server

1. Select your VM.
2. Click Start.
3. Select Install Ubuntu Server.
4. Choose your language.
5. Configure the keyboard.
6. Configure networking using DHCP.
7. Select the VM's virtual disk.
8. Create a username and password.
9. Enable OpenSSH Server if available.
10. Complete the installation.
11. Restart the VM.
12. Log in with your username and password.

**Important:** Install Ubuntu on the virtual disk, not on your actual Windows hard disk.

---

# 10. Server Virtualization – Practical Setup

## What is Server Virtualization?

**Server Virtualization allows us to create multiple virtual servers on one physical server using a hypervisor.**

### Example

Suppose a company has one physical server.

Instead of buying three separate physical servers, it can create three virtual servers.

```text
          Physical Server
                 |
                 v
             Hypervisor
                 |
       ---------------------
       |         |         |
       v         v         v
    Web VM   Database VM  App VM
       |         |         |
     Nginx     MySQL     Node.js
```

### Why do we use Server Virtualization?

1. Saves hardware costs.
2. Runs multiple servers on one machine.
3. Reduces physical space.
4. Makes server management easier.
5. Keeps different server environments separate.
6. Makes backup and recovery easier.
7. Improves hardware utilization.

## Practical: Create My Own Virtual Web Server

For this practical, I will use:

- Physical Computer: Windows Laptop
- Hypervisor: VirtualBox
- Guest OS: Ubuntu Server
- Web Server: Nginx

### Step 1: Create Ubuntu Server VM

Follow Section 9 to create and install Ubuntu Server.

Use these example settings:

| Setting | Value |
|---|---|
| VM Name | Ubuntu-Server |
| OS | Ubuntu Server |
| CPU | 2 Cores |
| RAM | 2–4 GB |
| Storage | 25 GB |
| Network | NAT |

### Step 2: Log in to Ubuntu Server

After installation, log in using your Ubuntu username and password.

You will see the Ubuntu command-line terminal.

### Step 3: Update Ubuntu

Run:

```bash
sudo apt update
```

This updates the package information.

Now run:

```bash
sudo apt upgrade -y
```

This upgrades the installed packages.

### Step 4: Install Nginx

Nginx is web server software used to serve websites and web applications.

Run:

```bash
sudo apt install nginx -y
```

### Step 5: Start Nginx

Run:

```bash
sudo systemctl start nginx
```

Enable Nginx to start automatically when Ubuntu boots:

```bash
sudo systemctl enable nginx
```

Check whether Nginx is running:

```bash
sudo systemctl status nginx
```

If everything is working, you should see:

```text
Active: active (running)
```

### Step 6: Check the Server IP Address

Run:

```bash
hostname -I
```

This displays the IP address assigned to your Ubuntu VM.

Example:

```text
10.0.2.15
```

Your actual IP address may be different.

### Step 7: Configure Port Forwarding in VirtualBox

With the default NAT network, your VM can access the internet, but Windows cannot normally access the VM's web server directly.

We can solve this using port forwarding.

1. Shut down the Ubuntu VM.
2. Open VirtualBox.
3. Select Ubuntu-Server.
4. Open Settings.
5. Select Network.
6. Keep Attached to as NAT.
7. Expand Advanced.
8. Click Port Forwarding.
9. Add a new rule:

| Field | Value |
|---|---|
| Name | Nginx |
| Protocol | TCP |
| Host IP | 127.0.0.1 |
| Host Port | 8080 |
| Guest IP | Leave blank |
| Guest Port | 80 |

10. Save the settings.
11. Start the Ubuntu VM again.

### Step 8: Open the Web Server

Open your Windows browser.

Enter:

```text
http://127.0.0.1:8080
```

You should see the default Nginx welcome page.

This means your Ubuntu virtual machine is successfully running a web server.

### Step 9: Create Your Own HTML Page

Open the Ubuntu terminal and run:

```bash
sudo nano /var/www/html/index.html
```

Add this HTML code:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Virtual Server</title>
</head>
<body>
    <h1>Welcome to My Virtual Server!</h1>
    <p>This website is running on Ubuntu Server.</p>
</body>
</html>
```

Save the file:

1. Press Ctrl + O.
2. Press Enter.
3. Press Ctrl + X.

Now open your Windows browser again:

```text
http://127.0.0.1:8080
```

You should see your own webpage.

### Step 10: Create Multiple Virtual Servers

Now we can create two more Ubuntu Server VMs in VirtualBox.

| VM | Purpose | Software |
|---|---|---|
| VM 1 | Web Server | Nginx |
| VM 2 | Database Server | MySQL |
| VM 3 | Application Server | Node.js |

Architecture:

```text
              Windows Laptop
             (Physical Computer)
                     |
                     v
                 VirtualBox
                 Hypervisor
                     |
          -----------------------
          |          |          |
          v          v          v
       Web VM     Database VM  App VM
          |          |          |
        Nginx       MySQL      Node.js
```

**Note:** These are separate virtual machines. To make them communicate, configure their virtual networking appropriately. Also, give each VM enough CPU, RAM and storage.

Now we have learned how to create and use a virtual web server on a Windows laptop.

---

# 11. Important Virtualization Terms

| Term | Meaning |
|---|---|
| Physical Machine | Actual computer |
| Virtual Machine | Computer created using software |
| Hypervisor | Software that manages virtual machines |
| Host OS | OS installed on physical computer |
| Guest OS | OS installed inside a VM |
| CPU Virtualization | Assigning virtual CPU resources |
| Memory Virtualization | Assigning virtual RAM |
| Storage Virtualization | Managing storage resources virtually |
| Network Virtualization | Creating virtual networks |
| Snapshot | Saves the state of a VM |
| Clone | Copy of an existing VM |
| ISO Image | Operating system installation image |
| VDI | VirtualBox virtual disk image format |

---

# 12. Advantages and Disadvantages

## Advantages

1. Saves money.
2. Reduces hardware requirements.
3. Runs multiple operating systems.
4. Helps in software testing.
5. Improves hardware utilization.
6. Provides isolated environments.
7. Makes backup and recovery easier.
8. Useful in cloud computing.

## Disadvantages

1. Requires sufficient RAM and CPU.
2. Running multiple VMs can reduce performance.
3. Requires technical knowledge.
4. Physical hardware failure can affect multiple VMs.
5. Managing many VMs can become complex.

---

# 13. Conclusion

Virtualization is an important technology used in modern IT companies and data centers.

It helps us create multiple virtual computers and servers using one physical computer.

It is commonly used in:

- Software Development
- Server Management
- Cloud Computing
- Data Centers
- Application Testing
- IT Infrastructure

## What I Learned

- What is Virtualization?
- Physical Computer vs Virtual Computer.
- Types of Virtualization.
- Virtual Machines and Hypervisors.
- Type 1 vs Type 2 Hypervisor.
- Host OS vs Guest OS.
- CPU, RAM and Storage Allocation.
- VirtualBox Installation.
- Ubuntu Server Installation.
- Nginx Installation.
- Creating and running a virtual web server.

## Useful Resources

- VirtualBox: https://www.virtualbox.org/
- Ubuntu Server: https://ubuntu.com/server
- Ubuntu Documentation: https://documentation.ubuntu.com/server/
- Nginx Documentation: https://nginx.org/en/docs/
- Docker Documentation: https://docs.docker.com/

---

**These notes are part of my virtualization learning journey.**
