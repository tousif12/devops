# AWS EC2 Public IP vs Private IP - Simple Guide

## 1. Short answer

- **Public IP** = address for the **outside world (internet)**
- **Private IP** = address for **inside AWS (your VPC)**

**Analogy (office building):**

- Public IP = the building's street address (outsiders use it to reach you)
- Private IP = your desk extension number (people inside the building use it)

---

## 2. Does every EC2 have both?

| IP type | Every EC2 has it? |
|---|---|
| Private IP | **Yes, always** |
| Public IP | **Optional** (only if you enable auto-assign or attach an Elastic IP) |

Both IPs live on the same server. Your instance really only has the private IP configured on its ENI. AWS maps the public IP to it behind the scenes (NAT).

```
You (browser / SSH)
      |
      v
Public IP: 54.12.34.56      <- what you use from outside
      |   (AWS translates)
      v
Private IP: 10.0.1.10       <- what the instance really has
      |
   EC2 Instance
```

---

## 3. Who can use which IP?

| IP | Who can use it |
|---|---|
| Public IP (54.12.34.56) | Anyone on the internet (if the security group allows) |
| Private IP (10.0.1.10) | Only things inside the same VPC, or connected via VPN / Direct Connect |

Private ranges like `10.x.x.x` are **not routable on the internet**. If you type a private IP in your browser from home, it will not reach your EC2.

**Example:**

```
You at home (browser)
   → http://54.12.34.56   ✅ works (public IP)
   → http://10.0.1.10     ❌ does not work (private IP)

Database EC2 inside the same VPC
   → http://10.0.1.10     ✅ works (private IP)
```

> The server owns both IPs, but each one is used by a different audience.

---

## 4. What is the private IP used for?

### 1. Server-to-server communication inside AWS

Your web server talks to your database using the private IP:

```
Web EC2 (10.0.1.10)  →  Database EC2 (10.0.2.50)
```

- Faster
- No data transfer charges within the same Availability Zone
- Never touches the internet

### 2. Security

Servers with **only a private IP** (like databases) cannot be reached from the internet at all.

### 3. It stays the same

The private IP stays the same for the life of the instance, even after stop/start.

### 4. Connecting to your office or home network

VPN and Direct Connect connections to AWS use private IPs.

---

## 5. The private IP is your EC2's address inside AWS

Other resources (database, other servers) use your EC2's private IP to find it and talk to it.

```
Web EC2      (private IP: 10.0.1.10)
Database     (private IP: 10.0.2.50)
```

It works in both directions:

```
Web EC2 (10.0.1.10)  ──────►  Database (10.0.2.50)
        "connect to 10.0.2.50"

Database (10.0.2.50) ◄──────  Web EC2 (10.0.1.10)
        "request came from 10.0.1.10"
```

**Use it in your app config:**

```
DB_HOST=10.0.2.50
```

**Use it in security groups:** tell the database "only accept connections from 10.0.1.10", so no one else can talk to it, even inside the VPC.

---

## 6. Public IP can change, private IP does not

| Action | Private IP | Auto-assigned Public IP |
|---|---|---|
| Reboot | Same | Same |
| Stop, then start | **Same** | **Changes** |
| Terminate | Gone | Gone |

If you need a public IP that never changes, use an **Elastic IP**.

---

## 7. EC2 Scenario

```
              Internet user
                   |
                   v   (public IP only)
        Web Server EC2
        Public IP:  54.12.34.56
        Private IP: 10.0.1.10
                   |
                   v   (private IP only)
        Database EC2
        Public IP:  none
        Private IP: 10.0.2.50
```

- Users reach the web server through the **public IP**.
- The web server reaches the database through the **private IP**.
- Nobody on the internet can reach the database directly.

---

## 8. Summary

| Question | Answer |
|---|---|
| Which IP do I use for browser / SSH from home? | Public IP |
| Which IP do servers inside AWS use to talk to each other? | Private IP |
| Can the internet reach a private IP? | No |
| Does every EC2 have a private IP? | Yes |
| Does every EC2 have a public IP? | No, it's optional |
| Which one changes after stop/start? | Auto-assigned public IP |
| How to keep a public IP fixed? | Use an Elastic IP |
