# Eagle Bank Architecture Elements Reference

*Comprehensive guide to all containers and services in the AWS Well-Architected compliant FinTech architecture*

## **Responsibility Legend**
- 🟢 **Platform.sh Provides** - Fully managed by Platform.sh
- 🟠 **Shared Responsibility** - Joint implementation and management
- 🔵 **Your Implementation** - You design, build, and maintain

---

## 🏗️ **Container Hierarchy & Traffic Flow**

### **🔵 External Users Container**
**Purpose**: Represents end users accessing the system from outside all security boundaries  
**Traffic Allowed**:
- **Outbound**: HTTPS requests to Edge Security Layer
- **Inbound**: HTTPS responses from Edge Security Layer
- **Blocked**: Direct access to any internal services

#### Services:
- **[Mobile/Web Clients] 🔵** → AWS "Users" icon
  - **Purpose**: Mobile apps and web browsers used by Eagle Bank customers
  - **Services Provided**: User interface for account management, transactions, reporting

---

### **🟠 Edge Security Layer Container**
**Purpose**: First line of defense providing global content delivery, DDoS protection, and initial authentication  
**Traffic Allowed**:
- **Inbound**: HTTPS from External Users, Partner webhook callbacks
- **Outbound**: Authenticated requests to VPC, DevOps deployment commands
- **Internal**: Communication between edge security services
- **Blocked**: Direct external access to VPC services

#### Services:
- **[Global CDN] 🟢** → AWS "CloudFront" icon
  - **Purpose**: Global content delivery network with DDoS protection
  - **Services Provided**: Static asset caching, geographic distribution, basic DDoS mitigation

- **[Web Application Firewall] 🟠** → AWS "WAF" icon
  - **Purpose**: Application-level firewall filtering malicious requests
  - **Services Provided**: SQL injection protection, XSS filtering, rate limiting, custom rules

- **[Edge Authentication Gateway] 🔵** → AWS "API Gateway" icon
  - **Purpose**: Initial authentication and request routing before VPC entry
  - **Services Provided**: JWT validation, user session management, request routing

#### Sub-Container: **🔵 DevOps Pipeline Container**
**Purpose**: CI/CD and infrastructure management operating from secure control plane  
**Traffic Allowed**:
- **Inbound**: Git webhooks, developer authentication
- **Outbound**: Deployment commands to VPC, infrastructure provisioning
- **Internal**: Pipeline stage communication
- **Blocked**: Direct production data access

##### DevOps Services:
- **[CI/CD Pipeline] 🟢** → AWS "CodePipeline" icon
  - **Purpose**: Automated build, test, and deployment orchestration
  - **Services Provided**: Source control integration, automated testing, deployment coordination

- **[Infrastructure as Code] 🟢** → AWS "CloudFormation" icon
  - **Purpose**: Version-controlled infrastructure provisioning and updates
  - **Services Provided**: Resource provisioning, configuration management, environment consistency

- **[Automated Testing] 🔵** → AWS "CodeBuild" icon
  - **Purpose**: Comprehensive test suite execution in isolated environments
  - **Services Provided**: Unit tests, integration tests, security scanning, performance testing

- **[Blue-Green Deployment] 🟢** → AWS "CodeDeploy" icon
  - **Purpose**: Zero-downtime deployment with instant rollback capability
  - **Services Provided**: Traffic shifting, health checks, automated rollback

- **[Preview Environments] 🟢** → AWS "EC2" icon
  - **Purpose**: Isolated environments for testing features before production
  - **Services Provided**: Feature branch deployment, stakeholder review, integration testing

---

### **🟢 Virtual Private Cloud (Multi-AZ) Container**
**Purpose**: Isolated network environment containing all production infrastructure across multiple availability zones  
**Traffic Allowed**:
- **Inbound**: Authenticated requests from Edge Security Layer
- **Outbound**: Partner API calls via Egress Gateway, monitoring data to external services
- **Internal**: Secure communication between all VPC subnets and services
- **Blocked**: Direct internet access (except through controlled gateways)

#### Sub-Container: **🟢 Public Subnets (Multi-AZ)**
**Purpose**: Internet-accessible services for load balancing and outbound internet access  
**Traffic Allowed**:
- **Inbound**: Load-balanced traffic from Edge Security Layer
- **Outbound**: Internet access for private subnet services via NAT Gateway
- **Internal**: Communication with private subnets
- **Blocked**: Direct external access to private services

##### Public Subnet Services:
- **[Application Load Balancer] 🟢** → AWS "Application Load Balancer" icon
  - **Purpose**: Multi-AZ load balancing with health checks and SSL termination
  - **Services Provided**: Traffic distribution, health monitoring, SSL/TLS termination, sticky sessions

- **[NAT Gateways Multi-AZ] 🟢** → AWS "NAT Gateway" icon
  - **Purpose**: Secure outbound internet access for private subnet services
  - **Services Provided**: Network address translation, outbound connectivity, high availability

#### Sub-Container: **🟠 Private App Subnets (Multi-AZ)**
**Purpose**: Core application services isolated from direct internet access  
**Traffic Allowed**:
- **Inbound**: Load-balanced requests from Public Subnets, partner webhooks via WAF
- **Outbound**: Database queries, cache access, message queuing, partner API calls
- **Internal**: Service-to-service communication, shared services access
- **Blocked**: Direct internet access, unencrypted data transmission

##### Private App Subnet Services:
- **[API Gateway with Authentication] 🟠** → AWS "API Gateway" icon
  - **Purpose**: Internal API gateway with comprehensive authentication and authorization
  - **Services Provided**: Request routing, authentication validation, rate limiting, API versioning

- **[Webhook Gateway for Partner Callbacks] 🔵** → AWS "API Gateway" icon
  - **Purpose**: Dedicated gateway for receiving partner system callbacks and notifications
  - **Services Provided**: Partner authentication, payload validation, callback routing, retry handling

- **[Auto Scaling App Servers] 🟢** → AWS "Auto Scaling" icon
  - **Purpose**: Horizontally scaling application servers responding to demand
  - **Services Provided**: Business logic execution, user session management, transaction processing

- **[Distributed Cache Cluster] 🟢** → AWS "ElastiCache" icon
  - **Purpose**: High-performance in-memory caching for database optimization
  - **Services Provided**: Session storage, query result caching, application state management

- **[Message Queue with Dead Letter Queue] 🔵** → AWS "SQS" icon
  - **Purpose**: Asynchronous message processing with failure handling
  - **Services Provided**: Event-driven processing, task queuing, retry mechanisms, failure isolation

- **[Job Scheduler Service] 🟢** → AWS "EventBridge" icon
  - **Purpose**: Scheduled and event-driven task execution
  - **Services Provided**: Cron-like scheduling, event-based triggers, batch job coordination

- **[Egress Gateway with Allowlists] 🟠** → AWS "NAT Gateway" icon
  - **Purpose**: Controlled outbound access to partner APIs with allowlist enforcement
  - **Services Provided**: Partner API connectivity, request filtering, traffic monitoring

#### Sub-Container: **🟢 Private Data Subnets (Multi-AZ)**
**Purpose**: Data storage and processing services with maximum security isolation  
**Traffic Allowed**:
- **Inbound**: Authenticated queries from Private App Subnets only
- **Outbound**: Replication traffic, backup data to storage
- **Internal**: Database replication, backup processes
- **Blocked**: All external access, unencrypted connections

##### Private Data Subnet Services:
- **[Primary Database Multi-AZ] 🟢** → AWS "RDS" icon
  - **Purpose**: Primary transactional database with automatic failover across availability zones
  - **Services Provided**: ACID transactions, automatic backups, point-in-time recovery, encryption at rest

- **[Read Replica Cross-Region] 🟢** → AWS "RDS" icon
  - **Purpose**: Read-only database replica in different region for disaster recovery and read scaling
  - **Services Provided**: Read query offloading, disaster recovery, geographic data distribution

- **[Object Storage with Lifecycle Management] 🟠** → AWS "S3" icon
  - **Purpose**: Scalable object storage for documents, files, and long-term data archival
  - **Services Provided**: File storage, automated lifecycle policies, versioning, encryption

- **[Automated Backup Service] 🟢** → AWS "Backup" icon
  - **Purpose**: Centralized backup management across all data services
  - **Services Provided**: Scheduled backups, cross-region replication, compliance reporting, retention policies

- **[Search Engine Cluster] 🔵** → AWS "OpenSearch" icon
  - **Purpose**: Full-text search and analytics for transaction history and document search
  - **Services Provided**: Transaction search, document indexing, analytics dashboards, audit log search

#### Sub-Container: **🟠 Shared Services Layer**
**Purpose**: Cross-cutting services used by all application components  
**Traffic Allowed**:
- **Inbound**: Service requests from all VPC subnets
- **Outbound**: Authentication to external identity providers, monitoring data export
- **Internal**: Service-to-service authentication and authorization
- **Blocked**: Direct external access, unencrypted credential transmission

##### Shared Services:
- **[Central Identity Provider] 🔵** → AWS "Cognito" icon
  - **Purpose**: Centralized user authentication and identity management
  - **Services Provided**: User registration, authentication, password policies, MFA, SSO integration

- **[Secrets Management Service] 🟢** → AWS "Secrets Manager" icon
  - **Purpose**: Secure storage and rotation of API keys, passwords, and certificates
  - **Services Provided**: Secret rotation, encrypted storage, programmatic access, audit logging

- **[Key Management Service] 🔵** → AWS "KMS" icon
  - **Purpose**: Centralized encryption key management and cryptographic operations
  - **Services Provided**: Key generation, encryption/decryption operations, key rotation, HSM integration

- **[Centralized Monitoring] 🟢** → AWS "CloudWatch" icon
  - **Purpose**: System-wide performance monitoring, alerting, and observability
  - **Services Provided**: Metrics collection, alerting, dashboards, performance analysis

- **[Centralized Logging] 🟢** → AWS "CloudTrail" icon
  - **Purpose**: Comprehensive audit logging and security event tracking
  - **Services Provided**: Access logging, security event capture, compliance reporting, forensic analysis

- **[Role-Based Access Control] 🔵** → AWS "IAM" icon
  - **Purpose**: Fine-grained authorization and access control across all services
  - **Services Provided**: Role definition, permission management, access policies, principle of least privilege

---

## 🌐 **External Partner Infrastructure**

### **External Services (Completely Outside All Containers)**
**Purpose**: Third-party services providing specialized FinTech capabilities  
**Traffic Allowed**:
- **Inbound**: API responses to your Egress Gateway, webhook deliveries to your Webhook Gateway
- **Outbound**: API responses, webhook notifications
- **Blocked**: Direct access to your internal services

#### External Partner Services:
- **[Banking-as-a-Service Partner] 🔴** → AWS "Partner Network" icon
  - **Purpose**: Core banking infrastructure providing account management and transaction processing
  - **Services Provided**: Account creation, money movement, transaction processing, regulatory compliance

- **[Tax-Reporting-as-a-Service Partner] 🔴** → AWS "Partner Network" icon
  - **Purpose**: Automated tax document generation and regulatory reporting
  - **Services Provided**: 1099 generation, tax form preparation, regulatory filing, compliance tracking

---

## 🔄 **Traffic Flow Patterns**

### **Primary User Flow**
`External Users → CDN → WAF → Edge Auth → Load Balancer → API Gateway → App Servers → Database`

### **Webhook Ingress Flow**
`External Partners → WAF → Webhook Gateway → App Servers → Database`

### **Outbound Partner Integration**
`App Servers → Egress Gateway → External Partners`

### **Authentication Flow**
`All Services ↔ Identity Provider ↔ Secrets Management ↔ KMS`

### **Monitoring Flow**
`All Services → Centralized Monitoring & Logging`

### **Data Replication Flow**
`Primary Database → Read Replica & Backup Service`

---

## 📊 **Well-Architected Compliance Summary**

### **Security Pillar**: ✅
- Defense in depth with multiple security layers
- Network isolation via VPC and subnet boundaries
- Comprehensive identity and access management
- Encryption at rest and in transit

### **Reliability Pillar**: ✅
- Multi-AZ deployment for critical components
- Automated backup and disaster recovery
- Dead letter queues for failure handling
- Health checks and auto-recovery

### **Performance Efficiency**: ✅
- Auto-scaling based on demand
- Distributed caching for optimization
- Read replicas for database performance
- CDN for global content delivery

### **Operational Excellence**: ✅
- Infrastructure as Code
- Comprehensive monitoring and alerting
- Automated testing and deployment
- Preview environments for safe changes

### **Cost Optimization**: ✅
- Auto-scaling to match demand
- Lifecycle policies for data storage
- Right-sizing based on usage patterns
- Platform.sh managed services reduce operational overhead

This architecture provides a **production-ready, investor-grade FinTech platform** that leverages Platform.sh capabilities while maintaining full control over business-critical components.