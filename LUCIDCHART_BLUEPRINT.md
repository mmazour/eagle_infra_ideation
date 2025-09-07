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

**Color Scheme for Responsibilities:**
- 🟢 **Platform-provided**: `#4CAF50` (Green)
- 🟡 **Shared responsibility**: `#FF9800` (Orange) 
- 🔴 **You implement**: `#2196F3` (Blue)
- ⚫ **Container boundaries**: `#757575` (Gray)

### **Step 2: Create Container Hierarchy (Background to Foreground)**

#### **Level 1: Outermost Container**
- **Shape**: Large rounded rectangle
- **Label**: "Edge Security Layer"
- **Position**: Spans entire left side
- **Style**: Dotted border, light gray fill

#### **Level 2: VPC Container (Inside Edge)**
- **Shape**: Large rounded rectangle  
- **Label**: "Virtual Private Cloud (Multi-AZ)"
- **Position**: Inside Edge container, spans 70% of canvas
- **Style**: Solid border, very light blue fill

#### **Level 3: Subnet Containers (Inside VPC)**
Create three containers side-by-side:

**A. Public Subnets (Left)**
- **Label**: "Public Subnets (Multi-AZ)"
- **Style**: Light green fill
- **Contains**: Load balancers, NAT gateways

**B. Private App Subnets (Center)**
- **Label**: "Private App Subnets (Multi-AZ)" 
- **Style**: Light orange fill
- **Contains**: API Gateway, App servers, Cache, Queues

**C. Private Data Subnets (Right)**
- **Label**: "Private Data Subnets (Multi-AZ)"
- **Style**: Light red fill
- **Contains**: Databases, Object storage, Backups

### **Step 3: Add Individual Services**

#### **Edge Security Layer (Far Left)**
```
[Mobile/Web Clients] (External - gray)
         ↓
[Global CDN] (🟢 Platform - green)
         ↓ 
[Web App Firewall] (🟡 Shared - orange)
         ↓
[Edge Auth Gateway] (🔴 You implement - blue)
```

#### **Public Subnets**
```
[Application Load Balancer] (🟢 Platform - green)
[NAT Gateways Multi-AZ] (🟢 Platform - green)
```

#### **Private App Subnets (Main Application Layer)**
```
[API Gateway with Auth] (🟡 Shared - orange)
         ↓
[Auto Scaling App Servers] (🟢 Platform - green)
         ↓
[Distributed Cache] (🟢 Platform - green)
[Message Queue with DLQ] (🔴 You implement - blue)  
[Job Scheduler] (🟢 Platform - green)
```

#### **Private Data Subnets**
```
[Primary DB Multi-AZ] (🟢 Platform - green)
[Read Replica Cross-Region] (🟢 Platform - green)
[Object Storage with Lifecycle] (🟡 Shared - orange)
[Automated Backup] (🟢 Platform - green)
[Search Engine Cluster] (🔴 You implement - blue)
```

### **Step 4: Add Shared Services (Bottom Center)**
Create a separate container:
```
[Central Identity Provider] (🔴 You implement - blue)
[Secrets Management] (🟢 Platform - green)
[Key Management Service] (🔴 You implement - blue)
[Centralized Monitoring] (🟢 Platform - green)
[Centralized Logging] (🟢 Platform - green)
[Role-Based Access Control] (🔴 You implement - blue)
```

### **Step 5: Add DevOps Pipeline (Bottom)**
Create a horizontal flow:
```
[CI/CD Pipeline] → [Infrastructure as Code] → [Automated Testing] → [Blue-Green Deploy] → [Preview Environments]
```
**Colors**: All 🟢 Platform (green) except Testing (🔴 You implement - blue)

### **Step 6: Add External Integration (Right Side)**
```
[Egress Gateway] (🟡 Shared - orange)
         ↓
[Banking-as-a-Service] (External - gray)
[Tax-Reporting-as-a-Service] (External - gray)
```

### **Step 7: Add Connection Lines**

#### **Primary User Flow (Thick arrows)**
```
Clients → CDN → WAF → Edge Auth → Load Balancer → API Gateway → App Servers → Database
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
All major services → Logging Service
```

### **Step 8: Add Legend & Annotations**

**Legend (Top-right corner):**
```
🟢 Platform-Provided (Platform.sh handles)
🟡 Shared Responsibility (Platform.sh + You)  
🔴 You Implement (Your code/config)
⚫ External Services/Users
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