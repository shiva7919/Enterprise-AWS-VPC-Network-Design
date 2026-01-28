## Enterprise AWS VPC Network Design (with EC2 Validation)

**Cloud Platform:** Amazon Web Services (AWS)  
**Implementation Type:**  (AWS Management Console)  
**Scope:** Networking + minimal EC2 validation  
---

## 1️⃣ Objective

The objective of this implementation is to manually design and configure a scalable and secure AWS Virtual Private Cloud (VPC) and **validate the network behavior using EC2 instances**, without using any automation tools.

---

## 2️⃣ Design Overview

### Architecture Highlights

- Single `/16` VPC for long-term scalability  
- Six subnets with unequal CIDR sizes  
- Explicit public and private route tables  
- Internet access limited to administrative and edge layers  
- EC2 instances used only for validation  

### Core Components

- 1 VPC  
- 6 Subnets  
- 1 Internet Gateway  
- 2 Route Tables  
- 2 EC2 Instances  

📸 **Screenshot Placeholder**  
> High-level architecture diagram (VPC, subnets, IGW, route tables, EC2)
<img width="1638" height="559" alt="vpc-map" src="https://github.com/user-attachments/assets/ec533278-cd5a-4ae5-b182-e3131096ee65" />

---

## 3️⃣ VPC CIDR Planning

| Parameter | Value |
|---------|------|
| VPC Name | Enterprise-VPC |
| CIDR Block | 10.0.0.0/16 |
| DNS Resolution | Enabled |
| DNS Hostnames | Enabled |



---

## 4️⃣ Subnet Capacity Planning

### Subnet Design Table

| Subnet Name | Purpose | CIDR |
|------------|--------|------|
| Shared | Internal services | 10.0.0.0/19 |
| Platform | Containers / tools | 10.0.32.0/20 |
| App | Application tier | 10.0.48.0/21 |
| Web | Web tier | 10.0.56.0/22 |
| Edge | Ingress / LB | 10.0.60.0/23 |
| Admin | Bastion / Ops | 10.0.62.0/24 |

📸 **Screenshot Placeholder**  
> Subnets list showing all six subnets and CIDR blocks
<img width="1919" height="960" alt="subnets" src="https://github.com/user-attachments/assets/65225758-828e-47fb-8575-88fbbec94cf9" />

---

## 5️⃣  Subnet Creation

- All subnets created manually via AWS Console  
- Auto-assign public IPv4 enabled **only** for:
  - Admin Subnet
  - Edge Subnet  

📸 **Screenshot Placeholders**
> Subnet creation screen  
> Edit subnet settings – Auto-assign public IPv4 enabled

---

## 6️⃣ Internet Gateway Configuration

- Internet Gateway created and attached to the VPC  
- No subnet gains internet access by default  

📸 **Screenshot Placeholders**
> Internet Gateway created  
> Internet Gateway attached to VPC
<img width="1919" height="963" alt="igw" src="https://github.com/user-attachments/assets/600fe04f-35a6-46ff-83a0-006218eec7f2" />

---

## 7️⃣ Route Table Architecture

### Public Route Table
Used by Admin and Edge subnets.

| Destination | Target |
|------------|--------|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | Internet Gateway |

📸 **Screenshot Placeholder**  
> Public route table routes
<img width="1918" height="961" alt="Screenshot 2026-01-28 123258" src="https://github.com/user-attachments/assets/207610e2-2343-496a-b77e-56cd932cb72b" />

---

### Private Route Table
Used by Web, App, Platform, and Shared subnets.

| Destination | Target |
|------------|--------|
| 10.0.0.0/16 | local |

📸 **Screenshot Placeholder**  
> Private route table routes
<img width="1912" height="944" alt="Screenshot 2026-01-28 123313" src="https://github.com/user-attachments/assets/80ff79c0-7daf-4c34-8998-a86ee8a10cc5" />

---

## 8️⃣ Explicit Route Table Association

| Subnet | Route Table |
|------|------------|
| Admin | Public-RT |
| Edge | Public-RT |
| Web | Private-RT |
| App | Private-RT |
| Platform | Private-RT |
| Shared | Private-RT |

📸 **Screenshot Placeholders**
> Public route table subnet associations  
> Private route table subnet associations
<img width="1664" height="370" alt="Screenshot 2026-01-28 123220" src="https://github.com/user-attachments/assets/fe806ee4-dcc7-46ae-afe5-1275633483d6" />
<img width="1660" height="358" alt="Screenshot 2026-01-28 123230" src="https://github.com/user-attachments/assets/cfe857c0-4a52-44dd-bfb9-115fc8bc1fee" />

---

## 9️⃣ EC2 Instance Deployment (Manual)

Two EC2 instances were launched manually to validate routing behavior.

### EC2 Instance 1 – Public Instance

| Attribute | Value |
|--------|------|
| Name | Admin-EC2 |
| Subnet | Admin-Subnet |
| Public IP | Enabled |
| Purpose | Validate internet access |

📸 **Screenshot Placeholders**
> EC2 launch screen (Admin subnet selected)  
> Instance details showing public IPv4 address

---

### EC2 Instance 2 – Private Instance

| Attribute | Value |
|--------|------|
| Name | App-EC2 |
| Subnet | App-Subnet |
| Public IP | Disabled |
| Purpose | Validate internet isolation |

📸 **Screenshot Placeholders**
> EC2 launch screen (App subnet selected)  
> Instance details showing no public IPv4
<img width="1206" height="516" alt="test-1-wrkng" src="https://github.com/user-attachments/assets/58716d1b-307d-49be-b0b7-5d9cb829622c" />
<img width="1194" height="394" alt="test-2-not connect to internet" src="https://github.com/user-attachments/assets/05466d8a-ea38-4fcf-bfa0-38809fed236b" />

---

## 🔍 10️⃣ Network Behavior Validation (Observed)

### Observations

| Instance | Internet Access | Reason |
|--------|----------------|-------|
| Admin-EC2 | Allowed | Public route table + IGW |
| App-EC2 | Blocked | No default route to IGW |

Internal VPC communication remains possible due to the local VPC route.

📸 **Screenshot Placeholders**
> Successful internet access from Admin-EC2  
> Failed internet access from App-EC2

---

## 🔐 11️⃣ Security & Audit Considerations

- Private EC2 instance has no public IP  
- No IGW route exists in private route table  
- Internet exposure is limited and intentional  
- Configuration is fully auditable via routing  

---

## 🚀 12️⃣ Scalability & Future Readiness

- Remaining CIDR space available for growth  
- Additional EC2 tiers can be added safely  
- Multi-AZ and NAT Gateway can be introduced later  
- No re-IP required  

---

## ✅ 13️⃣ Conclusion

This implementation demonstrates:

- Complete manual AWS VPC configuration  
- Correct CIDR and routing design  
- Controlled internet access  
- Practical EC2-based validation of network behavior  

The solution is secure, scalable, and suitable for enterprise environments.

---
