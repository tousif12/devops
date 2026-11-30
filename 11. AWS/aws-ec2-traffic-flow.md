# AWS EC2 Traffic Flow - Incoming and Outgoing (Simple Guide)

## 1. The setup (example)

You have a website **me.com** running on an EC2 instance. It uses a **private database** inside the same VPC.

| Item | Value | What it is |
|---|---|---|
| Domain | `me.com` | Name for humans |
| Elastic IP | `1.1.1.1` | Public address of the web server (for the internet) |
| Web EC2 private IP | `10.0.1.10` | Real address of the web EC2 inside AWS (held by its ENI), in the **public subnet** |
| Database private IP | `10.0.2.50` | Address of the database, in the **private subnet**. It has **no public IP** |
| Visitor's IP | `49.36.10.5` | Example IP of the person opening your site |

> These IPs are made-up examples. Your real ones will be different.

### What are VPC, public subnet and private subnet?

**Analogy: an office building**

```
VPC             = the whole office building (your private network in AWS)
Public subnet   = the reception floor (visitors from outside can come in)
Private subnet  = the locked server-room floor (only staff from reception can enter)
```

- **VPC** (`10.0.0.0/16`): your own private network inside AWS. All your resources live here.
- **Subnet**: a smaller section of the VPC. It is just a **range of IP addresses**.
  - `10.0.1.0/24` means addresses `10.0.1.0` to `10.0.1.255`. The `/24` means the first three numbers (`10.0.1`) are fixed.
  - `10.0.2.0/24` means addresses `10.0.2.0` to `10.0.2.255`.
- **Public subnet** = a subnet whose route table **has** a route to the Internet Gateway. Resources here can be reached from the internet (if they also have a public IP).
- **Private subnet** = a subnet whose route table **has no** route to the Internet Gateway. Resources here cannot be reached from the internet.

> The names "public" and "private" are not settings. The only difference is the **route table**: does it send internet traffic to the Internet Gateway, or not?

**Why two subnets?** So the web server can face visitors in the public subnet, while the database stays hidden in the private subnet. They are in the same VPC, so they can still talk to each other using private IPs.

---

## 2. What is 10.0.1.10?

It is the **private IP of your web EC2**, held by its ENI. AWS picks it automatically from your subnet's range when you launch the instance.

```
VPC range:             10.0.0.0/16        (all addresses inside your VPC)
Public subnet range:   10.0.1.0/24        (10.0.1.0 to 10.0.1.255)
                            |
                            v
AWS gives your web EC2: 10.0.1.10         (one address from the subnet)
```

The Elastic IP `1.1.1.1` is just a **public label** that leads to this private IP.

```
Web EC2 Instance
 └── ENI (network card)
      ├── Private IP: 10.0.1.10      ← the EC2's real address
      └── Elastic IP: 1.1.1.1        ← public alias for 10.0.1.10
```

---

## 3. What is 10.0.2.50 (the private database)?

It is the **private IP of your database** (a database server on EC2, or Amazon RDS). It lives in a **private subnet** inside the same VPC.

```
VPC range:              10.0.0.0/16
Private subnet range:   10.0.2.0/24        (10.0.2.0 to 10.0.2.255)
                             |
                             v
AWS gives your database: 10.0.2.50
```

### Why is it private?

| What | Web server | Database |
|---|---|---|
| Public IP / Elastic IP | Yes (`1.1.1.1`) | **No** |
| Route to Internet Gateway (`0.0.0.0/0 → IGW`) | Yes | **No** |
| Security group allows | Port 80 from everyone | Port 3306 **only from the web server** |
| Reachable from the internet | Yes | **No** |

So nobody on the internet can reach the database. Only the web server can.

---

## 4. Every packet has two addresses

```
To   (destination) = where the packet is going  → the address you typed
From (source)      = who is sending             → your own IP (added automatically)
```

The **From** address is needed so the reply knows where to go back (like a return address on a letter).

---

## 5. Main diagram: everything together

The visitor never talks to the database. Only the web server does.

### Where things live

```
Internet
   |
[Internet Gateway]
   |
┌────────────── VPC (10.0.0.0/16) ──────────────┐
|                                                |
|   PUBLIC SUBNET (10.0.1.0/24)                  |
|   ┌────────────────────────────────────────┐   |
|   |  Web EC2                               |   |
|   |  Private IP:  10.0.1.10                |   |
|   |  Elastic IP:  1.1.1.1                  |   |
|   └────────────────────────────────────────┘   |
|                      |                         |
|                      | port 3306               |
|                      | (private IPs only)      |
|                      v                         |
|   PRIVATE SUBNET (10.0.2.0/24)                 |
|   ┌────────────────────────────────────────┐   |
|   |  Database                              |   |
|   |  Private IP:  10.0.2.50                |   |
|   |  No public IP, no internet route       |   |
|   └────────────────────────────────────────┘   |
|                                                |
└────────────────────────────────────────────────┘
```

### The journey, step by step

```
  Visitor (49.36.10.5)  opens http://me.com
          |
          | (0) DNS says: me.com = 1.1.1.1
          v
  [Internet Gateway]
          |   (1) Receives  To: 1.1.1.1
          |       Changes   destination → 10.0.1.10
          v
  Web EC2 (10.0.1.10)
          |   (2) Needs data, asks the database
          |       To: 10.0.2.50   From: 10.0.1.10   (inside VPC, no change)
          v
  Database (10.0.2.50)
          |   (3) Replies
          |       To: 10.0.1.10   From: 10.0.2.50   (inside VPC, no change)
          v
  Web EC2 (10.0.1.10)
          |   (4) Builds the page, replies to the visitor
          |       To: 49.36.10.5  From: 10.0.1.10
          v
  [Internet Gateway]
          |   (5) Changes   source 10.0.1.10 → 1.1.1.1
          v
  Visitor (49.36.10.5)
              (6) Receives the page, From: 1.1.1.1
```

**In one line:**

```
Visitor → IGW → Web EC2 → Database → Web EC2 → IGW → Visitor
```

The detailed version of each step (firewalls, route tables) is in sections 6 to 8 below.

---

## 6. Incoming flow (visitor to web EC2), step by step

```
Visitor's device (49.36.10.5)
   |   Builds packet:
   |   To:   1.1.1.1       ← from DNS (me.com)
   |   From: 49.36.10.5    ← visitor's own IP, added automatically
   v
Internet
   |   Routes it to AWS because AWS owns 1.1.1.1
   v
[Internet Gateway]   ← belongs to the VPC, created automatically
   |   Receives: From 49.36.10.5 → To 1.1.1.1
   |   Uses:     mapping table (1.1.1.1 ↔ 10.0.1.10)
   |   Changes:  DESTINATION only
   |   Sends:    From 49.36.10.5 → To 10.0.1.10
   v
 VPC (router)
   |   Receives: To 10.0.1.10
   |   Uses:     route table ("local" route for the VPC range)
   |   Changes:  nothing, only decides where to deliver
   v
[Network ACL]   ← firewall at the subnet boundary
   |   Receives: same packet
   |   Uses:     inbound NACL rules (default allows all)
   |   Changes:  nothing, only allows or blocks
   v
[Security Group]   ← firewall on the ENI
   |   Receives: From 49.36.10.5, port 80
   |   Uses:     inbound rule (allow port 80 from 0.0.0.0/0)
   |   Changes:  nothing, only allows or blocks (no match = dropped)
   v
 Web EC2 (ENI: private IP 10.0.1.10)
       Receives: From 49.36.10.5 → To 10.0.1.10
       Web server answers. EC2 never sees 1.1.1.1.
```

---

## 7. Web EC2 talks to the private database

The web server needs data (for example, a product list), so it asks the database. This happens **inside the VPC only**. The Internet Gateway is **not involved** and **no address is changed**.

### 7a. Web EC2 asks the database (request)

```
 Web EC2 (ENI: private IP 10.0.1.10)
   |   Builds query packet:
   |   To:   10.0.2.50     ← database private IP (in your app config: DB_HOST=10.0.2.50)
   |   From: 10.0.1.10     ← its own private IP
   |   Port: 3306
   v
[Security Group of web EC2]
   |   Uses:     outbound rules (default allows all)
   |   Changes:  nothing
   v
 VPC (router)
   |   Receives: To 10.0.2.50
   |   Uses:     "local" route (10.0.0.0/16 is inside the VPC)
   |   Changes:  nothing, delivers it inside the VPC (no Internet Gateway)
   v
[Network ACL of private subnet]
   |   Uses:     inbound NACL rules (default allows all)
   |   Changes:  nothing, only allows or blocks
   v
[Security Group of database]
   |   Receives: From 10.0.1.10, port 3306
   |   Uses:     inbound rule (allow port 3306 from 10.0.1.10)
   |   Changes:  nothing, only allows or blocks (any other source = dropped)
   v
 Database (ENI: private IP 10.0.2.50)
       Receives: From 10.0.1.10 → To 10.0.2.50
       Runs the query.
```

### 7b. Database answers the web EC2 (response)

```
 Database (ENI: private IP 10.0.2.50)
   |   Creates reply:
   |   To:   10.0.1.10     ← taken from the request's "From"
   |   From: 10.0.2.50     ← its own private IP
   v
[Security Group of database]
   |   Uses:     stateful memory, reply is automatically allowed
   |   Changes:  nothing
   v
[Network ACL of private subnet]
   |   Uses:     outbound NACL rules (default allows all)
   |   Changes:  nothing
   v
 VPC (router)
   |   Uses:     "local" route
   |   Changes:  nothing, delivers it inside the VPC
   v
 Web EC2 (ENI: private IP 10.0.1.10)
       Receives: From 10.0.2.50 → To 10.0.1.10
       Builds the web page using this data.
```

---

## 8. Outgoing flow (web EC2 back to visitor), step by step

```
 Web EC2 (ENI: private IP 10.0.1.10)
   |   Creates reply (the web page):
   |   To:   49.36.10.5    ← taken from the visitor's request "From"
   |   From: 10.0.1.10     ← its own private IP
   v
[Security Group]
   |   Uses:     stateful memory, reply is automatically allowed
   |   Changes:  nothing
   v
[Network ACL]
   |   Uses:     outbound NACL rules (default allows all)
   |   Changes:  nothing
   v
 VPC (router)
   |   Receives: To 49.36.10.5 (not a VPC address)
   |   Uses:     route table rule 0.0.0.0/0 → Internet Gateway
   |   Changes:  nothing, sends it to the IGW
   v
[Internet Gateway]
   |   Receives: From 10.0.1.10 → To 49.36.10.5
   |   Uses:     same mapping table, reversed (10.0.1.10 → 1.1.1.1)
   |   Changes:  SOURCE only
   |   Sends:    From 1.1.1.1 → To 49.36.10.5
   v
Internet
       Visitor's browser receives: From 1.1.1.1
       This is the IP it asked for (me.com), so it accepts and shows the page.
```

---

## 9. Step 0: How DNS fits in

```
Visitor types: http://me.com
   |
   v
[DNS]   ← e.g. Route 53 or your domain provider
   |   Receives: "What is the IP of me.com?"
   |   Uses:     the A record you created: me.com → 1.1.1.1
   |   Changes:  nothing, it just answers
   |   Replies:  "me.com is 1.1.1.1"
   v
Visitor's browser now knows the Elastic IP
```

---

## 10. What if someone tries to reach the database directly?

```
Visitor → http://10.0.2.50:3306
   ❌ Fails. 10.0.x.x is a private range, not routable on the internet.

Visitor → tries to find a public IP of the database
   ❌ Fails. The database has no public IP and no Elastic IP.

Another server in the VPC (10.0.1.99) → 10.0.2.50:3306
   ❌ Dropped by the database security group (only 10.0.1.10 is allowed).

Web EC2 (10.0.1.10) → 10.0.2.50:3306
   ✅ Works.
```

---

## 11. Who changes what

| Component | Uses | Changes the packet? |
|---|---|---|
| DNS | A record (me.com → 1.1.1.1) | No (just answers) |
| Internet Gateway (incoming) | Public to private mapping | **Yes** (destination: 1.1.1.1 → 10.0.1.10) |
| VPC router | Route table | No |
| Network ACL | NACL rules | No |
| Security Group | Security group rules | No |
| Web EC2 to Database (inside VPC) | Local route | **No** (private to private, no translation) |
| Internet Gateway (outgoing) | Same mapping, reversed | **Yes** (source: 10.0.1.10 → 1.1.1.1) |

**Only the Internet Gateway changes the address.** Everything else only routes or allows/blocks. Traffic between the web server and the database stays inside the VPC and is never changed.

---

## 12. Good to know

- The **Internet Gateway** belongs to the **VPC**, not to EC2. In the default VPC, AWS creates it for you. See it at **VPC → Internet Gateways**.
- The EC2 **never knows its public IP**. Run `ip addr` on it and you will only see `10.0.1.10`.
- **Security groups are stateful:** if the request is allowed in, the reply is automatically allowed out.
- **Network ACLs are stateless:** they check inbound and outbound rules separately.
- A **private subnet** is simply a subnet whose route table has **no** `0.0.0.0/0 → Internet Gateway` route.
- If the database ever needs to go **out** to the internet (for example, for updates), use a **NAT Gateway**. It allows outbound only, so the internet still cannot reach the database.
- In the security group of the database, you can allow the **web server's security group** instead of its IP. This keeps working even if the web server's private IP changes.

---

## 13. Summary

| Question | Answer |
|---|---|
| What is `me.com`? | The name humans type |
| What is `1.1.1.1`? | Elastic IP, the public address of the web server |
| What is `10.0.1.10`? | Private IP of the web EC2, held by its ENI |
| What is `10.0.2.50`? | Private IP of the database, in the private subnet |
| What is `49.36.10.5`? | The visitor's own IP |
| Who converts public to private IP? | Internet Gateway |
| Does the visitor talk to the database? | No, only the web server does |
| Can the internet reach the database? | No (no public IP, no internet route, security group blocks it) |
| Does EC2 know its public IP? | No, only its private IP |
