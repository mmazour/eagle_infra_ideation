# Eagle Bank Architecture - Startup MVP LucidChart Blueprint

*Based on simplified startup architecture specification in `architecture-startup-mvp.mmd`*

## 🎯 **Executive Summary**
This blueprint creates a **lean, startup-focused architecture diagram** showing Eagle Bank's MVP FinTech platform. Emphasizes **speed to market**, **cost efficiency**, and **managed services** over enterprise complexity.

---

## 🏗️ **Layout Strategy: Simplified Left-to-Right Flow**

### **Visual Narrative for Investors:**
```
[Users] → [Edge Security] → [Load Balancing] → [Application Layer]
                              ↓                        ↓
                         [GitHub CI/CD]        [Managed Services APIs]
                              ↑                        ↓
                         [External Partners]   [Basic Monitoring]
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

### **Step 2: Create Simplified Container Hierarchy**

#### **Level 1: Edge Security Container**
- **Shape**: Rounded rectangle
- **Label**: "Edge Security Layer"
- **Position**: Center-left of canvas (users will be to the left of this)
- **Style**: Apply **Highlight** style (container boundaries)

#### **Level 2: VPC Container (Inside Edge)**
- **Shape**: Large rounded rectangle  
- **Label**: "Virtual Private Cloud"
- **Position**: Inside Edge container, spans 60% of canvas
- **Style**: Apply **Highlight** style (container boundaries)

#### **Level 3: Subnet Containers (Inside VPC)**
Create three containers side-by-side:

**A. Public Subnets (Left)**
- **Label**: "Public Subnets"
- **Style**: Apply **Highlight** style (container boundaries)
- **Contains**: Load balancer, NAT gateway

**B. Private App Subnets (Center)**
- **Label**: "Private App Subnets" 
- **Style**: Apply **Highlight** style (container boundaries)
- **Contains**: API Gateway, App servers, Cache, Queue, Webhook Gateway

**C. Shared Services (Right)**
- **Label**: "Shared Services"
- **Style**: Apply **Highlight** style (container boundaries)
- **Contains**: Identity, Secrets, Basic Monitoring

### **Step 3: Add Individual Services**

#### **External Users (Far Left - Outside All Containers)**
```
[Mobile/Web Users] → AWS "Users" icon → Apply **Success** style (external users)
```

#### **Edge Security Layer (Inside Container)**
```
[CDN with DDoS Protection] → AWS "CloudFront" icon → Apply **Primary** style (Platform-provided)
         ↓ 
[Web Application Firewall] → AWS "WAF" icon → Apply **Secondary** style (Shared)
         ↓
[Edge Authentication] → AWS "API Gateway" icon → Apply **Accent** style (You implement)
```

#### **Public Subnets**
```
[Application Load Balancer] → AWS "Application Load Balancer" icon → Apply **Primary** style (Platform-provided)
[NAT Gateway] → AWS "NAT Gateway" icon → Apply **Primary** style (Platform-provided)
```

#### **Private App Subnets**
```
[API Gateway] → AWS "API Gateway" icon → Apply **Secondary** style (Shared)
[Webhook Gateway] → AWS "API Gateway" icon → Apply **Accent** style (You implement)
[Auto Scaling App Servers] → AWS "Auto Scaling" icon → Apply **Primary** style (Platform-provided)
[Redis Cache] → AWS "ElastiCache" icon → Apply **Primary** style (Platform-provided)
[Message Queue] → AWS "SQS" icon → Apply **Accent** style (You implement)
```

#### **Shared Services**
```
[Identity Provider] → AWS "Cognito" icon → Apply **Accent** style (You implement)
[Secrets Management] → AWS "Secrets Manager" icon → Apply **Primary** style (Platform-provided)
[Basic Monitoring] → AWS "CloudWatch" icon → Apply **Primary** style (Platform-provided)
```

### **Step 4: Add External Managed Services (Right Side)**
```
[Managed Database Aurora] → AWS "RDS" icon → Apply **Primary** style (Platform-provided)
[S3 Object Storage] → AWS "S3" icon → Apply **Primary** style (Platform-provided)
[GitHub Actions CI/CD] → AWS "CodePipeline" icon → Apply **Error** style (External services)
```

### **Step 5: Add External Partners (Far Right - Outside All Containers)**
```
[Banking-as-a-Service] → AWS "Partner Network" icon → Apply **Error** style (External services)
[Tax-Reporting-as-a-Service] → AWS "Partner Network" icon → Apply **Error** style (External services)
```

### **Step 6: Add Connection Lines**

#### **Primary User Flow (Thick arrows)**
```
[External] Users → [Edge] CDN → WAF → Edge Auth → [VPC] Load Balancer → API Gateway → App Servers
```

#### **Data Access Flow (Medium arrows)**
```
App Servers → Managed Database (API call)
App Servers → Redis Cache
App Servers → S3 Storage (API call)
App Servers → Message Queue
```

#### **Authentication Flow (Dotted lines)**
```
Edge Auth ↔ Identity Provider
API Gateway ↔ Identity Provider  
App Servers ↔ Secrets Management
```

#### **External Partner Integration (Orange arrows)**
```
App Servers → NAT Gateway → External Partners (BaaS/TRaaS)
External Partners → WAF → Webhook Gateway → App Servers
```

#### **CI/CD Flow (Blue arrows)**
```
GitHub Actions → App Servers (deployment)
```

#### **Monitoring Flow (Green lines)**
```
App Servers → Basic Monitoring
API Gateway → Basic Monitoring
Database → Basic Monitoring (managed service metrics)
```

### **Step 7: Add Simplified Legend**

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
- **API Calls**: Label connections to external managed services as "API"
- **Managed**: Add "(Managed)" labels to external database and storage
- **GitHub**: Label CI/CD connection as "Git Push → Deploy"

---

## 🎨 **Startup Presentation Tips**

### **For Investor Presentations:**

1. **Emphasize speed** - "MVP in weeks, not months"
2. **Highlight cost efficiency** - Platform.sh + managed services = low burn rate
3. **Show scalability path** - Can add enterprise features as you grow
4. **Focus on core value** - Less infrastructure, more feature development
5. **Risk mitigation** - Proven managed services reduce technical risk

### **Key Investment Messaging:**
- **"Lean but professional"** - Startup agility with enterprise-grade foundation
- **"Managed service strategy"** - Focus engineering on differentiation, not infrastructure
- **"GitHub-native workflow"** - Familiar developer experience, fast onboarding
- **"Platform.sh partnership"** - Proven FinTech hosting with compliance built-in

---

## 📊 **Startup Architecture Story**

**Slide 1 Narrative:**
*"Eagle Bank's MVP architecture leverages managed services and Platform.sh to achieve enterprise-grade security and compliance while maintaining startup speed and cost efficiency. Our engineering team focuses on FinTech features, not infrastructure management."*

**Key Startup Advantages:**
- **Fast MVP delivery**: 6-8 weeks instead of 6 months
- **Low operational overhead**: Managed services handle scaling and maintenance  
- **Proven reliability**: AWS/Platform.sh SLAs without in-house DevOps team
- **Cost predictability**: Pay-as-you-scale pricing models
- **Easy talent acquisition**: Standard GitHub + AWS toolchain

**Scalability Path:**
- **Phase 1 (MVP)**: Current simplified architecture
- **Phase 2 (Growth)**: Add search, advanced monitoring, multi-region
- **Phase 3 (Scale)**: Custom infrastructure, dedicated security team

---

This blueprint creates a **realistic, buildable startup architecture** that you can actually implement quickly while still looking professional to investors and maintaining a clear path to enterprise-scale architecture as you grow.