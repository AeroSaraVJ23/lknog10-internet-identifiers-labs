![LKNOG Logo](../assets/lknog-logo.png)

# Lab 05: Generating and Publishing Delegation Signer (DS) Records

**LKNOG10 DNSSEC Workshop — Colombo, Sri Lanka**  
**Instructor:** Champika Wijayatunga  
**Platform:** TE Labs Virtual Lab Environment

---

## 1. Introduction

This lab focuses on generating a **Delegation Signer (DS) record** for a DNSSEC-signed child zone and publishing it in the parent zone to establish the DNSSEC chain of trust.

In the previous lab, DNSSEC signing was configured on the hidden primary authoritative DNS server (`grpX-soa`). The zone now has DNSSEC keys and digitally signed resource records.

However, signing the child zone alone does not establish a complete chain of trust. The parent zone must also publish a DS record that corresponds to the child's Key Signing Key (KSK).

In this exercise, participants will generate the DS record from the KSK, submit it to the parent zone through the TE Labs network diagram, and verify that the DS record has been published successfully.

### Lab objectives

By completing this lab, participants will learn how to:

- Identify the Key Signing Key (KSK) from the generated DNSSEC keys.
- Generate a DS record using `dnssec-dsfromkey`.
- Understand two different methods of generating DS records.
- Submit the generated DS record to the parent zone.
- Verify the published DS record using `dig`.
- Inspect the DNSSEC delegation chain using `dig +trace`.
- Validate DNSSEC information using an online DNS lookup tool.

### Domain information

| Component | Domain |
|---|---|
| Child domain | `grpX.<lab_domain>.te-labs.training` |
| Parent domain | `<lab_domain>.te-labs.training` |
| Hidden primary authoritative server | `grpX-soa` |
| Primary server IPv4 address | `100.100.X.66` |
| Recursive resolver 1 | `grpX-resolv1` |
| Recursive resolver 2 | `grpX-resolv2` |

**Important:** Replace `X` with your assigned group number and `<lab_domain>` with your assigned lab domain.

---

## 2. Understanding the Delegation Signer (DS) Record

A DS record is stored in the parent zone and contains a cryptographic digest of the child zone's KSK.

It allows validating resolvers to establish a chain of trust between the parent and child zones.

The DNSSEC chain of trust works as follows:

1. The parent zone publishes a DS record for the child zone.
2. The DS record corresponds to the child's KSK.
3. The child's DNSKEY record set contains the public KSK.
4. The resolver checks whether the child's KSK matches the DS record published by the parent.
5. If the cryptographic verification succeeds, the resolver can continue validating the child's signed DNS records.

### KSK and ZSK identification

From the previous lab, BIND9 generated two DNSSEC keys.

| Key | Key Tag | Purpose |
|---|---:|---|
| ZSK | `05509` | Signs the zone's resource record sets. |
| KSK | `20107` | Signs the DNSKEY record set and is used to generate the DS record. |

**Important:** The DS record must be generated from the **KSK**, not the ZSK.

The key tag identifies the DNSSEC key. It is included in the DS record to help identify the corresponding key.

---

## 3. Access the Hidden Primary Authoritative Server

Access the TE Labs virtual lab environment:

https://lk.te-labs.training/

1. Select your assigned group number.
2. Open the terminal session.
3. Access the hidden primary authoritative DNS server:

`grpX-soa`

All DS generation activities in this section must be performed on the hidden primary authoritative server.

---

## 4. Inspect the Signed Zone and DNSSEC Keys

Before generating the DS record, verify that the zone is signed and identify the generated DNSSEC keys.

### Step 1 — Query the SOA record with DNSSEC information

Execute:

```bash
$ dig @localhost SOA grpX.<lab_domain>.te-labs.training +dnssec
```

Example output:

```text
;; ANSWER SECTION:
grpX.<lab_domain>.te-labs.training. 300 IN SOA \
soa.grpX.<lab_domain>.te-labs.training. \
dnsadmin.grpX.<lab_domain>.te-labs.training. \
8 604800 86400 2419200 86400

grpX.<lab_domain>.te-labs.training. 300 IN RRSIG \
SOA 13 4 300 20260602193359 20260518183359 \
5509 grpX.<lab_domain>.te-labs.training. \
InetVyxXESBLJ5MAkPPoF8QfQwczNlIhfM/PspJkV3mLopErJ6HauX46 \
TmwF32XZAIk7Vsu6oaH3LrH9ELhjqQ==
```

The presence of an `RRSIG` record indicates that the SOA record set has a DNSSEC signature.

### Step 2 — Inspect the DNSSEC key files

Execute:

```bash
$ ls -l /var/lib/bind/keys/
```

Example output:

```text
-rw-r--r-- 1 bind bind 481 May 18 19:33 KgrpX.<lab_domain>.te-labs.training.+013+05509.key
-rw------- 1 bind bind 235 May 18 19:33 KgrpX.<lab_domain>.te-labs.training.+013+05509.private
-rw-r--r-- 1 bind bind 566 May 18 19:33 KgrpX.<lab_domain>.te-labs.training.+013+05509.state

-rw-r--r-- 1 bind bind 594 May 18 18:28 KgrpX.<lab_domain>.te-labs.training.+013+20107.key
-rw------- 1 bind bind 290 May 18 18:28 KgrpX.<lab_domain>.te-labs.training.+013+20107.private
-rw-r--r-- 1 bind bind 740 May 18 18:28 KgrpX.<lab_domain>.te-labs.training.+013+20107.state
```

### Step 3 — Identify the KSK key tag

From the example output:

- ZSK key tag: `05509`
- KSK key tag: `20107`

For this exercise, the KSK key tag is `20107`.

Your actual key tags may differ. Always identify the KSK generated in your own environment.

---

## 5. Create a Directory to Store DS Key Files

Create a separate directory to store the generated DS records.

### Step 1 — Create the DS directory

```bash
$ sudo mkdir -p /var/lib/bind/ds
```

This creates the directory `/var/lib/bind/ds`.

### Step 2 — Assign directory ownership

```bash
$ sudo chown -R bind:bind /var/lib/bind/ds
```

This assigns ownership of the directory to the `bind` user and group.

### Step 3 — Create a DS record file

```bash
$ sudo touch /var/lib/bind/ds/DS_YOUR-KSK-key-tag.grpX
```

Replace `YOUR-KSK-key-tag` with your actual KSK key tag.

For example, if your KSK key tag is `20107`:

```bash
$ sudo touch /var/lib/bind/ds/DS_20107.grpX
```

This file will be used to store the generated DS record.

---

## 6. Generate the DS Record

There are two methods available for generating the DS record.

Both methods generate a DS record corresponding to the KSK of your child zone.

### Method 1 — Generate the DS record from the KSK file

The first method uses the public KSK file generated by BIND9.

Execute:

```bash
$ sudo bash -c "dnssec-dsfromkey /var/lib/bind/keys/KgrpX.<lab_domain>.te-labs.training.+XYZ+YOUR-KSK-key-tag.key > /var/lib/bind/ds/DS_YOUR-KSK-key-tag.grpX"
```

Replace the placeholders:

| Placeholder | Replacement |
|---|---|
| `grpX` | Your assigned group |
| `<lab_domain>` | Your assigned lab domain |
| `XYZ` | DNSSEC algorithm number from the key filename |
| `YOUR-KSK-key-tag` | Your actual KSK key tag |

For example, using the sample algorithm number `013` and KSK key tag `20107`:

```bash
$ sudo bash -c "dnssec-dsfromkey /var/lib/bind/keys/KgrpX.<lab_domain>.te-labs.training.+013+20107.key > /var/lib/bind/ds/DS_20107.grpX"
```

The command uses `dnssec-dsfromkey` to calculate the DS record from the public KSK file and redirects the result into the specified output file.

### Method 2 — Generate the DS record using dig and dnssec-dsfromkey

The second method retrieves the DNSKEY records directly from the local BIND9 server and passes them to `dnssec-dsfromkey`.

Execute:

```bash
$ sudo bash -c "dig @localhost DNSKEY grpX.<lab_domain>.te-labs.training | dnssec-dsfromkey -f - grpX.<lab_domain>.te-labs.training > /var/lib/bind/ds/DS_YOUR-KSK-key-tag.grpX"
```

This command performs the following operations:

1. `dig @localhost DNSKEY` queries the local authoritative DNS server for the zone's DNSKEY records.
2. The pipe (`|`) passes the DNS response to the next command.
3. `dnssec-dsfromkey -f -` reads the DNSKEY records from standard input.
4. The domain name identifies the zone for which the DS record is generated.
5. The output is redirected to the DS file.

**Note:** Both methods should produce the DS record for the same KSK when using the same key and digest settings.

---

## 7. Inspect the Generated DS Record

After generating the DS record, inspect the output file to ensure that it contains the expected information.

Execute:

```bash
$ cat /var/lib/bind/ds/DS_YOUR-KSK-key-tag.grpX
```

For example:

```bash
$ cat /var/lib/bind/ds/DS_20107.grpX
```

The output should resemble:

```text
grpX.<lab_domain>.te-labs.training. IN DS 20107 13 2 7D4BCDF6A57633D709E7F078C13B70F649E72516F36CBA3EA01B8795A7EBE394
```

### Understanding the DS record fields

| Field | Example | Description |
|---|---|---|
| Domain name | `grpX.<lab_domain>.te-labs.training.` | Child zone name. |
| Record type | `DS` | Identifies a Delegation Signer record. |
| Key tag | `20107` | Identifies the corresponding KSK. |
| Algorithm | `13` | ECDSAP256SHA256. |
| Digest type | `2` | SHA-256. |
| Digest | `7D4BCDF6...` | Cryptographic digest of the DNSKEY. |

**Important:** The key tag and digest must correspond to the KSK used to sign your child zone. Your generated digest will depend on your actual key.

---

## 8. Submit the DS Record to the Parent Zone

Once the DS record has been generated, it must be submitted to the parent zone.

For this workshop, the TE Labs platform provides an interface through the lab network diagram to update the DS records.

### Step 1 — Display the generated DS record

On the hidden primary authoritative server (`grpX-soa`), execute:

```bash
$ cat /var/lib/bind/ds/DS_YOUR-KSK-key-tag.grpX
```

Copy the complete DS record from the output.

Make sure you copy the entire record, including the key tag, algorithm number, digest type and digest.

### Step 2 — Open the group network diagram

Open the network diagram for your assigned group:

```text
https://<lab_domain>.te-labs.training/grpX
```

Replace:

- `<lab_domain>` with your assigned lab domain.
- `X` with your assigned group number.

### Step 3 — Update the DS record

1. Locate the text field labelled **"Update your DS records!"**.
2. Paste the complete DS record copied from the primary server.
3. Click **Submit**.

### Step 4 — Wait for publication

After submitting the DS record, wait approximately **5 minutes** before continuing.

This allows the parent zone to publish the DS record.

**Important:** Do not proceed immediately. Allow the specified time for the update to become available.

---

## 9. Verify That the DS Record Has Been Published

After submitting the DS record and waiting for the update, verify that it is published in the parent zone.

This verification should be performed from the client terminal (`grpX-cli`).

### Step 1 — Query the DS record

Execute:

```bash
$ dig DS grpX.<lab_domain>.te-labs.training
```

### Example output

```text
; <<>> DiG 9.20.22-1+ubuntu24.04.1+deb.sury.org+1-Ubuntu <<>> DS grpX.<lab_domain>.te-labs.training

;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 51759
;; flags: qr rd ra ad; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; QUESTION SECTION:
;grpX.<lab_domain>.te-labs.training. IN DS

;; ANSWER SECTION:
grpX.<lab_domain>.te-labs.training. 300 IN DS 20107 13 2
7D4BCDF6A57633D709E7F078C13B70F649E72516F36CBA3EA01B8795A7EBE394

;; Query time: 86 msec
;; SERVER: 100.100.42.67#53(100.100.42.67) (UDP)
;; WHEN: Tue May 19 16:10:33 UTC 2026
;; MSG SIZE rcvd: 131
```

Your output may differ depending on your group, DNS server and query time.

### Step 2 — Interpret the response

Check the following fields:

| Field | Expected result | Meaning |
|---|---|---|
| `status` | `NOERROR` | The DNS query completed successfully. |
| `ANSWER` | `1` | One answer was returned in this example. |
| Record type | `DS` | The parent zone returned the DS record. |
| Key tag | `20107` | Corresponds to the KSK key tag. |
| Algorithm | `13` | ECDSAP256SHA256. |
| Digest type | `2` | SHA-256. |
| Digest | Matches generated DS | Confirms that the published DS corresponds to the generated record. |

**Verification checkpoint:** Compare the DS record returned by `dig` with the record generated on `grpX-soa`.

The key tag, algorithm, digest type and digest should match.

---

## 10. Validate the DNSSEC Delegation

After confirming that the DS record is published in the parent zone, proceed to validate the DNSSEC delegation.

This section uses two methods:

1. Command-line verification using `dig +trace`.
2. GUI-based verification using DNSChecker.

### Method 1 — Command-Line Verification

Perform this activity from the recursive resolver systems:

- `grpX-resolv1`
- `grpX-resolv2`

#### Step 1 — Access the recursive resolvers

Log in to your assigned resolver terminals.

#### Step 2 — Trace the DS delegation

Execute:

```bash
$ dig DS grpX.<lab_domain>.te-labs.training +trace
```

The `+trace` option instructs `dig` to follow the DNS delegation path from the root servers down to the requested domain.

It displays the DNS responses received from the different levels of the DNS hierarchy.

#### Example output

The following output illustrates the delegation path.

**Root zone:**

```text
. IN NS e.root-servers.net.
. IN NS i.root-servers.net.
. IN NS d.root-servers.net.
. IN NS b.root-servers.net.
. IN NS l.root-servers.net.
. IN NS c.root-servers.net.
. IN NS a.root-servers.net.
. IN NS f.root-servers.net.
. IN NS h.root-servers.net.
. IN NS m.root-servers.net.
. IN NS g.root-servers.net.
. IN NS j.root-servers.net.
. IN NS k.root-servers.net.
```

**Training TLD:**

```text
training. IN NS v0n0.nic.training.
training. IN NS v0n1.nic.training.
training. IN NS v0n2.nic.training.
training. IN NS v0n3.nic.training.
training. IN NS v2n0.nic.training.
training. IN NS v2n1.nic.training.

training. IN DS 44281 8 2 80DD6F1AAD9C85FED280BC232C0DD8426C09DD7BDD6F6E6BC16232E252CBA059
```

**te-labs.training:**

```text
te-labs.training. IN NS ns-496.awsdns-62.com.
te-labs.training. IN NS ns-646.awsdns-16.net.
te-labs.training. IN NS ns-1446.awsdns-52.org.
te-labs.training. IN NS ns-2035.awsdns-62.co.uk.

te-labs.training. IN DS 36139 13 2 91FDFE874FC24788CD78C985DB3EB70574AA43977308CCA7B6344F1604044AF8
```

**Parent domain:**

```text
<lab_domain>.te-labs.training. IN NS ns-1048.awsdns-03.org.
<lab_domain>.te-labs.training. IN NS ns-2001.awsdns-58.co.uk.
<lab_domain>.te-labs.training. IN NS ns-481.awsdns-60.com.
<lab_domain>.te-labs.training. IN NS ns-517.awsdns-00.net.

<lab_domain>.te-labs.training. IN DS 23939 13 2 2C2571BBD1B663BEB9C3EA5D53619D50812B0E548B1C19AEE749A5DC2BF9838D
```

**Child domain:**

```text
grpX.<lab_domain>.te-labs.training. 300 IN DS 20107 13 2
7D4BCDF6A57633D709E7F078C13B70F649E72516F36CBA3EA01B8795A7EBE394
```

The final response should contain the DS record for your child domain.

#### Understanding the trace

The trace demonstrates how DNS resolution follows the hierarchy:

1. Root DNS servers provide delegation information for the `training` TLD.
2. The `training` zone provides delegation information for `te-labs.training`.
3. The `te-labs.training` parent zone provides delegation information for your assigned lab domain.
4. The parent zone returns the DS record for your child domain.

The presence of the expected DS record at the child delegation confirms that the DS has been published in the parent zone.

**Important:** `dig +trace` displays the delegation path and DNSSEC records. It is useful for inspecting the chain, but the trace alone does not establish that a recursive resolver has successfully validated the entire chain cryptographically.

---

### Method 2 — GUI-Based Verification Using DNSChecker

Participants can also inspect DNS records using an online DNS lookup tool.

**Tool:** DNSChecker  
Website: https://dnschecker.org/

#### Option A — DNSKEY Lookup

Open:

https://dnschecker.org/#DNSKEY/grpX.<lab_domain>.te-labs.training

1. Enter your child domain:

   `grpX.<lab_domain>.te-labs.training`

2. Select the DNSKEY record type.
3. Initiate the DNS lookup.
4. Inspect the returned DNSKEY records.

#### Option B — DS Lookup

Open:

https://dnschecker.org/ds-lookup.php?query=grpX.<lab_domain>.te-labs.training&dns=google

Alternatively, use the DNSChecker website:

1. Open DNSChecker.
2. Enter your child domain:

   `grpX.<lab_domain>.te-labs.training`

3. Select a DNS server, for example, Google.
4. Select the record type **All**.
5. Click **Lookup DNS**.
6. Inspect the returned DNS records.

Compare the DS information with the record generated on the hidden primary authoritative server.

**Note:** Online lookup results may depend on the selected resolver and its cache. If the DS record is not immediately visible, allow additional time and try again.

---

## 11. Understanding Successful DNSSEC Delegation

At the end of this exercise, the following conditions should be satisfied:

| Stage | Expected state |
|---|---|
| Child zone signing | DNSSEC signing completed on `grpX-soa`. |
| KSK identification | Correct KSK key tag identified. |
| DS generation | DS record successfully generated. |
| Parent zone update | DS record submitted through the lab diagram. |
| DS publication | DS record visible in the parent zone. |
| Delegation verification | `dig +trace` displays the expected DS record. |
| DNSKEY inspection | Child zone DNSKEY records are available for inspection. |

The DS record published in the parent zone must correspond to the KSK published by the child zone.

When the parent DS and child DNSKEY information match, a validating resolver can use them to authenticate the child zone's DNSKEY record set and continue validating its signed records.

---

## 12. Summary of Commands

| Task | Command |
|---|---|
| Inspect signed SOA | `dig @localhost SOA grpX.<lab_domain>.te-labs.training +dnssec` |
| List DNSSEC keys | `ls -l /var/lib/bind/keys/` |
| Create DS directory | `sudo mkdir -p /var/lib/bind/ds` |
| Set directory ownership | `sudo chown -R bind:bind /var/lib/bind/ds` |
| Create DS file | `sudo touch /var/lib/bind/ds/DS_YOUR-KSK-key-tag.grpX` |
| Generate DS from KSK file | `dnssec-dsfromkey /path/to/KSK.key` |
| Generate DS from DNSKEY response | `dig @localhost DNSKEY zone \| dnssec-dsfromkey -f - zone` |
| Display generated DS | `cat /var/lib/bind/ds/DS_YOUR-KSK-key-tag.grpX` |
| Query published DS | `dig DS grpX.<lab_domain>.te-labs.training` |
| Trace DNSSEC delegation | `dig DS grpX.<lab_domain>.te-labs.training +trace` |

---

## 13. Lab Completion Checklist

- [ ] Accessed the hidden primary authoritative DNS server (`grpX-soa`).
- [ ] Verified that the child zone is DNSSEC-signed.
- [ ] Inspected the DNSSEC key files.
- [ ] Identified the KSK key tag.
- [ ] Created `/var/lib/bind/ds`.
- [ ] Created a DS output file.
- [ ] Generated the DS record using Method 1 or Method 2.
- [ ] Inspected the generated DS record.
- [ ] Copied the complete DS record.
- [ ] Submitted the DS record through the **"Update your DS records!"** field in the group network diagram.
- [ ] Waited approximately five minutes.
- [ ] Verified the published DS record using `dig`.
- [ ] Checked that the published DS matches the generated DS.
- [ ] Performed a DNS delegation trace using `dig +trace`.
- [ ] Inspected DNSKEY information using DNSChecker.

---

## 14. Conclusion

In this lab, participants generated a Delegation Signer (DS) record from the KSK of their DNSSEC-signed child zone.

They submitted the DS record to the parent zone using the TE Labs network diagram and verified its publication using command-line DNS queries and online DNS lookup tools.

This exercise demonstrates an essential step in DNSSEC deployment: connecting a signed child zone to its parent through a matching DS record.

**With the DS record published and matching the child zone's KSK, the DNSSEC delegation chain can be established and validated by DNSSEC-enabled recursive resolvers.**

