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
Organize diagrams by system/component:
```
/
├── architecture/     # High-level system architecture
├── components/       # Component diagrams
├── flows/           # Process and data flows
├── sequences/       # Sequence diagrams
└── exports/         # Generated images and exports
```