# ☁️ Microsoft Azure Fundamentals (AZ-900)

A complete beginner-friendly guide to Microsoft Azure Fundamentals Certification (AZ-900).

---

# 📌 What is Cloud Computing?

Cloud Computing is the delivery of computing services over the internet instead of using local servers or personal computers.

These services include:

- Servers
- Storage
- Databases
- Networking
- Software
- Analytics
- Artificial Intelligence

---

# 📌 Benefits of Cloud Computing

## 1. High Availability
- Services remain available even during failures.
- Backup systems are used.

## 2. Scalability
- Increase or decrease resources based on demand.

### Vertical Scaling
- Increase CPU, RAM, Storage of existing machine.

### Horizontal Scaling
- Add more machines/servers.

## 3. Elasticity
- Automatically scale resources when needed.

## 4. Reliability
- Multiple copies of data are stored.

## 5. Predictability
- Consistent performance and cost management.

## 6. Security
- Built-in security features.
- Encryption and access control.

## 7. Governance
- Maintain standards and compliance.

## 8. Manageability
- Easy monitoring and maintenance.

---

# 📌 Cloud Service Models

## 1. Infrastructure as a Service (IaaS)

Azure provides:
- Virtual Machines
- Networking
- Storage

Customer manages:
- Applications
- Data
- Runtime
- Operating System

Examples:
- Azure Virtual Machines
- Azure Virtual Network

### Advantages
- Full control
- Flexible
- Easy migration

---

## 2. Platform as a Service (PaaS)

Azure provides:
- Hardware
- Operating System
- Runtime
- Development Tools

Customer manages:
- Applications
- Data

Examples:
- Azure App Service
- Azure SQL Database

### Advantages
- Faster development
- Less maintenance
- Easy deployment

---

## 3. Software as a Service (SaaS)

Complete software delivered over internet.

Examples:
- Microsoft 365
- Outlook
- Teams
- OneDrive

### Advantages
- No installation required
- Automatic updates
- Accessible from anywhere

---

# 📌 Cloud Deployment Models

## 1. Public Cloud

Owned and operated by cloud provider.

Examples:
- Microsoft Azure
- AWS
- Google Cloud

### Advantages
- Low cost
- No maintenance
- High scalability

---

## 2. Private Cloud

Used by a single organization.

### Advantages
- Better control
- More security

### Disadvantages
- Higher cost
- Maintenance required

---

## 3. Hybrid Cloud

Combination of Public and Private Cloud.

### Advantages
- Flexibility
- Better security
- Gradual migration

---

# 📌 Consumption-Based Model

In Azure, you pay only for what you use.

### Benefits

- No upfront cost
- Pay-as-you-go
- Better cost control

---

# 📌 Capital Expenditure (CapEx)

Money spent on:
- Buildings
- Servers
- Hardware

### Characteristics

- Large initial investment
- Maintenance cost

---

# 📌 Operational Expenditure (OpEx)

Money spent on:
- Cloud services
- Monthly subscriptions

### Characteristics

- Pay as you use
- No upfront hardware purchase

---

# 📌 Shared Responsibility Model

Security responsibility is shared between:

## Cloud Provider
- Physical security
- Data center security
- Network infrastructure

## Customer
- Data
- Accounts
- Access permissions

---

# 📌 Regions

A region is a geographical area containing one or more data centers.

Examples:
- East US
- West Europe
- Central India
- South India

Benefits:
- Low latency
- Data residency
- Disaster recovery

---

# 📌 Region Pairs

Two regions linked together for disaster recovery.

Example:
- West US ↔ East US

Benefits:
- Backup
- Business continuity
- Automatic recovery

---

# 📌 Availability Zones

Separate physical locations within an Azure region.

Each zone has:
- Independent power
- Independent cooling
- Independent networking

Benefits:
- High availability
- Fault tolerance

---

# 📌 Availability Sets

Used to protect Azure Virtual Machines from failures.

Components:

## Fault Domain
Physical hardware separation.

## Update Domain
Protects during updates and maintenance.

---

# 📌 Azure Data Centers

Azure data centers contain:

- Servers
- Storage systems
- Networking devices
- Security systems

Characteristics:

- Highly secure
- Globally distributed
- Energy efficient

---

# ☁️ Microsoft Azure Fundamentals (AZ-900)
# Part 2 - Azure Architecture & Core Services

---

# 📌 Azure Architecture Components

Azure architecture consists of various components that help organize, deploy, and manage resources efficiently.

## Architecture Hierarchy

```text
Management Group
    ↓
Subscription
    ↓
Resource Group
    ↓
Resources
```

---

# 📌 Azure Account

An Azure Account is required to access Azure services.

### Purpose
- Sign in to Azure Portal
- Manage subscriptions
- Create resources
- Access billing information

---

# 📌 Azure Subscription

A subscription provides authorized access to Azure services.

### Functions
- Billing Management
- Resource Access
- Cost Tracking
- Resource Allocation

### Benefits
- Separate environments
- Budget control
- Access management

---

# 📌 Management Groups

Management Groups help organize multiple subscriptions.

### Uses
- Apply policies
- Manage access
- Simplify administration

### Example

```text
Management Group
 ├── Development Subscription
 ├── Testing Subscription
 └── Production Subscription
```

---

# 📌 Resource Group

A Resource Group is a logical container for Azure resources.

### Benefits

- Easy Management
- Resource Organization
- Cost Tracking
- Security Control

### Example

```text
Resource Group
 ├── Virtual Machine
 ├── Database
 ├── Storage Account
 └── Virtual Network
```

---

# 📌 Azure Resources

Anything created in Azure is called a Resource.

### Examples

- Virtual Machine
- Storage Account
- Database
- Load Balancer
- Virtual Network

---

# 📌 Azure Regions

A Region is a geographical area containing one or more data centers.

### Examples

- Central India
- South India
- East US
- West Europe
- Japan East

### Benefits

- Low Latency
- Disaster Recovery
- Data Residency
- Compliance Support

---

# 📌 Region Pairs

Every Azure region is paired with another region.

### Purpose

- Disaster Recovery
- Backup Support
- High Availability

### Benefits

- Business Continuity
- Data Protection
- Planned Updates Management

---

# 📌 Availability Zones

Availability Zones are physically separate locations within an Azure region.

Each zone has:

- Separate Power
- Separate Cooling
- Separate Network

### Benefits

- Fault Tolerance
- High Availability
- Disaster Protection

### Example

```text
Region
 ├── Zone 1
 ├── Zone 2
 └── Zone 3
```

---

# 📌 Availability Sets

Used to protect Virtual Machines from hardware failures and maintenance downtime.

## Fault Domain

Represents physical hardware separation.

### Purpose

If one hardware rack fails, other racks continue working.

---

## Update Domain

Represents logical grouping of VMs.

### Purpose

During maintenance, Azure updates one group at a time.

---

# 📌 Azure Virtual Machines (VM)

A Virtual Machine is a software-based computer running in Azure.

### Uses

- Hosting Applications
- Testing Software
- Development
- Web Hosting

### Features

- Full OS Control
- Windows Support
- Linux Support
- Scalability

### Advantages

- Flexible
- Easy Migration
- High Availability

---

# 📌 Virtual Machine Scale Sets (VMSS)

Allows automatic deployment and management of multiple identical VMs.

### Benefits

- Auto Scaling
- Load Distribution
- High Availability

### Use Cases

- Large Web Applications
- Enterprise Applications

---

# 📌 Azure Virtual Desktop

Provides desktop virtualization in the cloud.

### Features

- Remote Access
- Secure Connection
- Centralized Management

### Benefits

- Work From Anywhere
- Reduced Infrastructure Cost

---

# 📌 Azure App Service

Platform as a Service (PaaS) for building and hosting applications.

### Supported Languages

- .NET
- Java
- Python
- Node.js
- PHP

### Features

- Auto Scaling
- Built-in Security
- Continuous Deployment

### Benefits

- No Server Management
- Faster Development

---

# 📌 Azure Functions

Serverless computing service.

Run code without managing servers.

### Characteristics

- Event Driven
- Automatic Scaling
- Pay Per Execution

### Use Cases

- File Processing
- Notifications
- API Backends

---

# 📌 Azure Container Instances (ACI)

Run containers without managing virtual machines.

### Features

- Fast Deployment
- Lightweight
- Flexible

### Benefits

- Reduced Cost
- Easy Container Hosting

---

# 📌 Azure Kubernetes Service (AKS)

Managed Kubernetes platform for container orchestration.

### Features

- Container Management
- Auto Scaling
- Load Balancing

### Benefits

- Simplified Kubernetes
- High Availability

---

# 📌 Containers vs Virtual Machines

| Feature | Container | Virtual Machine |
|----------|-----------|-----------|
| Startup Time | Seconds | Minutes |
| Size | Small | Large |
| Performance | Fast | Moderate |
| OS Required | Shared OS | Separate OS |
| Resource Usage | Low | High |

---

# 📌 Azure Networking

Azure Networking enables communication between resources.

### Components

- Virtual Network
- Load Balancer
- VPN Gateway
- ExpressRoute
- DNS

---

# 📌 Virtual Network (VNet)

A private network inside Azure.

### Features

- Secure Communication
- Resource Isolation
- Network Segmentation

### Benefits

- Improved Security
- Flexible Configuration

---

# 📌 Subnet

A subnet divides a Virtual Network into smaller networks.

### Advantages

- Better Organization
- Improved Security
- Traffic Control

---

# 📌 Network Security Group (NSG)

Controls inbound and outbound network traffic.

### Functions

- Allow Traffic
- Deny Traffic

### Security Benefits

- Network Protection
- Access Control

---

# 📌 Azure Load Balancer

Distributes traffic among multiple servers.

### Benefits

- High Availability
- Better Performance
- Reduced Downtime

---

# 📌 Azure Application Gateway

Web traffic load balancer.

### Features

- SSL Termination
- URL Routing
- Web Application Firewall

---

# 📌 VPN Gateway

Connects Azure networks with on-premises networks.

### Uses

- Hybrid Cloud
- Secure Communication

---

# 📌 ExpressRoute

Private dedicated connection between organization and Azure.

### Advantages

- Faster Speed
- More Reliable
- Higher Security

### Difference

VPN Gateway → Internet Connection

ExpressRoute → Private Connection

---

# 📌 Azure DNS

Domain Name System service in Azure.

### Purpose

Converts:

```text
Domain Name → IP Address
```

Example:

```text
google.com → 142.x.x.x
```

### Benefits

- Fast Resolution
- High Availability
- Secure Domain Hosting

---

# 📌 Important AZ-900 Revision

Azure Account → Access Azure

Subscription → Billing & Access

Resource Group → Logical Container

Resource → Azure Service

Region → Geographical Area

Availability Zone → High Availability

VM → Virtual Computer

VMSS → Auto Scaling VMs

App Service → Web App Hosting

Azure Functions → Serverless Computing

AKS → Kubernetes Service

VNet → Private Network

NSG → Traffic Filtering

VPN Gateway → Secure Connectivity

ExpressRoute → Private Connection

Load Balancer → Traffic Distribution

Azure DNS → Domain Resolution

---


# ☁️ Microsoft Azure Fundamentals (AZ-900)
# Part 3 - Azure Storage, Security, Identity, Governance & Cost Management

---

# 📌 Azure Storage

Azure Storage is a cloud-based service used to store data securely, durably, and scalably.

### Features

- Highly Available
- Durable
- Secure
- Scalable
- Accessible Anywhere

### Benefits

- Backup and Recovery
- Disaster Recovery
- Big Data Analytics
- Application Data Storage

---

# 📌 Types of Azure Storage

Azure provides multiple storage services:

1. Blob Storage
2. Disk Storage
3. File Storage
4. Queue Storage
5. Table Storage

---

# 📌 Blob Storage

Blob (Binary Large Object) Storage stores unstructured data.

### Examples

- Images
- Videos
- Audio Files
- PDFs
- Documents
- Backups

### Types of Blob Storage

#### Block Blob

Used for:

- Images
- Videos
- Documents

Most commonly used blob type.

---

#### Append Blob

Used when data is continuously added.

Examples:

- Logs
- Monitoring Data

---

#### Page Blob

Used for random read/write operations.

Examples:

- Virtual Machine Disks

---

# 📌 Blob Access Tiers

Azure provides different access tiers to optimize cost.

---

## Hot Tier

Used for frequently accessed data.

### Characteristics

- High Storage Cost
- Low Access Cost

### Example

- Active Project Files

---

## Cool Tier

Used for infrequently accessed data.

### Characteristics

- Lower Storage Cost
- Higher Access Cost

### Example

- Monthly Reports

---

## Archive Tier

Used for rarely accessed data.

### Characteristics

- Lowest Storage Cost
- Highest Retrieval Time

### Example

- Historical Records
- Long-term Backup

---

# 📌 Azure Disk Storage

Provides persistent storage for Virtual Machines.

### Types

#### Standard HDD

- Low Cost
- Basic Performance

---

#### Standard SSD

- Better Performance
- Moderate Cost

---

#### Premium SSD

- High Performance
- Low Latency

---

#### Ultra Disk

- Highest Performance
- Enterprise Workloads

---

# 📌 Azure Files

Managed file sharing service.

### Protocols Supported

- SMB
- NFS

### Benefits

- Shared Access
- Easy Migration
- Cloud-based File Storage

---

# 📌 Azure Queue Storage

Stores messages between application components.

### Benefits

- Asynchronous Communication
- Decoupled Applications
- Reliable Messaging

### Example

```text
Application A
      ↓
 Queue Storage
      ↓
Application B
```

---

# 📌 Azure Table Storage

Stores structured NoSQL data.

### Characteristics

- Schema-less
- Fast Access
- Cost Effective

### Suitable For

- Large Datasets
- Web Applications

---

# 📌 Azure Identity Services

Identity services control authentication and authorization.

---

# 📌 Microsoft Entra ID (Azure Active Directory)

Cloud-based Identity and Access Management Service.

### Functions

- Authentication
- Authorization
- User Management
- Application Access

### Benefits

- Secure Login
- Centralized Identity Management
- Single Sign-On

---

# 📌 Authentication

Verifies user identity.

### Examples

- Username
- Password
- OTP
- Fingerprint

Question:

```text
Who are you?
```

---

# 📌 Authorization

Determines what a user can access.

Question:

```text
What are you allowed to do?
```

---

# 📌 Single Sign-On (SSO)

Allows users to log in once and access multiple applications.

### Benefits

- Better User Experience
- Reduced Password Fatigue
- Improved Productivity

---

# 📌 Multi-Factor Authentication (MFA)

Requires multiple verification methods.

### Examples

Something You Know
- Password

Something You Have
- Mobile Phone

Something You Are
- Fingerprint

### Benefits

- Strong Security
- Reduced Account Compromise

---

# 📌 Conditional Access

Provides access based on conditions.

### Conditions

- User Location
- Device Type
- Risk Level

### Example

Allow login only from company devices.

---

# 📌 Role-Based Access Control (RBAC)

Controls access based on assigned roles.

### Principle

Least Privilege Access

Users get only required permissions.

---

## Common Roles

### Owner

- Full Access
- Manage Resources
- Manage Permissions

---

### Contributor

- Create Resources
- Modify Resources

Cannot manage permissions.

---

### Reader

- View Resources Only

Cannot make changes.

---

# 📌 Azure Security

Security is a major component of Azure.

---

# 📌 Defense in Depth

Multiple layers of security.

### Layers

1. Physical Security
2. Identity Security
3. Perimeter Security
4. Network Security
5. Compute Security
6. Application Security
7. Data Security

---

# 📌 Zero Trust Model

Principle:

```text
Never Trust, Always Verify
```

### Core Principles

- Verify Explicitly
- Use Least Privilege Access
- Assume Breach

---

# 📌 Microsoft Defender for Cloud

Provides security management and threat protection.

### Features

- Security Recommendations
- Threat Detection
- Compliance Monitoring

### Benefits

- Improved Security Posture
- Continuous Monitoring

---

# 📌 Azure Firewall

Managed network security service.

### Functions

- Traffic Filtering
- Threat Protection
- Centralized Security

---

# 📌 DDoS Protection

Protects against Distributed Denial of Service attacks.

### Benefits

- Attack Detection
- Automatic Mitigation
- High Availability

---

# 📌 Azure Governance

Governance ensures compliance and resource management.

---

# 📌 Azure Policy

Enforces organizational rules.

### Examples

- Allow only approved regions
- Restrict VM sizes
- Enforce tagging

### Benefits

- Compliance
- Standardization
- Cost Control

---

# 📌 Resource Locks

Prevent accidental changes.

---

## Delete Lock

Resource cannot be deleted.

---

## Read-Only Lock

Resource cannot be modified or deleted.

---

# 📌 Tags

Metadata assigned to resources.

### Examples

```text
Environment = Production
Department = IT
Project = Website
```

### Benefits

- Resource Organization
- Cost Tracking
- Reporting

---

# 📌 Azure Cost Management

Helps monitor and optimize cloud spending.

### Features

- Cost Analysis
- Budget Creation
- Cost Reports
- Spending Alerts

---

# 📌 Factors Affecting Cost

1. Resource Type
2. Usage Time
3. Storage Size
4. Network Traffic
5. Azure Region

---

# 📌 Pricing Calculator

Used to estimate Azure costs before deployment.

### Benefits

- Cost Planning
- Budget Estimation
- Resource Comparison

---

# 📌 TCO Calculator

TCO = Total Cost of Ownership

Used to compare:

```text
On-Premises Cost
          VS
Azure Cloud Cost
```

### Benefits

- Migration Planning
- Cost Analysis

---

# 📌 Service Level Agreement (SLA)

Microsoft's guarantee regarding service availability.

### Example

99.9% Availability

Means service remains available for most of the time.

### Higher SLA

- More Reliability
- Less Downtime

---

# 📌 Azure Advisor

Provides recommendations for:

- Cost Optimization
- Security
- Performance
- Reliability
- Operational Excellence

---

# 📌 Azure Monitor

Monitoring service for Azure resources.

### Functions

- Collect Metrics
- Generate Alerts
- Performance Monitoring
- Diagnostics

---

# 📌 Log Analytics

Analyzes logs collected from Azure resources.

### Benefits

- Troubleshooting
- Monitoring
- Reporting

---

# 📌 Azure Service Health

Provides information about:

- Service Issues
- Planned Maintenance
- Health Advisories

---

# 📌 Azure Marketplace

Online marketplace for Azure solutions.

### Contains

- Applications
- Services
- Virtual Machines
- Development Tools

---

# 📌 Important AZ-900 Exam Differences

## Authentication vs Authorization

Authentication → Verify Identity

Authorization → Verify Permissions

---

## Hot vs Cool vs Archive Tier

Hot → Frequently Accessed

Cool → Occasionally Accessed

Archive → Rarely Accessed

---

## VPN Gateway vs ExpressRoute

VPN Gateway → Internet-Based Connection

ExpressRoute → Private Dedicated Connection

---

## Azure Policy vs RBAC

Azure Policy → What Resources Can Be Created

RBAC → Who Can Access Resources

---

## Availability Zone vs Availability Set

Availability Zone → Different Physical Locations

Availability Set → Protects VMs Inside Datacenter

---

# 📌 AZ-900 Quick Revision Sheet

Cloud Models
- Public Cloud
- Private Cloud
- Hybrid Cloud

Service Models
- IaaS
- PaaS
- SaaS

Compute
- Virtual Machines
- VM Scale Sets
- App Service
- Functions
- AKS

Networking
- VNet
- Load Balancer
- VPN Gateway
- ExpressRoute
- DNS

Storage
- Blob Storage
- Disk Storage
- File Storage
- Queue Storage
- Table Storage

Identity
- Microsoft Entra ID
- SSO
- MFA
- RBAC

Security
- Zero Trust
- Defense in Depth
- Firewall
- DDoS Protection
- Defender for Cloud

Governance
- Azure Policy
- Resource Locks
- Tags

Monitoring
- Azure Monitor
- Log Analytics
- Service Health

Cost Management
- Pricing Calculator
- TCO Calculator
- SLA
- Azure Advisor

---

# 🎯 AZ-900 Exam Strategy

1. Understand cloud concepts clearly.
2. Memorize IaaS, PaaS, SaaS differences.
3. Learn Azure core services.
4. Revise storage types and access tiers.
5. Focus on Microsoft Entra ID, MFA, RBAC.
6. Understand Governance services.
7. Learn Cost Management tools.
8. Practice AZ-900 mock tests.
9. Revise important comparisons.
10. Read Microsoft Learn documentation.

---

# ✅ AZ-900 Complete Syllabus Covered

✔ Cloud Concepts

✔ Azure Architecture

✔ Azure Compute Services

✔ Azure Networking

✔ Azure Storage

✔ Identity Services

✔ Security Services

✔ Governance & Compliance

✔ Cost Management

✔ Monitoring Tools
# 🚀 Microsoft Azure Fundamentals (AZ-900) Important Questions & Answers

---

# ☁️ Cloud Computing Basics

## Q1. What is Microsoft Azure?

### Answer:
Microsoft Azure is a cloud computing platform provided by Microsoft that offers services such as computing, storage, networking, databases, AI, analytics, and security over the internet.

---

## Q2. What is Cloud Computing?

### Answer:
Cloud Computing is the delivery of computing services such as servers, storage, databases, networking, and software over the internet on a pay-as-you-go basis.

---

## Q3. What are the benefits of Cloud Computing?

### Answer:
- High Availability
- Scalability
- Elasticity
- Reliability
- Security
- Cost Efficiency
- Disaster Recovery
- Global Reach

---

## Q4. What are the Cloud Deployment Models?

### Answer:

### Public Cloud
- Owned by cloud provider
- Accessible over internet
- Low maintenance

**Examples:**
- Microsoft Azure
- AWS
- Google Cloud

### Private Cloud
- Used by one organization
- More control and security

### Hybrid Cloud
- Combination of Public and Private Cloud
- Greater flexibility

---

## Q5. What is Scalability?

### Answer:
Scalability is the ability to increase or decrease resources according to workload requirements.

### Types:
#### Vertical Scaling
- Increase CPU
- Increase RAM
- Increase Storage

#### Horizontal Scaling
- Add more servers

---

## Q6. What is Elasticity?

### Answer:
Elasticity is the automatic addition or removal of resources based on demand.

---

## Q7. What is High Availability?

### Answer:
High Availability ensures services remain available even during failures.

---

## Q8. What is Fault Tolerance?

### Answer:
Fault Tolerance is the ability of a system to continue operating even when one component fails.

---

# ☁️ Service Models

## Q9. What is IaaS?

### Answer:
Infrastructure as a Service provides virtualized infrastructure resources.

### Examples:
- Azure Virtual Machines
- Azure Virtual Network

---

## Q10. What is PaaS?

### Answer:
Platform as a Service provides a platform to develop, deploy, and manage applications.

### Examples:
- Azure App Service
- Azure SQL Database

---

## Q11. What is SaaS?

### Answer:
Software as a Service provides ready-to-use software over the internet.

### Examples:
- Microsoft 365
- Outlook
- Microsoft Teams

---

## Q12. Difference Between IaaS, PaaS and SaaS

| Feature | IaaS | PaaS | SaaS |
|----------|----------|----------|----------|
| Infrastructure | Azure | Azure | Azure |
| Operating System | User | Azure | Azure |
| Runtime | User | Azure | Azure |
| Application | User | User | Azure |
| Data | User | User | Azure |

---

# ☁️ Azure Architecture

## Q13. What is an Azure Region?

### Answer:
An Azure Region is a geographical area containing one or more Azure data centers.

### Examples:
- Central India
- South India
- East US
- West Europe

---

## Q14. What is a Region Pair?

### Answer:
A Region Pair consists of two Azure regions linked together for disaster recovery and business continuity.

---

## Q15. What is an Availability Zone?

### Answer:
Availability Zones are physically separate locations within an Azure region.

### Features:
- Independent Power
- Independent Cooling
- Independent Networking

---

## Q16. What is an Availability Set?

### Answer:
Availability Sets protect Virtual Machines from planned maintenance and hardware failures.

---

## Q17. What is an Azure Resource?

### Answer:
Any service created in Azure is called a Resource.

### Examples:
- Virtual Machine
- Storage Account
- Database

---

## Q18. What is a Resource Group?

### Answer:
A Resource Group is a logical container used to organize Azure resources.

---

## Q19. What is an Azure Subscription?

### Answer:
A Subscription provides access to Azure services and manages billing.

---

## Q20. What is a Management Group?

### Answer:
Management Groups help manage multiple Azure subscriptions.

---

# ☁️ Compute Services

## Q21. What is Azure Virtual Machine (VM)?

### Answer:
An Azure Virtual Machine is a software-based computer running in Azure.

---

## Q22. What is Virtual Machine Scale Set (VMSS)?

### Answer:
VMSS automatically manages and scales multiple identical virtual machines.

---

## Q23. What is Azure App Service?

### Answer:
Azure App Service is a Platform as a Service (PaaS) used for hosting web applications.

---

## Q24. What is Azure Functions?

### Answer:
Azure Functions is a serverless computing service that runs code without managing servers.

---

## Q25. What is Azure Kubernetes Service (AKS)?

### Answer:
AKS is a managed Kubernetes service for container orchestration.

---

## Q26. What are Containers?

### Answer:
Containers are lightweight packages containing application code and dependencies.

### Example:
- Docker Containers

---

## Q27. Difference Between VM and Container

| Feature | Virtual Machine | Container |
|-----------|-----------|-----------|
| Operating System | Separate OS | Shared OS |
| Startup Time | Slow | Fast |
| Resource Usage | High | Low |
| Size | Large | Small |

---

# ☁️ Networking

## Q28. What is Virtual Network (VNet)?

### Answer:
A Virtual Network is a private network in Azure that enables secure communication between resources.

---

## Q29. What is a Subnet?

### Answer:
A Subnet is a smaller network created within a Virtual Network.

---

## Q30. What is Azure Load Balancer?

### Answer:
Azure Load Balancer distributes incoming traffic across multiple servers.

---

## Q31. What is VPN Gateway?

### Answer:
VPN Gateway securely connects on-premises networks to Azure through the internet.

---

## Q32. What is ExpressRoute?

### Answer:
ExpressRoute provides a private dedicated connection between Azure and an organization.

---

## Q33. Difference Between VPN Gateway and ExpressRoute

| VPN Gateway | ExpressRoute |
|-------------|-------------|
| Uses Internet | Private Connection |
| Lower Cost | Higher Cost |
| Moderate Speed | High Speed |

---

## Q34. What is Azure DNS?

### Answer:
Azure DNS converts domain names into IP addresses.

---

# ☁️ Storage Services

## Q35. What is Azure Storage?

### Answer:
Azure Storage is a cloud storage solution used to store and manage data.

---

## Q36. What is Blob Storage?

### Answer:
Blob Storage stores unstructured data.

### Examples:
- Images
- Videos
- PDFs
- Documents

---

## Q37. What are Blob Access Tiers?

### Answer:

### Hot Tier
- Frequently Accessed Data

### Cool Tier
- Less Frequently Accessed Data

### Archive Tier
- Rarely Accessed Data

---

## Q38. What is Azure Files?

### Answer:
Azure Files provides managed cloud file shares.

---

## Q39. What is Queue Storage?

### Answer:
Queue Storage stores messages between application components.

---

## Q40. What is Table Storage?

### Answer:
Table Storage is a NoSQL data storage service.

---

# ☁️ Identity & Security

## Q41. What is Microsoft Entra ID?

### Answer:
Microsoft Entra ID (formerly Azure Active Directory) is a cloud-based Identity and Access Management service.

---

## Q42. What is Authentication?

### Answer:
Authentication verifies the identity of a user.

**Question Answered:**
Who are you?

---

## Q43. What is Authorization?

### Answer:
Authorization determines what actions a user can perform.

**Question Answered:**
What are you allowed to do?

---

## Q44. Authentication vs Authorization

| Authentication | Authorization |
|---------------|---------------|
| Verify Identity | Verify Permissions |
| Login Process | Access Control |

---

## Q45. What is Single Sign-On (SSO)?

### Answer:
SSO allows users to log in once and access multiple applications.

---

## Q46. What is Multi-Factor Authentication (MFA)?

### Answer:
MFA requires multiple methods of verification before granting access.

---

## Q47. What is RBAC?

### Answer:
Role-Based Access Control manages permissions based on assigned roles.

---

## Q48. Common RBAC Roles

### Owner
- Full Access

### Contributor
- Manage Resources

### Reader
- View Only

---

## Q49. What is Zero Trust?

### Answer:
Zero Trust is a security model based on:

> Never Trust, Always Verify

---

## Q50. What is Defense in Depth?

### Answer:
Defense in Depth uses multiple layers of security.

### Layers:
1. Physical Security
2. Identity Security
3. Network Security
4. Application Security
5. Data Security

---

# ☁️ Security Services

## Q51. What is Microsoft Defender for Cloud?

### Answer:
Provides security monitoring, threat detection, and compliance recommendations.

---

## Q52. What is Azure Firewall?

### Answer:
Azure Firewall is a managed network security service used to filter traffic.

---

## Q53. What is Azure DDoS Protection?

### Answer:
Protects applications from Distributed Denial of Service (DDoS) attacks.

---

# ☁️ Governance & Compliance

## Q54. What is Azure Policy?

### Answer:
Azure Policy helps enforce organizational standards and compliance requirements.

---

## Q55. What are Resource Locks?

### Answer:
Resource Locks prevent accidental modification or deletion.

### Types:
- Delete Lock
- Read-Only Lock

---

## Q56. What are Tags?

### Answer:
Tags are metadata labels used to organize resources.

### Example:

```text
Department = IT
Environment = Production
Project = Website
```

---

# ☁️ Monitoring Services

## Q57. What is Azure Monitor?

### Answer:
Azure Monitor collects and analyzes performance data from Azure resources.

---

## Q58. What is Log Analytics?

### Answer:
Log Analytics is used to analyze and query logs collected from Azure resources.

---

## Q59. What is Azure Service Health?

### Answer:
Azure Service Health provides information about outages, maintenance, and service advisories.

---

# ☁️ Cost Management

## Q60. What is Pay-As-You-Go?

### Answer:
A pricing model where users pay only for the resources they consume.

---

## Q61. What is CapEx?

### Answer:
Capital Expenditure refers to upfront investments in hardware and infrastructure.

---

## Q62. What is OpEx?

### Answer:
Operational Expenditure refers to ongoing costs such as cloud subscriptions.

---

## Q63. What is Azure Pricing Calculator?

### Answer:
A tool used to estimate Azure costs before deployment.

---

## Q64. What is TCO Calculator?

### Answer:
TCO (Total Cost of Ownership) Calculator compares on-premises costs with Azure cloud costs.

---

## Q65. What is SLA?

### Answer:
Service Level Agreement is Microsoft's guarantee regarding service availability.

### Example:
99.9% Uptime

---

## Q66. What is Azure Advisor?

### Answer:
Azure Advisor provides recommendations for:
- Cost Optimization
- Security
- Reliability
- Performance

---

# 🎯 AZ-900 Most Important Revision Questions

1. What is Cloud Computing?
2. Benefits of Cloud Computing?
3. Public vs Private vs Hybrid Cloud?
4. IaaS vs PaaS vs SaaS?
5. Region vs Availability Zone?
6. Availability Zone vs Availability Set?
7. VM vs Container?
8. VPN Gateway vs ExpressRoute?
9. Authentication vs Authorization?
10. Azure Policy vs RBAC?
11. Hot vs Cool vs Archive Tier?
12. Azure Storage Types?
13. Microsoft Entra ID Features?
14. Azure Security Services?
15. Azure Governance Services?
16. Azure Cost Management Tools?
17. Azure Monitor vs Log Analytics?
18. What is SLA?
19. What is Azure Advisor?
20. What is Azure App Service?

---
