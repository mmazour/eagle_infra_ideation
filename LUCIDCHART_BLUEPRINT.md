# Eagle Bank Architecture - LucidChart Blueprint

*Based on AWS Well-Architected architectural specification in `architecture-wellarchitected.mmd`*

## 🎯 **Executive Summary**
This blueprint guides you in creating an investor-ready architecture diagram showing Eagle Bank's FinTech platform following AWS Well-Architected principles, with clear delineation of Platform.sh responsibilities vs. your implementation.

---

## 🏗️ **Layout Strategy: Left-to-Right Flow**

### **Visual Narrative for Investors:**
```
[Users] → [Edge Security] → [Load Balancing] → [Application Layer] → [Data Layer]
                              ↓
                         [External Partners]
                              ↑
                         [DevOps Pipeline]
```

---

## 📋 **Step-by-Step Build Guide**

### **Step 1: Set Up Canvas & Styling**

**Canvas Settings:**
- Size: Landscape (16:9 ratio for presentations)
- Background: White
- Grid: Enabled for alignment

**Shape Library Setup:**
1. Click **"More Shapes"** in the left panel
2. Search for **"AWS Architecture"**  
3. Enable the AWS library for professional, industry-standard iconography
4. Use AWS shapes regardless of actual platform (universally recognized)

**LucidChart Style Configuration:**

Set up these styles first for consistent application:

**Primary** (Platform-provided):
- Border color: `#4CAF50` (green)
- Fill color: `#E8F5E8` (very light green) 
- Border style: Solid, 2px width
- Text color: `#253D6E` (company blue)

**Secondary** (Shared responsibility):
- Border color: `#FF9800` (orange)
- Fill color: `#FFF3E0` (very light orange)
- Border style: Solid, 2px width  
- Text color: `#253D6E` (company blue)

**Accent** (You implement):
- Border color: `#2196F3` (blue)
- Fill color: `#E3F2FD` (very light blue)
- Border style: Solid, 2px width
- Text color: `#253D6E` (company blue)

**Highlight** (Container boundaries):
- Border color: `#757575` (gray)
- Fill color: `#FAFAFA` (very light gray)
- Border style: Dashed, 3px width
- Text color: `#424242` (dark gray)

**Success** (External users - clients):
- Border color: `#607D8B` (blue-gray)
- Fill color: `#ECEFF1` (very light blue-gray)
- Border style: Solid, 2px width
- Text color: `#253D6E` (company blue)

**Error** (External services - BaaS/TRaaS):
- Border color: `#9E9E9E` (medium gray)
- Fill color: `#F5F5F5` (light gray)
- Border style: Dotted, 2px width
- Text color: `#253D6E` (company blue)

**Default** (Connection labels/annotations):
- Border color: None
- Fill color: `#FFFFFF` (white)
- Border style: None
- Text color: `#253D6E` (company blue)

### **Step 2: Create Container Hierarchy (Background to Foreground)**

#### **Level 1: Outermost Container**
- **Shape**: Large rounded rectangle
- **Label**: "Edge Security Layer"
- **Position**: Center-left of canvas (users will be to the left of this)
- **Style**: Apply **Highlight** style (container boundaries)

#### **Level 2: VPC Container (Inside Edge)**
- **Shape**: Large rounded rectangle  
- **Label**: "Virtual Private Cloud (Multi-AZ)"
- **Position**: Inside Edge container, spans 70% of canvas
- **Style**: Apply **Highlight** style (container boundaries)

#### **Level 3: Subnet Containers (Inside VPC)**
Create four containers inside the VPC:

**A. Public Subnets (Left)**
- **Label**: "Public Subnets (Multi-AZ)"
- **Style**: Apply **Highlight** style (container boundaries)
- **Contains**: Load balancers, NAT gateways

**B. Private App Subnets (Center)**
- **Label**: "Private App Subnets (Multi-AZ)" 
- **Style**: Apply **Highlight** style (container boundaries)
- **Contains**: API Gateway, App servers, Cache, Queues

**C. Private Data Subnets (Right)**
- **Label**: "Private Data Subnets (Multi-AZ)"
- **Style**: Apply **Highlight** style (container boundaries)
- **Contains**: Databases, Object storage, Backups

**D. Shared Services Layer (Bottom)**
- **Label**: "Shared Services Layer"
- **Style**: Apply **Highlight** style (container boundaries)
- **Contains**: Identity, Secrets, KMS, Monitoring, Logging, RBAC

### **Step 3: Add Individual Services**

#### **External Users (Far Left - Outside All Containers)**
```
[Mobile/Web Clients] → AWS "Users" icon → Apply **Success** style (external users)
```

#### **Edge Security Layer (Inside Container)**
```
[Global CDN] → AWS "CloudFront" icon → Apply **Primary** style (Platform-provided)
         ↓ 
[Web App Firewall] → AWS "WAF" icon → Apply **Secondary** style (Shared)
         ↓
[Edge Auth Gateway] → AWS "API Gateway" icon → Apply **Accent** style (You implement)
```

#### **Public Subnets**
```
[Application Load Balancer] → AWS "Application Load Balancer" icon → Apply **Primary** style (Platform-provided)
[NAT Gateways Multi-AZ] → AWS "NAT Gateway" icon → Apply **Primary** style (Platform-provided)
```

#### **Private App Subnets (Main Application Layer)**
```
[API Gateway with Auth] → AWS "API Gateway" icon → Apply **Secondary** style (Shared)
[Webhook Gateway] → AWS "API Gateway" icon → Apply **Accent** style (You implement)
         ↓
[Auto Scaling App Servers] → AWS "Auto Scaling" icon → Apply **Primary** style (Platform-provided)
         ↓
[Distributed Cache] → AWS "ElastiCache" icon → Apply **Primary** style (Platform-provided)
[Message Queue with DLQ] → AWS "SQS" icon → Apply **Accent** style (You implement)
[Job Scheduler] → AWS "EventBridge" icon → Apply **Primary** style (Platform-provided)
```

#### **Private Data Subnets**
```
[Primary DB Multi-AZ] → AWS "RDS" icon → Apply **Primary** style (Platform-provided)
[Read Replica Cross-Region] → AWS "RDS" icon → Apply **Primary** style (Platform-provided)
[Object Storage with Lifecycle] → AWS "S3" icon → Apply **Secondary** style (Shared)
[Automated Backup] → AWS "Backup" icon → Apply **Primary** style (Platform-provided)
[Search Engine Cluster] → AWS "OpenSearch" icon → Apply **Accent** style (You implement)
```

### **Step 4: Add Shared Services (Inside VPC Container)**
Create a container **inside the VPC container** with **Highlight** style (container boundaries):
```
[Central Identity Provider] → AWS "Cognito" icon → Apply **Accent** style (You implement)
[Secrets Management] → AWS "Secrets Manager" icon → Apply **Primary** style (Platform-provided)
[Key Management Service] → AWS "KMS" icon → Apply **Accent** style (You implement)
[Centralized Monitoring] → AWS "CloudWatch" icon → Apply **Primary** style (Platform-provided)
[Centralized Logging] → AWS "CloudTrail" icon → Apply **Primary** style (Platform-provided)
[Role-Based Access Control] → AWS "IAM" icon → Apply **Accent** style (You implement)
```

### **Step 5: Add DevOps Pipeline (Inside Edge Security, Outside VPC)**
Create a horizontal flow container **inside the Edge Security Layer but outside the VPC container** with **Highlight** style (container boundaries):
```
[CI/CD Pipeline] → AWS "CodePipeline" icon → Apply **Primary** style (Platform-provided)
[Infrastructure as Code] → AWS "CloudFormation" icon → Apply **Primary** style (Platform-provided)
[Automated Testing] → AWS "CodeBuild" icon → Apply **Accent** style (You implement)
[Blue-Green Deploy] → AWS "CodeDeploy" icon → Apply **Primary** style (Platform-provided)
[Preview Environments] → AWS "EC2" icon → Apply **Primary** style (Platform-provided)
```

### **Step 6: Add External Integration**

#### **Inside Private App Subnets (Your Infrastructure)**
```
[Egress Gateway] → AWS "NAT Gateway" icon → Apply **Secondary** style (Shared)
```

#### **Completely Outside Edge Security Layer (Partner Infrastructure)**
```
[Banking-as-a-Service] → AWS "Partner Network" icon → Apply **Error** style (External services)
[Tax-Reporting-as-a-Service] → AWS "Partner Network" icon → Apply **Error** style (External services)
```

### **Step 7: Add Connection Lines**

#### **Primary User Flow (Thick arrows)**
```
[External] Clients → [Edge Security] CDN → WAF → Edge Auth → [VPC] Load Balancer → API Gateway → App Servers → Database
```

#### **Webhook Ingress Flow (Medium arrows)**
```
External Partners → WAF → Webhook Gateway → App Servers → Database
```

#### **Bidirectional Partner Integration (Orange arrows)**
```
App Servers ←→ NAT Gateway ←→ External Partners (BaaS/TRaaS)
External Partners → Webhook Gateway (for callbacks/notifications)
```

#### **Authentication Flow (Dotted lines)**
```
Edge Auth ←→ Identity Provider
API Gateway ←→ Identity Provider  
App Servers ←→ RBAC
```

#### **Security Flow (Red lines)**
```
App Servers ←→ Secrets Management
Identity Provider ←→ Secrets Management
Secrets Management ←→ KMS
```

#### **External Integration (Orange lines)**
```
App Servers → Egress Gateway → External Partners
```

#### **Data Replication (Blue lines)**
```
Primary DB → Read Replica
Primary DB → Backup Service
Object Storage → Backup Service
```

#### **Monitoring (Green lines)**
```
All major services → Monitoring Service
API Gateway → Monitoring Service
Webhook Gateway → Monitoring Service  
App Servers → Monitoring Service
Database → Monitoring Service
All major services → Logging Service
```

### **Step 8: Add Legend & Annotations**

**Legend (Top-right corner):**
Create small sample boxes with each style applied:
```
[Platform-Provided] → Apply **Primary** style
[Shared Responsibility] → Apply **Secondary** style  
[You Implement] → Apply **Accent** style
[External Users] → Apply **Success** style
[External Services] → Apply **Error** style
[Container Boundaries] → Apply **Highlight** style
```

**Key Annotations:**
- **Multi-AZ**: Add "(Multi-AZ)" labels to critical components
- **Auto-scaling**: Add expansion arrows to scalable services
- **Encryption**: Add lock icons to secure connections
- **Backup**: Add curved arrows for data replication

---

## 🎨 **Professional Presentation Tips**

### **For Investor Presentations:**

1. **Simplify on first slide** - Show only primary user flow
2. **Layer complexity** - Add detailed services on subsequent slides  
3. **Highlight differentiators** - Call out unique "You Implement" components
4. **Show cost efficiency** - Emphasize Platform.sh green components
5. **Security story** - Make the multiple security layers obvious

### **Visual Hierarchy:**
- **Largest**: Container boundaries (subnets, VPC)
- **Medium**: Core services (App servers, Database)
- **Smaller**: Supporting services (Monitoring, Backup)
- **Smallest**: Connectors and utilities

### **Connection Styling:**
- **Primary flow**: Thick arrows (3-4px)
- **Secondary flows**: Medium arrows (2px)
- **Management/monitoring**: Thin lines (1px)
- **Use colors** to group connection types

---

## 📊 **Architectural Story for Investors**

**Slide 1 Narrative:**
*"Eagle Bank's architecture follows AWS Well-Architected principles with Platform.sh providing the heavy-lifting infrastructure (green), allowing our team to focus on unique FinTech features (blue) while sharing responsibility for integration points (orange)."*

**Key Investment Points:**
- **Scalability**: Auto-scaling, Multi-AZ deployment
- **Security**: Multiple security layers, proper secret management
- **Reliability**: Automated backups, read replicas, dead letter queues
- **Efficiency**: Platform.sh handles infrastructure, team focuses on business logic
- **Compliance**: Well-Architected framework ensures FinTech best practices

---

This blueprint creates a **professional, investor-ready architecture diagram** that tells the complete story of your Well-Architected FinTech platform while clearly showing the value of your Platform.sh partnership.