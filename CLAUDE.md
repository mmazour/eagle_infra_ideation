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

## Directory Structure
Current organization:
```
/
├── images/                    # Exported PNG/SVG files from online tools
├── architecture.mmd          # Working Mermaid diagram (syntax-corrected)
├── architecture-wellarchitected.mmd  # Architectural specification (pseudocode)
├── MERMAID_TROUBLESHOOTING.md      # Comprehensive debugging guide
└── LUCIDCHART_BLUEPRINT.md         # Professional diagram creation guide
```

## Process Preferences & Lessons Learned

### Architecture Development Workflow
1. **Start with architectural specification** - Create logical structure first
2. **AWS Well-Architected audit** - Ensure production FinTech compliance  
3. **Architectural pseudocode** - Use Mermaid syntax as specification language
4. **Professional visualization** - LucidChart for investor presentations

### Mermaid.js: Use Cases & Limitations

#### ✅ **Good For:**
- Architectural specifications and documentation
- Technical team communication
- Version-controlled architecture pseudocode
- Rapid iteration on logical structures

#### ❌ **Avoid For:**
- Investor presentations (layout algorithm failures)
- Complex nested architectures (architecture-beta type)
- Professional/business audience diagrams
- Anything requiring precise visual control

#### 🔧 **If You Must Use Mermaid:**
- Reference `MERMAID_TROUBLESHOOTING.md` for syntax issues
- Test incrementally with minimal examples
- Use `xxd` and `sed` for character-level debugging
- Consider it "architectural pseudocode" not final output

### Tool Selection Guidelines

#### For **Technical Documentation**: 
- Mermaid (with syntax vigilance)
- Store as `.mmd` for version control

#### For **Business Presentations**:
- LucidChart (manual layout control)
- Export as high-res PNG/PDF

#### For **Complex Architecture**:
- Start: Mermaid specification
- Validate: Well-Architected principles  
- Present: LucidChart professional version

### Quality Standards

#### Architecture Diagrams Must Include:
- **Security boundaries** - Clear edge, network, and data isolation
- **Reliability patterns** - Multi-AZ, replication, backup strategies
- **Operational components** - Monitoring, logging, CI/CD
- **Responsibility delineation** - Platform vs. You vs. Shared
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

### Context Management
- Capture lessons in CLAUDE.md before context compaction
- Use TodoWrite for complex multi-step processes
- Document process improvements and tool limitations
- Maintain architectural specifications separately from visual diagrams