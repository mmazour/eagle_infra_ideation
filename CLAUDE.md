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