![LKNOG Logo](../assets/lknog-logo.png)

# LKNOG10 DNSSEC Workshop – Colombo, Sri Lanka

**Lab 03: Setting Up DNS Authoritative Servers**

**Workshop Facilitator:** Champika Wijayatunga

---

## Introduction

This lab focuses on setting up DNS authoritative servers using a primary-secondary architecture.

Participants will configure a **Hidden Primary Authoritative Server** and two **Secondary Authoritative Servers** using different DNS server implementations.

The primary authoritative server will use BIND9 from ISC, while the secondary servers will use BIND9 and NSD.

The lab demonstrates how DNS zone data is configured on a primary server and transferred to secondary servers to provide authoritative DNS services.

## Goals

By completing this lab, participants will be able to:

1. Understand the architecture of primary and secondary DNS authoritative servers.
2. Configure a hidden primary authoritative server using BIND9.
3. Create and configure DNS zone files.
4. Configure a secondary authoritative server using BIND9.
5. Configure a secondary authoritative server using NSD.
6. Understand DNS zone transfers (AXFR) and DNS NOTIFY.
7. Validate DNS configurations and verify zone propagation.
8. Query authoritative servers to retrieve DNS zone information.

## Command Conventions

> [!WARNING]
> Commands preceded by `$` should be executed as a general user (not as root).
>
> Commands preceded by `#` should be executed as root.
>
> Commands with specific command-line prompts indicate that commands should be executed on remote equipment or within another program.

## Lab Environment and Equipment Access

The lab consists of five main DNS-related systems and a router.

### 1. Lab Infrastructure

| Hostname | Role | IPv4 Address (eth0) | IPv6 Address (eth0) |
|---|---|---|---|
| `grpX-ns1` | Secondary Authoritative (BIND9) | `100.100.X.130` | `fd89:59e0:X:128::130` |
| `grpX-ns2` | Secondary Authoritative (NSD) | `100.100.X.131` | `fd89:59e0:X:128::131` |
| `grpX-resolv1` | Recursive Resolver (BIND9) | `100.100.X.67` | `fd89:59e0:X:64::67` |
| `grpX-resolv2` | Recursive Resolver (Unbound) | `100.100.X.68` | `fd89:59e0:X:64::68` |
| `grpX-soa` | Hidden Primary Authoritative (BIND9) | `100.100.X.66` | `fd89:59e0:X:64::66` |

### 2. Router Interfaces

| Router Interface | IPv4 Address | IPv6 Address |
|---|---|---|
| `eth0` | `100.64.1.X` | `fd89:59e0:0:1::X` |
| `eth1` | `100.100.X.1` | `fd89:59e0:X::1` |
| `eth2` | `100.100.X.65` | `fd89:59e0:X:64::1` |
| `eth3` | `100.100.X.129` | `fd89:59e0:X:128::1` |
| `eth4` | `100.100.X.193` | `fd89:59e0:X:192::1` |

### 3. Equipment Access

| Component | Hostname | DNS Software |
|---|---|---|
| Client | `grpX-cli` | DNS client tools |
| Primary Authoritative Server (Hidden) | `grpX-soa` | BIND9 (ISC) |
| Secondary Authoritative Server | `grpX-ns1` | BIND9 (ISC) |
| Secondary Authoritative Server | `grpX-ns2` | NSD (NLnet Labs) |

> [!NOTE]
> Replace `X` with your assigned group number and `<lab_domain>` with the domain name assigned to your lab environment.

---

# Part 1: Configuring the Hidden Primary Authoritative Server

## 1.1 Hidden Primary Server – `grpX-soa`

The hidden primary authoritative server is responsible for maintaining the original DNS zone data.

In this lab, the primary server runs BIND9 and is not directly published as an authoritative nameserver in the parent zone.

The secondary authoritative servers (`grpX-ns1` and `grpX-ns2`) obtain their zone data from this primary server through DNS zone transfers.

The domain name used in this lab is:

```text
grpX.<lab_domain>.te-labs.training
```

## 1.2 Understanding the Parent Zone Configuration

The parent zone (`<lab_domain>.te-labs.training`) has already been configured with the following DNS records.

These records delegate the `grpX` subdomain to the two secondary authoritative servers.

```dns
; grpX

grpX    NS      ns1.grpX.<lab_domain>.te-labs.training.
grpX    NS      ns2.grpX.<lab_domain>.te-labs.training.

ns1.grpX    A       100.100.X.130
ns1.grpX    AAAA    fd89:59e0:X:128::130

ns2.grpX    A       100.100.X.131
ns2.grpX    AAAA    fd89:59e0:X:128::131
```

**Important observations:**

- `grpX` is delegated to `ns1` and `ns2`.
- The parent zone publishes the addresses of both secondary nameservers.
- The hidden primary server (`grpX-soa`) is not included in the public delegation records.
- The secondary servers are responsible for serving the delegated zone.

## 1.3 Creating the DNS Zone Directory and Zone File

Access the hidden primary server (`grpX-soa`).

Create the directory for storing DNS zone files:

```bash
$ sudo mkdir -p /var/lib/bind/zones
```

Create a new zone file:

```bash
$ sudo touch /var/lib/bind/zones/db.grpX
```

Set the appropriate ownership:

```bash
$ sudo chown -R bind:bind /var/lib/bind
```

Open the zone file for editing:

```bash
$ sudo nano /var/lib/bind/zones/db.grpX
```

## 1.4 Configuring the DNS Zone File

Add the following DNS records to the zone file:

```dns
; grpX

$TTL 300

@ IN SOA soa.grpX.<lab_domain>.te-labs.training. dnsadmin.grpX.<lab_domain>.te-labs.training. (
    1       ; Serial
    604800  ; Refresh
    86400   ; Retry
    2419200 ; Expire
    86400   ; Negative Cache TTL
)

@       NS      ns1.grpX.<lab_domain>.te-labs.training.
@       NS      ns2.grpX.<lab_domain>.te-labs.training.

@       TXT     "I AM LEARNING DNS AND IT IS FUN"

ns1     A       100.100.X.130
ns1     AAAA    fd89:59e0:X:128::130

ns2     A       100.100.X.131
ns2     AAAA    fd89:59e0:X:128::131

www     A       100.100.X.130
```

### Understanding the Zone File Records

| Record / Parameter | Description |
|---|---|
| `$TTL 300` | Sets the default Time to Live (TTL) to 300 seconds. |
| `SOA` | Start of Authority record containing administrative information about the zone. |
| `Serial` | Version number of the zone. Secondary servers use it to determine whether an updated zone transfer is required. |
| `Refresh` | Interval after which a secondary server checks the primary server for updates. |
| `Retry` | Interval before retrying a failed refresh attempt. |
| `Expire` | Maximum time a secondary server can continue serving the zone without successfully refreshing it. |
| `Negative Cache TTL` | Specifies the negative caching TTL associated with the SOA record. |
| `NS` | Identifies the authoritative nameservers for the zone. |
| `A` | Maps a hostname to an IPv4 address. |
| `AAAA` | Maps a hostname to an IPv6 address. |
| `TXT` | Stores arbitrary text information in DNS. |

> [!IMPORTANT]
> The SOA serial number must be incremented whenever the zone data is modified. Secondary servers use this value to identify updated zone data.

## 1.5 Validating the DNS Zone File

Navigate to the zone directory:

```bash
$ cd /var/lib/bind/zones/
```

Validate the zone file using `named-checkzone`:

```bash
$ named-checkzone grpX.<lab_domain>.te-labs.training db.grpX
```

### Expected Output

```text
zone grpX.<lab_domain>.te-labs.training/IN: loaded serial 1
OK
```

If the output indicates `OK`, the zone file has passed the validation check.

## 1.6 Adding the Zone to the BIND9 Configuration

Open the local BIND9 configuration file:

```bash
$ sudo nano /etc/bind/named.conf.local
```

Add the following zone configuration:

```conf
zone "grpX.<lab_domain>.te-labs.training" {
    type primary;
    file "/var/lib/bind/zones/db.grpX";
    allow-transfer { any; };
    also-notify {
        100.100.X.130;
        100.100.X.131;
    };
};
```

### Understanding the Configuration

| Parameter | Description |
|---|---|
| `zone` | Specifies the domain name of the authoritative zone. |
| `type primary` | Identifies this server as the primary authoritative server for the zone. |
| `file` | Specifies the location of the DNS zone file. |
| `allow-transfer` | Specifies which servers are permitted to request zone transfers. |
| `also-notify` | Specifies secondary DNS servers that should receive DNS NOTIFY messages when the zone changes. |

> [!NOTE]
> The supplied workshop configuration uses `allow-transfer { any; };`. This permits any requesting host to attempt a zone transfer. In production environments, restrict zone transfers to explicitly authorized secondary servers.

## 1.7 Validating the BIND9 Configuration

Validate the complete BIND9 configuration:

```bash
$ sudo named-checkconf
```

If the configuration is valid, no errors should be displayed.

## 1.8 Reloading BIND9

Reload BIND9 to apply the configuration changes:

```bash
$ sudo rndc reload
```

### Expected Output

```text
server reload successful
```

## 1.9 Checking BIND9 Service Status

Check whether the BIND9 service is running:

```bash
$ sudo systemctl status bind9
```

### Expected Output

An example of the service status is shown below:

```text
● named.service - BIND Domain Name Server
     Loaded: loaded (/usr/lib/systemd/system/named.service; enabled; preset: enabled)
     Active: active (running) since Wed 2026-05-06 06:27:31 UTC; 1 week 1 day ago
       Docs: man:named(8)
    Main PID: 46629 (named)
      Status: "running"
      Tasks: 50 (limit: 152825)
      Memory: 19.2M (peak: 20.7M)
        CPU: 142ms
      CGroup: /system.slice/named.service
              └─46629 /usr/sbin/named -f -u bind
```

Example log messages:

```text
May 14 18:47:39 soa.grpX.<lab_domain>.te-labs.training named[46629]:
zone grpX.<lab_domain>.te-labs.training/IN: sending notifies (serial 1)

May 14 18:47:39 soa.grpX.<lab_domain>.te-labs.training named[46629]:
all zones loaded

May 14 18:47:39 soa.grpX.<lab_domain>.te-labs.training named[46629]:
running
```

The server may also log DNS NOTIFY messages sent to the secondary servers:

```text
zone grpX.<lab_domain>.te-labs.training/IN: sending notify to 100.100.X.130
zone grpX.<lab_domain>.te-labs.training/IN: sending notify to 100.100.X.131
```

These messages indicate that the primary server is notifying the secondary servers about the zone.

## 1.10 Querying the Zone on the Local Primary Server

Verify that the zone is loaded and that the primary server responds authoritatively.

Execute:

```bash
$ dig @localhost SOA grpX.<lab_domain>.te-labs.training +multi
```

### Expected Output

```text
; <<>> DiG 9.20.22-1+ubuntu24.04.1+deb.sury.org+1-Ubuntu <<>> @localhost soa grpX.<lab_domain>.te-labs.training +multi
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 30311
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232

;; QUESTION SECTION:
;grpX.<lab_domain>.te-labs.training. IN SOA

;; ANSWER SECTION:
grpX.<lab_domain>.te-labs.training. 300 IN SOA
soa.grpX.<lab_domain>.te-labs.training.
dnsadmin.grpX.<lab_domain>.te-labs.training. (
                                1          ; serial
                                604800     ; refresh (1 week)
                                86400      ; retry (1 day)
                                2419200    ; expire (4 weeks)
                                86400      ; minimum (1 day)
                                )

;; Query time: 0 msec
;; SERVER: 127.0.0.1#53(localhost) (UDP)
;; WHEN: Fri May 15 18:12:11 UTC 2026
;; MSG SIZE  rcvd: 132
```

### Understanding the Response

Pay attention to the following:

- `status: NOERROR` indicates that the query was successfully processed.
- `aa` indicates that the response is authoritative.
- `ANSWER: 1` indicates that one answer record was returned.
- `serial: 1` indicates the current zone serial number.
- `SERVER: 127.0.0.1#53` identifies the local DNS server that responded.

---

# Part 2: Configuring the Secondary Authoritative Server Using BIND9

## 2.1 Secondary Server – `grpX-ns1`

The first secondary authoritative server runs BIND9 from ISC.

It obtains DNS zone data from the hidden primary authoritative server (`grpX-soa`) through DNS zone transfers.

The secondary server maintains a copy of the zone data and serves authoritative DNS responses to clients.

## 2.2 Creating the Secondary Zone Directory and File

Access the secondary server (`grpX-ns1`).

Create the directory for storing DNS zone files:

```bash
$ sudo mkdir -p /var/lib/bind/zones
```

Create the secondary zone file:

```bash
$ sudo touch /var/lib/bind/zones/db.grpX.secondary
```

Set the appropriate ownership:

```bash
$ sudo chown -R bind:bind /var/lib/bind
```

## 2.3 Configuring the Secondary Zone

Open the local BIND9 configuration file:

```bash
$ sudo nano /etc/bind/named.conf.local
```

Add the following configuration:

```conf
// Do any local configuration here

zone "grpX.<lab_domain>.te-labs.training" {
    type secondary;
    file "/var/lib/bind/zones/db.grpX.secondary";
    masters {
        100.100.X.66;
    };
};
```

### Understanding the Configuration

| Parameter | Description |
|---|---|
| `zone` | Specifies the domain name of the zone. |
| `type secondary` | Identifies the server as a secondary authoritative server. |
| `file` | Specifies where the transferred zone data will be stored. |
| `masters` | Identifies the primary server from which the secondary obtains zone data. |

In this configuration, the primary server is:

```text
100.100.X.66
```

## 2.4 Validating the BIND9 Configuration

Validate the configuration:

```bash
$ sudo named-checkconf
```

If no errors are reported, the configuration is syntactically valid.

## 2.5 Reloading BIND9

Reload the server:

```bash
$ sudo rndc reload
```

### Expected Output

```text
server reload successful
```

## 2.6 Checking BIND9 Service Status

Check the service status:

```bash
$ sudo systemctl status bind9
```

### Expected Output

An example of the service status is shown below:

```text
● named.service - BIND Domain Name Server
     Loaded: loaded (/usr/lib/systemd/system/named.service; enabled; preset: enabled)
     Active: active (running) since Thu 2026-04-16 15:19:22 UTC; 4 weeks 0 days ago
       Docs: man:named(8)
    Main PID: 294 (named)
      Status: "running"
      Tasks: 50 (limit: 152825)
      Memory: 36.4M (peak: 39.3M)
      CPU: 26.414s
      CGroup: /system.slice/named.service
              └─294 /usr/sbin/named -f -u bind
```

Example zone transfer log messages:

```text
May 14 19:09:27 ns1.grpX.<lab_domain>.te-labs.training named[294]:
zone grpX.<lab_domain>.te-labs.training/IN: Transfer started.

May 14 19:09:27 ns1.grpX.<lab_domain>.te-labs.training named[294]:
transfer of 'grpX.<lab_domain>.te-labs.training/IN'
from 100.100.X.66#53: transferred serial 1
```

Additional log messages may indicate that the secondary server is notifying the other secondary server:

```text
zone grpX.<lab_domain>.te-labs.training/IN: sending notify
```

The successful transfer of serial `1` indicates that the secondary server has received the zone data from the primary server.

---

# Part 3: Configuring the Secondary Authoritative Server Using NSD

## 3.1 Secondary Server – `grpX-ns2`

The second secondary authoritative server runs NSD (Name Server Daemon), developed by NLnet Labs.

Unlike the previous secondary server, which uses BIND9, this server uses NSD to provide authoritative DNS services.

This section demonstrates how to configure NSD as a secondary authoritative server and retrieve zone data from the hidden primary server.

## 3.2 Creating the NSD Zone Directory and File

Access the secondary server (`grpX-ns2`).

Create the directory for storing zone files:

```bash
$ sudo mkdir -p /var/lib/nsd
```

Set the appropriate ownership:

```bash
$ sudo chown -R nsd:nsd /var/lib/nsd
```

Create the secondary zone file:

```bash
$ sudo touch /var/lib/nsd/db.grpX.secondary
```

## 3.3 Configuring NSD

Open the NSD configuration file:

```bash
$ sudo nano /etc/nsd/nsd.conf
```

Add the following configuration:

```conf
# NSD configuration file for Debian.
#
# See the nsd.conf(5) man page.
#
# See /usr/share/doc/nsd/examples/nsd.conf
# for a commented reference config file.

server:
    # Log only to syslog.
    log-only-syslog: yes

include: "/etc/nsd/nsd.conf.d/*.conf"

server:
    zonesdir: "/var/lib/nsd"
    hide-version: no
    version: "grpX"
    hide-identity: no
    #identity:

pattern:
    name: "fromprimary"
    allow-notify: 100.100.X.66 NOKEY
    request-xfr: AXFR 100.100.X.66 NOKEY

zone:
    name: "grpX.<lab_domain>.te-labs.training"
    zonefile: "db.grpX.secondary"
    include-pattern: "fromprimary"
```

### Understanding the Configuration

| Parameter | Description |
|---|---|
| `server` | Defines global NSD server settings. |
| `zonesdir` | Specifies the directory where DNS zone files are stored. |
| `hide-version` | Controls whether the NSD version information is hidden. |
| `version` | Specifies the version string returned by NSD. |
| `hide-identity` | Controls whether server identity information is hidden. |
| `pattern` | Defines reusable configuration settings for zones. |
| `name` | Identifies the configuration pattern. |
| `allow-notify` | Specifies which primary server is allowed to send DNS NOTIFY messages. |
| `request-xfr` | Specifies the server from which zone transfers are requested and the transfer type. |
| `AXFR` | Specifies a full DNS zone transfer. |
| `NOKEY` | Indicates that no TSIG key is configured for this transfer. |
| `zone` | Defines the authoritative zone handled by NSD. |
| `zonefile` | Specifies the local zone file used by NSD. |
| `include-pattern` | Associates the zone with the previously defined configuration pattern. |

The primary server used for zone transfers is:

```text
100.100.X.66
```

## 3.4 Validating the NSD Configuration

Validate the NSD configuration:

```bash
$ sudo nsd-checkconf /etc/nsd/nsd.conf
```

If the configuration is valid, no errors should be reported.

## 3.5 Reloading NSD Configuration

Apply the configuration changes using:

```bash
$ sudo nsd-control reconfig
```

### Expected Output

```text
reconfig start, read /etc/nsd/nsd.conf
ok
```

## 3.6 Checking NSD Service Status

Reload the NSD service:

```bash
$ sudo systemctl reload nsd
```

Check the service status:

```bash
$ sudo systemctl status nsd
```

### Expected Output

An example of the service status is shown below:

```text
● nsd.service - Name Server Daemon
     Loaded: loaded (/usr/lib/systemd/system/nsd.service; enabled; preset: enabled)
     Active: active (running) since Fri 2026-05-15 06:17:30 UTC; 12h ago
       Docs: man:nsd(8)
    Main PID: 51413 (nsd: xfrd)
      Tasks: 3 (limit: 152825)
      Memory: 38.0M (peak: 41.6M)
      CPU: 255ms
      CGroup: /system.slice/nsd.service
              ├─51413 /usr/sbin/nsd -d -P
              ├─51434 /usr/sbin/nsd -d -P
              └─54024 /usr/sbin/nsd -d -P
```

Example log messages:

```text
May 15 06:17:30 ns2.grpX.<lab_domain>.te-labs.training nsd[51413]:
nsd starting (NSD 4.8.0)

May 15 06:17:30 ns2.grpX.<lab_domain>.te-labs.training nsd[51434]:
nsd started (NSD 4.8.0), pid 51413

May 15 18:19:51 ns2.grpX.<lab_domain>.te-labs.training nsd[51413]:
zone grpX.<lab_domain>.te-labs.training serial 1 is updated to 2
```

These messages indicate that NSD has started and that the zone data has been updated.

---

# Part 4: Testing and Verifying Zone Propagation

## 4.1 Understanding Zone Propagation

After configuring the primary and secondary authoritative servers, verify that the zone data has been successfully transferred.

The primary server (`grpX-soa`) maintains the original zone data.

The secondary servers (`grpX-ns1` and `grpX-ns2`) receive copies of the zone through DNS zone transfers.

The following mechanisms are involved:

- **DNS NOTIFY:** The primary server informs secondary servers when zone data changes.
- **AXFR:** Transfers the complete DNS zone from the primary to a secondary server.
- **SOA Serial Number:** Allows secondary servers to identify whether the zone data has been updated.

## 4.2 Querying the SOA Record from All Authoritative Servers

From the client machine (`grpX-cli`), execute the following commands.

**1. Query the SOA record from the hidden primary server**

```bash
$ dig SOA grpX.<lab_domain>.te-labs.training. @100.100.X.66
```

**2. Query the SOA record from the BIND9 secondary server**

```bash
$ dig SOA grpX.<lab_domain>.te-labs.training. @100.100.X.130
```

**3. Query the SOA record from the NSD secondary server**

```bash
$ dig SOA grpX.<lab_domain>.te-labs.training. @100.100.X.131
```

Compare the responses returned by the three servers.

Pay particular attention to:

- The `AA` (Authoritative Answer) flag.
- The SOA serial number.
- The responding DNS server.
- The returned zone information.

## 4.3 Examining SOA Records Using Different Output Options

**4. Retrieve only the SOA record information from the NSD secondary server**

```bash
$ dig SOA grpX.<lab_domain>.te-labs.training. @100.100.X.131 +short
```

**5. Retrieve the SOA record using multi-line output**

```bash
$ dig SOA grpX.<lab_domain>.te-labs.training. @100.100.X.131 +multi
```

## 4.4 Verifying NS Records

**6. Retrieve only the NS record values from the BIND9 secondary server**

```bash
$ dig NS grpX.<lab_domain>.te-labs.training. @100.100.X.130 +short
```

**7. Retrieve the NS records using multi-line output**

```bash
$ dig NS grpX.<lab_domain>.te-labs.training. @100.100.X.130 +multi
```

## 4.5 Discussion

**Question:** Is your zone propagation working? Can you retrieve your zone data from the secondary authoritative servers?

Discuss the following observations with the workshop facilitators:

1. Are all three authoritative servers returning the expected SOA records?
2. Do the SOA serial numbers match across the primary and secondary servers?
3. Are the secondary servers returning authoritative responses?
4. Can you retrieve the NS records from the secondary servers?
5. What happens if the zone transfer fails?
6. What is the role of DNS NOTIFY in propagating zone updates?

---

# 5. Lab Completion

After completing this lab, participants should be able to:

- Understand the hidden primary and secondary authoritative DNS architecture.
- Configure a primary authoritative server using BIND9.
- Create and validate DNS zone files.
- Configure a BIND9 secondary authoritative server.
- Configure an NSD secondary authoritative server.
- Understand DNS NOTIFY and AXFR zone transfers.
- Verify zone propagation using SOA and NS queries.
- Interpret authoritative DNS responses.

## Further Exploration

Participants are encouraged to explore the official documentation to understand authoritative DNS server configuration, zone transfers, and DNS operational practices.

- [ISC BIND 9 Documentation](https://bind9.readthedocs.io/)
- [ISC BIND 9 Knowledge Base](https://kb.isc.org/)
- [NSD Documentation – NLnet Labs](https://www.nlnetlabs.nl/projects/nsd/about/)
- [NLnet Labs](https://www.nlnetlabs.nl/)
- [ICANN](https://www.icann.org/)
- [IANA](https://www.iana.org/)
- [APNIC](https://www.apnic.net/)

---

**LKNOG10 – DNSSEC Workshop**

Colombo, Sri Lanka

**Workshop Facilitator:** Champika Wijayatunga

*Lanka Network Operators Group (LKNOG)*
