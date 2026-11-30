# AWS Load Balancers: ALB vs NLB vs GLB (GWLB)

A practical guide to the three main types of **AWS Elastic Load Balancing (ELB)**: what each one does, when to pick it, how to set it up, and how it fits into real application architectures.

> **Note on naming:** In AWS, "GLB" means the **Gateway Load Balancer**, officially shortened to **GWLB**. This guide uses both names. (Google Cloud also has a "Global Load Balancer", but that is a different product and isn't covered here.)

---

## Table of Contents

1. [Quick Summary](#1-quick-summary)
2. [OSI Layer Refresher](#2-osi-layer-refresher)
3. [Application Load Balancer (ALB)](#3-application-load-balancer-alb)
4. [Network Load Balancer (NLB)](#4-network-load-balancer-nlb)
5. [Gateway Load Balancer (GLB / GWLB)](#5-gateway-load-balancer-glb--gwlb)
6. [Side-by-Side Comparison](#6-side-by-side-comparison)
7. [Decision Guide: Which One Should I Use?](#7-decision-guide-which-one-should-i-use)
8. [Combined Architectures (Using Them Together)](#8-combined-architectures-using-them-together)
9. [Common Mistakes and Best Practices](#9-common-mistakes-and-best-practices)
10. [⚠️ Important: Creating an Image (AMI) for Instances Behind a Load Balancer](#10-️-important-creating-an-image-ami-for-instances-behind-a-load-balancer)
11. [Cheat Sheet](#11-cheat-sheet)

---

## 1. Quick Summary

| Load Balancer | OSI Layer | Understands | Best For | One-liner |
|---|---|---|---|---|
| **ALB** | Layer 7 (Application) | HTTP, HTTPS, gRPC, WebSocket | Web apps, APIs, microservices | "Smart traffic cop that reads the request" |
| **NLB** | Layer 4 (Transport) | TCP, UDP, TLS | High performance, static IPs, non-HTTP traffic | "Fast pipe that forwards connections" |
| **GWLB** | Layer 3 (Network) | IP packets (GENEVE) | Firewalls, IDS/IPS, deep packet inspection | "Sends traffic through security appliances" |

---

## 2. OSI Layer Refresher

The layer a load balancer works at decides what it can "see" and therefore what decisions it can make.

```
┌─────────────────────────────────────────────────────────────┐
│ Layer 7 - Application   │ HTTP headers, URL path, cookies   │ ◄── ALB
├─────────────────────────────────────────────────────────────┤
│ Layer 6 - Presentation  │ TLS / encryption                  │
├─────────────────────────────────────────────────────────────┤
│ Layer 5 - Session       │ Sessions                          │
├─────────────────────────────────────────────────────────────┤
│ Layer 4 - Transport     │ TCP / UDP ports                   │ ◄── NLB
├─────────────────────────────────────────────────────────────┤
│ Layer 3 - Network       │ IP addresses, raw packets         │ ◄── GWLB
├─────────────────────────────────────────────────────────────┤
│ Layer 2 - Data Link     │ MAC / frames                      │
├─────────────────────────────────────────────────────────────┤
│ Layer 1 - Physical      │ Cables, signals                   │
└─────────────────────────────────────────────────────────────┘
```

- **Higher layer** = more intelligence (content-based routing), more processing per request.
- **Lower layer** = less intelligence, more raw speed and protocol flexibility.

---

## 3. Application Load Balancer (ALB)

### 3.1 What It Is

The ALB works at **Layer 7**. It ends the client's HTTP/HTTPS connection, **reads the request** (host, path, headers, query string, method, source IP), and routes it to the right **target group** using rules you define.

### 3.2 Key Features

| Feature | What it gives you |
|---|---|
| **Path-based routing** | `/api/*` → API service, `/images/*` → media service |
| **Host-based routing** | `shop.example.com` → shop, `admin.example.com` → admin |
| **Header / query / method routing** | Route by `User-Agent`, `?version=v2`, `POST` vs `GET` |
| **TLS termination** | Certificates handled centrally via AWS Certificate Manager (ACM); SNI supports many certificates |
| **Authentication** | Built-in login via Amazon Cognito or any OIDC provider (Google, Okta, Azure AD) |
| **WebSockets & HTTP/2 & gRPC** | Real-time apps and modern RPC |
| **Target types** | EC2 instances, IP addresses (containers / on-prem), **Lambda functions** |
| **Sticky sessions** | Cookie-based affinity |
| **Fixed responses & redirects** | HTTP→HTTPS redirects, maintenance pages, without a backend |
| **Weighted target groups** | Blue/green and canary deployments (e.g. 90% v1 / 10% v2) |
| **AWS WAF integration** | Block SQL injection, XSS, bots and abusive IPs at the edge of your app |
| **Slow start** | New targets get traffic gradually |

### 3.3 Limitations

- **No static IP.** The DNS name resolves to IPs that change. (Workaround: put an NLB or AWS Global Accelerator in front.)
- Only HTTP/HTTPS/gRPC. Can't balance raw TCP (databases, MQTT, SMTP) or UDP.
- Adds slightly more latency than an NLB because it inspects every request.

### 3.4 Use Cases

1. **Microservices behind one domain**: route by path to different ECS/EKS services.
2. **Multi-tenant SaaS**: route by subdomain (`tenant1.app.com`, `tenant2.app.com`).
3. **Serverless web backends**: ALB → Lambda without API Gateway.
4. **Blue/green and canary releases**: weighted target groups.
5. **Kubernetes Ingress**: the AWS Load Balancer Controller creates ALBs from `Ingress` objects.
6. **Apps that need login at the edge**: offload OIDC/Cognito auth to the ALB.

### 3.5 Real-World Scenarios

| Scenario | How ALB is used |
|---|---|
| **E-commerce platform** (Amazon-style store) | `/cart/*` → Cart service, `/search/*` → Search service, `/checkout/*` → Payment service. WAF blocks card-testing bots. |
| **Streaming platform web UI** | `/api/*` → backend APIs, `/` → frontend SSR containers, WebSockets for live chat. |
| **Banking portal** | Host-based routing for `retail.` vs `corporate.` portals, OIDC auth, WAF, HTTPS-only. |
| **Food delivery app API** | Mobile clients call `api.app.com`; ALB routes `/orders`, `/riders`, `/restaurants` to separate EKS services. |
| **Internal admin tools** | Internal ALB plus Cognito/Okta auth. No code changes in the tools themselves. |

### 3.6 Architecture: Microservices E-commerce on ALB

```mermaid
flowchart TB
    U[Users / Browsers / Mobile Apps] --> R53[Route 53<br/>shop.example.com]
    R53 --> CF[CloudFront CDN<br/>optional]
    CF --> WAF[AWS WAF]
    WAF --> ALB[Application Load Balancer<br/>HTTPS :443, ACM cert]

    subgraph VPC[VPC - Multi-AZ]
        ALB -->|"/ (default)"| TG1[TG: Frontend<br/>ECS / EKS pods]
        ALB -->|"/api/products/*"| TG2[TG: Product Service]
        ALB -->|"/api/cart/*"| TG3[TG: Cart Service]
        ALB -->|"/api/checkout/*"| TG4[TG: Checkout Service]
        ALB -->|"/api/notify/*"| TG5[TG: Lambda function]

        TG2 --> DB1[(Aurora)]
        TG3 --> DB2[(ElastiCache Redis)]
        TG4 --> DB3[(DynamoDB)]
    end
```

**ASCII version:**

```
                     Internet
                        │
                 ┌──────▼──────┐
                 │  Route 53   │
                 └──────┬──────┘
                 ┌──────▼──────┐
                 │   AWS WAF   │
                 └──────┬──────┘
          ┌─────────────▼─────────────┐
          │  ALB (public subnets)     │
          │  Listener :80 → redirect  │
          │  Listener :443 → rules    │
          └──┬────────┬────────┬──────┘
   /         │ /api/* │        │ admin.example.com
  ┌──────────▼┐ ┌─────▼─────┐ ┌▼───────────┐
  │ Frontend  │ │ API svc   │ │ Admin svc  │   (private subnets,
  │ TG (AZ-a, │ │ TG (AZ-a, │ │ TG + OIDC  │    across 2-3 AZs)
  │  AZ-b)    │ │  AZ-b)    │ │  auth      │
  └───────────┘ └─────┬─────┘ └────────────┘
                      │
                 ┌────▼────┐
                 │   RDS   │
                 └─────────┘
```

### 3.7 Easy ALB Setup Flow (Step by Step)

```mermaid
flowchart TD
    P["0️⃣ Prerequisites<br/>VPC + subnets in 2+ AZs<br/>Security groups: SG-ALB, SG-App"]
    --> E["1️⃣ Launch EC2 from Launch Template<br/>(or Auto Scaling Group)<br/>spread across 2+ AZs"]
    --> T["2️⃣ Create Target Group<br/>Target type: Instances · Protocol/Port: HTTP:80<br/>Health check: /health/ → 200<br/>Register EC2 instances"]
    --> A["3️⃣ Create ALB<br/>Scheme: Internet-facing or Internal"]
    --> N["4️⃣ Network Mapping<br/>Select VPC · Select 2+ AZs<br/>1 subnet per AZ"]
    --> S["5️⃣ Security Group<br/>Attach SG-ALB"]
    --> L["6️⃣ Listeners & Routing<br/>HTTP:80 → redirect to HTTPS<br/>HTTPS:443 → Target Group (ACM cert)"]
    --> D["7️⃣ DNS<br/>Route 53 alias record → ALB DNS name"]
    --> V["8️⃣ Test ✅<br/>Targets show 'healthy' → open the URL"]
```

**ASCII version:**

```
 ┌───────────────────────────┐
 │ 0. PREREQUISITES          │  VPC, subnets in 2+ AZs, security groups
 └─────────────┬─────────────┘
               ▼
 ┌───────────────────────────┐
 │ 1. LAUNCH EC2             │  From Launch Template / Auto Scaling Group
 │    (2+ AZs)               │  Instances in PRIVATE subnets
 └─────────────┬─────────────┘
               ▼
 ┌───────────────────────────┐
 │ 2. TARGET GROUP           │  • Target type: Instances / IP / Lambda
 │                           │  • Protocol & port: HTTP : 80 (app port)
 │                           │  • Health check: path /health/, codes 200
 │                           │  • Register the EC2 instances
 └─────────────┬─────────────┘
               ▼
 ┌───────────────────────────┐
 │ 3. CREATE ALB             │  Scheme: Internet-facing  OR  Internal
 └─────────────┬─────────────┘
               ▼
 ┌───────────────────────────┐
 │ 4. NETWORK MAPPING        │  • VPC
 │                           │  • 2+ Availability Zones
 │                           │  • 1 subnet per AZ
 │                           │    (public = internet-facing,
 │                           │     private = internal)
 └─────────────┬─────────────┘
               ▼
 ┌───────────────────────────┐
 │ 5. SECURITY GROUP         │  SG-ALB: allow 80/443 from users
 └─────────────┬─────────────┘
               ▼
 ┌───────────────────────────┐
 │ 6. LISTENERS & ROUTING    │  • HTTP :80  → redirect to HTTPS
 │                           │  • HTTPS:443 → forward to Target Group
 │                           │  • SSL certificate from ACM
 │                           │  • (Optional) path/host rules, WAF
 └─────────────┬─────────────┘
               ▼
 ┌───────────────────────────┐
 │ 7. DNS                    │  Route 53 alias: app.example.com → ALB
 └─────────────┬─────────────┘
               ▼
 ┌───────────────────────────┐
 │ 8. TEST ✅                │  Target Group → Targets = "healthy"
 └───────────────────────────┘
```

> ### ⚠️ Important: Who Decides Where EC2 Instances Run?
>
> - **You do, when you launch each EC2 instance**, by choosing its **subnet** (Launch wizard → *Network settings → Subnet*). The **ALB doesn't place instances**. It only sends traffic to them.
> - **Region ≠ Availability Zone:**
>   - **Region** = geographic area → `us-west-1`, `us-east-1`
>   - **AZ** = separate data center **inside** a region → `us-west-1a`, `us-west-1b`
> - **An ALB works in ONE region** and spreads traffic across **AZs in that region**. It can't spread across `us-east-1`, `us-east-2` and `us-west-1`.
> - **The ALB must be in the same region as your EC2 instances**, and you must enable the **same AZs** in its *Network mapping*.
>
> ```
> EC2 created in us-west-1 → ALB in us-west-1
>    EC2-1 → subnet in us-west-1a
>    EC2-2 → subnet in us-west-1b
>    EC2-3 → subnet in us-west-1a
> ```
>
> - ✅ Check each instance: **EC2 → Instances → "Availability Zone" column**. If all are in one AZ, relaunch some in another.
> - ✅ **Easiest:** use an **Auto Scaling Group** with subnets in 2+ AZs. It **spreads the instances automatically**.
> - 🌍 **Need multiple regions?** Build **one ALB plus EC2 instances per region** (copy the AMI), then use **Route 53 / Global Accelerator** in front.

#### Instances in Different Regions? One ALB per Region + Route 53 / Global Accelerator ✅ (Recommended)

```
                Users
                  │
     Route 53 / Global Accelerator
        /                     \
 us-west-1                  us-east-1
 ALB → EC2s                 ALB → EC2s
```

- Each region gets its **own ALB** with its own instances.
- **Route 53** sends each user to the **nearest** region (latency routing) or to a **backup** region if one fails (failover routing).
- **Global Accelerator** does the same with **2 static IPs** and faster routing.
- This is the **real multi-region setup**: if a whole region goes down, the other keeps serving.

**Internet-facing vs Internal:**

| | **Internet-facing** 🌍 | **Internal** 🔒 |
|---|---|---|
| **Who can reach it** | Anyone on the internet | Only inside the VPC / VPN / peered networks |
| **ALB subnets** | **Public** subnets (route to Internet Gateway) | **Private** subnets |
| **IP addresses** | Public + private IPs | Private IPs only |
| **Use for** | Websites, public APIs, mobile backends | Internal microservices, admin tools, backend APIs |

**Quick tips:**
- ✅ **EC2 instances stay in private subnets** even with an internet-facing ALB. Only the ALB sits in public subnets.
- ✅ Choose **at least 2 AZs**. AWS requires it, and it gives you high availability.
- ⭐ **EC2 security group inbound: port 80, source = the ALB's security group.** See [9.5](#95-security-group-setup-for-alb--ec2-port-80-) for the full picture.
- ✅ Target **"unhealthy"?** Check the health check path, the success code (200), the security group and that the app is running on the target port.

---

## 4. Network Load Balancer (NLB)

### 4.1 What It Is

The NLB works at **Layer 4**. It forwards **TCP, UDP and TLS** connections to targets using a flow hash (protocol, source/destination IP and port). It **does not read HTTP content**, which makes it extremely fast. It can handle **millions of requests per second** with **very low latency**.

### 4.2 Key Features

| Feature | What it gives you |
|---|---|
| **Static IP per AZ** | One fixed IP per Availability Zone. You can attach your own **Elastic IPs**, which is ideal for firewall allow-lists. |
| **Ultra-low latency** | Designed for latency-sensitive workloads |
| **TCP, UDP, TCP_UDP, TLS** | Any protocol on top of TCP/UDP: databases, MQTT, DNS, SIP, game servers |
| **Source IP preservation** | Backends see the real client IP (with instance targets; Proxy Protocol v2 for others) |
| **TLS termination** | Optional. Offload TLS at the NLB, or pass it through untouched. |
| **AWS PrivateLink** | NLB is the backbone for exposing a service privately to other VPCs/accounts (VPC Endpoint Services) |
| **Target types** | EC2 instances, IPs (including on-prem over VPN/Direct Connect), **ALB as a target** |
| **Long-lived connections** | Good for WebSocket-like TCP sessions, IoT devices, streaming |
| **Security groups** | Supported on NLBs (configure at creation) |
| **Handles sudden spikes** | No pre-warming needed for most traffic patterns |

### 4.3 Limitations

- No content-based routing (no paths, hosts or headers).
- No built-in WAF (put WAF on an ALB behind it, or on CloudFront).
- No HTTP-level features (redirects, auth, cookies, fixed responses).
- Health checks are simpler (TCP, HTTP, HTTPS), but routing itself is blind to HTTP.

### 4.4 Use Cases

1. **Need a static or Elastic IP**: partners or corporate firewalls allow-list fixed IPs.
2. **Non-HTTP protocols**: MQTT (IoT), SMTP, FTP, LDAP, RDP, SIP/VoIP, custom binary protocols.
3. **UDP workloads**: game servers, DNS, video streaming, syslog.
4. **Extreme performance**: trading platforms, ad-tech bidding, real-time telemetry.
5. **Exposing a SaaS service privately**: PrivateLink endpoint service to customers' VPCs.
6. **Database / cache proxies**: load balancing read replicas, Kafka brokers, Redis clusters (TCP).
7. **Static IP in front of an ALB**: NLB → ALB, so you get fixed IPs *and* L7 routing.

### 4.5 Real-World Scenarios

| Scenario | How NLB is used |
|---|---|
| **Multiplayer online game** | UDP traffic for match servers; NLB distributes players across EC2 game-server fleets with very low latency. |
| **IoT fleet (smart meters, vehicles)** | Millions of devices keep long-lived MQTT/TLS connections on port 8883 to broker clusters. |
| **Fintech / stock trading** | Order-routing engines over raw TCP; microsecond-sensitive; partners allow-list the NLB Elastic IPs. |
| **B2B SaaS vendor** | Exposes its API to enterprise customers via **PrivateLink**. Traffic never touches the public internet. |
| **VoIP / video conferencing** | SIP signaling (TCP/UDP) and media relays (TURN servers) behind NLB. |
| **Hybrid cloud** | IP targets point to on-premises servers over Direct Connect during a migration. |

### 4.6 Architecture: Real-Time Gaming / IoT Platform on NLB

```mermaid
flowchart TB
    subgraph Clients
        G[Game Clients<br/>UDP :7777]
        I[IoT Devices<br/>MQTT/TLS :8883]
    end

    G --> R53[Route 53]
    I --> R53
    R53 --> NLB[Network Load Balancer<br/>Elastic IPs: 1 per AZ]

    subgraph VPC[VPC - Multi-AZ]
        NLB -->|UDP 7777| TGG[TG: Game Servers<br/>EC2 Auto Scaling]
        NLB -->|TLS 8883<br/>terminated at NLB| TGM[TG: MQTT Brokers<br/>EC2 / EKS]
        TGG --> REDIS[(ElastiCache<br/>Session State)]
        TGM --> KIN[Kinesis / MSK<br/>Event Stream]
        KIN --> ANA[Analytics / Storage]
    end
```

### 4.7 Architecture: SaaS Service Exposed via PrivateLink

```
   Customer A VPC                Customer B VPC
  ┌───────────────┐            ┌───────────────┐
  │ App servers   │            │ App servers   │
  │      │        │            │      │        │
  │ ┌────▼──────┐ │            │ ┌────▼──────┐ │
  │ │ Interface │ │            │ │ Interface │ │
  │ │ VPC       │ │            │ │ VPC       │ │
  │ │ Endpoint  │ │            │ │ Endpoint  │ │
  │ └────┬──────┘ │            │ └────┬──────┘ │
  └──────┼────────┘            └──────┼────────┘
         │      AWS PrivateLink       │
         └──────────────┬─────────────┘
                        │  (private AWS backbone, no internet)
   SaaS Provider VPC    │
  ┌─────────────────────▼──────────────────────┐
  │   VPC Endpoint Service                     │
  │            │                               │
  │   ┌────────▼─────────┐                     │
  │   │ Network Load     │                     │
  │   │ Balancer (intern)│                     │
  │   └───┬──────────┬───┘                     │
  │  ┌────▼───┐  ┌───▼────┐                    │
  │  │ API    │  │ API    │   (AZ-a, AZ-b)     │
  │  │ node 1 │  │ node 2 │                    │
  │  └────────┘  └────────┘                    │
  └────────────────────────────────────────────┘
```

---

## 5. Gateway Load Balancer (GLB / GWLB)

### 5.1 What It Is

The GWLB works at **Layer 3**. Its job is not to serve your app. It lets you **insert third-party virtual network appliances** (firewalls, intrusion detection/prevention, deep packet inspection) **transparently into the traffic path**, and scale them like any other target group.

It combines two things:
1. A **transparent network gateway**: one entry and exit point for all traffic.
2. A **load balancer**: spreads traffic across a fleet of appliances and does health checks.

Traffic is wrapped in **GENEVE encapsulation (UDP port 6081)**, so appliances see the **original packet unchanged** (original source and destination IPs).

### 5.2 Key Components

| Component | Role |
|---|---|
| **Gateway Load Balancer** | Lives in the *security/inspection VPC*; distributes packets to appliances |
| **Appliance target group** | EC2 instances running Palo Alto, Fortinet, Check Point, Cisco, Suricata, etc. |
| **GWLB Endpoint (GWLBe)** | A VPC endpoint (built on PrivateLink) placed in *application VPCs*; used as a **next hop in route tables** |
| **Route tables** | Steer traffic: IGW → GWLBe → app subnet, and app subnet → GWLBe → IGW |

### 5.3 Key Features

- **Transparent inspection**: the source IP is preserved; apps and clients don't know it's there.
- **Bump-in-the-wire**: works for **all IP traffic, all ports and protocols** (IP listener, no port config).
- **Flow stickiness**: keeps a flow on the same appliance (5-tuple by default; 3-tuple or 2-tuple configurable). This matters for stateful firewalls.
- **Health checks and failover** for appliances.
- **Auto Scaling** for the appliance fleet.
- **Centralized security**: one inspection VPC serving many app VPCs and accounts.
- **AWS Marketplace integration**: many vendor appliances support GWLB natively.

### 5.4 Limitations

- Not for application load balancing. It doesn't route by content or port to app servers.
- Appliances must support **GENEVE**. Most major vendor appliances do.
- Route table design adds complexity. Asymmetric routing mistakes are the #1 issue.
- Adds a small amount of latency (an extra hop through the appliance).

### 5.5 Use Cases

1. **Centralized next-generation firewall (NGFW)** for all inbound and outbound internet traffic.
2. **Intrusion detection/prevention (IDS/IPS)** across many VPCs.
3. **Egress filtering**: control which domains or IPs workloads can reach.
4. **East-west inspection**: inspect VPC-to-VPC traffic through a Transit Gateway.
5. **Compliance requirements** (PCI-DSS, HIPAA, ISO 27001 network security controls): proof that all traffic is inspected.
6. **Lift-and-shift of on-prem security tooling**: keep the same vendor firewall policies in AWS.

### 5.6 Real-World Scenarios

| Scenario | How GWLB is used |
|---|---|
| **Bank / payment processor** | All internet traffic to payment apps passes through a Palo Alto firewall fleet behind GWLB to meet PCI-DSS. |
| **Healthcare provider** | IDS/IPS inspects traffic to patient-data systems; logs go to a SIEM. |
| **Large enterprise (100+ AWS accounts)** | One central inspection VPC; every spoke VPC routes through it via Transit Gateway + GWLB. |
| **MSSP (Managed Security Service Provider)** | Offers "firewall-as-a-service" to customers via GWLB endpoints in their VPCs. |
| **Government workloads** | Mandatory deep packet inspection of all egress traffic. |

### 5.7 Architecture A: Inbound Inspection (Distributed Model)

Traffic from the internet is inspected **before** it reaches the app.

```mermaid
flowchart LR
    INET[Internet] --> IGW[Internet Gateway]

    subgraph APPVPC[Application VPC]
        IGW -->|"Ingress route table:<br/>app subnet → GWLBe"| GWLBE[GWLB Endpoint]
        GWLBE -->|"inspected traffic"| ALB[ALB / App Subnet]
        ALB --> APP[App Servers]
    end

    subgraph SECVPC[Security / Inspection VPC]
        GWLB[Gateway Load Balancer]
        GWLB <-->|GENEVE :6081| FW1[Firewall Appliance 1]
        GWLB <-->|GENEVE :6081| FW2[Firewall Appliance 2]
        GWLB <-->|GENEVE :6081| FW3[Firewall Appliance 3]
    end

    GWLBE <-.->|PrivateLink| GWLB
```

**Packet flow, step by step:**

```
1. Client ──► Internet Gateway
2. IGW ingress route table: "destination app-subnet → next hop GWLBe"
3. GWLBe ──(PrivateLink)──► GWLB in Security VPC
4. GWLB ──(GENEVE)──► Firewall appliance (picked by flow hash)
5. Firewall inspects: ALLOW or DROP
6. Allowed packet ──► back to GWLB ──► GWLBe
7. GWLBe ──► ALB / app servers (original source IP preserved)
8. Return traffic follows the SAME path in reverse (symmetric routing)
```

### 5.8 Architecture B: Centralized Inspection with Transit Gateway (Hub and Spoke)

Best for organizations with many VPCs and accounts. It inspects **north-south** (internet) and **east-west** (VPC-to-VPC) traffic.

```
           ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
           │  Spoke VPC   │  │  Spoke VPC   │  │  Spoke VPC   │
           │  (Prod App)  │  │  (Dev App)   │  │  (Data/DB)   │
           └──────┬───────┘  └──────┬───────┘  └──────┬───────┘
                  │                 │                 │
                  └────────┬────────┴────────┬────────┘
                           │                 │
                    ┌──────▼─────────────────▼──────┐
                    │        Transit Gateway         │
                    │  (all spoke routes → inspect)  │
                    └──────────────┬─────────────────┘
                                   │
           ┌───────────────────────▼────────────────────────┐
           │            Inspection / Security VPC           │
           │                                                │
           │   TGW attachment subnet                        │
           │          │                                     │
           │   ┌──────▼──────┐                              │
           │   │   GWLBe     │                              │
           │   └──────┬──────┘                              │
           │   ┌──────▼──────────────┐                      │
           │   │ Gateway Load Balancer│                     │
           │   └──┬───────┬───────┬──┘                      │
           │  ┌───▼──┐ ┌──▼───┐ ┌─▼────┐   Auto Scaling     │
           │  │ FW-1 │ │ FW-2 │ │ FW-3 │   firewall fleet   │
           │  └──────┘ └──────┘ └──────┘                    │
           │                                                │
           │   NAT Gateway ──► Internet Gateway ──► Internet│
           └────────────────────────────────────────────────┘

  TIP: Turn on Transit Gateway "appliance mode" on the inspection VPC
       attachment so both directions of a flow use the same AZ/appliance.
```

---

## 6. Side-by-Side Comparison

| Capability | ALB | NLB | GWLB |
|---|---|---|---|
| **OSI layer** | 7 | 4 | 3 |
| **Protocols** | HTTP, HTTPS, gRPC, WebSocket | TCP, UDP, TCP_UDP, TLS | All IP traffic (GENEVE to appliances) |
| **Routing logic** | Path, host, header, query, method, source IP | Flow hash (5-tuple) | Flow hash + stickiness to appliances |
| **Static IP / Elastic IP** | ❌ (use NLB or Global Accelerator in front) | ✅ | N/A (used via route tables) |
| **Preserves client IP** | Via `X-Forwarded-For` header | ✅ Natively (instance targets) / Proxy Protocol v2 | ✅ Fully transparent |
| **TLS termination** | ✅ | ✅ (optional) | ❌ |
| **WAF integration** | ✅ | ❌ | ❌ (the appliances *are* the security layer) |
| **Built-in auth (OIDC/Cognito)** | ✅ | ❌ | ❌ |
| **Lambda targets** | ✅ | ❌ | ❌ |
| **ALB as target** | ❌ | ✅ | ❌ |
| **PrivateLink** | ❌ directly (via NLB in front) | ✅ Endpoint services | ✅ GWLB endpoints |
| **Latency** | Low (ms) | Ultra-low | Low (extra appliance hop) |
| **Throughput** | High | Very high (millions RPS) | High (scales with appliance fleet) |
| **Sticky sessions** | Cookie-based | Source IP based | Flow-based (2/3/5-tuple) |
| **Health checks** | HTTP/HTTPS (status code matching) | TCP, HTTP, HTTPS | TCP, HTTP, HTTPS |
| **Typical targets** | Web apps, APIs, containers, Lambda | Game servers, brokers, DBs, ALBs | Firewalls, IDS/IPS appliances |
| **Typical user** | App / backend developers | Platform / network / performance engineers | Security / network teams |

---

## 7. Decision Guide: Which One Should I Use?

### 7.1 Decision Flowchart

```mermaid
flowchart TD
    START([What traffic do I need to handle?]) --> Q1{Do I need to insert<br/>firewalls / IDS / IPS<br/>appliances transparently?}
    Q1 -->|Yes| GWLB[✅ Gateway Load Balancer]
    Q1 -->|No| Q2{Is the traffic<br/>HTTP / HTTPS / gRPC?}

    Q2 -->|No - TCP/UDP/custom| NLB1[✅ Network Load Balancer]
    Q2 -->|Yes| Q3{Do I need a static IP,<br/>PrivateLink, or<br/>ultra-low latency?}

    Q3 -->|No| Q4{Need path/host routing,<br/>WAF, auth, Lambda,<br/>canary releases?}
    Q4 -->|Yes| ALB1[✅ Application Load Balancer]
    Q4 -->|No, simple pass-through| EITHER[ALB for features,<br/>NLB for raw speed]

    Q3 -->|Yes, AND need L7 routing| COMBO[✅ NLB → ALB<br/>combined pattern]
    Q3 -->|Yes, no L7 needed| NLB2[✅ Network Load Balancer]
```

### 7.2 "Best When to Use" Rules of Thumb

**Choose ALB when:**
- ✅ You run a web app, REST/GraphQL API or gRPC service.
- ✅ You have microservices and want **one domain, many services**.
- ✅ You need **WAF**, **OIDC login**, **redirects** or **canary deployments**.
- ✅ You're on ECS/EKS and want Ingress-style routing.
- ✅ You want to invoke **Lambda** over HTTP without API Gateway.

**Choose NLB when:**
- ✅ Clients or partners need a **static or allow-listed IP**.
- ✅ The protocol is **not HTTP** (MQTT, SMTP, DNS, SIP, game protocols, databases).
- ✅ You need **UDP**.
- ✅ **Latency** and **throughput** are critical (trading, gaming, ad-tech).
- ✅ You're publishing a service through **PrivateLink**.
- ✅ The backend must see the **real client IP** at the TCP level.

**Choose GWLB when:**
- ✅ Security or compliance requires **all traffic to pass through a firewall/IDS**.
- ✅ You want to run **third-party security appliances** (Palo Alto, Fortinet, Check Point, etc.) at scale.
- ✅ You need **centralized inspection** across many VPCs and accounts.
- ✅ You're inspecting **east-west** traffic between VPCs.

**Avoid:**
- ❌ ALB for raw TCP/UDP (it can't do it).
- ❌ NLB when you need URL-based routing or WAF (no L7 awareness).
- ❌ GWLB as an app load balancer (that's not its job).
- ❌ Classic Load Balancer (CLB) for new builds. It's legacy; migrate to ALB or NLB.

---

## 8. Combined Architectures (Using Them Together)

In production, these load balancers are often **chained together**, each doing what it's best at.

### 8.1 Pattern 1: NLB in Front of ALB (Static IP + L7 Routing)

**Problem:** A partner bank must allow-list your IPs, but you also need path-based routing and WAF.

```
Partner / Client
      │  (allow-listed Elastic IPs)
┌─────▼──────┐
│    NLB     │  ← static Elastic IPs, TCP :443 pass-through
└─────┬──────┘
      │  (target type = ALB)
┌─────▼──────┐
│    ALB     │  ← TLS termination, WAF, path routing
└──┬──────┬──┘
   │      │
 /api   /portal
   ▼      ▼
 [API]  [Portal]
```

Also used to expose **ALB-based apps via PrivateLink** (PrivateLink requires an NLB).

### 8.2 Pattern 2: Full Enterprise Stack (GWLB + ALB + NLB)

A full design for a regulated platform, such as a fintech with a web app, mobile API, and real-time market-data feed:

```mermaid
flowchart TB
    INET[Internet Users & Partners] --> R53[Route 53]
    R53 --> CF[CloudFront + Shield]
    R53 --> IGW[Internet Gateway]
    CF --> IGW

    subgraph SEC[Security VPC]
        GWLB[Gateway Load Balancer] <--> FW[Firewall Fleet<br/>Auto Scaling]
    end

    subgraph APP[Application VPC - Multi-AZ]
        IGW --> GWLBE[GWLB Endpoint]
        GWLBE -.->|inspection| GWLB
        GWLBE --> ALB[ALB + WAF<br/>Web & REST APIs]
        GWLBE --> NLB[NLB<br/>Elastic IPs<br/>Market data TCP feed]

        ALB -->|/| WEB[Web Frontend]
        ALB -->|/api/*| API[API Services - EKS]
        ALB -->|/auth/*| AUTH[Auth Service]

        NLB --> FEED[Streaming Feed Servers]

        API --> DB[(Aurora)]
        API --> CACHE[(Redis)]
        FEED --> MSK[MSK / Kafka]
    end
```

**Why each piece is there:**

| Layer | Component | Reason |
|---|---|---|
| Edge | CloudFront + Shield | DDoS protection, caching static assets |
| Perimeter | **GWLB + firewalls** | Compliance: every packet inspected (IDS/IPS) |
| Web & API | **ALB + WAF** | Path routing to microservices, OWASP protection, OIDC |
| Real-time feed | **NLB** | Static IPs for partner allow-lists, low-latency TCP |
| Data | Aurora, Redis, Kafka | Persistence, caching, streaming |

### 8.3 Pattern 3: Multi-Region Active-Active

```
                     ┌─────────────────────┐
                     │ Route 53 (latency / │
                     │ failover routing)   │
                     │  or Global          │
                     │  Accelerator        │
                     └─────┬─────────┬─────┘
                           │         │
              ┌────────────▼─┐     ┌─▼────────────┐
              │ us-east-1    │     │ eu-west-1    │
              │  ALB ──► EKS │     │  ALB ──► EKS │
              │  NLB ──► EC2 │     │  NLB ──► EC2 │
              └──────┬───────┘     └───────┬──────┘
                     │   Aurora Global DB  │
                     └──────────◄─►────────┘
```

> Load balancers are **regional**. For global traffic, use **Route 53** (DNS-based) or **AWS Global Accelerator** (anycast static IPs; works in front of ALB and NLB) to spread traffic across regions.

### 8.4 Pattern 4: Internal Microservices (Private ALB + Private NLB)

```
  Public ALB ──► Frontend / BFF services
                      │
          ┌───────────┴────────────┐
          ▼                        ▼
   Internal ALB             Internal NLB
   (HTTP microservices)     (gRPC-over-TCP / Kafka / Redis proxies)
   orders, users, catalog   high-throughput internal data plane
```

---

## 9. Common Mistakes and Best Practices

### 9.1 General (All Types)

- ✅ **Deploy across at least 2 AZs** (3 for production) for high availability.
- ✅ **Enable access logs** (to S3) and **CloudWatch metrics/alarms** (e.g. `UnHealthyHostCount`, `HTTPCode_ELB_5XX_Count`, `TargetResponseTime`).
- ✅ **Turn on deletion protection** for production load balancers.
- ✅ **Tune health checks**: a dedicated `/health` endpoint that checks real dependencies, with sensible thresholds.
- ✅ **Set deregistration delay** (connection draining) to match request duration. Shorter speeds up deployments; longer protects long requests.
- ✅ **Manage everything as code** (Terraform / CloudFormation / CDK).
- ✅ **Tag** load balancers for cost tracking (`env`, `team`, `app`).

### 9.2 ALB

- ✅ Always redirect **HTTP → HTTPS**, and use a modern TLS policy (TLS 1.2+ / 1.3).
- ✅ Attach **AWS WAF** with AWS managed rule groups (Core Rule Set, Known Bad Inputs, rate limiting).
- ✅ Enable **`drop_invalid_header_fields`** to reduce request-smuggling risk.
- ✅ The app should trust **`X-Forwarded-For`** only from the ALB (lock backend security groups to the ALB's security group).
- ❌ Don't hard-code ALB IPs. They change. Use the DNS name or an alias record.
- ⚠️ Watch out for rule limits per listener when you have many microservices; group by host or path prefix.

### 9.3 NLB

- ✅ Use **Elastic IPs** if anyone will allow-list you.
- ✅ Decide on **cross-zone load balancing** deliberately (off by default for NLB; turning it on evens out traffic but may add inter-AZ data charges).
- ✅ If using IP targets and you need the client IP, enable **Proxy Protocol v2** and make sure the backend supports it.
- ✅ Add **security groups** at creation time (they can't be added to an existing NLB that was created without them).
- ❌ Don't expect HTTP features (redirects, header routing). Put an ALB behind it if you need those.

### 9.4 GWLB

- ✅ Keep routing **symmetric**. Both directions of a flow must go through the same GWLBe/AZ.
- ✅ Enable **Transit Gateway appliance mode** in hub-and-spoke designs.
- ✅ Use **Auto Scaling** for appliances and size the fleet for peak plus failure of one AZ.
- ✅ Choose **flow stickiness** to match the appliance's needs (stateful firewalls need consistent flows).
- ✅ Decide whether appliances **fail open or fail closed** when all are unhealthy. This is a security vs. availability trade-off.
- ❌ Don't forget the **ingress route table on the IGW** (edge association). Without it, inbound traffic skips inspection.

### 9.5 Security Group Setup for ALB + EC2 (Port 80) ⭐

You need **2 security groups**: one for the ALB and one for the EC2 instances.

```
   👤 Users (Internet)
          │
          │  HTTP (port 80)
          ▼
 ┌──────────────────────────────────────────┐
 │  ALB                                     │  ← 🔒 security group
 │  Security group: SG-ALB                  │
 │                                          │
 │  Inbound rule:                           │
 │    Type   : HTTP                         │
 │    Port   : 80                           │
 │    Source : 0.0.0.0/0  (any IP)          │
 │                                          │
 │  Listener: HTTP :80 → forward to TG-web  │
 └──────────────────────────────────────────┘
          │
          ▼
 ┌──────────────────────────────────────────┐
 │  Target Group: TG-web                    │  ← 📋 just a list + health check
 │    Targets      : EC2-1, EC2-2           │     (NO security group)
 │    Port         : 80                     │
 │    Health check : /health/ → 200         │
 └──────────────────────────────────────────┘
          │                      │
          │  HTTP (port 80)      │  HTTP (port 80)
          ▼                      ▼
 ┌───────────────────┐   ┌───────────────────┐
 │  EC2-1            │   │  EC2-2            │  ← 🔒 security group
 │  SG: SG-EC2       │   │  SG: SG-EC2       │
 └───────────────────┘   └───────────────────┘

   SG-EC2 inbound rule (same for both instances):
     Type   : HTTP
     Port   : 80
     Source : SG-ALB  (only the ALB)
```

> 📝 **Port** = *which door* traffic comes in through (80 = HTTP). **Source** = *who* is allowed in (`0.0.0.0/0` = any IP, or a security group like `SG-ALB`).

**Who does what:**

| Part | Job |
|---|---|
| **ALB listener** | "Traffic on port 80? Send it to **TG-web**." |
| **Target group** | "These are the servers (EC2-1, EC2-2). Send traffic only to the **healthy** ones." |
| **Security groups** | "Is this traffic **allowed in**?" (on the **ALB** and the **EC2 instances** only) |

> 💡 **Easy analogy:** the ALB is the **receptionist**, the target group is the **staff list** showing who's available, and security groups are the **door locks**.

**The two rules:**

| Security group | Attached to | Inbound rule | Source |
|---|---|---|---|
| **SG-ALB** | ALB | HTTP, port **80** | `0.0.0.0/0` (anyone on the internet) |
| **SG-EC2** | EC2 instances | HTTP, port **80** | **SG-ALB** (select the ALB's security group, e.g. `sg-0abc123`) |

**In the console (SG-EC2 → Edit inbound rules):**
`Type: HTTP` → `Port: 80` → `Source: Custom` → start typing `sg-` → **select the ALB's security group**.

**Why:**
- ✅ Users can reach the app **only through the ALB**. Direct access to an EC2 IP is blocked.
- ✅ Health checks from the ALB are allowed too.
- ✅ Use the **security group as the source**, not IPs, because ALB IPs change.
- ❌ **If you forget the SG-EC2 rule:** targets show **"unhealthy"** and the ALB URL gives a **502/504** error.

> 💡 **Later, with HTTPS:** add port **443** from `0.0.0.0/0` to **SG-ALB** only. SG-EC2 can stay on port 80 from SG-ALB.

### 9.6 Health Check Endpoint Security (with Django Example)

- ALB/NLB health checks **can't send auth tokens or headers**, so every app needs **one small endpoint without auth**. That's normal.
- Health checks come **from the load balancer's private IPs, directly to the instance**. They **skip listener rules**.

**Keep it safe:**
- ✅ Use a **dedicated path** (`/health/`), not `/`.
- ✅ Return just **`200 OK`**. No versions, hostnames or error details.
- ✅ **No DB queries**, so it stays fast and can't be used to overload the DB. A DB hiccup also won't mark **all** instances unhealthy at once.
- ✅ **Block it from the public:** ALB listener rule `/health/` → **fixed response 404**. Health checks still work.
- ✅ The instance security group allows traffic **only from the ALB's security group**.

**Django: answer health checks in a middleware, placed first:**

```python
# myapp/middleware.py
from django.http import HttpResponse

class HealthCheckMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        if request.path == "/health/":
            return HttpResponse("OK")
        return self.get_response(request)

# settings.py
MIDDLEWARE = ["myapp.middleware.HealthCheckMiddleware", "django.middleware.security.SecurityMiddleware", ...]
```

**Why a middleware?** It avoids common Django causes of **"unhealthy" targets**:

| Gotcha | Problem |
|---|---|
| `ALLOWED_HOSTS` | The ALB sends the instance's **private IP** as the Host header → **400** |
| `SECURE_SSL_REDIRECT` | HTTP health check → **301**, but the ALB expects **200** |
| `APPEND_SLASH` | `/health` → **301**. Make the ALB path match exactly: `/health/` |

> 💡 For deep checks (DB, Redis, Celery), use **`django-health-check`** on a **separate internal URL** for monitoring. Keep the ALB check simple.

---

## 10. ⚠️ Important: Creating an Image (AMI) for Instances Behind a Load Balancer

> **Important short notes:** Read these before you scale out servers behind an ALB or NLB.

### 10.1 Snapshot vs AMI

- **EBS snapshot:** a backup of **one disk**. It **cannot** launch a server by itself.
- **AMI (Amazon Machine Image):** a **launchable server template**. It contains disk snapshots plus boot settings.
- When you click **"Create Image"**, AWS **takes the snapshots for you** and builds the AMI.

**AMI = EBS snapshots + image metadata:**

| ✅ Included in the AMI | ❌ NOT included (set in the launch template instead) |
|---|---|
| **Snapshots of ALL attached EBS volumes** (root + extra data volumes, unless you exclude them) | **Instance type** (t3.medium etc.) |
| **Block device mapping:** which disks, their size, type (gp3 etc.), and delete-on-termination | **Security groups** |
| **Boot info:** architecture (x86/ARM), root device name, virtualization and boot mode | **Key pair** |
| **Launch permissions:** which accounts can use the AMI | **IAM role** (instance profile) |
| | **User data** (startup script) |
| | **Network:** VPC, subnet, private/public/Elastic IP |
| | **RAM / running processes** (the image is a disk copy, not a memory copy) |
| | **Instance store (ephemeral) volume data** (lost, never in the AMI) |

> 💡 **Easy way to remember:** **AMI = "what's on the disk + how to boot it."** **Launch template = "what kind of server, in which network, with which permissions."**

> 💰 **Cost tip:** **Deregistering an AMI does NOT delete its snapshots.** Delete the snapshots too (EC2 → Snapshots), or you keep paying for storage.

### 10.2 The Process (Step by Step)

1. **Set up one server:** install the OS updates, your app, its libraries, config and agents.
2. **Create an AMI** from it. AWS takes the disk snapshots automatically.
3. **Create a launch template** that uses that AMI (instance type, security group, IAM role, user data).
4. **Create an Auto Scaling Group** from the launch template and attach it to the load balancer's **target group**.
5. New servers start, pass **health checks**, and begin receiving traffic.
6. **New release?** Build a new AMI → update the launch template → run an **Instance Refresh** to replace the old servers.

```
1 Server → AMI → Launch Template → Auto Scaling Group → Target Group → Load Balancer → Users
```

### 10.3 What an AMI Contains

- An AMI copies the **whole disk at that moment**: OS, app, config **and any data on it**.
- It's a **frozen copy**. Data written **after** the image (new orders, uploads, sessions) stays **only on the server that received it**.
- If that server is removed by Auto Scaling, **its local data is lost**.

| Put in the AMI ✅ | Keep outside the server ❌ |
|---|---|
| OS, app code, libraries, config, agents | Database → RDS / DynamoDB |
| | Uploaded files → S3 / EFS |
| | Sessions → ElastiCache Redis / DynamoDB |
| | Passwords and keys → Secrets Manager / SSM Parameter Store |

> **Rule:** the AMI is a **template for the server**, not a place to store live data. All servers behind the load balancer must share the same database or storage.

### 10.4 Reboot vs No Reboot (When Creating the Image)

**Why reboot?** On a running server, some changes are still in **memory** and haven't been written to disk, or files may be **half-written**. Rebooting writes everything to disk and pauses changes, so the image comes out **clean and not corrupted**.

| Option | Result |
|---|---|
| **Reboot (default)** ✅ | Safe, clean image. The server is down for a minute or two. |
| **No reboot** ⚠️ | No downtime, but there's a small risk of corrupted files in the image |

> 💡 **Analogy:** it's like closing your documents before copying a folder to a USB drive. If a file is still open, the copy might be broken.

### 10.5 Golden Rules

- ✅ **Build images from a separate setup server**, not from a live production server. Then the reboot causes no downtime.
- ✅ If you must image a server behind the load balancer: **remove it from the target group → create the image (with reboot) → add it back**.
- ✅ **No secrets in the image.** Load passwords and keys at boot through the instance's IAM role.
- ✅ **Clean up before imaging:** remove logs, temporary files, SSH keys and shell history.
- ✅ **Name and tag AMIs by version** (e.g. `web-app-v1.4-2026-11-30`) and **keep the previous AMI** for quick rollback.
- ✅ **Rebuild images regularly** (e.g. monthly) to include OS security patches.
- ✅ **Automate it** with **EC2 Image Builder** or **HashiCorp Packer** instead of making images by hand.

### 10.6 Copying an Instance to Another Region (Copy AMI)

AMIs are **regional**. An AMI in `us-east-1` can't be used directly in `eu-west-1`. To run the same server in another region, you **copy the AMI** there first.

**Steps:**

1. Go to **EC2 → AMIs** → select your AMI → **Actions → Copy AMI** (or the **Copy AMI** button on the AMI details page).
2. Choose the **destination region**, give it a name, and pick the encryption option (KMS key) if needed.
3. Wait until the copied AMI's status is **Available** in the destination region.
4. In the **destination region**, create the **launch template** using the **new AMI ID**.
5. Create the **Auto Scaling Group** and **load balancer / target group** in that region.

```
Region A: AMI ──(Copy AMI)──► Region B: new AMI (new ID) → Launch Template → ASG → Load Balancer
```

**CLI (run against the destination region):**

```bash
aws ec2 copy-image \
  --source-region us-east-1 \
  --source-image-id ami-0123456789abcdef0 \
  --region eu-west-1 \
  --name "web-app-v1.4-eu"
```

**⚠️ Important notes:**

- 🆔 The copied AMI gets a **new AMI ID** in the new region. Update your launch templates with it.
- 🌍 **Regional resources must be recreated** in the new region: VPC, subnets, **security groups**, **key pairs**, load balancer, target groups and **ACM certificates**. IAM roles are global, so they work as-is.
- 🔐 **Encrypted AMIs** need a **KMS key in the destination region**. Choose one during the copy.
- 🗄️ **Only the image is copied.** Databases (RDS), S3 buckets and secrets are **not** copied. Set those up or replicate them separately.
- 🏷️ Tags and launch permissions are **not always copied**. Check the "copy tags" option and re-share the AMI if needed.
- 💰 You pay for **data transfer** during the copy and **snapshot storage** in both regions.
- ✅ Copying is common for **disaster recovery (DR)** and **multi-region deployments**. Automate it with EC2 Image Builder's distribution settings.

### 10.7 💡 Pro Tip: Use a Launch Template to Launch Multiple Instances for an ALB

Don't launch servers one by one through the console wizard. Save all the settings **once** in a **launch template** and reuse it. Every instance behind the ALB will then be **identical**.

**What a launch template stores:**

| Setting | Example |
|---|---|
| AMI | `ami-0123...` (your golden image) |
| Instance type | `t3.medium` |
| Security group | `sg-app` (allows traffic **only from the ALB's security group**) |
| IAM role (instance profile) | Access to S3 / Secrets Manager |
| Key pair | Optional (prefer SSM Session Manager) |
| User data | Startup script (pull config, start the app) |
| Storage and tags | 20 GB gp3, `env=prod`, `app=web` |

**Two ways to use it:**

| Method | How | When |
|---|---|---|
| **Manual** | EC2 → Launch Templates → **Actions → Launch instance from template** → set **Number of instances** (e.g. 3) → then **register them in the ALB target group** | Quick tests, small or static setups |
| **Auto Scaling Group (recommended)** ✅ | Create an ASG from the template → attach it to the ALB **target group** → set min/desired/max | Production. Instances are **added to the ALB automatically**, unhealthy ones get **replaced**, and the fleet **scales** with traffic. |

```
Launch Template (v1, v2, v3...) ──► Auto Scaling Group (min 2 / desired 3 / max 6)
                                          │  auto-registers instances
                                          ▼
                              ALB ──► Target Group ──► Instance 1 | Instance 2 | Instance 3
                                                          (spread across AZs)
```

**Why it's a pro move:**

- ✅ **Same settings every time.** No "forgot the security group" or "wrong instance type" mistakes.
- ✅ **Versioning.** A new AMI or setting means a new template version (v2, v3). Roll back by switching to an older version.
- ✅ **Required by Auto Scaling.** Launch templates are the modern way, replacing the older launch configurations.
- ✅ **Zero-downtime updates.** Update the template version → run **ASG Instance Refresh** → servers get replaced gradually while the ALB keeps serving traffic.
- ✅ **Spread across AZs.** Select subnets in 2–3 AZs in the ASG for high availability.

> ⚠️ Set the ASG **health check type to "ELB"** so it replaces instances that **fail the ALB health check**, not only instances that crash.

### 10.8 Launch Template: From a Running Instance vs From Your AMI

> ⚠️ **Key point:** a template made **from a running instance does NOT copy its current disk**. It points to the **original AMI** the instance was launched from.

| | **Template from a running instance** | **Template from your AMI** |
|---|---|---|
| **Disk contents** | ❌ Uses the **original base AMI** (e.g. plain Ubuntu). Anything you installed or changed afterwards is **missing**. | ✅ Uses **your AMI**, so it has your current setup |
| **Settings** (instance type, security group, key pair, IAM role, user data, tags, storage) | ✅ **Copied automatically** from the instance | ✍️ You **fill them in yourself** |
| **Effort** | Fast, fewer clicks | A bit more work |

**Example:** you launched from an Ubuntu AMI and installed Nginx and your app, then used **"Create template from instance"**. New servers come up as **plain Ubuntu, without Nginx or your app**.

**✅ Best of both (pro way):**
1. **Create an AMI** from your instance. This captures the disk.
2. **Create a template from the instance.** This copies the settings.
3. In the template, **swap the AMI ID** for **your new AMI**.

> ⚠️ **Watch out with "from instance":** it can copy a **specific subnet or network interface**. Remove those for Auto Scaling Groups, since the ASG picks the subnets. Also check the copied **user data** for secrets.

---

## 11. Cheat Sheet

```
┌──────────────────────────────────────────────────────────────────────┐
│                    WHICH AWS LOAD BALANCER?                          │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  "Route /api to service A and /web to service B"      →  ALB         │
│  "Protect my web app with WAF"                        →  ALB         │
│  "Add Google/Okta login without changing code"        →  ALB         │
│  "Call Lambda over HTTP"                              →  ALB         │
│  "Canary release 10% of traffic"                      →  ALB         │
│                                                                      │
│  "Partner needs a fixed IP to allow-list"             →  NLB         │
│  "UDP game server / DNS / VoIP"                       →  NLB         │
│  "MQTT for 1M IoT devices"                            →  NLB         │
│  "Lowest latency possible"                            →  NLB         │
│  "Expose my service privately via PrivateLink"        →  NLB         │
│                                                                      │
│  "All traffic must pass through our Palo Alto/Fortinet" → GWLB       │
│  "Central IDS/IPS for 50 VPCs"                        →  GWLB        │
│  "Inspect VPC-to-VPC traffic"                         →  GWLB + TGW  │
│                                                                      │
│  "Static IP AND path routing"                         →  NLB → ALB   │
│  "Global users, multi-region"                         →  Route 53 /  │
│                                                         Global Accel.│
│                                                         + ALB/NLB    │
└──────────────────────────────────────────────────────────────────────┘
```

### Memory Trick

> **A**LB = **A**pplication. It **reads** your requests (Layer 7).
> **N**LB = **N**etwork. It **races** your packets (Layer 4).
> **G**WLB = **G**ateway. It **guards** your traffic (Layer 3).

---

### References (verify the latest limits and features in the official docs)

- AWS Elastic Load Balancing documentation: https://docs.aws.amazon.com/elasticloadbalancing/
- Application Load Balancer user guide: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/
- Network Load Balancer user guide: https://docs.aws.amazon.com/elasticloadbalancing/latest/network/
- Gateway Load Balancer user guide: https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/
- AWS Load Balancer Controller (EKS): https://kubernetes-sigs.github.io/aws-load-balancer-controller/
