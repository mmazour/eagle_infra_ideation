# Mermaid Architecture Diagrams Troubleshooting Guide

This document captures lessons learned from debugging Mermaid `architecture-beta` diagrams and provides systematic approaches to fixing common issues.

## Quick Reference: Common Problems & Solutions

### 1. **Parsing Errors with Square Brackets `[` `]`**
**Problem**: `unexpected character: ->[<- at offset: XXX`  
**Cause**: Hyphens inside service title brackets confuse the parser  
**Solution**: Remove all hyphens from inside `[title]` brackets
```diff
- service cdn(server)[CDN + TLS + Basic DDoS - Platform] in edge
+ service cdn(server)[CDN TLS Basic DDoS Platform] in edge
```

### 2. **Invalid Icons**
**Problem**: Custom icon names cause parsing failures  
**Valid icons only**: `cloud`, `database`, `disk`, `internet`, `server`  
**Solution**: Replace all custom icons with valid defaults
```diff
- service clients(users)[Clients] in edge
+ service clients(server)[Clients] in edge
```

### 3. **Special Characters in Titles**
**Problem**: Unicode, emojis, and punctuation break parsing  
**Solution**: Remove or replace problematic characters
```bash
# Remove emojis, ampersands, plus signs, slashes
sed -i '' 's/🟢\|🟡\|🟠//g; s/&/and/g; s/+/ /g; s|/| |g' diagram.mmd
```

### 4. **Connection Syntax Errors**
**Problem**: `Expecting token of type 'ARROW_DIRECTION' but found 'servicename'`  
**Correct format**: `service1:direction -- direction:service2`  
**Wrong format**: `service1:direction -- service2:direction`
```diff
- clients:B -- cdn:T
+ clients:B -- T:cdn
```

### 5. **Compound Words with Hyphens**
**Problem**: Words like `multi-zone`, `break-glass` in titles cause issues  
**Solution**: Remove hyphens from compound words
```bash
sed -i '' 's/multi-zone/multizone/g; s/break-glass/breakglass/g' diagram.mmd
```

## Systematic Debugging Methodology

### Phase 1: Isolate the Problem
1. **Start minimal**: Create a test file with just basic structure
```mermaid
---
title: Test
---
architecture-beta
    service test(server)[Test Service]
```

2. **Add incrementally**: Add elements one by one until it breaks
3. **Use offset information**: Error offset numbers help locate exact problem areas
```bash
# Find character at specific offset
dd if=diagram.mmd bs=1 skip=331 count=10 2>/dev/null
```

### Phase 2: Fix Character Issues
```bash
# Systematic cleanup with sed
sed -i '' \
  -e 's/🟢\|🟡\|🟠//g' \
  -e 's/&/and/g' \
  -e 's/+/ /g' \
  -e 's|/| |g' \
  -e 's/ - / /g' \
  -e 's/multi-zone/multizone/g' \
  -e 's/break-glass/breakglass/g' \
  diagram.mmd
```

### Phase 3: Fix Structure Issues
1. **Icons**: Replace all with: `server`, `cloud`, `database`, `disk`, `internet`
2. **Connections**: Use format `service1:dir -- dir:service2`

## Diagnostic Tools & Commands

### Character Analysis
```bash
# Hex dump to find problematic characters
xxd -s 320 -l 30 diagram.mmd

# Find specific patterns
grep -n '\[.*-.*\]' diagram.mmd  # Hyphens in brackets
grep -n '[🟢🟡🟠&+/]' diagram.mmd  # Special characters
```

### Testing Workflow
```bash
# 1. Test minimal structure
echo -e "---\ntitle: Test\n---\narchitecture-beta\n    service test(server)[Test]" > test.mmd

# 2. Test connections
echo -e "    service a(server)[A]\n    service b(server)[B]\n    a:B -- T:b" >> test.mmd

# 3. Test incrementally with parts of main diagram
head -20 main.mmd > test-partial.mmd
```

## Architecture-Beta Specific Rules

### Service Definition Syntax
```mermaid
service {id}({icon})[{title}] in {group}
```
- `{icon}` must be one of: `cloud`, `database`, `disk`, `internet`, `server`
- `{title}` cannot contain: hyphens, emojis, special Unicode, `&`, `+`, `/`
- Compound words: use `multizone` not `multi-zone`

### Group Definition Syntax
```mermaid
group {id}({icon})[{title}]
```
- Same icon and title restrictions as services

### Connection Syntax
```mermaid
{service1}:{T|B|L|R} -- {T|B|L|R}:{service2}
```
- Directions: `T`=top, `B`=bottom, `L`=left, `R`=right
- Optional arrows: `-->` or `<--`

## Error Pattern Recognition

| Error Message | Likely Cause | Solution |
|---------------|--------------|----------|
| `unexpected character: ->[<-` | Hyphens in service titles | Remove hyphens from `[title]` |
| `Expecting token of type 'ARROW_DIRECTION'` | Wrong connection syntax | Fix to `service:dir -- dir:service` |
| `but found: 'CDN'` followed by connection errors | Parser confused by title content | Simplify service titles |

## Prevention Checklist

Before creating new diagrams:
- [ ] Use only valid icons (`server`, `cloud`, `database`, `disk`, `internet`)
- [ ] Avoid hyphens in service/group titles
- [ ] Avoid emojis, Unicode symbols, `&`, `+`, `/`
- [ ] Use correct connection syntax: `service1:dir -- dir:service2`
- [ ] Test incrementally as you build

## Tools Integration

### Claude Code CLAUDE.md Integration
Add to your `CLAUDE.md`:
```bash
# Validate Mermaid architecture diagram
mmdc -i diagram.mmd --parseMMDFile

# Clean common issues
sed -i '' 's/ - / /g; s/&/and/g; s|/| |g' diagram.mmd
```

---

*This is a living document. Add new discoveries and solutions as you encounter them.*