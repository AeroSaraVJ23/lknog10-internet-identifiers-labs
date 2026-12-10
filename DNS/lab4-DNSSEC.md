![LKNOG Logo](../assets/lknog-logo.png)

# Lab 04: DNSSEC Signing on a Hidden Primary Authoritative Server

**LKNOG10 DNSSEC Workshop — Colombo, Sri Lanka**  
**Instructor:** Champika Wijayatunga  
**Platform:** TE Labs Virtual Lab Environment  
**Primary DNS Server:** `grpX-soa`  
**DNS Software:** BIND9 (ISC)

---

## 1. Introduction

This lab focuses on configuring **DNS Security Extensions (DNSSEC)** on a hidden primary authoritative DNS server using BIND9.

DNSSEC adds cryptographic authentication to DNS responses. It enables DNS resolvers to verify that DNS data has not been modified and that the information originates from an authorised source.

In this exercise, participants will configure DNSSEC signing on the hidden primary authoritative DNS server, generate the required cryptographic keys, and verify that the DNS zone has been successfully signed.

### Lab objectives

By completing this lab, participants will learn how to:

- Configure DNSSEC signing on a BIND9 authoritative DNS server.
- Create and configure a directory for DNSSEC key storage.
- Define a DNSSEC policy using BIND9.
- Generate Key Signing Keys (KSKs) and Zone Signing Keys (ZSKs).
- Verify the DNSSEC signing status of a zone.
- Inspect DNSKEY and RRSIG records using `dig`.
- Verify that the signed DNS zone is available from the secondary authoritative DNS server.

### Equipment and access

| Component | Details |
|---|---|
| Primary hidden authoritative server | `grpX-soa` |
| DNS software | BIND9 (ISC) |
| Primary server IPv4 address | `100.100.X.66` |
| Secondary authoritative server 1 | `grpX-ns1` |
| Secondary server IPv4 address | `100.100.X.130` |
| Secondary authoritative server 2 | `grpX-ns2` |
| Secondary server IPv4 address | `100.100.X.131` |

**Note:** Replace `X` with your assigned group number and `<lab_domain>` with the domain configured for your group.

---

## 2. Understanding DNSSEC Keys

Before configuring DNSSEC, it is useful to understand the two types of keys used in this exercise.

### 2.1 Key Signing Key (KSK)

The Key Signing Key is used to digitally sign the DNSKEY record set of a DNS zone.

Its public key is published in the DNSKEY record set. The KSK is also used to establish the connection between the zone's DNSKEY records and its parent zone through a Delegation Signer (DS) record.

### 2.2 Zone Signing Key (ZSK)

The Zone Signing Key is used to digitally sign the other resource record sets within the DNS zone.

This allows resolvers to verify the authenticity and integrity of DNS records.

### 2.3 KSK vs ZSK

| Feature | KSK | ZSK |
|---|---|---|
| Full name | Key Signing Key | Zone Signing Key |
| Purpose | Signs the DNSKEY record set | Signs other zone record sets |
| Typical lifecycle in this lab | 365 days | 60 days |
| Algorithm | ECDSAP256SHA256 | ECDSAP256SHA256 |

The DNSSEC policy configured in this lab manages the lifecycle and rollover of these keys automatically.

---

## 3. Access the Hidden Primary Authoritative Server

Access your assigned group environment through the TE Labs virtual lab platform.

1. Open the lab portal: https://lk.te-labs.training/
2. Select your assigned group number.
3. Open the terminal session.
4. Access the hidden primary authoritative DNS server:

`grpX-soa`

The DNSSEC configuration activities in this lab must be performed on this server.

**Important:** Make sure you are working on `grpX-soa`, not on the recursive resolvers or secondary authoritative servers.

---

## 4. Create a Directory for DNSSEC Keys

BIND9 requires a directory to store the DNSSEC key files generated during zone signing.

Create a directory named `keys` under `/var/lib/bind/`.

### Step 1 — Create the directory

```bash
$ sudo mkdir -p /var/lib/bind/keys
```

The `-p` option creates the directory if it does not already exist.

### Step 2 — Assign ownership

```bash
$ sudo chown -R bind:bind /var/lib/bind/keys
```

This assigns ownership of the directory and its contents to the `bind` user and group.

**Why is this necessary?**

BIND9 runs under the `bind` system account. The service needs the appropriate permissions to create, read and manage DNSSEC key files.

---

## 5. Configure BIND9 for DNSSEC Signing

Next, configure the authoritative DNS zone to enable DNSSEC signing.

### Step 1 — Open the BIND local configuration file

```bash
$ sudo nano /etc/bind/named.conf.local
```

### Step 2 — Configure the zone

Add or update the following zone configuration.

```bind
zone "grpX.<lab_domain>.te-labs.training" {
    type primary;
    file "/var/lib/bind/zones/db.grpX";

    allow-transfer { any; };
    also-notify {
        100.100.X.130;
        100.100.X.131;
    };

    key-directory "/var/lib/bind/keys";
    inline-signing yes;
    dnssec-policy te-labs;
};
```

### Understanding the configuration

| Configuration directive | Description |
|---|---|
| `zone` | Specifies the DNS zone being configured. |
| `type primary` | Identifies this server as the primary authoritative server. |
| `file` | Specifies the path to the original zone file. |
| `allow-transfer` | Defines which hosts are permitted to transfer the zone. |
| `also-notify` | Specifies the secondary authoritative servers to notify when the zone changes. |
| `key-directory` | Defines where DNSSEC key files are stored. |
| `inline-signing yes` | Enables automatic inline signing of the zone. |
| `dnssec-policy` | Associates the zone with the defined DNSSEC policy. |

**Note:** The `allow-transfer { any; };` directive is retained from the workshop configuration. In production deployments, zone transfers should be restricted to authorised secondary servers and protected appropriately.

---

## 6. Define the DNSSEC Policy

A DNSSEC policy defines how BIND9 generates, manages, and rotates cryptographic keys, as well as how it maintains DNSSEC signatures.

Add the following policy definition to the BIND configuration.

```bind
// DNSSEC POLICIES
dnssec-policy te-labs {
    dnskey-ttl 300;

    keys {
        ksk lifetime 365d algorithm ecdsap256sha256;
        zsk lifetime 60d algorithm ecdsap256sha256;
    };

    max-zone-ttl 300;
    parent-ds-ttl 300;
    parent-propagation-delay 1h;

    publish-safety 7d;
    retire-safety 7d;

    signatures-refresh 5d;
    signatures-validity 15d;
    signatures-validity-dnskey 15d;

    zone-propagation-delay 1h;
};
```

### Understanding the DNSSEC policy parameters

| Parameter | Configured value | Description |
|---|---|---|
| `dnskey-ttl` | 300 seconds | TTL for DNSKEY records. |
| `ksk lifetime` | 365 days | Defines the lifetime of the Key Signing Key. |
| `zsk lifetime` | 60 days | Defines the lifetime of the Zone Signing Key. |
| `algorithm` | `ecdsap256sha256` | Cryptographic algorithm used for both keys. |
| `max-zone-ttl` | 300 seconds | Maximum zone record TTL considered by the policy. |
| `parent-ds-ttl` | 300 seconds | TTL associated with the parent DS record. |
| `parent-propagation-delay` | 1 hour | Estimated time allowed for parent DS information to propagate. |
| `publish-safety` | 7 days | Safety period before retiring or replacing keys. |
| `retire-safety` | 7 days | Safety period associated with key retirement. |
| `signatures-refresh` | 5 days | Interval for refreshing signatures. |
| `signatures-validity` | 15 days | Validity period for ordinary zone signatures. |
| `signatures-validity-dnskey` | 15 days | Validity period for DNSKEY signatures. |
| `zone-propagation-delay` | 1 hour | Estimated zone propagation delay. |

**Important:** These values are the parameters specified for this workshop exercise. BIND9 uses the policy to manage key generation, publication, rollover and signing operations.

---

## 7. Apply the Configuration

After adding the zone configuration and DNSSEC policy, save the file and apply the changes.

### Step 1 — Restart the BIND9 service

```bash
$ sudo systemctl restart bind9
```

This restarts the BIND9 service so that it reads the updated configuration.

### Step 2 — Reload the server configuration

```bash
$ sudo rndc reload
```

Expected output:

```text
server reload successful
```

The reload command requests BIND9 to reload its configuration and zone data.

---

## 8. Verify DNSSEC Key Generation

Once the DNSSEC configuration has been applied, BIND9 should generate the required cryptographic keys.

### Step 1 — Inspect the DNSSEC key directory

Execute:

```bash
$ ls -la /var/lib/bind/keys
```

You should see files similar to the following:

```text
-rw-r--r-- 1 bind bind 481 May 18 19:33 KgrpX.<lab_domain>.te-labs.training.+013+05509.key
-rw------- 1 bind bind 235 May 18 19:33 KgrpX.<lab_domain>.te-labs.training.+013+05509.private
-rw-r--r-- 1 bind bind 566 May 18 19:33 KgrpX.<lab_domain>.te-labs.training.+013+05509.state

-rw-r--r-- 1 bind bind 594 May 18 18:28 KgrpX.<lab_domain>.te-labs.training.+013+20107.key
-rw------- 1 bind bind 290 May 18 18:28 KgrpX.<lab_domain>.te-labs.training.+013+20107.private
-rw-r--r-- 1 bind bind 740 May 18 18:28 KgrpX.<lab_domain>.te-labs.training.+013+20107.state
```

The key identifiers and file sizes shown above are examples. Your generated key identifiers may differ.

### Step 2 — Understand the generated files

BIND9 generates several files for each DNSSEC key.

| File extension | Description |
|---|---|
| `.key` | Contains the public key information. |
| `.private` | Contains the private key material. |
| `.state` | Stores the key's lifecycle and management state. |

**Security note:** Private key files contain sensitive cryptographic material. Do not share, publish, or expose `.private` files.

### Step 3 — Identify the KSK and ZSK

The generated keys should include:

- One Key Signing Key (KSK).
- One Zone Signing Key (ZSK).

The key roles can be identified using the DNSSEC status command in the next section.

---

## 9. Verify the DNSSEC Signing Status

BIND9 provides the `rndc dnssec -status` command to inspect the DNSSEC policy and the status of the keys associated with a zone.

Execute:

```bash
$ rndc dnssec -status grpX.<lab_domain>.te-labs.training
```

### Example output

```text
dnssec-policy: te-labs
current time: Tue May 19 14:01:58 2026

key: 20107 (ECDSAP256SHA256), KSK
published:      yes - since Mon May 18 18:28:59 2026
key signing:    yes - since Mon May 18 18:28:59 2026
Next rollover scheduled on Tue May 11 17:23:59 2027
- goal:           omnipresent
- dnskey:         rumoured
- ds:             hidden
- key rrsig:      rumoured

key: 5509 (ECDSAP256SHA256), ZSK
published:      yes - since Mon May 18 18:28:59 2026
zone signing:   yes - since Mon May 18 18:28:59 2026
Next rollover scheduled on Fri Jul 10 17:23:59 2026
- goal:           omnipresent
- dnskey:         rumoured
- zone rrsig:    omnipresent
```

Your output may contain different key identifiers, dates and key states.

### Understanding the output

| Field | Description |
|---|---|
| `dnssec-policy` | The DNSSEC policy applied to the zone. |
| `KSK` | Identifies the Key Signing Key. |
| `ZSK` | Identifies the Zone Signing Key. |
| `published` | Indicates whether the key has been published. |
| `key signing` | Indicates whether the KSK is being used for key signing. |
| `zone signing` | Indicates whether the ZSK is being used for zone signing. |
| `Next rollover scheduled` | Displays the next scheduled key rollover. |
| `dnskey` | Shows the DNSKEY publication state. |
| `ds` | Shows the state of the Delegation Signer record. |
| `key rrsig` | Shows the state of the DNSKEY RRset signature. |
| `zone rrsig` | Shows the state of the zone's resource record signatures. |

The status values such as `rumoured`, `omnipresent`, and `hidden` represent stages in BIND9's DNSSEC key lifecycle.

**Important:** A key being published and used for signing does not necessarily mean that the complete chain of trust has been established.

---

## 10. Inspect the Signing Operations

Use the following command to inspect the signing operations associated with the zone.

```bash
$ rndc signing -list grpX.<lab_domain>.te-labs.training
```

Example output:

```text
Done signing with key 5509/ECDSAP256SHA256
Done signing with key 20107/ECDSAP256SHA256
```

This indicates that BIND9 has completed the signing operations using the generated ZSK and KSK.

---

## 11. Query the Signed DNS Zone

After confirming the signing status, use `dig` to inspect the DNS records served by the primary authoritative server.

The following queries help identify the DNSSEC-related records and verify that signatures are being returned.

### Important distinction: Signing vs Chain of Trust

<mark>Warning</mark>

At this stage, you have only signed the DNS zone. You have **not yet established the complete DNSSEC chain of trust**.

The zone can contain DNSKEY and RRSIG records while still lacking a valid DS record in its parent zone.

A signed zone alone does not guarantee that recursive resolvers can validate it as trusted.

### 11.1 Query the SOA record

```bash
$ dig SOA grpX.<lab_domain>.te-labs.training @100.100.X.66
```

This queries the Start of Authority (SOA) record from the primary authoritative DNS server.

### 11.2 Query the SOA record with DNSSEC information

```bash
$ dig SOA grpX.<lab_domain>.te-labs.training @100.100.X.66 +dnssec
```

The `+dnssec` option requests DNSSEC-related records, including signatures, where available.

### 11.3 Query the DNSKEY records

```bash
$ dig DNSKEY grpX.<lab_domain>.te-labs.training @100.100.X.66
```

This retrieves the DNSKEY records published by the primary authoritative server.

### 11.4 Query DNSKEY records with DNSSEC information and detailed formatting

```bash
$ dig DNSKEY grpX.<lab_domain>.te-labs.training @100.100.X.66 +dnssec +multi
```

The options are:

| Option | Description |
|---|---|
| `+dnssec` | Requests DNSSEC-related records. |
| `+multi` | Displays resource records in a more readable, multiline format. |

Inspect the DNSKEY and RRSIG records in the response.

---

## 12. Verify DNSSEC Records on the Secondary Authoritative Server

The next step is to query the secondary authoritative DNS server and verify that the signed zone is available there.

The secondary server used in this exercise is:

`grpX-ns1` — `100.100.X.130`

### 12.1 Query DNSKEY records from the secondary server

```bash
$ dig DNSKEY grpX.<lab_domain>.te-labs.training @100.100.X.130
```

### 12.2 Query DNSKEY records with DNSSEC information

```bash
$ dig DNSKEY grpX.<lab_domain>.te-labs.training @100.100.X.130 +dnssec +multi
```

### 12.3 Query the SOA record with DNSSEC information

```bash
$ dig SOA grpX.<lab_domain>.te-labs.training @100.100.X.130 +dnssec +multi
```

Compare the responses received from the primary and secondary servers.

Look for:

- The DNSKEY records.
- The RRSIG records.
- The SOA record.
- Consistent zone information between the primary and secondary servers.

This helps verify that the signed zone is being served by the secondary authoritative server as expected.

---

## 13. Summary of Commands

The following table provides a quick reference to the commands used throughout this lab.

| Task | Command |
|---|---|
| Create DNSSEC key directory | `sudo mkdir -p /var/lib/bind/keys` |
| Assign directory ownership | `sudo chown -R bind:bind /var/lib/bind/keys` |
| Edit BIND configuration | `sudo nano /etc/bind/named.conf.local` |
| Restart BIND9 | `sudo systemctl restart bind9` |
| Reload BIND configuration | `sudo rndc reload` |
| Inspect generated keys | `ls -la /var/lib/bind/keys` |
| Check DNSSEC status | `rndc dnssec -status grpX.<lab_domain>.te-labs.training` |
| Inspect signing operations | `rndc signing -list grpX.<lab_domain>.te-labs.training` |
| Query SOA record | `dig SOA grpX.<lab_domain>.te-labs.training @100.100.X.66` |
| Query DNSKEY records | `dig DNSKEY grpX.<lab_domain>.te-labs.training @100.100.X.66` |
| Query DNSKEY with signatures | `dig DNSKEY grpX.<lab_domain>.te-labs.training @100.100.X.66 +dnssec +multi` |

---

## 14. Lab Completion Checklist

Before completing this exercise, ensure that you have performed the following tasks.

- [ ] Accessed the hidden primary authoritative DNS server (`grpX-soa`).
- [ ] Created `/var/lib/bind/keys`.
- [ ] Assigned ownership to the `bind` user and group.
- [ ] Updated `/etc/bind/named.conf.local`.
- [ ] Configured the zone for inline DNSSEC signing.
- [ ] Defined the `te-labs` DNSSEC policy.
- [ ] Restarted the BIND9 service and reloaded the configuration.
- [ ] Verified that the KSK and ZSK key files were generated.
- [ ] Checked the DNSSEC status using `rndc dnssec -status`.
- [ ] Inspected signing operations using `rndc signing -list`.
- [ ] Queried the SOA and DNSKEY records from the primary server.
- [ ] Queried the DNSKEY and SOA records from the secondary server.
- [ ] Identified the DNSKEY and RRSIG records in the query responses.
- [ ] Understood that the zone is signed but the complete chain of trust has not yet been established.

---

## 15. Conclusion

In this lab, participants configured DNSSEC signing on a hidden primary authoritative DNS server using BIND9.

They created the DNSSEC key storage directory, configured a DNSSEC policy, generated KSK and ZSK key pairs, and inspected the signing status of the zone.

Finally, they used DNS queries to inspect DNSKEY and RRSIG records served by the primary and secondary authoritative DNS servers.

**The next stage is to establish and verify the DNSSEC chain of trust by configuring the required DS information in the parent zone.**

