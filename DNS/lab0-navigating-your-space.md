![LKNOG Logo](../../assets/lknog-logo.png)

# Lab Introduction and Environment Setup

**LKNOG10 — Internet Identifiers Workshop**  
**Lab Platform:** [https://lk.te-labs.training/](https://lk.te-labs.training/)

---

## 1. Introduction

This document introduces the virtual lab environment used throughout the LKNOG10 Internet Identifiers workshop.

Participants will access the practical lab environment through the TE Labs platform. The platform provides access to individual, group-based network environments containing Linux-based systems, DNS servers, and network devices.

Each participant will be assigned to a specific group. The group number determines which virtual lab environment they should access.

**Lab portal:** https://lk.te-labs.training/

## 2. Accessing the Virtual Lab Environment

### Step 1 — Open the Lab Portal

Open a web browser and navigate to:

https://lk.te-labs.training/

The landing page displays a list of numbered lab environments.

### Step 2 — Select Your Assigned Group

Each participant must identify their assigned group number before accessing the environment.

1. Locate your assigned group number on the landing page.
2. Click the corresponding number.
3. The platform will open the terminal session associated with that group.
4. Wait for the terminal interface to load.

**Important:** Make sure you select the number assigned to your group. Do not select another group's environment.

### Landing Page

The following screenshot shows the TE Labs landing page, where participants can select their assigned lab environment.

![TE Labs Virtual Lab Landing Page](../../assets/te-labs-landing-page.png)

*Figure 1: TE Labs virtual lab landing page. Select the numbered environment corresponding to your assigned group.*

### Step 3 — Access the Terminal

After selecting your group number, the platform opens a terminal session in a new window or browser tab.

The terminal provides access to a Linux-based command-line environment.

Participants will use this terminal to execute commands, inspect network configurations, perform DNS queries, and interact with the systems assigned to their group.

**Note:** The terminal is accessed through the browser. You do not need to install a separate Linux operating system on your personal computer to use the provided lab environment.

## 3. Command-Line Conventions

Throughout this lab, commands use the following conventions:

| Symbol | Description |
|---|---|
| `$` | Execute the command as a general user (non-root). |
| `#` | Execute the command as the root user. |
| `rtrX>` | Execute commands on remote network equipment. |
| `mysql>` | Execute commands within a specific application or program. |

**Note:** Unless otherwise specified, all commands in this lab should be executed as a general user.

### Understanding the Terminal Prompts

For example:

**General user:**
```bash
$ hostname
```

**Root user:**
```bash
# systemctl status bind9
```

**Router command-line interface:**
```text
rtrX>
```

**MySQL command-line interface:**
```sql
mysql>
```

The command prompt indicates the environment in which a command should be executed. Do not execute router commands in the Linux shell or Linux commands in the router CLI.

## 4. Lab Environment

The workshop uses a group-based network topology. Each group is assigned its own network environment, with devices connected through different network segments.

The following equipment and systems are used during the workshop.

| Component | Hostname | IPv4 Address |
|---|---|---|
| Router | `rtrX` | Multiple interfaces |
| Client | `grpX-cli` | `100.100.X.2` |
| Primary Authoritative DNS Server | `grpX-soa` | `100.100.X.66` |
| DNS Resolver 1 | `grpX-resolv1` | `100.100.X.67` |
| DNS Resolver 2 | `grpX-resolv2` | `100.100.X.68` |
| Secondary Authoritative DNS Server 1 | `grpX-ns1` | `100.100.X.130` |
| Secondary Authoritative DNS Server 2 | `grpX-ns2` | `100.100.X.131` |

**Understanding `X`:**

The character `X` represents your assigned group number.

For example, if you belong to Group 5:

- `grpX-cli` becomes `grp5-cli`.
- `grpX-resolv1` becomes `grp5-resolv1`.
- `100.100.X.67` becomes `100.100.5.67`.

Always replace `X` with your assigned group number when working with hostnames and IP addresses.

## 5. Understanding the Network Topology

The following diagram illustrates the network architecture used for each group.

![grpX Network Topology](../../assets/grpX-network-topology.png)

*Figure 2: grpX network topology.*

The lab environment is divided into several network segments. Each segment serves a different purpose.

### 5.1 LAN — Client Network

**Network:** `100.100.X.0/26`

The LAN segment contains the client machine used by participants to perform practical activities.

| Device | IPv4 Address |
|---|---|
| Router interface | `100.100.X.1` |
| Client (`grpX-cli`) | `100.100.X.2` |

The client machine is the primary workstation from which participants can execute commands and access other systems within the lab network.

### 5.2 INT — Internal Network

**Network:** `100.100.X.64/26`

The internal network contains the primary authoritative DNS server and the recursive DNS resolvers.

| Device | IPv4 Address |
|---|---|
| Router interface | `100.100.X.65` |
| Primary authoritative server (`grpX-soa`) | `100.100.X.66` |
| Resolver 1 (`grpX-resolv1`) | `100.100.X.67` |
| Resolver 2 (`grpX-resolv2`) | `100.100.X.68` |

This segment is used for internal DNS operations and resolver-related activities.

### 5.3 DMZ — Demilitarized Zone

**Network:** `100.100.X.128/26`

The DMZ contains the secondary authoritative DNS servers.

| Device | IPv4 Address |
|---|---|
| Router interface | `100.100.X.129` |
| Secondary DNS server 1 (`grpX-ns1`) | `100.100.X.130` |
| Secondary DNS server 2 (`grpX-ns2`) | `100.100.X.131` |

This segment hosts the secondary authoritative DNS infrastructure used during DNS configuration and zone-transfer exercises.

### 5.4 bb-net — Backbone Network

The backbone network provides connectivity between the group router and the external network infrastructure.

The topology identifies this network using the address range:

- IPv4: `100.64.1.x/22`
- IPv6: As indicated in the topology diagram.

### 5.5 Router (`rtrX`)

The router connects the different network segments and provides routing between them.

The router interfaces shown in the topology are:

| Network Segment | Router IPv4 Address |
|---|---|
| LAN | `100.100.X.1` |
| INT | `100.100.X.65` |
| DMZ | `100.100.X.129` |
| bb-net | Group-specific address |

## 6. Lab Addressing Scheme

The overall lab address space is based on:

| Address Family | Address Space |
|---|---|
| IPv4 | `100.64.0.0/10` |
| IPv6 | As indicated in the supplied network topology |

Each group operates within its assigned address ranges.

The following IPv4 network segments are used:

| Network Segment | Network Address | Prefix Length |
|---|---|---|
| LAN | `100.100.X.0` | `/26` |
| INT | `100.100.X.64` | `/26` |
| DMZ | `100.100.X.128` | `/26` |

**Important:** Use the addressing information assigned to your group. Do not use IP addresses belonging to another group's environment.

## 7. Initial Environment Verification

After accessing your assigned terminal, it is good practice to verify that you are connected to the expected Linux system.

The following commands can be used for initial inspection.

### 7.1 Check the Hostname

```bash
$ hostname
```

This displays the hostname of the system you are currently accessing.

For example:

```text
grpX-cli
```

### 7.2 Check Network Interfaces

```bash
$ ip addr
```

This displays the network interfaces and their assigned IP addresses.

For a shorter output:

```bash
$ ip -br addr
```

### 7.3 Check the Routing Table

```bash
$ ip route
```

This displays the system's routing table, including its configured routes and default gateway.

**Note:** These are initial inspection commands. Follow the relevant lab instructions before making any network configuration changes.

## 8. Important Guidelines

- Always access the group assigned to you.
- Use the correct hostname and IP address for your group.
- Pay attention to the command prompt before executing commands.
- Unless explicitly instructed otherwise, execute Linux commands as a general user.
- Do not modify configurations on other groups' systems.
- Follow the instructor's instructions during practical activities.
- Keep your terminal session open while performing the exercises, unless instructed otherwise.

## 9. Ready to Begin

Once you have successfully accessed your assigned terminal and identified your group environment, you are ready to proceed with the practical exercises.

The subsequent lab guides will provide the commands, configuration steps, and verification procedures required for each activity.

**Happy learning!**
