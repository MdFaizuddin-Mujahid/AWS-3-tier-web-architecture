# Highly Available 3-Tier Web Application on AWS

![AWS](https://img.shields.io/badge/AWS-ap--southeast--2-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-3--Tier%20Multi--AZ-FF9900?style=for-the-badge)
![SSL/TLS](https://img.shields.io/badge/HTTPS-CloudFront%20%2B%20ACM-2EA44F?style=for-the-badge)
![Auto Scaling](https://img.shields.io/badge/Scaling-EC2%20Auto%20Scaling-0073BB?style=for-the-badge)

A fault-tolerant, auto-scaling **3-tier web application** architected and deployed from scratch on **Amazon Web Services (`ap-southeast-2`)**. The infrastructure separates presentation, application logic, and persistent database storage across isolated multi-AZ subnets, secured with layered Security Groups, keyless **AWS Systems Manager (SSM)** access, **Amazon CloudFront** edge delivery, **Route 53** DNS, and wildcard **ACM SSL/TLS** certificates.

- **Custom Domain:** `https://project.faizuddin.in`
- **Tech Stack:** React + Nginx (Web Tier) | Node.js + PM2 (Application Tier) | MySQL 8.4 (Database Tier)

---

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [End-to-End Request Flow](#end-to-end-request-flow)
3. [AWS Infrastructure Specifications](#aws-infrastructure-specifications)
4. [Security & Defense-in-Depth Design](#security--defense-in-depth-design)
5. [Implementation Proof & Screenshots](#implementation-proof--screenshots)
6. [Key Engineering Takeaways](#key-engineering-takeaways)

---

## Architecture Overview

![AWS 3-Tier Architecture Diagram](./architecture/aws-3tier-architecture.png)

### End-to-End Request Flow
1. **DNS & Edge Caching (`Route 53` + `CloudFront`):** Users access `https://project.faizuddin.in`, resolved via **Amazon Route 53** Alias records to an **Amazon CloudFront** distribution secured with an **ACM wildcard SSL certificate (`us-east-1`)**.
2. **Presentation Tier (`App-External-ALB` + `Web-ASG`):** CloudFront forwards HTTPS requests to **`App-External-ALB`** (secured with an `ap-southeast-2` ACM wildcard certificate), which distributes traffic across **`Web-ASG`** EC2 instances (`Nginx` + `React`) deployed across `ap-southeast-2a` and `ap-southeast-2b`.
3. **Application Tier (`App-Internal-ALB` + `APP-ASG`):** Nginx reverse-proxies `/api/*` requests to **`App-Internal-ALB`**, which load-balances traffic across **`APP-ASG`** EC2 instances (`Node.js` + `PM2` listening on port `4000`) inside isolated private application subnets.
4. **Database Tier (`Amazon RDS MySQL`):** The Node.js backend executes read/write queries against **Amazon RDS MySQL (`my-3-tier-db`)** inside isolated private database subnets, with outbound private-subnet traffic routed through a **NAT Gateway** and **S3 Gateway Endpoint**.

---

## AWS Infrastructure Specifications

| Layer | AWS Services | Resource Names & Configuration |
| :--- | :--- | :--- |
| **DNS & Edge** | Route 53, CloudFront, ACM | Hosted zone `faizuddin.in`, CNAME `project.faizuddin.in`, dual-region ACM wildcard certificates (`us-east-1` & `ap-southeast-2`) |
| **VPC & Networking** | VPC, Subnets, IGW, NAT GW, VPC Endpoint | `3-tier-project-vpc` (`192.168.0.0/16`) across 2 AZs (`ap-southeast-2a`, `ap-southeast-2b`), 6 subnets (2 Public, 2 Private App, 2 Private DB), S3 Gateway Endpoint |
| **Web Tier** | External ALB, Target Group, Launch Template, ASG | `App-External-ALB` (HTTP `80` -> HTTPS `443` redirect), `Web-TG`, `Web-LT` (`Web-server-AMI`, `t3.micro`), `Web-ASG` (`Min: 2, Desired: 5, Max: 7`) |
| **Application Tier** | Internal ALB, Target Group, Launch Template, ASG | `App-Internal-ALB`, `APP-TG` (`:4000 /health`), `App-LT` (`App-server-AMI`, `t3.micro`), `APP-ASG` (`Min: 2, Desired: 5, Max: 7`) |
| **Database Tier** | Amazon RDS (MySQL), DB Subnet Group | `my-3-tier-db` (`db.t3.micro`, MySQL, `Publicly accessible: No`) inside `tier-subnet-grp` (`DB1` & `DB2`) |
| **Security & Ops** | Security Groups, IAM, Systems Manager (SSM) | 5 chained Security Groups, IAM instance profile (`3-tier-project-role`), keyless administration via SSM Session Manager |

---

## Security & Defense-in-Depth Design

- **Strict Tier Isolation:** Application servers (`APP-ASG`) and the database (`my-3-tier-db`) reside exclusively in private subnets with no public IP addresses or direct internet routes.
- **Chained Security Groups (Least Privilege):**
  - `Web-ALB-SG`: Accepts inbound HTTP (`80`) and HTTPS (`443`) from internet/CloudFront traffic.
  - `Web-SG`: Accepts HTTP (`80`) strictly from `Web-ALB-SG`.
  - `App-ALB-SG`: Accepts HTTP (`80`) strictly from `Web-SG`.
  - `App-SG`: Accepts application traffic (`4000`) strictly from `App-ALB-SG`.
  - `Database-SG`: Accepts MySQL (`3306`) strictly from `App-SG`.
- **Zero-Bastion Operations:** Eliminated SSH key exposure and bastion host overhead by attaching least-privilege IAM instance profiles to Launch Templates and administering private EC2 instances via **AWS Systems Manager Session Manager**.

---

## Implementation Proof & Screenshots

### 1. Live Application with End-to-End HTTPS (`https://project.faizuddin.in`)
![Live Application HTTPS](./screenshots/01-live-app-https.png)

### 2. Multi-AZ VPC & Subnet Architecture (`192.168.0.0/16`)
![VPC Resource Map](./screenshots/02-vpc-resource-map.png)

### 3. Multi-AZ EC2 Compute Distribution (`ap-southeast-2a` & `ap-southeast-2b`)
![EC2 Instances Across AZs](./screenshots/03-ec2-instances-az.png)

### 4. Custom Golden AMIs (`Web-server-AMI` & `App-server-AMI`)
![Golden AMIs](./screenshots/04-golden-amis.png)

### 5. Auto Scaling Groups (`Web-ASG` & `APP-ASG`)
![Auto Scaling Groups](./screenshots/05-auto-scaling-groups.png)

<details>
<summary><strong>Click to Expand Detailed Launch Template & Auto Scaling Configurations</strong></summary>

#### Web Tier Auto Scaling Group (`Web-ASG`)
![Web-ASG Details](./screenshots/06-web-asg-details.png)

#### Application Tier Auto Scaling Group (`APP-ASG`)
![APP-ASG Details](./screenshots/07-app-asg-details.png)

</details>

### 6. Private Amazon RDS MySQL & Tiered Security Group Rules
![RDS Database Summary](./screenshots/08-rds-mysql-summary.png)
![RDS Security Group Inbound Rules](./screenshots/09-rds-security-rules.png)

---

## Key Engineering Takeaways

- **Dual-Region ACM Certificates for CloudFront + ALB:** CloudFront requires SSL/TLS certificates to be provisioned in **`us-east-1`** regardless of where the origin lives, while regional Application Load Balancers require certificates in their local region (**`ap-southeast-2`**).
- **Wildcard Subject Alternative Names (`*.faizuddin.in`):** Issuing a single-domain certificate for `faizuddin.in` causes browser CN/SAN mismatches when serving subdomains like `project.faizuddin.in`; including `*.faizuddin.in` resolves subdomain HTTPS cleanly.
- **Process Persistence Across Auto Scaling Events:** Configuring **PM2** startup hooks and **Nginx** systemd services prior to capturing Golden AMIs (`Web-server-AMI` and `App-server-AMI`) ensures newly scaled EC2 instances pass ALB `/health` checks immediately upon boot.

---

