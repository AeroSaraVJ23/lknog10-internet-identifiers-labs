![LKNOG Logo](../../assets/lknog-logo.png)

# LKNOG10 DNSSEC Workshop – Colombo, Sri Lanka

**Facilitator:** Champika Wijayatunga

# Lab 01: Introduction to Domain Information Groper (`dig`)

---

## 1. Introduction

Working with `dig` and understanding its output are essential skills for DNS troubleshooting, analysis, and debugging.

The **Domain Information Groper (`dig`)** is a flexible command-line utility used to query DNS servers, retrieve DNS resource records, and investigate DNS resolution behaviour.

Although `dig` provides an extensive range of options, this lab focuses on its commonly used features and introduces some of its advanced capabilities. Participants are encouraged to explore the tool further beyond this workshop.

## 2. Learning Objectives

By completing this lab, participants will be able to:

1. Become familiar with the use of the `dig` command-line tool.
2. Retrieve and examine different DNS resource records.
3. Understand and interpret the different sections of `dig` output.
4. Identify common DNS configuration and resolution issues.
5. Retrieve and examine DNSSEC-related resource records.

## 3. Command-Line Conventions

Throughout this lab, commands use the following conventions:

| Symbol | Description |
|---|---|
| `$` | Execute the command as a general user (non-root). |
| `#` | Execute the command as the root user. |
| `rtrX>` | Execute commands on remote network equipment. |
| `mysql>` | Execute commands within a specific application or program. |

**Note:** Unless otherwise specified, all commands in this lab should be executed as a general user.

## 4. Lab Environment

The following equipment and systems are used during this workshop.

| Component | Hostname / Details |
|---|---|
| Client | `grpX-cli` |
| DNS Resolver | `grpX-resolv1` |
| DNS Software | BIND9 (ISC) |

Participants should use the assigned client and resolver systems where applicable.

---

## 5. Understanding the `dig` Tool

The `dig` utility was originally distributed with BIND and is commonly available on Unix-like operating systems.

It is primarily used for:

- Querying DNS servers.
- Retrieving DNS resource records.
- Investigating DNS resolution issues.
- Examining DNS responses.
- Troubleshooting DNSSEC-related configurations.

Other DNS implementations provide similar utilities, such as `kdig`. Older DNS troubleshooting utilities include `nslookup` and `host`.

### 5.1 Accessing the Manual

The `dig` manual provides a comprehensive list of available options and usage instructions.

```bash
man dig
```

You do not need to memorise every available option. Focus on understanding the commonly used commands and their outputs.

### 5.2 Basic Syntax

A typical `dig` command follows this structure:

```bash
dig @SERVER NAME TYPE
```

Where:

| Parameter | Description |
|---|---|
| `SERVER` | DNS server hostname or IP address to query. |
| `NAME` | Domain name or resource record name to look up. |
| `TYPE` | DNS resource record type, such as A, AAAA, MX, NS, SOA, or DNSKEY. |

**Important:**

- If no DNS server is specified, `dig` uses the name servers configured in `/etc/resolv.conf`.
- If no record type is specified, `dig` queries for an A record by default.
- If no usable resolver is configured, `dig` may attempt to query the local host.

### 5.3 Understanding `dig` Output

A typical `dig` response contains several sections.

#### Example command

```bash
dig www.icann.org A
```

#### Important output sections

**1. Command Information**

The output begins with information about the `dig` version and the command executed.

**2. HEADER Section**

The HEADER section provides information about the DNS response, including the response status, flags, and query identifiers.

The following flags are important when analysing DNS responses:

| Flag | Meaning | Description |
|---|---|---|
| QR | Query Response | Indicates whether the message is a query or response. |
| AA | Authoritative Answer | Indicates that the responding server is authoritative for the queried data. |
| TC | Truncated | Indicates that the response was truncated. |
| RD | Recursion Desired | Indicates that recursion was requested. |
| RA | Recursion Available | Indicates that the server supports recursion. |
| AD | Authentic Data | Indicates that the resolver considers the answer data authenticated through DNSSEC validation. |
| CD | Checking Disabled | Indicates that DNSSEC checking was disabled for the query. |
| Z | Reserved | Reserved flag bits. |

**3. OPT PSEUDOSECTION**

Displays additional information associated with EDNS (Extension Mechanisms for DNS), such as supported UDP payload size and DNSSEC-related options.

**4. QUESTION SECTION**

Displays the original DNS query, including the queried domain name, class, and record type.

**5. ANSWER SECTION**

Contains the DNS resource records returned in response to the query.

This is generally the most important section when retrieving DNS information.

**6. AUTHORITY SECTION**

Contains information about the authoritative servers for the queried domain or zone, when provided.

**7. ADDITIONAL SECTION**

Contains supplementary records that may assist in processing the response, such as IP addresses of name servers.

**8. STATISTICS SECTION**

Displays query metadata, including:

| Field | Description |
|---|---|
| `Query time` | Time taken to receive the response. |
| `SERVER` | IP address and port of the responding DNS server. |
| `WHEN` | Timestamp when the query was executed. |
| `MSG SIZE rcvd` | Size of the received DNS response message in bytes. |

**Tip:** Not every response contains all these sections. The sections displayed depend on the query and the response received.

---

## 6. Sending DNS Queries Using `dig`

In this section, you will perform DNS queries against different resolvers and examine the responses.

### 6.1 Querying Different DNS Resolvers

**Objective:** Retrieve the IPv4 address associated with `www.icann.org` using different DNS resolvers.

Execute the following commands:

**1. Query the system-configured resolver**

```bash
dig www.icann.org A
```

**2. Query Google Public DNS**

```bash
dig @8.8.8.8 www.icann.org A
```

**3. Query Quad9 DNS**

```bash
dig @9.9.9.9 www.icann.org A
```

**4. Query Cloudflare DNS**

```bash
dig @1.1.1.1 www.icann.org A
```

**Exercise 1 – Compare DNS Responses**

Compare the outputs obtained from all four queries.

Consider the following questions:

1. Are the returned IP addresses identical?
2. Are the query times different?
3. Do the responding server addresses differ?
4. Are the response flags identical?
5. Are there any differences in the ANSWER, AUTHORITY, or ADDITIONAL sections?
6. Why might different DNS resolvers return different results?

**Discussion:** Discuss your observations with the workshop facilitators.

### 6.2 Querying Different DNS Resource Records

Now explore different DNS resource record types using the assigned resolver.

**5. Retrieve the NS records**

```bash
dig NS icann.org
```

**6. Retrieve the A record**

```bash
dig www.icann.org A
```

**7. Retrieve the SOA record**

```bash
dig SOA icann.org
```

**8. Query the SOA record from a specific name server**

```bash
dig SOA icann.org @ns.icann.org.
```

**Exercise 2 – Examine DNS Resource Records**

Investigate the returned records and identify:

- The authoritative name servers for `icann.org`.
- The IPv4 address associated with `www.icann.org`.
- The primary name server specified in the SOA record.
- The responsible party's mailbox field in the SOA record.
- The SOA serial number and other timing parameters.

Discuss the results with your facilitators.

---

## 7. Exploring Useful `dig` Options

The `dig` utility provides several options that simplify DNS queries and assist with troubleshooting.

### 7.1 `+short` – Display Concise Results

The `+short` option displays only the queried resource record values.

**9. Execute:**

```bash
dig www.icann.org A +short
```

**Expected result:** One or more IPv4 addresses, without the full DNS response sections.

### 7.2 `+noall +answer` – Display Only the Answer Section

The `+noall` option suppresses the default output sections, while `+answer` displays the ANSWER section.

**10. Execute:**

```bash
dig www.icann.org A +noall +answer
```

**Expected result:** The returned DNS resource record information, including its TTL, class, type, and value.

### 7.3 `+trace` – Trace DNS Resolution

The `+trace` option follows the DNS delegation hierarchy, starting from the root DNS servers and proceeding through the relevant delegations towards the destination domain.

**11. Execute:**

```bash
dig www.icann.org A +trace
```

**Exercise:** Observe the sequence of DNS servers involved in resolving the domain.

Identify:

- The root DNS servers.
- The relevant Top-Level Domain (TLD) name servers.
- The authoritative name servers for the destination domain.

### 7.4 `-x` – Reverse DNS Lookup

The `-x` option performs a reverse DNS lookup by querying the PTR record associated with an IP address.

**12. Execute:**

```bash
dig -x 192.0.47.7
```

**Exercise:** Identify the PTR record returned, if available.

### 7.5 `-f` – Query Multiple Domains from a File

The `-f` option allows multiple DNS queries to be read from a file.

First, create a text file containing the domain names:

```bash
echo "icann.org google.com gmail.com" > test_batch_lookup.txt
```

Execute the following command:

**13. Execute:**

```bash
dig -f test_batch_lookup.txt +short
```

**Exercise:** Observe how `dig` processes multiple queries from the input file.

### 7.6 CHAOS Class Queries – Server Information

DNS supports different record classes. The CHAOS (`CH`) class can be used to query certain server-specific information.

Some DNS servers expose diagnostic information through special TXT records.

**hostname.bind**

The `hostname.bind` query may return the hostname of the DNS server, if the server permits it.

**14. Execute:**

```bash
dig CHAOS TXT hostname.bind @ns.icann.org.
```

**15. Execute:**

```bash
dig CHAOS TXT hostname.bind @d.root-servers.net
```

**id.server**

The `id.server` query may return an identifier associated with the DNS server.

**16. Execute:**

```bash
dig CHAOS TXT ID.SERVER @d.root-servers.net
```

**17. Execute:**

```bash
dig CHAOS TXT ID.SERVER @9.9.9.9
```

**18. Execute:**

```bash
dig CHAOS TXT ID.SERVER @ns.icann.org.
```

**version.bind**

BIND servers may respond to queries for `version.bind` using a TXT record in the CHAOS class.

By default, this may disclose the installed BIND version. However, administrators can configure servers to hide or customise this information.

**19. Execute:**

```bash
dig CHAOS TXT version.bind @ns.icann.org.
```

**20. Execute:**

```bash
dig CHAOS TXT version.bind @d.root-servers.net
```

**21. Execute:**

```bash
dig CHAOS TXT version.bind @9.9.9.9
```

**Exercise – Server Information Discovery**

Compare the results of the CHAOS class queries.

Consider:

1. Which servers provide hostname information?
2. Which servers provide server identifiers?
3. Can you retrieve the BIND version from every queried server?
4. Why might DNS administrators restrict access to this information?

**Note:** These diagnostic queries may return no answer or be refused. This is expected when the queried server does not expose the requested information.

---

## 8. Using `dig` to Retrieve DNSSEC Information

DNSSEC (Domain Name System Security Extensions) adds cryptographic authentication to DNS data. It enables validating resolvers to verify the authenticity and integrity of DNS responses.

DNSSEC introduces additional DNS resource record types, including:

- **RRSIG:** Contains digital signatures associated with DNS resource record sets.
- **DNSKEY:** Contains public keys used for DNSSEC validation.
- **DS:** Delegation Signer record used to establish the chain of trust between parent and child zones.

In this section, you will retrieve and examine these DNSSEC-related records.

### 8.1 Retrieving RRSIG Records

The `+dnssec` option sets the DNSSEC OK (DO) bit in the EDNS OPT record, indicating that the client wishes to receive DNSSEC-related records where available.

**22. Query the A record with DNSSEC information**

```bash
dig www.icann.org A +dnssec
```

**23. Query the NS records with DNSSEC information**

```bash
dig icann.org NS +dnssec
```

**Exercise:** Examine the output and identify any RRSIG records returned.

Look for:

- The algorithm used for the signature.
- The key tag.
- The signature inception time.
- The signature expiration time.
- The signer name.

### 8.2 Retrieving DNSKEY Records

DNSKEY records contain the public keys associated with a DNSSEC-enabled zone.

These keys are used by validating resolvers to verify the signatures attached to DNS resource records.

**24. Retrieve the DNSKEY records**

```bash
dig icann.org DNSKEY
```

**25. Display DNSKEY records in a more readable format**

```bash
dig icann.org DNSKEY +multi
```

**Exercise:** Examine the DNSKEY output and identify:

- The flags field.
- The protocol field.
- The algorithm number.
- The public key data.

### 8.3 Retrieving DS Records

The Delegation Signer (DS) record establishes a link between a parent zone and a child zone in the DNSSEC chain of trust.

It contains a cryptographic digest of a DNSKEY record from the child zone.

**26. Retrieve the DS record**

```bash
dig icann.org DS
```

**Exercise:** Examine the returned DS record and identify:

- Key tag.
- DNSSEC algorithm.
- Digest type.
- Digest value.

**Discussion:** Explain how DS records help establish the DNSSEC chain of trust between parent and child zones.

---

## 9. Lab Review and Discussion

After completing the exercises, review the following questions:

1. What is the purpose of the `dig` utility?
2. What is the difference between querying a system-configured resolver and specifying a public resolver?
3. What information can be obtained from A, NS, and SOA records?
4. What is the difference between forward and reverse DNS lookups?
5. How does the `+trace` option help troubleshoot DNS resolution?
6. What information is displayed by the `+short` and `+noall +answer` options?
7. What are RRSIG, DNSKEY, and DS records?
8. How does DNSSEC help protect DNS responses against data tampering?
9. What is the purpose of the DNSSEC chain of trust?

## 10. Further Reading and References

Explore the following resources to develop a deeper understanding of DNS and DNSSEC.

- [BIND 9 Documentation – ISC](https://bind9.readthedocs.io/)
- [dig Manual Page](https://bind9.readthedocs.io/en/latest/manpages.html)
- [DNSSEC – ICANN](https://www.icann.org/resources/pages/dnssec-what-is-it-why-important-2019-03-05-en)
- [DNSSEC – APNIC](https://www.apnic.net/community/security/dnssec/)
- [RFC 4033 – DNS Security Introduction and Requirements](https://www.rfc-editor.org/rfc/rfc4033)
- [RFC 4034 – Resource Records for DNS Security Extensions](https://www.rfc-editor.org/rfc/rfc4034)
- [RFC 4035 – Protocol Modifications for DNS Security Extensions](https://www.rfc-editor.org/rfc/rfc4035)

---

## Acknowledgements

This lab is based on the practical DNS training material prepared for the **LKNOG10 DNSSEC Workshop**, conducted in Colombo, Sri Lanka.

**Facilitator:** Champika Wijayatunga

**Event:** LKNOG10 – Lanka Network Operators Group

---

*LKNOG10 | Advancing Internet Operations Through Knowledge Sharing* 