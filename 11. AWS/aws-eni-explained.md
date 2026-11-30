# AWS EC2 Network Interface (ENI) - Simple Guide

## 1. What is an ENI?

**ENI = Elastic Network Interface**

It is a **virtual network card** for your EC2 instance.

**Real-life example:** A laptop has a Wi-Fi card to connect to the internet. If you add a second LAN card, the laptop can connect to two different networks. An ENI works the same way for EC2.

---

## 2. Is an ENI an IP address?

**No.** The ENI is the network card. The IP address lives **inside** it.

**Analogy:**

- ENI = SIM card slot (the hardware)
- IP address = phone number (assigned to it)

> **1 ENI = 1 network card = at least 1 private IP**

---

## 3. What does an ENI contain?

- A private IP address (from the subnet)
- A public IP / Elastic IP (optional)
- A MAC address
- Security groups (firewall rules)

---

## 4. Every EC2 already has 1 ENI

When you launch an EC2 instance, AWS **automatically creates and attaches one ENI** (called `eth0`, the primary ENI).

That is why you can SSH into your server or open your website, even though you never attached an ENI yourself.

```
Every EC2 launch:   1 ENI (automatic, cannot be removed)
Extra ENIs:         optional, you add them yourself
```

**How to see it:**
EC2 -> your instance -> **Networking** tab, or EC2 -> **Network Interfaces** in the left menu.

---

## 5. What happens with 2 ENIs?

You get **2 different IPs**, because each ENI gets its own IP from its own subnet.

```
EC2 Instance
 ├── ENI-1  →  IP: 10.0.1.10   (public subnet)
 └── ENI-2  →  IP: 10.0.2.10   (private subnet)
```

One server, two network cards, two different IP addresses.

---

## 6. Why attach multiple ENIs?

### Reason 1: Separate public and private traffic

- ENI-1 -> public subnet (users visit your website)
- ENI-2 -> private subnet (connects to your database)

### Reason 2: Separate admin access

- ENI-1 -> normal app traffic (open to everyone on port 80/443)
- ENI-2 -> SSH/management only (open to your office IP only)

Each ENI has its **own security group**, so rules can be different.

### Reason 3: Failover (high availability)

If server A crashes, move its ENI to server B. The IP address moves with it, so users notice no change.

### Reason 4: Licensing

Some software is locked to a MAC address. An ENI keeps the same MAC even if you move it to another instance.

### Reason 5: Network appliances

Firewalls, NAT, and similar devices sit between two subnets, so they need one interface in each.

---

## 7. EC2 Scenarios

### Scenario A: Web server + private database

```
                 Internet
                    |
                    v
        EC2 Instance (Web Server)
         ├── ENI-1  →  IP: 10.0.1.10   (public subnet)
         |             Security Group: allow 80/443 from anywhere
         |
         └── ENI-2  →  IP: 10.0.2.10   (private subnet)
                       Security Group: allow DB traffic only
                              |
                              v
                      RDS Database (10.0.2.50)
```

- Users reach the website through **ENI-1**.
- The server talks to the database privately through **ENI-2**.
- The database is never exposed to the internet.

### Scenario B: Separate admin access

```
EC2 Instance
 ├── ENI-1  →  IP: 10.0.1.10   → Public users (port 80/443)
 └── ENI-2  →  IP: 10.0.3.10   → Admin SSH (only from office IP)
```

Even if someone attacks the public side, SSH is on a separate, locked-down network card.

### Scenario C: Failover

```
BEFORE:
  Server A (running)  ← ENI-2 (IP: 10.0.2.10)
  Server B (standby)

Server A crashes!

AFTER:
  Server A (dead)
  Server B (running)  ← ENI-2 (IP: 10.0.2.10)  (moved over)
```

The IP `10.0.2.10` stays the same, so users keep working with no config change.

---

## 8. Quick CLI example

```bash
# Create an extra ENI
aws ec2 create-network-interface \
  --subnet-id subnet-0abc123 \
  --groups sg-0def456 \
  --description "Secondary ENI"

# Attach it to an instance
aws ec2 attach-network-interface \
  --network-interface-id eni-0123456789abcdef0 \
  --instance-id i-0123456789abcdef0 \
  --device-index 1
```

---

## 9. Important rules

- ENI and instance must be in the **same Availability Zone**.
- ENI and instance must be in the **same VPC**.
- The primary ENI (`eth0`) cannot be detached.
- How many ENIs you can attach depends on the **instance type** (bigger types allow more).

---

## 10. Summary

| Question | Answer |
|---|---|
| What is an ENI? | A virtual network card for EC2 |
| Is it an IP? | No, the IP lives inside it |
| Does every EC2 have one? | Yes, 1 is attached automatically |
| Why add more? | Separate networks, security, failover, licensing |
| 2 ENIs = ? | 2 different IPs, each with its own security group |
