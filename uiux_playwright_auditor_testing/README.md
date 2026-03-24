# UI/UX Playwright Auditor Skill

## Overview

A comprehensive skill for conducting systematic UI/UX audits using Playwright browser automation. Combines automated accessibility checks with structured heuristic evaluation (Nielsen + WCAG) across multiple viewports.

## What This Skill Does

1. **Structured Workflow**: Guides through 5 phases from planning to reporting
2. **Framework-Based**: Applies Nielsen's 10 Usability Heuristics and WCAG 2.1 systematically
3. **Multi-Viewport Testing**: Tests desktop (1920×1080) and mobile (375×667) by default
4. **Evidence-Based**: Requires specific findings tied to concrete elements with proof
5. **Standardized Output**: Consistent report format with severity ratings and recommendations
6. **User Permission System**: Asks before testing sensitive actions (logout, delete, payment)

## File Structure

```
uiux_playwright_auditor/
├── SKILL.md (497 lines - main workflow)
├── references/
│   ├── nielsen-heuristics.md (10 usability heuristics with examples)
│   ├── wcag-guidelines.md (WCAG 2.1 Level A & AA criteria)
│   ├── mobile-ux.md (Mobile-specific design guidelines)
│   ├── anti-patterns.md (Common UI/UX mistakes catalog)
│   ├── performance-ux.md (Performance impact on UX)
│   └── responsive-checks.md (Responsive testing matrix)
└── examples/
    └── example-report.md (Complete sample audit)
```

## How to Use

### Triggering the Skill

The skill activates when you say:
- "Audit this website"
- "Review the UI/UX of [URL]"
- "Check usability of this app"
- "Evaluate accessibility"
- "Test responsiveness"
- "Apply Nielsen heuristics to [URL]"
- "Check WCAG compliance"

### Typical Workflow

1. **You provide a URL**
2. **Skill guides through Phase 1 (Planning)**:
   - Confirms viewports to test
   - Sets exploration limits
   - Handles authentication if needed
   - Identifies sensitive actions and asks permission
3. **Automated testing runs**:
   - Desktop viewport audit
   - Mobile viewport audit
   - Responsive comparison
4. **Framework evaluation**:
   - All 10 Nielsen heuristics checked explicitly
   - WCAG POUR principles verified
5. **Report generated** using standardized template

### Example Usage

```
You: "Audit the UI/UX of https://example.com"

Claude: [Activates uiux-playwright-auditor skill]

Phase 1: Planning & Discovery
- URL: https://example.com
- Viewports: Desktop (1920×1080) + Mobile (375×667)
- Max depth: 3 levels
- Max pages: 20
- No authentication required
- No sensitive actions detected

[Proceeds with systematic audit...]

[Generates structured report with specific findings]
```

## Key Features

### Systematic Framework Application

**Nielsen's 10 Heuristics** checked for every audit:
1. Visibility of system status
2. Match between system and real world
3. User control and freedom
4. Consistency and standards
5. Error prevention
6. Recognition rather than recall
7. Flexibility and efficiency of use
8. Aesthetic and minimalist design
9. Help users recognize, diagnose, and recover from errors
10. Help and documentation

**WCAG POUR Principles** verified:
- Perceivable
- Operable
- Understandable
- Robust

### Multi-Viewport Testing

- **Default**: Tests both desktop and mobile
- **Desktop**: 1920×1080 (standard)
- **Mobile**: 375×667 (iPhone SE - most constrained modern device)
- **Optional**: Custom viewports or tablet sizes

### Sensitive Action Handling

Before clicking:
- Logout/sign out buttons
- Delete/remove actions
- Payment/checkout flows
- Form submissions

**Skill asks for explicit permission**, then logs what was skipped in the report.

### Standardized Output Format

Every finding includes:
- **Element**: Specific selector or ref from snapshot
- **Problem**: Exact issue observed
- **Principle Violated**: Nielsen #X or WCAG X.X.X
- **Why It Matters**: User impact explanation
- **Recommendation**: Actionable fix with code example
- **Severity**: Low | Medium | High
- **Evidence**: Screenshot or code snippet

### Specificity Requirement

**No generic advice allowed.** Examples:

❌ **Bad (too generic):**
"Improve accessibility by adding alt text to images"

✅ **Good (specific):**
"Image at `img[src*='hero.jpg']` (ref=e7) has empty alt attribute. Add: `alt='Team collaborating on laptop showing dashboard interface'`. Severity: High. Evidence: issue-homepage-2-desktop.png"

## Configuration Defaults

| Setting | Default | Adjustable |
|---------|---------|-----------|
| Desktop viewport | 1920×1080 | Yes |
| Mobile viewport | 375×667 (iPhone SE) | Yes |
| Max depth | 3 levels | Yes |
| Max pages | 20 | Yes |
| Test both viewports | Yes | Yes |
| Allow logout | No | Via user permission |
| Allow delete | No | Via user permission |
| Allow checkout | No | Via user permission |

## Testing Methodology

### Automated Checks (JavaScript)
- Images without alt text
- Form inputs without labels
- Buttons without accessible names
- Heading hierarchy violations
- Touch targets below 44×44px (mobile)
- Horizontal scrolling (mobile)
- Text below 16px (mobile)
- Color contrast ratios
- Keyboard accessibility

### Manual Evaluation
- Nielsen heuristics application
- WCAG success criteria verification
- User flow testing
- Responsive behavior comparison

### Evidence Collection
- Accessibility tree snapshots (primary)
- Screenshots for visual proof
- Console error logs
- Network request analysis

## Benefits

### Compared to Ad-Hoc Auditing:

1. **Systematic**: Won't miss frameworks or principles
2. **Consistent**: Same quality audit every time
3. **Complete**: All heuristics and criteria checked
4. **Specific**: Every finding tied to concrete elements
5. **Actionable**: Code examples provided
6. **Evidence-Based**: No assertions without proof
7. **Multi-Viewport**: Desktop and mobile covered
8. **Safe**: Asks before clicking dangerous buttons

### Test Results

Baseline behavior (without skill):
- Ad-hoc issue discovery
- Inconsistent output format
- Mixed specificity
- No systematic framework application

With skill:
- ✓ Structured phases followed
- ✓ All 10 Nielsen heuristics applied explicitly
- ✓ WCAG POUR principles checked systematically
- ✓ Standardized output template used
- ✓ Specific findings with element refs
- ✓ Both viewports tested
- ✓ Framework evaluation summary included

## Common Use Cases

### Before Launch
"Audit our beta site at https://beta.example.com before we go live"

### Accessibility Review
"Check WCAG compliance of our checkout flow"

### Mobile Optimization
"Test responsiveness of our product pages on mobile"

### Competitor Analysis
"Review the UI/UX of https://competitor.com and identify areas where we can improve"

### Redesign Validation
"Audit our redesigned homepage and compare with Nielsen heuristics"

## Advanced Usage

### Custom Viewports
"Test this site at 768px (iPad) and 1440px (MacBook Pro)"

### Specific Framework Focus
"Apply Nielsen heuristics to the admin dashboard"

### Deep Exploration
"Audit up to 50 pages, exploring 5 levels deep"

### Authentication Required
Skill will detect login forms and prompt for credentials securely

## Limitations

**This skill does NOT:**
- Test actual assistive technology (screen readers, switch controls)
- Perform automated visual regression testing
- Load test or stress test
- Test backend functionality or APIs
- Replace human testing with real users

**This skill IS for:**
- Systematic heuristic evaluation
- Accessibility checks (automated + manual)
- Responsive design testing
- Framework-based auditing
- Evidence-based findings

## References

The skill includes comprehensive reference documentation:

- **nielsen-heuristics.md**: Full explanations with examples and testing guidance
- **wcag-guidelines.md**: WCAG 2.1 quick reference with JavaScript check patterns
- **mobile-ux.md**: Touch targets, typography, navigation, forms, gestures
- **anti-patterns.md**: Common mistakes to avoid
- **performance-ux.md**: How performance metrics affect user experience
- **responsive-checks.md**: Testing matrix for breakpoints and layouts
- **example-report.md**: Complete sample showing proper format and specificity

## Maintenance

**Line count**: 497 lines (under 500 limit for optimal performance)

**Last tested**: 2026-03-24 with baseline comparison

**Frameworks**: Nielsen (1994), WCAG 2.1 (2018), Apple HIG, Material Design

**Browser**: Uses Playwright MCP tools for automation

---

Created using TDD for skills methodology. Tested systematically with baseline comparison showing significant improvement in audit quality and consistency.
