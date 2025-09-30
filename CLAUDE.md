# Claude Code Configuration for Diagrams Repository

This repository contains system diagrams in various formats including Mermaid.js, PlantUML, and LucidChart exports.

## File Extensions
- `.mmd` - Mermaid.js diagrams
- `.puml` - PlantUML diagrams
- `.lucid` - LucidChart exports/references

## Common Commands

### Mermaid.js
```bash
# Install Mermaid CLI (if needed)
npm install -g @mermaid-js/mermaid-cli

# Generate SVG from Mermaid diagram
mmdc -i diagram.mmd -o diagram.svg

# Generate PNG from Mermaid diagram
mmdc -i diagram.mmd -o diagram.png
```

### PlantUML
```bash
# Generate diagram from PlantUML (requires Java and plantuml.jar)
java -jar plantuml.jar diagram.puml

# Generate SVG
java -jar plantuml.jar -tsvg diagram.puml
```

### Validation
```bash
# Validate Mermaid syntax
mmdc -i diagram.mmd --parseMMDFile

# Check all Mermaid files in directory
find . -name "*.mmd" -exec mmdc -i {} --parseMMDFile \;
```

## Directory Structure & File Purposes
Current organization with specific purposes:
```
/
├── images/                           # Exported PNG/SVG files from online tools
├── architecture.mmd                 # Working Mermaid (syntax-corrected, limited scope)
├── architecture-wellarchitected.mmd # MASTER architectural specification (pseudocode)
├── architecture-simple.mmd          # Simplified test version for Mermaid validation
├── MERMAID_TROUBLESHOOTING.md       # Comprehensive debugging guide
└── LUCIDCHART_BLUEPRINT.md          # Professional diagram manual construction guide
```

### **File Hierarchy & Usage:**
- **`architecture-wellarchitected.mmd`** = **SOURCE OF TRUTH** - Complete architectural specification
- **`LUCIDCHART_BLUEPRINT.md`** = **PRESENTATION GUIDE** - Manual construction for investors
- **`architecture.mmd`** = **WORKING DRAFT** - Syntax-validated but incomplete
- **`architecture-simple.mmd`** = **TEST HARNESS** - For validating Mermaid syntax changes

## Process Preferences & Lessons Learned

### Architecture Development Workflow (Refined Process)
1. **Create architectural specification** - `architecture-wellarchitected.mmd` as source of truth
2. **AWS Well-Architected audit** - Validate against all 5 pillars for FinTech compliance  
3. **Accept Mermaid limitations** - Use as specification language, not rendering tool
4. **Design LucidChart blueprint** - Manual construction guide with style system
5. **Build professional presentation** - Investor-ready diagrams with complete manual control
6. **Maintain bidirectional updates** - Specification → Blueprint → Presentation → Feedback → Specification

### **Key Insight: Separation of Concerns**
- **Logic/Structure** → Mermaid pseudocode (version controlled)
- **Visual Presentation** → LucidChart manual construction (hand-tweakable)
- **Process Documentation** → Blueprint markdown (repeatable instructions)

### Mermaid.js: Use Cases & Limitations

#### ✅ **Good For:**
- Architectural specifications and documentation
- Technical team communication
- Version-controlled architecture pseudocode
- Rapid iteration on logical structures

#### ❌ **Avoid For:**
- Investor presentations (layout algorithm failures)
- Complex nested architectures (architecture-beta type breaks spectacularly)
- Professional/business audience diagrams
- Anything requiring precise visual control
- **Production architecture documentation** (layout destroys meaning)

#### 🔧 **If You Must Use Mermaid:**
- Reference `MERMAID_TROUBLESHOOTING.md` for syntax issues
- Test incrementally with minimal examples
- Use `xxd` and `sed` for character-level debugging
- Consider it "architectural pseudocode" not final output
- **Accept that complex nested architectures will not render properly** - this is not a failure on your part

#### 🚨 **Critical Limitation: Nested Architecture Layout**
**The architecture-beta layout algorithm fundamentally fails with proper hierarchical nesting:**
- Container boundaries overlap instead of nesting properly
- Services scatter in vertical columns instead of logical groupings
- Connection lines create visual chaos instead of clear flows
- **Result**: Completely unusable for professional presentation

**This is why our workflow separates specification (Mermaid) from presentation (LucidChart)**

### Tool Selection Guidelines

#### For **Technical Documentation**: 
- Mermaid (with syntax vigilance) - `architecture-wellarchitected.mmd`
- Store as `.mmd` for version control and team communication
- Don't worry about rendering complex nested architectures

#### For **Business Presentations**:
- LucidChart (manual layout control) with Styles system
- Export as high-res PNG/PDF for investor decks
- Use blueprint methodology for consistent, repeatable results

#### For **Complex Architecture**:
- Start: Mermaid specification (accept it won't render)
- Validate: Well-Architected principles compliance
- Blueprint: Manual construction guide with style mapping
- Present: LucidChart professional version with full control

## LucidChart Integration Patterns

### **Styles System for Consistent Visual Taxonomy**
Use LucidChart's fixed style names mapped to architectural responsibilities:

```
Primary → Platform-provided services (green borders/fills)
Secondary → Shared responsibility (orange borders/fills)  
Accent → You implement (blue borders/fills)
Highlight → Container boundaries (gray dashed borders)
Success → External users/clients (blue-gray styling)
Error → External services/partners (gray dotted borders)
Default → Connection labels and annotations
```

### **Blueprint Construction Methodology**
1. **Configure styles first** - Set up all 7 styles with consistent colors/borders
2. **Build containers first** - Create hierarchy with Highlight style (boundaries)
3. **Add services by responsibility** - Apply Primary/Secondary/Accent styles consistently  
4. **Layer connections last** - Different arrow weights for different flow types
5. **Add legend with style samples** - Visual reference for responsibility mapping

### **Style Configuration Template**
For company branding consistency:
- **Text color**: `#253D6E` (company blue) across all styles
- **Border styles**: Solid (services), Dashed (containers), Dotted (external)
- **Fill colors**: Very light tints that don't overwhelm text
- **Border weights**: 2px (services), 3px (containers)

## FinTech Architecture Patterns

### **Critical FinTech Requirements**
- **Bidirectional partner integration** - Both outbound API calls and inbound webhooks
- **Webhook security isolation** - Separate ingress gateway for partner callbacks
- **Multi-AZ reliability** - All critical components across availability zones
- **Proper secrets management** - HSM/KMS integration for sensitive data
- **Compliance-ready monitoring** - Centralized logging and audit trails

### **Well-Architected Validation Checklist**
Use this for architectural reviews:

**Security Pillar:**
- [ ] Defense in depth (multiple security layers)
- [ ] Separate webhook vs. user API ingress  
- [ ] Proper secrets management and rotation
- [ ] Network isolation (public/private/data subnets)

**Reliability Pillar:**
- [ ] Multi-AZ deployment for critical components
- [ ] Database replication and automated backups
- [ ] Dead letter queues for message processing
- [ ] Health checks and auto-recovery

**Performance Efficiency:**
- [ ] Auto-scaling groups for variable load
- [ ] Proper caching strategies
- [ ] Read replicas for database performance

**Operational Excellence:**
- [ ] CI/CD pipeline with preview environments
- [ ] Infrastructure as Code
- [ ] Centralized monitoring and alerting
- [ ] Blue-green deployment capability

**Cost Optimization:**
- [ ] Resource scheduling and lifecycle policies
- [ ] Right-sizing based on actual usage patterns

### Quality Standards

#### Architecture Diagrams Must Include:
- **Security boundaries** - Clear edge, network, and data isolation
- **Reliability patterns** - Multi-AZ, replication, backup strategies  
- **Bidirectional flows** - Both outbound calls and inbound webhooks for partners
- **Operational components** - Monitoring, logging, CI/CD
- **Responsibility delineation** - Platform vs. You vs. Shared (color-coded)
- **Data flow clarity** - User journey and external integrations

#### Presentation Requirements:
- **Investor-ready** - Professional styling and clear value proposition
- **Hand-tweakable** - Manual layout control for storytelling
- **Layered complexity** - Simple overview, detailed technical slides
- **Color-coded responsibilities** - Visual responsibility mapping

### Debugging Practices

#### For Mermaid Issues:
```bash
# Find exact error location
xxd -s OFFSET -l 30 diagram.mmd

# Clean common problematic characters  
sed -i '' 's/ - / /g; s/&/and/g; s|/| |g' diagram.mmd

# Test incrementally
head -20 diagram.mmd > test.mmd  # Test partial diagram
```

#### Architecture Validation:
- AWS Well-Architected Framework checklist
- FinTech security requirements review
- Multi-AZ and backup strategy verification
- External integration security audit

## External Integration Patterns (Learned)

### **Webhook Architecture Best Practices**
- **Separate webhook gateway** - Don't mix with user-facing API gateway
- **Dedicated ingress path** - External partners → WAF → Webhook Gateway → Backend
- **Different authentication** - API keys for webhooks vs. user tokens for APIs
- **Isolated monitoring** - Separate alerts and metrics for partner integrations
- **Rate limiting separation** - Different policies for partner vs. user traffic

### **Bidirectional FinTech Integration**
Required for production FinTech systems:
- **Outbound**: Your system calls partner APIs (BaaS, TRaaS) 
- **Inbound**: Partner systems call your webhooks (trade execution, tax form ready)
- **Security isolation**: Different network paths and authentication methods
- **Monitoring coverage**: Both directions must be monitored and alerted

### Context Management & Documentation
- **Capture lessons immediately** - Update CLAUDE.md before context compaction
- **Use TodoWrite for complex workflows** - Track multi-step architectural changes
- **Separate concerns cleanly** - Logic (Mermaid) vs. Presentation (LucidChart) vs. Process (Blueprint)
- **Version control architectural decisions** - Specification files track evolution over time
- **Document tool limitations and workarounds** - Save future time and frustration

### Workflow Optimization Patterns
- **File purpose clarity** - Each file has specific role in the workflow
- **Style system leverage** - Use LucidChart constraints to create consistency
- **Blueprint methodology** - Repeatable process for professional diagram creation
- **Well-Architected validation** - Systematic compliance checking for FinTech requirements

---

# Infrastructure Planning & Vendor Evaluation Methodology

*Patterns and insights learned from comprehensive Platform.sh evaluation and multi-application architecture design*

## Infrastructure Planning Methodology

### **Well-Architected Principles as Framework**
1. **Start with AWS Well-Architected principles** as universal framework
2. **Map each pillar to specific vendor capabilities** and limitations
3. **Identify "batteries included" vs custom implementation** requirements
4. **Create phased implementation roadmap** aligned with business development stages
5. **Model costs from pre-revenue perspective** through operational scale
6. **Research vendor-specific limitations early** (migration restrictions, tier locks)
7. **Validate compliance requirements** against vendor certifications and capabilities

### **Vendor Evaluation Process**
1. **Service-by-service capability mapping** with AWS equivalents
2. **Pricing structure analysis** including hidden costs and tier requirements
3. **Multi-application architecture support** evaluation
4. **Security isolation capabilities** assessment
5. **Scaling limitations and requirements** identification
6. **Migration and upgrade path** constraints
7. **Future-proofing considerations** (version support, roadmap alignment)

### **Documentation Standards for Infrastructure Planning**
- **Comprehensive implementation guides** with practical code examples
- **Service responsibility matrix** (Platform vs Shared vs Your Implementation)
- **Phased cost modeling** with business stage alignment
- **Configuration examples** for each service and integration
- **Limitation documentation** with workaround strategies
- **Polling locations** for vendor updates and announcements
- **Architecture decision records** with rationale and alternatives

## Multi-Application Architecture Patterns

### **"Principle of Least Privilege" Implementation**
**Core Philosophy**: Each service should see only its required data, secrets, cache, and services

**Implementation Layers**:
1. **Database Isolation**: Service-specific databases with endpoint-based access control
2. **Secret Segregation**: Vault endpoints providing isolated cryptographic operations
3. **Cache Separation**: Redis database numbers or separate cache services per application
4. **Environment Isolation**: Application-specific environment variables and configuration
5. **Service Access Control**: Relationship-based service access with explicit permissions

### **Multi-Service Architecture Benefits**
- **Security**: Complete isolation between customer-facing, partner-facing, and core services
- **Scalability**: Independent scaling based on service-specific load patterns
- **Maintainability**: Clear separation of concerns and development responsibilities
- **Compliance**: Audit-friendly access controls and data segregation
- **Cost Optimization**: Shared infrastructure with isolated application layers

### **Technology Stack Considerations**
- **Core Business Logic**: Ruby on Rails for comprehensive business rules and data modeling
- **Customer API Layer**: Node.js/TypeScript for GraphQL and high-performance client interactions
- **Partner Integration Layer**: Node.js/TypeScript for external API abstraction and security
- **Session Management**: Redis-based stateless architecture enabling horizontal scaling
- **Database Strategy**: PostgreSQL with service-specific databases for data isolation

## Platform.sh Specific Insights

### **"Golden Path" Services**
**Excellent Native Support**:
- **Multi-application architecture** via `.platform/applications.yaml`
- **Secret segregation** through Vault endpoint-based access control
- **Database isolation** using PostgreSQL endpoints and service-specific databases
- **CI/CD integration** with Git-based workflows and preview environments
- **Infrastructure as Code** through declarative YAML configuration

**Requires Workarounds**:
- **Redis database isolation** - Application-level database number selection
- **Object storage** - External services required (DigitalOcean Spaces, AWS S3)
- **Blue-green deployment** - Manual implementation using environment cloning

### **Cost Architecture Insights**
**Pricing Reality**:
- **Phase 0**: $22/month minimum (€20) - proof of concept only
- **Phase 1**: $50-80/month - realistic development with adequate resources
- **Phase 2**: $100-150/month - production-tier with CDN and monitoring
- **Phase 3**: $200-300/month - enhanced capabilities for real user testing
- **Phase 4**: $400-500/month (Standard) or $800-1200/month (Enterprise-Dedicated)

**Critical Cost Considerations**:
- **Euro-based pricing** with global consistency (no US vs UK differences)
- **Enterprise-Dedicated migration** requires new project creation (cannot upgrade existing)
- **Multi-application scaling** approximately 1.5-2x single-service costs
- **Advanced features** (monitoring, SSO, auto-scaling) locked behind expensive tiers

### **Limitations and Workarounds**
**Critical Limitations**:
- **No S3-equivalent object storage** - external services required
- **Enterprise-Dedicated migration impossible** - new project required
- **Basic monitoring on standard tiers** - external tools needed for pre-revenue phase
- **Redis endpoint isolation unsupported** - application-level database selection required

**Effective Workarounds**:
- **Static asset handling** through Fastly CDN integration
- **Redis database isolation** via environment variables and connection strings
- **External monitoring** with New Relic/Datadog free tiers during pre-revenue phase
- **Object storage** with DigitalOcean Spaces ($5/month) for basic needs

## Business-Aligned Development Phases

### **6-Phase Development Model**
1. **Phase 0**: Basic Infrastructure Setup ($22/month) - Minimum viable platform
2. **Phase 1**: Dev Phase ($50-80/month) - Full development environment
3. **Phase 2**: Sandbox Phase ($100-150/month) - Demo environment with fake data
4. **Phase 3**: Alpha Testing Phase ($200-300/month) - Limited real users, real effects
5. **Phase 4**: Pre Go-Live ($400-1200/month) - Production-equivalent infrastructure
6. **Phase 5+**: Launch & Operational - Revenue-based scaling

### **Downtime Tolerance by Phase**
- **Phases 0-3**: Scheduled maintenance acceptable
- **Phase 4**: Announced maintenance windows only
- **Phase 5+**: No scheduled downtime acceptable

### **Infrastructure Decision Points**
**Phase 3 → 4 Critical Decision**:
- **Standard Path**: Continue on Enhanced Standard tier (~$400-500/month)
- **Enterprise Path**: Create new Enterprise-Dedicated project (~$800-1200/month)
- **Migration Effort**: High for Enterprise-Dedicated (complete project recreation)
- **Capabilities Trade-off**: Read replicas and auto-scaling vs cost and migration complexity

## Architectural Preferences and Patterns

### **Core Architecture Values**
1. **"Principle of Least Privilege"** - Highest priority security consideration
2. **Simple Configuration** - Prefer declarative YAML over complex custom code
3. **Enterprise Security from Day One** - FinTech compliance requirements
4. **Cost-Conscious Scaling** - Align infrastructure costs with business development
5. **PostgreSQL Preference** - Specifically PostgreSQL, not MySQL/MariaDB alternatives
6. **Complete Service Isolation** - Data, secrets, cache, and environment segregation

### **Investigation and Decision-Making Patterns**
**Research Methodology**:
- **Comprehensive investigation** before architectural decisions
- **Step-by-step topic exploration** with follow-up questions
- **Understanding limitations upfront** rather than discovering them later
- **Both technical excellence and business pragmatism** in evaluation criteria
- **Detailed documentation** with practical implementation examples

**Working Style Preferences**:
- **Thorough option evaluation** with clear tradeoff analysis
- **Methodical progression** through related technical topics
- **Practical implementation focus** with real configuration examples
- **Future-proofing considerations** (polling locations, upgrade paths)
- **Cost modeling alignment** with business development phases

### **Documentation Requirements**
**Essential Documentation Elements**:
- **Complete configuration examples** for each service and integration
- **Service responsibility matrices** clearly defining what's provided vs implemented
- **Cost breakdown** by development phase with realistic resource requirements
- **Limitation documentation** with workaround strategies
- **Polling locations** for vendor updates (PostgreSQL 18, ISO 27001, etc.)
- **Architecture decision records** with rationale and alternative considerations

**Code Example Standards**:
- **Multiple language examples** (Node.js, Ruby, bash) where applicable
- **Environment-specific configuration** showing dev/staging/production differences
- **Security-focused implementation** demonstrating isolation and least privilege
- **Practical deployment examples** with real file locations and relationship configurations

### **Documentation Refactoring Patterns**
**Challenge**: Transform verbose, expository documentation into focused, actionable references

**Methodology Discovered**:
1. **Preserve critical technical differences** - unique value propositions and architectural distinctions
2. **Extract actionable commands** - focus on copy-paste ready instructions
3. **Maintain essential context** - keep explanatory content that aids understanding/troubleshooting
4. **Organize by workflow** - logical progression from setup through cleanup
5. **Preserve monitoring resources** - GitHub links, update sources, version tracking
6. **Eliminate narrative bloat** - remove lengthy background explanations and motivation

**Key Insight**: **"Reference documents should optimize for re-use, not first-time reading"**
- Prioritize quick lookup over comprehensive explanation
- Structure for scanning and finding specific commands
- Include just enough context to avoid cargo-cult copying
- Preserve future-proofing links more than historical context

**Quality Metrics for Actionable Documentation**:
- **Completeness**: Full operational lifecycle coverage
- **Scannability**: Clear section headers and command groupings
- **Copy-paste ready**: Commands that work without modification
- **Future-proofed**: Monitoring locations for updates and changes
- **Self-contained**: No external dependencies for core use cases

## Key Session Insights

### **Platform.sh Multi-Application Architecture**
**Game-Changing Discovery**: Platform.sh's endpoint-based isolation model provides **enterprise-grade security architecture** through simple YAML configuration:
- **Vault endpoints** for secret segregation
- **PostgreSQL endpoints** for database isolation
- **Application-specific environment variables** for configuration isolation
- **Service relationship control** for access management

**Cost-Effectiveness**: Complete "principle of least privilege" architecture achievable from **$22/month** foundation, scaling naturally with business growth.

### **Redis Database Isolation Insight**
**Limitation Discovery**: Platform.sh Redis doesn't support endpoint-based database isolation
**Elegant Workaround**: Redis URI pattern with database numbers (`redis://host:port/dbnum`) provides equivalent isolation through application-level configuration
**Implementation**: Environment variables + connection string modification = complete cache isolation

### **Infrastructure Planning Evolution**
**From**: Generic cloud architecture patterns
**To**: Vendor-specific capability mapping with business-aligned phasing
**Result**: Realistic implementation roadmap with accurate cost modeling and limitation awareness

**Key Insight**: The combination of AWS Well-Architected principles + vendor-specific capabilities + business development phases + compliance requirements + cost modeling creates a comprehensive infrastructure planning methodology that balances technical excellence, regulatory compliance, and startup pragmatism.

### **Compliance-Driven Architecture Patterns**
**Critical Discovery**: **Auditability is a first-class architectural requirement** for FinTech, not an afterthought
- **Inter-service communication logging** is essential for regulatory compliance but often missing from platform offerings
- **Platform limitations can drive better solutions**: Platform.sh's lack of automatic inter-service logging led to application-level implementation providing MORE control
- **Progressive compliance strategy**: Build compliance-ready foundation from Phase 1, evolve external integration as revenue scales

**Application-Level Audit Logging Benefits**:
- **Complete control** over what's logged and correlation tracking
- **Zero additional platform costs** during pre-revenue phases
- **PII redaction at source** (not post-processing) for true compliance
- **Structured JSON logging** with standardized fields across all services

### **Cost-Effective External Service Evaluation**
**Vendor Tier Assessment**: Distinguish between "top-tier" expensive services vs startup-appropriate alternatives
- **Budget-friendly options** ($3-79/month): LogDNA, Papertrail, Loggly
- **Mid-tier solutions** ($100-300/month): New Relic, Elastic Cloud, Grafana Loki
- **Enterprise solutions** ($400+/month): Datadog, Splunk for full-scale operations

**Key Pattern**: Always research multiple vendor tiers when evaluating external services - startup needs often align with mid-tier capabilities at fraction of enterprise costs

### **Compliance-Driven Architecture Methodology**
**New Framework Discovered**: FinTech architecture requires **compliance-first thinking** where regulatory requirements drive technical decisions:

1. **Auditability Assessment**: Evaluate platform audit logging capabilities early in vendor assessment
2. **Progressive Compliance Strategy**: Build compliance-ready foundations that scale cost-effectively
3. **Application-Level Control**: Sometimes platform limitations lead to better, more controlled solutions
4. **Correlation Architecture**: Design request tracking across all service boundaries from day one
5. **PII Protection at Source**: Implement data redaction before logging, never post-processing
6. **Retention Planning**: Consider long-term storage requirements in initial architecture decisions

**Performance vs Compliance Balance**:
- **Structured logging standards**: JSON with standardized fields across all services
- **Log volume optimization**: Sampling strategies for high-traffic scenarios
- **Async logging patterns**: Background processing for non-critical audit entries
- **Hot/cold storage**: Recent logs accessible, older logs archived for compliance

**Cost-Tier Vendor Strategy**:
- **Always research multiple tiers**: Budget → Mid-tier → Enterprise options
- **Startup-appropriate services**: Often mid-tier provides needed compliance features
- **Progressive scaling**: Start with budget options, upgrade as revenue supports
- **Avoid enterprise lock-in**: Maintain ability to switch vendors as needs evolve

---

# Context for Future Sessions

## User Architecture Values & Preferences
- **"Principle of least privilege"** is highest security priority
- **PostgreSQL preference** (not MySQL/MariaDB)
- **Simple configuration over complexity** (declarative YAML preferred)
- **Complete service isolation** across data/secrets/cache/environment layers
- **Business-aligned cost scaling** with development phases
- **Enterprise security from day one** for FinTech compliance
- **Auditability as architectural requirement** - inter-service logging essential
- **Progressive compliance implementation** - build foundation early, scale external services with revenue

## Technology Stack Decisions
- **Core Business Logic**: Ruby on Rails
- **Customer API Layer**: Node.js/TypeScript with GraphQL
- **Partner Integration Layer**: Node.js/TypeScript for external APIs
- **Session Management**: Redis-based stateless architecture
- **Database Strategy**: PostgreSQL with service-specific databases
- **Audit Strategy**: Application-level structured logging with correlation IDs across all service boundaries
- **Compliance Strategy**: PII redaction at source, structured JSON logging, 1+ year retention planning

## Platform.sh Architecture Insights
- **Multi-application support**: Excellent via `.platform/applications.yaml`
- **Secret isolation**: Vault endpoint-based segregation works perfectly
- **Database isolation**: PostgreSQL endpoints enable complete data separation
- **Cache isolation**: Redis requires application-level database number selection
- **Audit logging limitation**: No automatic inter-service request/response logging - requires application-level implementation
- **Cost scaling**: $22 → $50-80 → $100-150 → $200-300 → $400-1200/month by phase
- **Critical limitation**: Enterprise-Dedicated migration requires new project creation
- **External logging**: Enterprise/Elite tier required for log forwarding ($145+/month)
- **Compliance gap**: 100MB log trimming insufficient for FinTech retention requirements

## Investigation & Working Style Patterns
- **Comprehensive research** before architectural decisions
- **Step-by-step exploration** with follow-up questions revealing deeper insights
- **Practical implementation focus** with real configuration examples
- **Both technical excellence and business pragmatism** in evaluation
- **Detailed documentation** with code examples and polling locations for updates
- **Compliance-first thinking** - consider regulatory requirements as architectural drivers
- **Progressive implementation strategy** - build foundations that scale with business phases
- **Cost-tier vendor evaluation** - always research budget-friendly alternatives to enterprise services
- **Platform limitation assessment** - understand what's NOT provided as early as possible
- **Application-level control preference** - sometimes custom implementation provides better compliance than platform features
- **Documentation refactoring methodology** - transform verbose, incomplete guides into focused, actionable HOWTOs
- **Exposition vs actionability balance** - preserve valuable context while ruthlessly eliminating bloat
- **Reference document optimization** - organize by workflow (install → configure → operate → cleanup) rather than narrative structure

---

# Git Workflow & Development Standards

## Mandatory Git Practices

### **Merge Strategy**
- **NO SQUASH MERGES** - Always retain full git history
- **Always create merge commits** - Maintain coherent project timeline
- **Preserve commit granularity** - Individual commits tell the development story

### **Branch Management**
- **Never merge `main` into feature branch** - This pollutes history
- **Always rebase feature branch atop `main`** before merging
- **Feature branch must rebase cleanly** - Inability to rebase indicates deeper problems
- **Fix conflicts during rebase** - Never merge with unresolved integration issues

### **Development Standards**
- **Clean git usage is a core competency** - Assess developers on git proficiency
- **Coherent history is mandatory** - Future developers must understand project evolution
- **Rebase failure is a blocking issue** - Must be resolved before proceeding

### **Workflow Pattern**
```bash
# Correct feature branch workflow:
git checkout main
git pull origin main
git checkout feature-branch
git rebase main                    # Must succeed cleanly
git push origin feature-branch
# Create PR/MR with merge commit (no squash)
```

**Key Principle**: Git history reflects development discipline and team coordination. Clean rebasing demonstrates proper branch hygiene and conflict resolution skills.