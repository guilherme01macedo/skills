# Deployment Guide

## Installing the Skill

To install this skill in Claude Code, copy all files to your Claude skills directory:

```bash
# For Claude Code
cp -r uiux_playwright_auditor ~/.claude/skills/

# Verify installation
ls ~/.claude/skills/uiux_playwright_auditor/
```

## Directory Structure

```
uiux_playwright_auditor/
├── SKILL.md                      # Main skill (497 lines, <500 limit)
├── README.md                     # Complete documentation
├── references/                   # Framework documentation
│   ├── nielsen-heuristics.md     # Nielsen's 10 Usability Heuristics
│   ├── wcag-guidelines.md        # WCAG 2.1 Guidelines
│   ├── mobile-ux.md              # Mobile UX best practices
│   ├── anti-patterns.md          # Common UI/UX mistakes
│   ├── performance-ux.md         # Performance impact on UX
│   └── responsive-checks.md      # Responsive testing matrix
└── examples/
    └── example-report.md         # Sample audit report
```

## Skill Activation

The skill activates when you say:
- "Audit this website"
- "Review UI/UX of [URL]"
- "Check usability"
- "Evaluate accessibility"
- "Test responsiveness"
- Mentions of "Nielsen heuristics" or "WCAG compliance"

## Prerequisites

### Required Tools
- **Playwright MCP plugin** (for browser automation)
  - Provides browser navigation, snapshots, interaction tools
  - Should be pre-installed in Claude Code

### Optional but Recommended
- Modern browser installed (Chrome, Firefox, or Safari)
- Internet connection for auditing websites

## Verification

Test the skill installation:

```bash
# In Claude Code, ask:
"What skills do I have for UI/UX auditing?"

# Should list: uiux-playwright-auditor

# Test run:
"Audit the homepage at https://example.com"
```

## File Sizes

- **SKILL.md**: 16KB (497 lines - under 500 limit ✓)
- **References**: 76KB total (6 files)
- **Examples**: 12KB
- **Total**: ~104KB

## Line Counts

- SKILL.md: 497 lines
- References: ~2,000 lines
- Examples: ~800 lines
- **Total**: ~3,300 lines

## Version

- **Created**: 2026-03-24
- **Framework Version**: Nielsen (1994), WCAG 2.1 (2018)
- **Tested**: Baseline comparison completed ✓
- **Status**: Production-ready

## Support

For issues or questions:
1. Check README.md for usage examples
2. Review examples/example-report.md for output format
3. Consult references/ for framework details

## License

This skill is built on established frameworks:
- Nielsen's Usability Heuristics (Jakob Nielsen, 1994)
- WCAG 2.1 (W3C, 2018)
- Apple Human Interface Guidelines
- Material Design Guidelines

All framework references properly attributed in documentation.
