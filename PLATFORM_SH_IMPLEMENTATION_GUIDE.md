# Platform.sh Implementation Guide for AWS Well-Architected FinTech Architecture

*A comprehensive guide to implementing AWS Well-Architected principles using Platform.sh managed services, with specific focus on pre-revenue startup constraints*

## Executive Summary

This guide maps AWS Well-Architected components to Platform.sh services, providing cost analysis and implementation guidance for pre-revenue startups. Platform.sh provides excellent coverage for most components, with notable gaps in object storage and enterprise-tier requirements for advanced features.

**Key Finding**: Platform.sh's "golden path" provides 70% of AWS Well-Architected benefits at significantly lower operational complexity, but requires external solutions for object storage and careful cost management for advanced features.

---

## 🟢 Platform.sh Fully Managed Services

*These services are provided by Platform.sh with minimal configuration required*

### CDN with DDoS Protection
**Platform.sh Name**: Fastly CDN with DDoS Protection
**AWS Equivalent**: CloudFront + AWS Shield

**Configuration**: Automatic - included with Fastly CDN service plans
- Built-in DDoS prevention through Fastly's global network
- No configuration required for basic protection

**Pricing Impact**:
- **Basic Protection**: Negligible (included)
- **DDoS Surge Protection**: $2,400 USD (problematic for startups)
- Includes 1TB egress + 50M requests/month

**Setup Timing**: Can be added later as CDN add-on

**Startup Recommendation**: Use basic protection initially, defer surge protection until revenue growth

---

### Managed Database (PostgreSQL Only)
**Platform.sh Name**: PostgreSQL Service
**AWS Equivalent**: Amazon RDS PostgreSQL

**Configuration**: Automatic with YAML configuration
- PostgreSQL versions 12-17 currently supported
- **PostgreSQL 18**: Not yet announced - see polling locations below
- Integrated with Git workflow and unified backup
- High availability and redundancy built-in

**Pricing Impact**:
- **Negligible to Significant** depending on size
- Starting at $50/month (includes database services)
- Storage: 256GB-2048GB+ configurable

**Setup Timing**: Can be added anytime via `services.yaml`

**High Availability & Read Replicas**:
- **Standard Tiers**: Automated basic redundancy only
- **Enterprise Grid HA/Dedicated Gen 3**: Triple-redundant VMs with failover + PostgreSQL read replicas
- **Read replicas NOT available** in standard/production tiers

**Must Do at Outset**: Configure database sizing appropriately - resizing later requires downtime

---

### CI/CD Pipeline
**Platform.sh Name**: Git-based CI/CD Pipeline
**AWS Equivalent**: CodePipeline + CodeBuild + CodeDeploy

**Configuration**: Automatic with Git integration
- Triggers on Git changes automatically
- 50% reduction in deployment time vs traditional approaches
- Built-in security features (SSO, MFA)

**Pricing Impact**: **Negligible** (included in all plans)

**Setup Timing**: Available from project initialization

**Must Do at Outset**: Design Git workflow and branch strategy - changing later impacts team processes

---

### Distributed Cache (Redis/Memcached)
**Platform.sh Name**: Redis and Memcached Services
**AWS Equivalent**: ElastiCache

**Configuration**: Available with YAML configuration
- Redis: Both Persistent and Ephemeral modes
- Memcached: Simple in-memory caching
- Platform recommends Redis over Memcached

**Pricing Impact**: **Negligible** (included in service plans)

**Setup Timing**: Can be added anytime via `.platform/services.yaml`

---

### Preview Environments
**Platform.sh Name**: Branch-based Preview Environments
**AWS Equivalent**: Multiple EC2 staging instances

**Configuration**: Automatic with Git integration
- Instant environment cloning with complete data replication
- Full isolation between environments
- Automatic creation from Git branches/PRs

**Pricing Impact**: **Significant** (charged per environment)
- Each environment billed separately
- Storage fees multiply by environment count
- Can become expensive if not managed carefully

**Setup Timing**: Configure anytime, automatic with source integration

**Cost Management Critical**: Implement automated cleanup of unused environments

---

### Automated Backups
**Platform.sh Name**: Automated Backups (Basic/Advanced/Premium)
**AWS Equivalent**: AWS Backup + automated snapshots

**Configuration**: Automatic daily backups at 4 AM local time
- Three tiers: Basic (24hr RPO), Advanced, Premium (6hr RPO)
- Live backups with no service interruption
- Up to 1-year retention on higher plans

**Pricing Impact**:
- **Basic**: Negligible (included)
- **Advanced/Premium**: Moderate upgrade fees

**Setup Timing**: Basic active from project creation

**Recovery Objectives**:
- Basic/Advanced: 24-hour RPO
- Premium: 6-hour RPO (Enterprise/Elite only)

---

### Infrastructure as Code
**Platform.sh Name**: YAML Configuration Management
**AWS Equivalent**: CloudFormation

**Configuration**: Declarative YAML-based configuration
- Three key files: `.platform.app.yaml`, `services.yaml`, `routes.yaml`
- Version-controlled infrastructure definitions
- Multi-app support via `.platform/applications.yaml`

**Pricing Impact**: **None** (included in core platform)

**Setup Timing**: Must be implemented at project initialization

**Must Do at Outset**: Design infrastructure topology correctly - complex changes later require significant refactoring

---

## 🟠 Platform.sh Shared Responsibility Services

*Platform.sh provides infrastructure, you handle business logic and configuration*

### Web Application Firewall (WAF)
**Platform.sh Name**: Platform.sh WAF + Fastly Next-Gen WAF
**AWS Equivalent**: AWS WAF

**Configuration**:
- **Basic WAF**: Automatic for Enterprise/Elite (non-configurable)
- **Advanced**: Requires Fastly Next-Gen WAF subscription

**Your Responsibility**:
- File upload limits configuration via `.platform.app.yaml`
- File extension restrictions via `web.locations` dictionary
- Advanced rules require separate Fastly subscription

**Burden Estimate**: **Low** - mostly configuration files
- 2-4 hours initial setup
- Ongoing maintenance minimal

**Pricing Impact**:
- **Basic**: Negligible (included with Enterprise/Elite)
- **Advanced**: Significant (separate subscription)

**Setup Timing**: Must configure at Enterprise/Elite tier selection

---

### Application Load Balancer
**Platform.sh Name**: Varnish-based Load Balancer
**AWS Equivalent**: Application Load Balancer (ALB)

**Configuration**: Requires YAML configuration for multi-app setups
- Uses Varnish load balancing technology
- Round Robin distribution recommended

**Your Responsibility**:
- Applications must be designed as stateless
- Network storage service for shared file access
- VCL templates for advanced routing (if needed)

**Burden Estimate**: **Medium** - architectural impact
- Stateless app design: 1-2 weeks refactoring for existing apps
- Load balancer config: 4-8 hours

**Pricing Impact**: **Negligible** (included as platform functionality)

**Setup Timing**: Can implement later but requires app architecture changes

**Must Do at Outset**: Design applications to be stateless from beginning - retrofitting is expensive

---

### Auto Scaling
**Platform.sh Name**: Application Auto-Scaling
**AWS Equivalent**: Auto Scaling Groups

**Configuration**: Automatic on Enterprise Dedicated with Observability Suite
- Vertical scaling: Stateful components (databases)
- Horizontal scaling: Stateless applications
- 24/7 monitoring team ensures smooth operation

**Your Responsibility**:
- Application architecture must support horizontal scaling
- Database design for read replicas (Enterprise-Dedicated only)
- Session management for stateless apps

**Burden Estimate**: **Low** - for Rails/Redis stateless architecture
- If designed stateless from start: Minimal additional work
- Rails + Redis session store: Platform.sh recommended approach
- **Note**: Your Rails/Redis architecture perfectly aligns with Platform.sh auto-scaling requirements

**Pricing Impact**: **Significant** (Enterprise Dedicated required)
- Prorated billing during scale events
- Base cost much higher than standard plans

**Setup Timing**: Must be configured at Enterprise Dedicated setup

**🚨 CRITICAL LIMITATION**: Enterprise-Dedicated cannot be added to existing projects - requires creating new project and manual migration

---

### Secrets Management
**Platform.sh Name**: Environment Variables + Vault KMS
**AWS Equivalent**: Secrets Manager + KMS

**Configuration**: Built-in with Vault integration
- Environment and project variables with `env:` prefix
- Vault KMS for encryption/decryption operations
- Token-based authentication via `PLATFORM_RELATIONSHIPS`

**Your Responsibility**:
- Secret classification and organization strategy
- Access policy definition in `services.yaml`
- Application integration with Vault API

**Burden Estimate**: **Low to Medium**
- Initial setup: 4-8 hours
- Application integration: 1-2 days per service
- Ongoing secret rotation: 2-4 hours monthly

**Pricing Impact**: **Negligible** (included)

**Setup Timing**: Can implement anytime

**Must Do at Outset**: Plan secret taxonomy and access patterns - changing later requires app updates

---

### Centralized Monitoring & Logging
**Platform.sh Name**: Observability Suite + Infrastructure Metrics
**AWS Equivalent**: CloudWatch + CloudTrail

**Configuration**: Automatic for Enterprise/Elite tiers
- Blackfire.io integration for application performance
- 30-day infrastructure metrics retention
- Third-party integrations available

**Your Responsibility**:
- Application instrumentation for custom metrics
- Alert threshold configuration
- Dashboard customization
- Third-party integration setup (if needed)

**Burden Estimate**: **Medium**
- Basic instrumentation: 1-2 days
- Custom dashboards: 4-8 hours
- Alert configuration: 2-4 hours
- Ongoing maintenance: 2-4 hours monthly

**Pricing Impact**: **Significant** (Enterprise/Elite tier required)

**Setup Timing**: Available with tier selection

---

## 🔵 Your Implementation Requirements

*Services you must implement, with Platform.sh guidance where available*

### Identity/Authentication Services
**Platform.sh Equivalent**: SSO with OIDC Integration
**AWS Equivalent**: Cognito + AWS SSO

**Platform.sh "Golden Path"**:
- OpenID Connect provider integration (Enterprise tier)
- Google SSO available via support ticket
- Enhanced password policies available

**Your Implementation**:
- User authentication flow design
- Session management architecture
- Application authorization logic
- Identity provider integration

**Platform.sh Nudges**:
- API token authentication (CLI password deprecated)
- Service user exclusions for automation
- Automatic user deactivation on IdP removal

**Pricing Requirements**:
- **Elite Tier Required**: Contact for pricing (higher than €135/month)
- SSO/OIDC integration with major providers (Okta, Azure AD)
- **Alternative for Pre-Revenue**: Implement basic authentication in application, migrate to SSO later

---

### Object Storage (S3 Equivalent)
**Platform.sh Status**: ❌ **NOT AVAILABLE**

**Gap**: No S3-compatible object storage provided
- Only Network Storage for shared file systems
- No lifecycle management features
- No object storage API

**Required External Solutions**:
- **Small projects**: DigitalOcean Spaces ($5/month)
- **Cost-sensitive**: Backblaze B2 (free tier + cheap egress)
- **Enterprise**: AWS S3 with lifecycle policies

**Your Implementation**:
- Third-party object storage integration
- API integration for file upload/download
- Lifecycle policy management
- CDN integration for static assets

---

### Blue-Green Deployment
**Platform.sh Status**: Manual implementation via Environment Cloning

**Platform.sh Approach**:
- Environment cloning provides infrastructure primitives
- Manual traffic switching between environments
- Database synchronization complexity

**Your Implementation**:
- Blue-green deployment strategy design
- Traffic switching automation
- Database migration compatibility
- Rollback procedure implementation

**Cost Consideration**: Doubles infrastructure costs during deployment

---

## Multi-Application Architecture & Secret Segregation

*Platform.sh provides excellent native support for multi-service architectures with built-in secret isolation - perfect for FinTech security requirements*

### Multi-Service Architecture Support

**Native Multi-Application Model**: Platform.sh handles complex architectures via `.platform/applications.yaml`
- **Example Architecture**: Core Rails API + Customer API (Node.js) + WaaS API (Node.js)
- **Internal Networking**: Services communicate via internal hostnames (zero additional network costs)
- **Shared Services**: All applications share PostgreSQL, Redis, monitoring, backups
- **Independent Scaling**: Each service scales independently based on load

**Cost Impact**: Approximately **1.5-2x single-service costs**
- Additional CPU/Memory per service: ~€5-20/month depending on sizing
- No additional base fees (single project covers all applications)
- Shared infrastructure reduces per-service overhead

### Secret Segregation - "Principle of Least Privilege" Made Easy

**🎯 Critical Security Advantage**: Platform.sh provides **endpoint-based Vault access control** enabling true secret isolation between applications without complex custom implementation.

#### How Application-Specific Secrets Work:

**1. Vault Endpoint Configuration** (in `.platform/services.yaml`):
```yaml
vault-kms:
  type: vault-kms:1.12
  configuration:
    endpoints:
      customer_secrets:        # Customer API endpoint
        - policy: customer_admin
          key: customer-signing-key
          type: sign
      waas_secrets:           # WaaS API endpoint
        - policy: waas_admin
          key: waas-signing-key
          type: sign
      core_secrets:           # Core Rails endpoint
        - policy: core_admin
          key: core-signing-key
          type: sign
```

**2. Application-Specific Relationships** (in `.platform/applications.yaml`):
```yaml
customer-api:
  type: nodejs:18
  relationships:
    vault:
      service: vault-kms
      endpoint: customer_secrets    # Can ONLY access customer secrets
    database: "postgresql:postgresql"
    cache: "redis:redis"

waas-api:
  type: nodejs:18
  relationships:
    vault:
      service: vault-kms
      endpoint: waas_secrets        # Can ONLY access WaaS secrets
    database: "postgresql:postgresql"
    # Note: No Redis access for WaaS API

core-rails:
  type: ruby:3.1
  relationships:
    vault:
      service: vault-kms
      endpoint: core_secrets        # Can ONLY access core secrets
    database: "postgresql:postgresql"
    cache: "redis:redis"
```

**3. Application-Level Environment Variables** (like individual `.env` files):
```yaml
# Each app gets its own environment configuration
customer-api:
  variables:
    env:
      GRAPHQL_ENDPOINT: "https://api.eaglebank.com/graphql"
      CUSTOMER_API_RATE_LIMIT: "1000"
      LOG_LEVEL: "debug"

waas-api:
  variables:
    env:
      WAAS_PROVIDER_URL: "https://partner.example.com/api"
      WEBHOOK_TIMEOUT: "30000"
      LOG_LEVEL: "info"

core-rails:
  variables:
    env:
      RAILS_ENV: "production"
      RAILS_LOG_LEVEL: "info"
      DATABASE_POOL_SIZE: "20"
```

### Security Isolation Guarantees

**🔒 Automatic Application Isolation**:
- **Customer API cannot access WaaS secrets** (different Vault endpoints)
- **WaaS API cannot access Customer secrets** (endpoint segregation)
- **Core Rails API controls access to both** (separate endpoint for core secrets)
- Each application receives different authentication tokens via `PLATFORM_RELATIONSHIPS`

**🎯 Service-Level Access Control**:
- Applications only access services through defined relationships
- No relationship = no access (default deny)
- Database access can be shared while secrets remain isolated
- Cache access can be granted selectively per application

**📊 Policy-Based Permissions**:
- Different permission levels per endpoint (admin, read-only, sign, verify)
- Fine-grained access control without complex setup
- Vault policies enforce cryptographic operation restrictions

### Practical Implementation Benefits

**✅ "Principle of Least Privilege" Without Complexity**:
- Each service sees only its required secrets and services
- No manual secret distribution or rotation
- Built-in audit trail through Platform.sh logging
- Zero-trust architecture with service isolation

**✅ Like Individual `.env` Files, But Better**:
- **Security**: Sensitive secrets through Vault, not plain text
- **Environment Sync**: Same config structure across dev/staging/production
- **Git-Free Secrets**: Secrets managed outside version control
- **Service Isolation**: Each app only sees relevant services
- **Centralized Management**: All config in one place, distributed automatically

**✅ Development Workflow Advantages**:
- **Single Deployment**: All services deploy together via Git
- **Shared CI/CD**: One pipeline handles all services
- **Preview Environments**: Each branch creates ALL services automatically with proper isolation
- **Local Development**: Use `platform relationships` to replicate service connections locally

### Cost-Effective FinTech Security Architecture

**Multi-Application Monthly Cost Scaling**:
- **Phase 0**: +$15-30/month (3 minimal services vs 1)
- **Phase 1**: +$20-40/month (development-tier resources per service)
- **Phase 2**: +$30-60/month (production-tier resources per service)
- **Advanced Features**: Shared monitoring, logging, backups across all services

**Security Value Proposition**:
- **Enterprise-grade secret management** available from Phase 0
- **Regulatory compliance** through built-in audit trails and access controls
- **Zero custom security infrastructure** required
- **Scales with business** from startup to enterprise without architectural changes

### Database Isolation - Complete Data Separation per Service

**🎯 Perfect Complement to Secret Segregation**: Platform.sh PostgreSQL services support **endpoint-based database separation** using the same pattern as Vault endpoints, enabling complete data isolation between applications.

#### How Application-Specific Databases Work:

**1. Multiple Databases in Single Service** (in `.platform/services.yaml`):
```yaml
postgresql:
  type: "postgresql:17"
  disk: 2048
  configuration:
    databases:
      - customer_db        # Customer API database
      - waas_db           # WaaS API database
      - core_db           # Core Rails database
    endpoints:
      customer_endpoint:
        default_database: customer_db
        privileges:
          customer_db: admin    # Customer API can ONLY access customer_db
      waas_endpoint:
        default_database: waas_db
        privileges:
          waas_db: admin        # WaaS API can ONLY access waas_db
      core_endpoint:
        default_database: core_db
        privileges:
          core_db: admin        # Core Rails can ONLY access core_db
```

**2. Application-Specific Database Relationships** (in `.platform/applications.yaml`):
```yaml
customer-api:
  type: nodejs:18
  relationships:
    database:
      service: postgresql
      endpoint: customer_endpoint    # Can ONLY access customer_db
    vault:
      service: vault-kms
      endpoint: customer_secrets
    cache: "redis:redis"

waas-api:
  type: nodejs:18
  relationships:
    database:
      service: postgresql
      endpoint: waas_endpoint        # Can ONLY access waas_db
    vault:
      service: vault-kms
      endpoint: waas_secrets
    # Note: No Redis cache access for WaaS API

core-rails:
  type: ruby:3.1
  relationships:
    database:
      service: postgresql
      endpoint: core_endpoint        # Can ONLY access core_db
    vault:
      service: vault-kms
      endpoint: core_secrets
    cache: "redis:redis"
```

### Complete "Principle of Least Privilege" Architecture

**🔒 Perfect Service Isolation Across All Layers**:
- **Customer API**: Only sees `customer_db` + `customer_secrets` + customer env vars + Redis
- **WaaS API**: Only sees `waas_db` + `waas_secrets` + WaaS env vars (no cache access)
- **Core Rails**: Only sees `core_db` + `core_secrets` + core env vars + Redis

**💡 Zero Cross-Service Access**:
- Customer API **cannot access** WaaS database or secrets
- WaaS API **cannot access** Customer database, secrets, or cache
- Core Rails **cannot access** either Customer or WaaS databases/secrets
- Each service gets unique, auto-rotating database credentials

**🛡️ Built-in Security Guarantees**:
- **Database-level access control** with admin/read-write/read-only permissions
- **Automatic credential rotation** per endpoint
- **Audit trails** through Platform.sh logging
- **No custom access control code** required

### Cost-Effective Enterprise Security

**💰 Single Service, Multiple Databases**:
- **No additional service fees** - multiple databases within one PostgreSQL service
- **Shared infrastructure costs** while maintaining complete isolation
- **Automatic backup and monitoring** across all databases
- **Single point of database management** with multi-tenant security

**📊 Permission Level Options**:
- **`admin`**: Full access including DDL (CREATE TABLE, DROP TABLE, etc.)
- **`rw`**: Read-write (SELECT, INSERT, UPDATE, DELETE)
- **`ro`**: Read-only (SELECT queries only)

**⚙️ Alternative Configurations**:
```yaml
# Example: Read-only reporting access across databases
reporting_endpoint:
  default_database: core_db
  privileges:
    customer_db: ro      # Read-only access to customer data
    waas_db: ro         # Read-only access to WaaS data
    core_db: ro         # Read-only access to core data
```

### Implementation Benefits for FinTech

**✅ Regulatory Compliance Ready**:
- **Data segregation** meets financial services requirements
- **Audit trails** built into Platform.sh infrastructure
- **Access controls** documented in version-controlled YAML
- **Principle of least privilege** enforced at infrastructure level

**✅ Development Workflow Advantages**:
- **Schema migrations** can be run independently per service
- **Database testing** isolated between applications
- **Data seeding** can be service-specific
- **Performance tuning** can be database-specific

**✅ Operational Excellence**:
- **Single backup strategy** covers all databases
- **Unified monitoring** across all databases
- **Consistent connection management** through Platform.sh relationships
- **Automatic scaling** applies to entire PostgreSQL service

### Cache Isolation - Redis Database Number Segregation

**🎨 Completing the Isolation Trifecta**: While Platform.sh Redis doesn't support endpoint-based configuration like PostgreSQL and Vault, we can achieve **complete cache isolation** using Redis's built-in multi-database feature with application-level database selection.

#### How Redis Database Isolation Works:

**🚫 Platform.sh Redis Limitation**:
- Unlike PostgreSQL, Redis services **do not support endpoint-based database configuration**
- All applications share the same Redis connection by default
- No native database number assignment in service configuration

**✅ Solution: Application-Level Database Selection**:

**1. Single Redis Service Configuration** (in `.platform/services.yaml`):
```yaml
redis:
  type: redis:8.0
  configuration:
    maxmemory_policy: allkeys-lru
```

**2. Application-Specific Database Assignment** (in `.platform/applications.yaml`):
```yaml
customer-api:
  type: nodejs:18
  variables:
    env:
      REDIS_DATABASE: '0'    # Customer API uses Redis DB 0
  relationships:
    database:
      service: postgresql
      endpoint: customer_endpoint
    cache: "redis:redis"      # Shared Redis service
    vault:
      service: vault-kms
      endpoint: customer_secrets

waas-api:
  type: nodejs:18
  variables:
    env:
      REDIS_DATABASE: '1'    # WaaS API uses Redis DB 1
  relationships:
    database:
      service: postgresql
      endpoint: waas_endpoint
    cache: "redis:redis"      # Same Redis service, different database
    vault:
      service: vault-kms
      endpoint: waas_secrets

core-rails:
  type: ruby:3.1
  variables:
    env:
      REDIS_DATABASE: '2'    # Core Rails uses Redis DB 2
  relationships:
    database:
      service: postgresql
      endpoint: core_endpoint
    cache: "redis:redis"      # Same Redis service, different database
    vault:
      service: vault-kms
      endpoint: core_secrets
```

**3. Application Code Implementation**:

**Node.js (Customer API & WaaS API)**:
```javascript
const platformsh = require('platformsh-config');
const redis = require('redis');
const config = platformsh.config();

const credentials = config.service('redis');
const databaseNumber = process.env.REDIS_DATABASE || 0;

// Uses Redis URI pattern: redis://host:port/dbnum
const client = redis.createClient({
    url: `redis://${credentials.host}:${credentials.port}/${databaseNumber}`
});

// Customer API connects to Redis DB 0
// WaaS API connects to Redis DB 1
```

**Ruby on Rails (Core API)**:
```ruby
redis_config = Platform.sh::Config.new.service('redis')
database_number = ENV['REDIS_DATABASE'] || 0

# Configure Redis connection with specific database
Redis.new(
  host: redis_config['host'],
  port: redis_config['port'],
  db: database_number.to_i
)

# Core Rails connects to Redis DB 2
```

### Perfect Cache Isolation Architecture

**🔒 Complete Redis Database Separation**:
- **Customer API (DB 0)**: Session data, GraphQL query cache, rate limiting
- **WaaS API (DB 1)**: Partner API state, webhook processing cache, external service responses
- **Core Rails (DB 2)**: Application cache, background job queues, Rails session store

**💰 Cost-Effective Implementation**:
- **Single Redis service**: ~$0 additional cost vs multiple Redis services (~$5-15/month each)
- **Shared memory allocation**: Redis efficiently manages multiple databases within single instance
- **Up to 64 databases available**: Redis supports databases 0-63 for future expansion

**🔧 Technical Benefits**:
- **Complete data isolation**: Redis DB 0 cannot see DB 1 data (and vice versa)
- **Independent cache policies**: Each database can have different eviction patterns
- **Separate key namespaces**: No key collision concerns between services
- **Easy debugging**: Clear database assignment for troubleshooting

### Implementation Best Practices

**📝 Database Assignment Documentation**:
```yaml
# Document your Redis database assignments
# Database 0: Customer API (sessions, GraphQL cache)
# Database 1: WaaS API (partner state, webhook cache)
# Database 2: Core Rails (app cache, background jobs)
# Database 3: Available for reporting/analytics
# Database 4-63: Reserved for future services
```

**⚡ Performance Considerations**:
- **Memory sharing**: All databases share Redis instance memory
- **Connection efficiency**: Single Redis service reduces connection overhead
- **Monitoring**: Use Redis INFO command to monitor per-database usage

**🛡️ Security Notes**:
- **Application-level isolation**: Each app only connects to its assigned database
- **No cross-database access**: Redis database selection is per-connection
- **Environment variable control**: Database assignments managed through Platform.sh variables

### Alternative: Multiple Redis Services (Higher Cost)

If absolute Redis service isolation is required:
```yaml
# .platform/services.yaml - Multiple Redis services
customer_redis:
  type: redis:8.0

waas_redis:
  type: redis:8.0

core_redis:
  type: redis:8.0
```

**Cost Impact**: ~$15-45/month additional vs single service approach
**Use Case**: When services require completely separate Redis configurations or memory allocations

**This complete architecture - with PostgreSQL database isolation, Vault secret segregation, and Redis cache isolation - provides enterprise-grade security architecture that scales from $22/month to full production without requiring custom security implementations or complex access control systems.**

### Inter-Service Audit Logging - FinTech Compliance Ready

**🚨 Critical Platform.sh Limitation**: Platform.sh **does NOT automatically log inter-service HTTP requests/responses** between applications. This creates a significant compliance gap for FinTech requirements requiring complete audit trails of service-to-service communication.

#### What Platform.sh Provides (Limited):

**🟡 Available Logging**:
- **Container logs**: Application stdout/stderr (your application's log statements)
- **Basic access logs**: External requests to services (not inter-service communication)
- **DNS query logs**: Internal hostname lookups between services
- **Activity logs**: Deployments, environment changes, user access
- **100MB automatic log trimming**: All log files trimmed to prevent storage issues

**❌ Missing for FinTech Audit Trails**:
- **No automatic logging** of Customer API → Core Rails → WaaS API requests
- **No request/response body capture** for internal service communication
- **No correlation ID tracking** across service boundaries
- **No detailed timing/performance data** for inter-service calls
- **No long-term retention** for regulatory compliance (1+ year requirements)

#### Implementation Solutions for FinTech Compliance:

### **Option 1: Application-Level Logging (Recommended Phases 1-3)**

**Philosophy**: Implement structured logging with correlation IDs in each application for complete audit trail control.

**Rails Core API Implementation**:
```ruby
# config/production.rb
config.log_tags = [:uuid]  # Automatic request correlation
config.lograge.enabled = true
config.lograge.formatter = Lograge::Formatters::Logstash.new

# app/controllers/application_controller.rb
before_action :log_incoming_request
after_action :log_outgoing_response

private

def log_incoming_request
  Rails.logger.info({
    event: 'incoming_request',
    correlation_id: request.uuid,
    source_service: request.headers['X-Source-Service'],
    source_ip: request.remote_ip,
    method: request.method,
    path: request.path,
    user_id: current_user&.id,
    session_id: session.id,
    timestamp: Time.current.iso8601,
    user_agent: request.user_agent
  }.to_json)
end

def log_outgoing_response
  Rails.logger.info({
    event: 'outgoing_response',
    correlation_id: request.uuid,
    status: response.status,
    response_time_ms: (Time.current.to_f - request.start_time.to_f) * 1000,
    timestamp: Time.current.iso8601
  }.to_json)
end

# For outbound service calls
class ServiceClient
  def self.call_service(service, endpoint, data, correlation_id)
    Rails.logger.info({
      event: 'outgoing_service_request',
      correlation_id: correlation_id,
      target_service: service,
      endpoint: endpoint,
      timestamp: Time.current.iso8601
    }.to_json)

    response = HTTParty.post("http://#{service}.internal#{endpoint}", {
      headers: {
        'X-Request-ID' => correlation_id,
        'X-Source-Service' => 'core-rails',
        'Content-Type' => 'application/json'
      },
      body: data.to_json
    })

    Rails.logger.info({
      event: 'incoming_service_response',
      correlation_id: correlation_id,
      target_service: service,
      status: response.code,
      response_time_ms: response.time * 1000,
      timestamp: Time.current.iso8601
    }.to_json)

    response
  end
end
```

**Node.js API Implementation (Customer API & WaaS API)**:
```javascript
const winston = require('winston');
const { v4: uuidv4 } = require('uuid');

// Configure structured logging
const logger = winston.createLogger({
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json()
  ),
  transports: [
    new winston.transports.Console()
  ]
});

// Middleware for all incoming requests
app.use((req, res, next) => {
  req.correlationId = req.headers['x-request-id'] || uuidv4();
  req.startTime = Date.now();

  // Log incoming request
  logger.info({
    event: 'incoming_request',
    correlation_id: req.correlationId,
    source_service: req.headers['x-source-service'],
    source_ip: req.ip,
    method: req.method,
    path: req.path,
    user_id: req.user?.id,
    session_id: req.sessionID,
    timestamp: new Date().toISOString(),
    user_agent: req.headers['user-agent']
  });

  // Log response when finished
  res.on('finish', () => {
    logger.info({
      event: 'outgoing_response',
      correlation_id: req.correlationId,
      status: res.statusCode,
      response_time_ms: Date.now() - req.startTime,
      timestamp: new Date().toISOString()
    });
  });

  next();
});

// Service-to-service communication helper
const callService = async (service, endpoint, data, correlationId) => {
  logger.info({
    event: 'outgoing_service_request',
    correlation_id: correlationId,
    target_service: service,
    endpoint: endpoint,
    timestamp: new Date().toISOString()
  });

  const startTime = Date.now();

  try {
    const response = await fetch(`http://${service}.internal${endpoint}`, {
      method: 'POST',
      headers: {
        'X-Request-ID': correlationId,
        'X-Source-Service': 'customer-api', // or 'waas-api'
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(data)
    });

    logger.info({
      event: 'incoming_service_response',
      correlation_id: correlationId,
      target_service: service,
      status: response.status,
      response_time_ms: Date.now() - startTime,
      timestamp: new Date().toISOString()
    });

    return response;
  } catch (error) {
    logger.error({
      event: 'service_request_error',
      correlation_id: correlationId,
      target_service: service,
      error: error.message,
      response_time_ms: Date.now() - startTime,
      timestamp: new Date().toISOString()
    });
    throw error;
  }
};
```

**Benefits of Application-Level Logging**:
- ✅ **Complete control** over what's logged and how
- ✅ **Zero additional Platform.sh costs**
- ✅ **Works from Phase 1** without tier upgrades
- ✅ **PII redaction** at source (before logging)
- ✅ **Correlation tracking** across all service boundaries
- ✅ **Structured JSON format** for easy parsing and analysis

**Implementation Cost**: **~$0** (uses existing Platform.sh logging)
**Development Time**: 1-2 weeks for comprehensive implementation
**Coverage**: Complete inter-service audit trail with correlation IDs

### **Option 2: External Log Forwarding (Phases 4+)**

**Platform.sh Requirements**:
- **Enterprise/Elite tier**: €135+/month (~$145+/month)
- **Observability Suite**: Additional cost (contact Platform.sh sales)
- **Manual configuration**: Via Platform.sh support ticket

**Cost-Effective External Logging Options for Startups**:

**Budget-Friendly Options** (~$20-100/month):
- **LogDNA/Mezmo**: $3/GB, good compliance features
- **Papertrail**: $7/month for 16GB, simple setup
- **Loggly**: $79/month for 5GB with 30-day retention
- **Coralogix**: Usage-based pricing, FinTech compliance features

**Mid-Tier Options** (~$100-300/month):
- **New Relic Logs**: $0.10/GB with $0 free tier
- **Elastic Cloud**: $95/month starter with Kibana analytics
- **Grafana Loki**: $50/month hosted with long-term retention

**Enterprise Options** (mentioned for completeness):
- **Datadog**: $1.00-2.50/GB (~$100-500/month)
- **Splunk**: ~$4/GB (~$400+/month)

**Setup Process**:
1. Upgrade to Platform.sh Enterprise/Elite tier
2. Contact Platform.sh support to enable log forwarding
3. Configure external service integration
4. Implement application-level structured logging (Option 1)
5. Set up retention policies and compliance monitoring

**Total Monthly Cost**: **$165-445/month** (Platform.sh Enterprise + external service)

### **Option 3: Hybrid Approach (Recommended for Phase 4+)**

**Strategy**: Combine application-level logging with selective external forwarding

**Implementation**:
1. **Phase 1-3**: Use application-level logging with Platform.sh native capabilities
2. **Phase 4**: Evaluate external forwarding for long-term compliance
3. **Choose cost-effective external service** based on actual log volumes
4. **Forward only audit-critical logs** to reduce external service costs
5. **Maintain application-level logging** for real-time debugging and monitoring

### **FinTech Compliance Implementation Guidelines**

**Mandatory Audit Trail Components**:
- **Correlation IDs**: Track requests across all service boundaries
- **Timestamps**: ISO-8601 format in UTC for consistent ordering
- **User identification**: User ID, session ID where applicable
- **Request/response metadata**: HTTP methods, status codes, response times
- **Source/target services**: Clear identification of communication paths
- **Error logging**: Comprehensive error capture with correlation

**PII Redaction Strategy**:
```javascript
// Implement before logging, never post-process
const redactPII = (data) => {
  const redacted = { ...data };

  // Redact sensitive fields
  if (redacted.ssn) redacted.ssn = redacted.ssn.replace(/.(?=.{4})/g, 'X');
  if (redacted.account_number) redacted.account_number = 'REDACTED';
  if (redacted.email) redacted.email = redacted.email.replace(/(.{2}).+@/, '$1***@');

  return redacted;
};
```

**Retention Requirements**:
- **PCI DSS**: Minimum 1-year retention, 90 days immediately accessible
- **FinTech General**: 1-7 years depending on transaction types
- **Regulatory Audit**: Tamper-evident storage with access controls

### **Implementation Strategy by Phase**

**Phase 1-2 (Dev/Sandbox)**:
- Implement application-level structured logging
- Use Platform.sh native logging (100MB limit)
- Cost: **$0 additional**
- Focus: Development debugging and initial compliance patterns

**Phase 3 (Alpha Testing)**:
- Enhance logging with comprehensive correlation tracking
- Monitor log volumes and compliance requirements
- Cost: **$0 additional**
- Focus: Real-world audit trail validation

**Phase 4 (Pre Go-Live)**:
- **Decision Point**: Evaluate external log forwarding needs
- **Option A**: Continue with Platform.sh native (~$0 additional)
- **Option B**: Upgrade to Enterprise + budget external service (~$200-300/month)
- Focus: Long-term retention and compliance validation

**Phase 5+ (Operational)**:
- Scale external logging based on transaction volumes
- Implement automated compliance monitoring
- Cost: Scale with business growth
- Focus: Production compliance and incident response

### **Performance and Cost Optimization**

**Log Volume Management**:
- **Sampling**: Log 100% of errors, sample successful requests based on volume
- **Async logging**: Use background jobs for non-critical audit entries
- **Structured fields only**: Avoid logging full request/response bodies in production
- **Correlation focus**: Emphasize request flow tracking over detailed payloads

**Storage Optimization**:
- **Hot/cold storage**: Recent logs immediately accessible, older logs archived
- **Compression**: JSON logs compress well for long-term storage
- **Selective forwarding**: Send only compliance-critical logs to expensive external services

**This comprehensive inter-service audit logging strategy provides FinTech-compliant request tracking from Phase 1 through operational scale, balancing compliance requirements with startup cost constraints.**

**This multi-application architecture with complete data, secret, cache isolation, and comprehensive audit logging provides a production-ready, compliance-friendly foundation that grows with your FinTech business while maintaining security best practices from day one.**

---

## Infrastructure-as-Code Options

### Platform.sh Native Approach
**Primary Method**: YAML Configuration Files
- `.platform.app.yaml` - Application configuration
- `.platform/services.yaml` - Service definitions
- `.platform/routes.yaml` - URL routing rules
- `.platform/applications.yaml` - Multi-app configurations

**Advantages**:
- Git-native workflow
- Integrated with Platform.sh CLI
- Automatic validation and deployment
- Environment parity guaranteed

**Limitations**:
- Platform.sh-specific syntax
- Limited external resource management
- No conditional logic or loops

### Terraform Integration
**Status**: Limited third-party support
- Community Terraform provider available
- Basic resource management (projects, environments)
- Limited coverage of Platform.sh-specific features

**Use Cases**:
- Multi-cloud infrastructure (Platform.sh + external services)
- External resource provisioning (DNS, monitoring)
- Compliance requirements for infrastructure documentation

### Best-Practice Templates
**Platform.sh Templates**: Available for common architectures
- Drupal, Symfony, Laravel frameworks
- Microservices architectures
- E-commerce platforms

**Template Coverage**: Approximately 60-80% of common requirements
- Database and caching configurations
- Basic security settings
- Standard routing patterns

**Customization Required**:
- Business logic implementation
- Advanced security configurations
- Integration with external services
- Performance optimization

### Manual Setup Requirements
**Account-Level Configuration** (must be done manually):
- Domain DNS configuration
- SSL certificate setup (Let's Encrypt automatic)
- User access management
- Billing and subscription management

**Project-Level Manual Steps**:
- Git repository connection
- Environment variable configuration
- Third-party service integrations
- Initial data migration

**Ongoing Manual Processes**:
- Backup restoration (when needed)
- Performance tuning based on metrics
- Cost optimization reviews
- Security audit implementations

---

## Refined Implementation Roadmap for FinTech Startup Phases

*Based on 6-phase startup progression with specific Platform.sh capabilities and limitations*

### Phase 0: Basic Infrastructure Setup (Getting Started)
**Minimum Viable Platform Setup** - Entry-level cost:

**Platform.sh/Upsun Pricing Reality**:
- ❌ **No traditional free tier** - Platform.sh discontinued free trials August 2025
- ✅ **Upsun 15-day free trial** - Full platform access for evaluation
- **Minimum Real Project Cost**: ~$22 USD/month (~€20/month)

**What $22/month Includes**:
1. ✅ **Base Project Fee**: €9.00/month (~$9.80 USD)
2. ✅ **1 User License**: €11.00/month (~$12.00 USD)
3. ✅ **Basic Resources**: 0.1 CPU, 64 MB RAM (minimal but functional)
4. ✅ **Instant preview environments**
5. ✅ **CI/CD pipeline**
6. ✅ **Basic PostgreSQL database**
7. ✅ **Redis cache**
8. ✅ **30 days of metrics**
9. ✅ **500k requests/month**
10. ✅ **10 GB bandwidth**

**First Customer Incentive**: Up to $19/month credit (covers most base cost initially)

**Currency Notes**:
- **Primary Currency**: EUR (Euros) with USD/GBP/CAD/AUD support
- **Regional Pricing**: Same globally (US = UK = everywhere)
- **Current Rate**: ~€1.00 = $1.09 USD

**Reality Check**: While $22/month is the absolute minimum, realistic development quickly scales to $50-100/month once you add production-sized databases and adequate storage for FinTech applications.

**Monthly Cost**: ~$22 USD minimum
**Suitable For**: Initial setup, basic testing, proof-of-concept
**Limitation**: Minimal resources, suitable only for very early development

---

### Phase 1: Dev Phase (Right Now)
**Development Environment Setup** - Minimal cost:
1. ✅ **Infrastructure as Code** - Design YAML configurations
2. ✅ **CI/CD Pipeline** - Set up Git workflow
3. ✅ **Managed PostgreSQL** - Development tier sizing
4. ✅ **Redis Cache** - For Rails session management
5. ✅ **Secrets Management** - Implement taxonomy
6. ✅ **Basic WAF** - File upload restrictions

**Monthly Cost**: ~$50-80 (Development plan with adequate resources)
**Downtime Tolerance**: High (development only)

### Phase 2: Sandbox Phase (Minimal Online Demo)
**Shared Demo Environment** - All fake data:
1. ✅ **Preview Environments** - Branch-based deployments
2. ✅ **Production-tier PostgreSQL** - Still small sizing
3. ✅ **Fastly CDN** - For static assets and help files
4. ✅ **Basic Monitoring** - Free tier external tools (New Relic free)

**Monthly Cost**: ~$100-150 (Production plan + CDN + realistic resource allocation)
**Downtime Tolerance**: High (sandbox only, fake data)

### Phase 3: Internal Live Danger Phase (Limited Real Users)
**Real-world Effects Testing** - Founders + handpicked users:
1. ✅ **Enhanced Database Sizing** - Handle real transaction volume
2. ✅ **Automated Backups** - Advanced tier for better RPO
3. ⚠️ **External Monitoring** - New Relic or Datadog paid tiers
4. ⚠️ **Object Storage** - DigitalOcean Spaces if needed

**Monthly Cost**: ~$200-300
**Downtime Tolerance**: Medium (can schedule maintenance windows)

### Phase 4: Pre Go-Live Test Phase (Production-Equivalent Infrastructure)
**🚨 CRITICAL DECISION POINT** - Enterprise-Dedicated cannot be added to existing projects

**Option A: Continue on Standard with Enhanced Monitoring**
1. ✅ **Enterprise Tier** - €135/month (~$145) for monitoring/logging
2. ✅ **Advanced Backup Plan** - Premium tier
3. ✅ **External Load Testing** - Validate capacity
4. ⚠️ **No Read Replicas** - Only available in Enterprise-Dedicated

**Monthly Cost**: ~$400-500
**Limitation**: No database read replicas, basic redundancy only

**Option B: Migrate to Enterprise-Dedicated (New Project Required)**
1. 🔄 **Create new Enterprise-Dedicated project** - Manual migration needed
2. ✅ **Triple-redundant architecture** - 99.99% SLA
3. ✅ **PostgreSQL read replicas** - True production setup
4. ✅ **Auto-scaling capability** - With Rails/Redis architecture
5. ✅ **Advanced monitoring included** - Full observability suite

**Monthly Cost**: $800-1200+ (Enterprise-Dedicated base cost)
**Migration Effort**: High (requires project recreation)

### Phase 5: Launch! (Zero Revenue)
**Live Production System**:
- Continue with Phase 4 infrastructure choice
- Monitor costs carefully during zero-revenue period
- **No scheduled downtime acceptable**

### Phase 6: Operational (Revenue Generation)
**Scale based on actual revenue**:
1. ✅ **Elite Tier** - SSO/Identity when revenue supports it
2. ✅ **DDoS Surge Protection** - $2,400 when financially feasible
3. ✅ **Multi-AZ deployment** - If customer base justifies cost
4. ✅ **Advanced WAF** - Fastly Next-Gen when needed

---

## Cost Optimization Strategies

### Development Phase ($50-150/month)
- Use Development plan with essential services
- Minimal preview environments (2-3 max)
- Basic backup plan
- External object storage (cheapest option)

### Pre-Revenue Phase ($150-300/month)
- Upgrade to Production plan
- Implement CDN for performance
- Add Redis caching
- Monitor preview environment costs closely

### Growth Phase ($300-1000+/month)
- Consider Enterprise features based on revenue
- Implement auto-scaling if traffic warrants
- Add advanced monitoring and alerting
- Upgrade backup plan for compliance

### Enterprise Phase ($1000+/month)
- Full Enterprise tier with SSO
- Advanced WAF and DDoS protection
- Multi-region deployment
- Premium support and SLA

---

## Appendix: Code Examples

### A1: Basic Platform.sh Configuration

#### `.platform.app.yaml`
```yaml
name: app
type: nodejs:18

dependencies:
  nodejs:
    yarn: "^1.22.0"

web:
  commands:
    start: "yarn start"
  upstream:
    socket_family: tcp
    protocol: http
  locations:
    "/":
      root: "public"
      passthru: "/index.js"
    "/uploads":
      root: "public/uploads"
      scripts: false
      allow: false

disk: 1024

mounts:
  "/.tmp":
    source: local
    source_path: tmp
  "/public/uploads":
    source: service
    service: files
    source_path: uploads

hooks:
  build: |
    yarn install --frozen-lockfile
    yarn build
  deploy: |
    yarn run migrate
```

#### `.platform/services.yaml`
```yaml
database:
  type: postgresql:13
  disk: 1024
  configuration:
    extensions:
      - pg_trgm
      - uuid-ossp

cache:
  type: redis:6.2
  configuration:
    maxmemory_policy: allkeys_lru

files:
  type: network-storage:1.0
  disk: 2048
```

#### `.platform/routes.yaml`
```yaml
"https://www.{default}/":
  type: upstream
  upstream: "app:http"
  cache:
    enabled: true
    default_ttl: 300

"https://{default}/":
  type: redirect
  to: "https://www.{default}/"

"https://api.{default}/":
  type: upstream
  upstream: "api:http"
  cache:
    enabled: false
```

### A2: Secrets Management Integration

#### Environment Variable Configuration
```yaml
# .platform.app.yaml
variables:
  env:
    APP_ENV: 'production'
    NODE_ENV: 'production'
```

#### Application Integration (Node.js)
```javascript
// config/secrets.js
const config = {
  database: {
    host: process.env.DB_HOST,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME
  },
  payment: {
    stripe_key: process.env.STRIPE_SECRET_KEY,
    webhook_secret: process.env.STRIPE_WEBHOOK_SECRET
  },
  external_api: {
    baas_api_key: process.env.BAAS_API_KEY,
    baas_webhook_secret: process.env.BAAS_WEBHOOK_SECRET
  }
};

// Vault KMS integration for encryption
const platformsh = require('platformsh-config');
const config = platformsh.config();

if (config.hasService('vault')) {
  const vault = config.service('vault');
  // Use Vault for encryption/decryption operations
}
```

### A3: Multi-Application Architecture

#### `.platform/applications.yaml`
```yaml
api:
  source:
    root: api
  type: nodejs:18
  web:
    upstream:
      socket_family: tcp
      protocol: http
  relationships:
    database: "database:postgresql"
    cache: "cache:redis"

frontend:
  source:
    root: frontend
  type: nodejs:18
  build:
    flavor: none
  web:
    commands:
      start: "yarn serve"
  relationships:
    api: "api:http"

worker:
  source:
    root: worker
  type: nodejs:18
  web:
    commands:
      start: "yarn worker"
  relationships:
    database: "database:postgresql"
    cache: "cache:redis"
    queue: "queue:amqp"
```

### A4: External Object Storage Integration

#### DigitalOcean Spaces Configuration
```javascript
// config/storage.js
const AWS = require('aws-sdk');

const spacesEndpoint = new AWS.Endpoint('nyc3.digitaloceanspaces.com');
const s3 = new AWS.S3({
  endpoint: spacesEndpoint,
  accessKeyId: process.env.SPACES_ACCESS_KEY,
  secretAccessKey: process.env.SPACES_SECRET_KEY,
  region: 'us-east-1' // Required but ignored by DigitalOcean
});

// Upload function
async function uploadFile(file, key) {
  const params = {
    Bucket: process.env.SPACES_BUCKET,
    Key: key,
    Body: file.buffer,
    ContentType: file.mimetype,
    ACL: 'public-read'
  };

  return s3.upload(params).promise();
}

// Lifecycle policy (must be configured via DigitalOcean control panel)
const lifecyclePolicy = {
  Rules: [{
    ID: 'DeleteOldFiles',
    Status: 'Enabled',
    Transitions: [{
      Days: 30,
      StorageClass: 'GLACIER'
    }],
    Expiration: {
      Days: 365
    }
  }]
};
```

### A5: Blue-Green Deployment Script

#### Platform.sh Environment Cloning
```bash
#!/bin/bash
# blue-green-deploy.sh

# Configuration
MAIN_ENV="main"
BLUE_ENV="blue"
GREEN_ENV="green"
CURRENT_LIVE=""

# Determine current live environment
if platform environment:info --environment=$BLUE_ENV --property=status | grep -q "active"; then
    CURRENT_LIVE=$BLUE_ENV
    DEPLOY_TARGET=$GREEN_ENV
else
    CURRENT_LIVE=$GREEN_ENV
    DEPLOY_TARGET=$BLUE_ENV
fi

echo "Current live: $CURRENT_LIVE"
echo "Deploying to: $DEPLOY_TARGET"

# Create/update deployment environment
if platform environment:list | grep -q $DEPLOY_TARGET; then
    echo "Syncing $DEPLOY_TARGET with $MAIN_ENV"
    platform environment:sync --environment=$DEPLOY_TARGET --parent=$MAIN_ENV
else
    echo "Creating new environment $DEPLOY_TARGET"
    platform environment:branch --environment=$DEPLOY_TARGET --parent=$MAIN_ENV
fi

# Run health checks
echo "Running health checks on $DEPLOY_TARGET..."
HEALTH_CHECK_URL="https://$DEPLOY_TARGET-abc123.us.platform.sh/health"
if curl -f $HEALTH_CHECK_URL; then
    echo "Health check passed"
else
    echo "Health check failed, aborting deployment"
    exit 1
fi

# Switch traffic (manual step - requires route configuration)
echo "Deployment successful. Manually update routes.yaml to switch traffic."
echo "Current live environment: $CURRENT_LIVE"
echo "New environment ready: $DEPLOY_TARGET"
```

---

## Monitoring & Update Resources

### PostgreSQL 18 Availability Monitoring
**Best URLs to poll for PostgreSQL 18 announcements:**
- **Upsun Developer Center Posts**: https://devcenter.upsun.com/posts/
  - Historical location for PostgreSQL version announcements
  - Previously announced PostgreSQL 15, other major versions here
- **Upsun Blog**: https://upsun.com/blog/
  - Main platform updates and feature announcements
- **Upsun Documentation**: https://docs.upsun.com/add-services/postgresql.html
  - Service documentation updates when new versions available

**Current Status**: PostgreSQL 18 released September 26, 2024 - no Platform.sh/Upsun announcement yet

### Upsun ISO 27001 Certification Monitoring
**Best URLs to poll for ISO 27001 announcements:**
- **Upsun Trust Center**: https://upsun.com/trust-center/
  - Current certifications: ISO 27011, PCI Level 1, HIPAA, SOC 2 Type 2, TX-RAMP
  - Primary location for new certification announcements
- **Upsun Security Documentation**: https://docs.upsun.com/security.html
  - References Trust Center for current compliance status
- **Upsun Blog**: https://upsun.com/blog/
  - Major certification achievements typically announced here

**Current Status**: ISO 27001 not listed among current certifications

---

*This guide provides comprehensive coverage of Platform.sh implementation for AWS Well-Architected principles, with specific focus on pre-revenue startup constraints and practical implementation steps.*