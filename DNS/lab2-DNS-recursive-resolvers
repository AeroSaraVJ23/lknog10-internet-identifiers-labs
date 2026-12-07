![LKNOG Logo](../assets/lknog-logo.png)

# LKNOG10 Internet Identifiers Workshop – Colombo, Sri Lanka

**Lab 02: Setting Up DNS Recursive Resolvers**

**Workshop Facilitator:** Champika Wijayatunga

---

## Introduction

This lab focuses on setting up and configuring DNS recursive resolvers using two commonly deployed DNS server implementations:

- **BIND9** – developed by ISC (Internet Systems Consortium).
- **Unbound** – developed by NLnet Labs.

Participants will configure both DNS resolvers, validate their configurations, verify service availability, and perform DNS queries to examine DNSSEC validation behaviour.

## Goals

By completing this lab, participants will be able to:

1. Configure a recursive DNS resolver using BIND9.
2. Configure a recursive DNS resolver using Unbound.
3. Validate DNS server configurations and verify service status.
4. Test DNS resolution and DNSSEC validation.
5. Understand the `AD` (Authentic Data) and `CD` (Checking Disabled) flags in DNS responses.
6. Configure a client machine to use a specified DNS resolver.

## Command Conventions

> [!WARNING]
> Commands preceded by `$` should be executed as a general user (not as root).
>
> Commands preceded by `#` should be executed as root.
>
> Commands with specific command-line prompts (e.g., `rtrX>` or `mysql>`) indicate that commands should be executed on remote equipment or within another program.

## Equipment Access

| Component | Hostname | Description |
|---|---|---|
| Client | `grpX-cli` | Client machine used to perform DNS queries |
| Resolver 1 | `grpX-resolv1` | BIND9 recursive DNS resolver (ISC) |
| Resolver 2 | `grpX-resolv2` | Unbound recursive DNS resolver (NLnet Labs) |

**Lab Environment:**

- Operating System: Ubuntu
- DNS service port: `53`
- IPv4 network: `100.100.0.0/16`
- IPv6 network: `fd89:59e0::/32`

> [!NOTE]
> Replace `X` with your assigned group number and `<lab_domain>` with the domain name assigned to your lab environment. Use the resolver IP addresses and hostnames provided by the workshop facilitators.

---

# Part 1: Configuring BIND9 Recursive Resolver

## 1.1 Recursive Server – Resolv 1 (`grpX-resolv1`)

The first recursive resolver runs in an Ubuntu container with BIND9 already installed.

In this section, participants will configure BIND9 to provide recursive DNS resolution and DNSSEC validation.

## 1.2 Accessing the BIND Configuration Directory

Navigate to the BIND configuration directory:

```bash
$ cd /etc/bind
```

## 1.3 Configuring BIND9 Options

Open the BIND9 options configuration file:

```bash
$ sudo nano named.conf.options
```

Configure the resolver options as follows:

```conf
options {
    directory "/var/cache/bind";

    // Fix firewall allowing ports between client and nameservers you want
    // See http://www.kb.cert.org/vuls/id/800113

    // If ISP provided stable nameservers, can use as forwarders.
    // Uncomment and replace all-0's placeholder with IP address
    // forwarders {
    //     0.0.0.0;
    // };

    // Check BIND logs for root key expiry errors and update when reported
    // See https://www.isc.org/bind-keys

    dnssec-validation auto;

    listen-on port 53 {
        localhost;
        100.100.0.0/16;
    };

    listen-on-v6 port 53 {
        localhost;
        fd89:59e0::/32;
    };

    allow-query {
        localhost;
        100.100.0.0/16;
        fd89:59e0::/32;
    };

    recursion yes;
};
```

### Configuration Parameters

| Parameter | Description |
|---|---|
| `directory` | Specifies the working directory used by BIND. |
| `forwarders` | Specifies optional upstream DNS servers to which queries can be forwarded. |
| `dnssec-validation auto` | Enables automatic DNSSEC validation using the configured trust anchors. |
| `listen-on` | Specifies the IPv4 addresses and port on which BIND listens for DNS queries. |
| `listen-on-v6` | Specifies the IPv6 addresses and port on which BIND listens for DNS queries. |
| `allow-query` | Defines the clients and networks permitted to send DNS queries. |
| `recursion yes` | Enables recursive DNS resolution. |

> [!IMPORTANT]
> The resolver is configured to listen on port `53` and accept queries from the specified IPv4 and IPv6 networks. Ensure that the relevant firewall rules permit DNS traffic over both UDP and TCP port 53.

## 1.4 Validating the BIND9 Configuration

After saving the configuration, validate it using:

```bash
$ sudo named-checkconf
```

If the configuration is valid, the command should return without displaying errors.

## 1.5 Reloading BIND9

Reload the BIND9 configuration so that the changes take effect:

```bash
$ sudo rndc reload
```

## 1.6 Checking BIND9 Service Status

Check whether the BIND9 service is running:

```bash
$ sudo systemctl status bind9
```

### Expected Output

An example of the service status is shown below:

```text
● named.service - BIND Domain Name Server
     Loaded: loaded (/usr/lib/systemd/system/named.service; enabled; preset: enabled)
     Active: active (running) since Wed 2026-05-06 06:17:49 UTC; 1 week 1 day ago
       Docs: man:named(8)
   Main PID: 47520 (named)
     Status: "running"
      Tasks: 50 (limit: 152825)
     Memory: 46.7M (peak: 49.2M)
        CPU: 2.094s
     CGroup: /system.slice/named.service
             └─47520 /usr/sbin/named -f -u bind

May 14 09:18:47 resolv1.grpX.<lab_domain>.te-labs.training named[47520]: configuring command channel from '/etc/bind/rndc.key'
May 14 09:18:47 resolv1.grpX.<lab_domain>.te-labs.training named[47520]: managed-keys-zone: Key 20326 for zone . is now trusted (acceptance timer complete)
May 14 09:18:47 resolv1.grpX.<lab_domain>.te-labs.training named[47520]: managed-keys-zone: Key 38696 for zone . is now trusted (acceptance timer complete)
May 14 09:18:47 resolv1.grpX.<lab_domain>.te-labs.training named[47520]: reloading configuration succeeded
May 14 09:18:47 resolv1.grpX.<lab_domain>.te-labs.training named[47520]: reloading zones succeeded
May 14 09:18:47 resolv1.grpX.<lab_domain>.te-labs.training named[47520]: all zones loaded
May 14 09:18:47 resolv1.grpX.<lab_domain>.te-labs.training named[47520]: FIPS mode is disabled
May 14 09:18:47 resolv1.grpX.<lab_domain>.te-labs.training named[47520]: running
```

> [!NOTE]
> The output above is an example. Process IDs, timestamps, memory usage, and log entries may differ in your environment.

---

## 1.7 Testing the BIND9 Validating Resolver

Now that BIND9 has been configured, test whether the resolver is functioning correctly and performing DNSSEC validation.

Use the following commands to query the resolver.

**Resolver 1 IPv4 address:** `100.100.X.67`

### DNS Query Exercises

Execute the following commands from the client machine (`grpX-cli`).

**1. Query the SOA record for `com.`**

```bash
$ dig SOA com. @100.100.X.67
```

**2. Query the SOA record with DNSSEC information**

```bash
$ dig SOA com. @100.100.X.67 +dnssec
```

**3. Retrieve the A record for `www.icann.org`**

```bash
$ dig A www.icann.org @100.100.X.67
```

**4. Retrieve the NS records for `icann.org`**

```bash
$ dig NS icann.org @100.100.X.67
```

**5. Retrieve the DNSKEY record for your assigned lab domain**

```bash
$ dig DNSKEY grpX.<lab_domain>.te-labs.training @100.100.X.67
```

**6. Retrieve the NS records with DNSSEC information**

```bash
$ dig NS grpX.<lab_domain>.te-labs.training @100.100.X.67 +dnssec
```

**7. Retrieve the SOA record for your assigned lab domain**

```bash
$ dig SOA grpX.<lab_domain>.te-labs.training @100.100.X.67
```

**8. Query the DNSKEY record from the alternative DNS server**

```bash
$ dig DNSKEY grpX.<lab_domain>.te-labs.training @100.100.X.130
```

**9. Retrieve the DNSKEY record using multi-line output**

```bash
$ dig DNSKEY grpX.<lab_domain>.te-labs.training @100.100.X.130 +multi
```

**10. Retrieve the SOA record with DNSSEC information using multi-line output**

```bash
$ dig SOA grpX.<lab_domain>.te-labs.training @100.100.X.131 +dnssec +multi
```

### Discussion

**Question:** Did you receive the `ad` flag for the last three `dig` queries? Why?

Discuss the differences in the responses with the workshop facilitators.

Pay attention to:

- The DNS server being queried.
- Whether the response contains DNSSEC-related records.
- The presence or absence of the `AD` flag.
- Whether the queried DNS server performs DNSSEC validation.

---

## 1.8 Testing DNSSEC Validation with a Deliberately Invalid Domain

The domain `www.dnssec-failed.org` is used to demonstrate DNSSEC validation failures.

Run the following queries against different DNS resolvers.

**1. Query Quad9 directly**

```bash
$ dig www.dnssec-failed.org @9.9.9.9
```

**2. Query your BIND9 recursive resolver**

```bash
$ dig www.dnssec-failed.org @100.100.X.67
```

**3. Request DNSSEC information from your BIND9 resolver**

```bash
$ dig www.dnssec-failed.org +dnssec @100.100.X.67
```

**4. Disable DNSSEC checking for the query using `+cd`**

```bash
$ dig www.dnssec-failed.org +dnssec +cd @100.100.X.67
```

### Discussion

**Question:** Did you receive the `AD` flag? Why?

Consider the following when discussing your observations:

- How does a validating resolver handle DNSSEC validation failures?
- What happens when the `CD` (Checking Disabled) flag is used?
- How does the response change when DNSSEC checking is disabled?
- What is the difference between requesting DNSSEC records using `+dnssec` and disabling validation using `+cd`?

---

## 1.9 Configuring the Local Machine to Use the BIND9 Resolver

Instead of specifying the DNS server in every `dig` command, configure the client machine to use the BIND9 resolver by default.

Open the resolver configuration file:

```bash
$ sudo nano /etc/resolv.conf
```

Replace the existing contents with the following:

```conf
nameserver 100.100.X.67
```

Save the file.

### Testing the System-Configured Resolver

Now execute the following commands without explicitly specifying a DNS server.

**1. Query the SOA record for `com.`**

```bash
$ dig SOA com.
```

**2. Query the SOA record with DNSSEC information**

```bash
$ dig SOA com. +dnssec
```

**3. Retrieve the A record for `www.icann.org`**

```bash
$ dig A www.icann.org
```

**4. Retrieve the NS records for `icann.org`**

```bash
$ dig NS icann.org
```

**5. Retrieve the NS records for your assigned lab domain**

```bash
$ dig NS grpX.<lab_domain>.te-labs.training
```

**6. Retrieve the NS records with DNSSEC information**

```bash
$ dig NS grpX.<lab_domain>.te-labs.training +dnssec
```

**7. Retrieve the SOA record for your assigned lab domain**

```bash
$ dig SOA grpX.<lab_domain>.te-labs.training
```

**8. Retrieve the SOA record with DNSSEC information and multi-line output**

```bash
$ dig SOA grpX.<lab_domain>.te-labs.training +dnssec +multi
```

**9. Retrieve the DNSKEY record for your assigned lab domain**

```bash
$ dig DNSKEY grpX.<lab_domain>.te-labs.training
```

**10. Retrieve the DNSKEY record using multi-line output**

```bash
$ dig DNSKEY grpX.<lab_domain>.te-labs.training +multi
```

### Discussion

**Question:** Did you receive the `AD` flag in all cases?

Discuss why the `AD` flag may be present in some responses and absent in others.

---

# Part 2: Configuring Unbound Recursive Resolver

## 2.1 Recursive Server – Resolv 2 (`grpX-resolv2`)

The second recursive resolver runs in an Ubuntu container with Unbound already installed.

Unbound is a validating, recursive, and caching DNS resolver developed by NLnet Labs.

In this section, participants will configure Unbound to provide recursive DNS resolution and DNSSEC validation.

## 2.2 Accessing the Unbound Configuration Directory

Navigate to the Unbound configuration directory:

```bash
$ cd /etc/unbound
```

## 2.3 Configuring Unbound

Open the Unbound configuration file:

```bash
$ sudo nano unbound.conf
```

Configure the following options:

```conf
# Unbound configuration file for Debian.
#
# See the unbound.conf(5) man page.
#
# See /usr/share/doc/unbound/examples/unbound.conf
# for a commented reference configuration file.
#
# The following line includes additional configuration files
# from the /etc/unbound/unbound.conf.d directory.

include-toplevel: "/etc/unbound/unbound.conf.d/*.conf"

server:
    interface: 0.0.0.0
    interface: ::0

    access-control: 127.0.0.0/8 allow
    access-control: 100.100.0.0/16 allow
    access-control: fd89:59e0::/32 allow

    port: 53

    do-udp: yes
    do-tcp: yes
    do-ip4: yes
    do-ip6: yes
```

### Configuration Parameters

| Parameter | Description |
|---|---|
| `include-toplevel` | Includes additional configuration files from the specified directory. |
| `interface` | Specifies the network interfaces on which Unbound listens for DNS queries. |
| `access-control` | Defines which clients and networks are permitted to access the resolver. |
| `port` | Specifies the DNS listening port. |
| `do-udp` | Enables DNS queries over UDP. |
| `do-tcp` | Enables DNS queries over TCP. |
| `do-ip4` | Enables IPv4 communication. |
| `do-ip6` | Enables IPv6 communication. |

> [!NOTE]
> The configuration above explicitly enables Unbound's recursive resolver and validator modules through its default module configuration. The `interface` and `access-control` directives determine where the resolver listens and which clients can use it.

## 2.4 Validating the Unbound Configuration

After saving the configuration, validate it using:

```bash
$ sudo unbound-checkconf
```

### Expected Output

```text
unbound-checkconf: no errors in /etc/unbound/unbound.conf
```

If no errors are reported, the configuration file has passed the syntax validation check.

## 2.5 Restarting Unbound

Restart the Unbound service to apply the configuration changes:

```bash
$ sudo systemctl restart unbound
```

## 2.6 Checking Unbound Service Status

Verify that the Unbound service is running:

```bash
$ sudo systemctl status unbound
```

### Expected Output

An example of the service status is shown below:

```text
● unbound.service - Unbound DNS server
     Loaded: loaded (/usr/lib/systemd/system/unbound.service; enabled; preset: enabled)
     Active: active (running) since Thu 2026-05-14 10:59:18 UTC; 6h ago
       Docs: man:unbound(8)
    Process: 65359 ExecStartPre=/usr/libexec/unbound-helper chroot_setup (code=exited, status=0/SUCCESS)
    Process: 65362 ExecStartPre=/usr/libexec/unbound-helper root_trust_anchor_update (code=exited, status=0/SUCCESS)
   Main PID: 65365 (unbound)
      Tasks: 1 (limit: 152825)
     Memory: 8.4M (peak: 9.3M)
        CPU: 84ms
     CGroup: /system.slice/unbound.service
             └─65365 /usr/sbin/unbound -d -p

May 14 10:59:18 resolv2.grpX.<lab_domain>.te-labs.training systemd[1]: Starting unbound.service - Unbound DNS server...
May 14 10:59:18 resolv2.grpX.<lab_domain>.te-labs.training unbound[65365]: [65365:0] notice: init module 0: subnetcache
May 14 10:59:18 resolv2.grpX.<lab_domain>.te-labs.training unbound[65365]: [65365:0] notice: init module 1: validator
May 14 10:59:18 resolv2.grpX.<lab_domain>.te-labs.training unbound[65365]: [65365:0] notice: init module 2: iterator
May 14 10:59:18 resolv2.grpX.<lab_domain>.te-labs.training unbound[65365]: [65365:0] info: start of service (unbound 1.19.2).
May 14 10:59:18 resolv2.grpX.<lab_domain>.te-labs.training systemd[1]: Started unbound.service - Unbound DNS server.
May 14 15:03:12 resolv2.grpX.<lab_domain>.te-labs.training unbound[65365]: [65365:0] info: generate keytag query _ta-4f66-9728. NULL IN
```

> [!NOTE]
> The output above is an example. Actual process IDs, timestamps, memory usage, and log messages may differ depending on the environment.

---

## 2.7 Testing the Unbound Validating Resolver

After configuring Unbound, test its DNS resolution and DNSSEC validation capabilities.

**Resolver 2 IPv4 address:** `100.100.X.68`

### DNS Query Exercises

Execute the following commands from the client machine (`grpX-cli`).

**1. Query the SOA record for `com.`**

```bash
$ dig SOA com. @100.100.X.68
```

**2. Query the SOA record with DNSSEC information**

```bash
$ dig SOA com. @100.100.X.68 +dnssec
```

**3. Retrieve the A record for `www.icann.org`**

```bash
$ dig A www.icann.org @100.100.X.68
```

**4. Retrieve the NS records for `icann.org`**

```bash
$ dig NS icann.org @100.100.X.68
```

**5. Retrieve the DNSKEY record for your assigned lab domain**

```bash
$ dig DNSKEY grpX.<lab_domain>.te-labs.training @100.100.X.68
```

**6. Retrieve the NS records with DNSSEC information**

```bash
$ dig NS grpX.<lab_domain>.te-labs.training @100.100.X.68 +dnssec
```

**7. Retrieve the SOA record for your assigned lab domain**

```bash
$ dig SOA grpX.<lab_domain>.te-labs.training @100.100.X.68
```

**8. Query the DNSKEY record from the alternative DNS server**

```bash
$ dig DNSKEY grpX.<lab_domain>.te-labs.training @100.100.X.130
```

**9. Retrieve the DNSKEY record using multi-line output**

```bash
$ dig DNSKEY grpX.<lab_domain>.te-labs.training @100.100.X.130 +multi
```

**10. Retrieve the SOA record with DNSSEC information using multi-line output**

```bash
$ dig SOA grpX.<lab_domain>.te-labs.training @100.100.X.131 +dnssec +multi
```

### Discussion

**Question:** Did you receive the `AD` flag for the last three `dig` queries? Why?

Discuss the differences in the DNS responses and identify which servers are performing DNSSEC validation.

---

## 2.8 Testing DNSSEC Validation with a Deliberately Invalid Domain

Repeat the DNSSEC validation tests using the deliberately DNSSEC-invalid domain `www.dnssec-failed.org`.

**1. Query Quad9 directly**

```bash
$ dig www.dnssec-failed.org @9.9.9.9
```

**2. Query your Unbound recursive resolver**

```bash
$ dig www.dnssec-failed.org @100.100.X.68
```

**3. Request DNSSEC information from your Unbound resolver**

```bash
$ dig www.dnssec-failed.org +dnssec @100.100.X.68
```

**4. Disable DNSSEC checking for the query**

```bash
$ dig www.dnssec-failed.org +dnssec +cd @100.100.X.68
```

### Discussion

**Question:** Did you receive the `AD` flag? Why?

Consider:

- How does Unbound handle DNSSEC validation failures?
- What is the effect of the `+dnssec` option?
- What is the effect of the `+cd` option?
- How does the response change when DNSSEC checking is disabled?

---

## 2.9 Configuring the Local Machine to Use the Unbound Resolver

Configure the client machine to use Unbound as its default DNS resolver.

Open the resolver configuration file:

```bash
$ sudo nano /etc/resolv.conf
```

Replace the existing contents with:

```conf
nameserver 100.100.X.68
```

Save the file.

### Testing the System-Configured Resolver

Execute the following commands without explicitly specifying a DNS server.

**1. Query the SOA record for `com.`**

```bash
$ dig SOA com.
```

**2. Query the SOA record with DNSSEC information**

```bash
$ dig SOA com. +dnssec
```

**3. Retrieve the A record for `www.icann.org`**

```bash
$ dig A www.icann.org
```

**4. Retrieve the NS records for `icann.org`**

```bash
$ dig NS icann.org
```

**5. Retrieve the NS records for your assigned lab domain**

```bash
$ dig NS grpX.<lab_domain>.te-labs.training
```

**6. Retrieve the NS records with DNSSEC information**

```bash
$ dig NS grpX.<lab_domain>.te-labs.training +dnssec
```

**7. Retrieve the SOA record for your assigned lab domain**

```bash
$ dig SOA grpX.<lab_domain>.te-labs.training
```

**8. Retrieve the SOA record with DNSSEC information and multi-line output**

```bash
$ dig SOA grpX.<lab_domain>.te-labs.training +dnssec +multi
```

**9. Retrieve the DNSKEY record for your assigned lab domain**

```bash
$ dig DNSKEY grpX.<lab_domain>.te-labs.training
```

**10. Retrieve the DNSKEY record using multi-line output**

```bash
$ dig DNSKEY grpX.<lab_domain>.te-labs.training +multi
```

### Discussion

**Question:** Did you get the `AD` flag in all cases?

Discuss the responses and explain the differences between DNSSEC-enabled queries and responses validated by the recursive resolver.

---

# 3. Understanding DNSSEC Validation Flags

Throughout this lab, you have encountered two important DNS header flags: `AD` and `CD`.

### 3.1 Authentic Data (`AD`)

The `AD` flag indicates that the responding recursive resolver considers the answer data authentic based on successful DNSSEC validation.

- `AD` present: The resolver has successfully validated the relevant DNSSEC data.
- `AD` absent: The response is not marked as authenticated. This does not necessarily mean that the data is invalid; the queried data may be unsigned, or the response may not have been validated.

### 3.2 Checking Disabled (`CD`)

The `CD` flag indicates that the client requests the resolver not to perform DNSSEC validation checks for the query.

Using the `+cd` option allows participants to observe how a resolver responds when DNSSEC checking is disabled.

### 3.3 DNSSEC Query Options

| Option | Purpose |
|---|---|
| `+dnssec` | Requests DNSSEC-related information, including signatures where available, by setting the DNSSEC OK (DO) bit. |
| `+cd` | Sets the Checking Disabled (CD) flag in the DNS query. |
| `+multi` | Formats DNS record output across multiple lines for easier reading. |

> [!IMPORTANT]
> Requesting DNSSEC records with `+dnssec` is not the same as performing DNSSEC validation. DNSSEC validation is performed by a validating recursive resolver.

---

# 4. Lab Completion

After completing this lab, participants should be able to:

- Configure BIND9 as a recursive DNS resolver.
- Configure Unbound as a recursive DNS resolver.
- Validate DNS server configuration files.
- Restart and monitor DNS services.
- Perform DNS queries against different recursive resolvers.
- Examine DNSSEC validation behaviour.
- Interpret the `AD` and `CD` flags.
- Configure a client machine to use a specified DNS resolver.

## Further Exploration

Participants are encouraged to explore the official documentation to learn more about DNS resolver configuration, DNSSEC validation, and operational best practices.

- [ISC BIND 9 Documentation](https://bind9.readthedocs.io/)
- [ISC BIND 9 Knowledge Base](https://kb.isc.org/)
- [Unbound Documentation](https://unbound.docs.nlnetlabs.nl/)
- [NLnet Labs](https://www.nlnetlabs.nl/)
- [ICANN](https://www.icann.org/)
- [IANA](https://www.iana.org/)
- [APNIC](https://www.apnic.net/)

---

**LKNOG10 – Internet Identifiers Workshop**

Colombo, Sri Lanka

**Workshop Facilitator:** Champika Wijayatunga

*Lanka Network Operators Group (LKNOG)*
