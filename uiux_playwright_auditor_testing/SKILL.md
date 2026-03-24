---
name: uiux-playwright-auditor
description: Use when asked to "audit a website", "review UI/UX", "check usability", "evaluate accessibility", "assess user experience", "analyze interface", "test responsiveness", or when Nielsen heuristics, WCAG compliance, or usability testing are mentioned
---

# UI/UX Playwright Auditor

## Overview

This skill guides comprehensive UI/UX audits using Playwright browser automation. It combines automated accessibility checks with structured heuristic evaluation (Nielsen + WCAG) across multiple viewports.

**Core principle**: Evidence-based, specific findings tied to concrete elements with actionable recommendations.

## When to Use

- User requests website/app usability audit
- Accessibility evaluation needed
- Responsive design testing required
- Specific mention of Nielsen heuristics or WCAG
- UI/UX quality assessment before launch

**When NOT to use:**
- Pure visual design feedback (no interaction testing)
- Backend API testing
- Performance-only testing (use dedicated perf tools)

## Quick Start

```
1. Get URL from user
2. Run Phase 1 (Planning) - scope, viewports, permissions
3. Run Phase 2 (Desktop Audit)
4. Run Phase 3 (Mobile Audit)
5. Run Phase 4 (Responsive Comparison)
6. Generate structured report
```

## Phase 1: Planning & Discovery

**ALWAYS start with this phase. Do not skip.**

### 1.1 Get Starting URL
Ask user: "What URL should I audit?"

### 1.2 Configure Viewports
Ask user via `AskUserQuestion`:
- "Which viewports should I test?"
  - Desktop only (1920x1080)
  - Mobile only (375x667 iPhone SE)
  - **Both (recommended)** ← default
  - Custom dimensions

### 1.3 Set Exploration Limits
Ask user:
- "How deep should I explore?" (default: 3 levels)
- "Maximum pages to audit?" (default: 20)

### 1.4 Authentication (if needed)
1. Navigate to starting URL
2. Take `browser_snapshot` to check for login indicators
3. Search snapshot for: "log in", "sign in", "email", "password", "username"
4. If found, ask user via `AskUserQuestion`:
   - "Site requires authentication. Provide credentials?" (Yes/No)
   - If Yes: "Username/email?" and "Password?" (separate questions, mark password as sensitive)
   - If No: "Audit public pages only?"

**Critical**: Never log or store credentials. Use them only for immediate login.

### 1.5 Identify Sensitive Actions
1. Take `browser_snapshot` of starting page
2. Search for sensitive action patterns:
   - Logout/sign out: "logout", "sign out", "log out"
   - Delete/remove: "delete", "remove", "erase", "clear"
   - Payment: "checkout", "pay", "purchase", "buy"
   - Destructive forms: "submit", "send", "post" (if irreversible)
3. If found, ask user via `AskUserQuestion` for EACH action type:
   - "Should I test logout flow?" (No by default)
   - "Should I test delete/remove actions?" (No by default)
   - "Should I explore checkout/payment pages?" (No by default)
   - "Should I submit forms?" (Yes/No depending on context)
4. Store permissions and respect throughout audit

**Log skipped actions in final report.**

### 1.6 Plan Navigation Strategy
- Prioritize: main navigation, CTAs, primary user flows
- Track visited URLs in Set to prevent loops
- Respect depth and page limits
- Skip actions not permitted by user

## Phase 2: Desktop Audit

### 2.1 Setup Desktop Viewport
```
Use browser_resize: 1920x1080
```

### 2.2 Navigate and Analyze
For each page (up to max_pages, max_depth):

**2.2.1 Capture Page State**
- Use `browser_snapshot` as PRIMARY tool (not screenshots)
- Capture `browser_console_messages` (level: "warning")
- Capture `browser_network_requests` (includeStatic: false)

**2.2.2 Run Automated Checks** (see checklist below)

**2.2.3 Find Navigation Targets**
From snapshot, identify clickable elements:
- Main navigation links
- Call-to-action buttons
- Forms (if permitted)
- Secondary navigation

**2.2.4 Track State**
- Add current URL to visited_urls Set
- Check if any links point to unvisited pages
- Calculate current depth from starting page

**2.2.5 Navigate to Next Page**
- Choose highest priority unvisited link
- Check permissions (skip if sensitive action not permitted)
- Click and repeat 2.2.1-2.2.5
- Stop if: max_pages reached, max_depth reached, no new pages found

### 2.3 Take Evidence Screenshots
For each significant finding, capture screenshot:
```
browser_take_screenshot(type: "png", filename: "issue-{page}-{issue-number}-desktop.png")
```

## Phase 3: Mobile Audit

### 3.1 Setup Mobile Viewport
```
Use browser_resize: 375x667 (iPhone SE)
```

### 3.2 Repeat Navigation
- Navigate same pages as desktop audit (use visited_urls list)
- Run same automated checks
- Capture mobile-specific screenshots
- Document mobile-specific issues

### 3.3 Mobile-Specific Checks
Run these IN ADDITION to standard checks:

**Touch Targets:**
```javascript
// Run via browser_evaluate
const elements = document.querySelectorAll('a, button, input, select, textarea, [role="button"], [onclick]');
let tooSmall = 0;
elements.forEach(el => {
  const rect = el.getBoundingClientRect();
  const size = Math.min(rect.width, rect.height);
  if (size < 44) tooSmall++;
});
// Return count and percentage
```

**Horizontal Scroll:**
```javascript
// Run via browser_evaluate
const hasHorizontalScroll = document.documentElement.scrollWidth > document.documentElement.clientWidth;
// Return boolean and scroll width if true
```

**Text Readability:**
```javascript
// Run via browser_evaluate
const bodyText = getComputedStyle(document.body).fontSize;
const fontSize = parseInt(bodyText);
// Check if < 16px
```

**Hamburger Menu (if present):**
- Find hamburger button in snapshot
- Click to open
- Verify menu appears
- Check all menu items are tappable
- Close menu

## Phase 4: Responsive Comparison

### 4.1 Compare Layouts
For each page audited in both viewports:

**Check for:**
- Content hidden on mobile that's visible on desktop (is it important?)
- Navigation changes (hamburger vs full nav)
- Layout shifts (does content reflow well?)
- Form differences (do inputs work equally well?)

**Document as "Responsive Issue" if:**
- Critical content disappears on mobile
- Navigation becomes unusable
- Layout breaks (overlapping text, cut-off buttons)
- Forms harder to use on mobile

### 4.2 Identify Breakpoint Problems
If issues found, use `browser_resize` to test intermediate sizes:
- 768px (tablet portrait)
- 1024px (tablet landscape)
- Find exact width where layout breaks

## Automated Checks Checklist

Run these checks for EVERY page in BOTH viewports:

### Accessibility Checks (from snapshot + JavaScript)

**Links:**
- [ ] Links with empty text or no aria-label (count, percentage, specific refs)
- [ ] Links with non-descriptive text ("click here", "read more")

**Forms:**
- [ ] Inputs without labels, aria-label, or aria-labelledby
- [ ] Forms without submit button or unclear submission method
- [ ] Missing autocomplete attributes on personal info fields

**Images:**
- [ ] Images without alt attributes
- [ ] Decorative images with non-empty alt (should be alt="")

**Structure:**
- [ ] Heading hierarchy violations (skipped levels)
- [ ] Multiple H1 tags or missing H1
- [ ] Landmark elements (main, nav, footer) present and unique

**Interactive:**
- [ ] Buttons without accessible names
- [ ] Custom controls without ARIA roles
- [ ] Keyboard focus order (test with Tab key)
- [ ] Focus indicators visible (3:1 contrast ratio)

### Console Checks
- [ ] JavaScript errors that affect functionality
- [ ] Warning messages about deprecated APIs
- [ ] Network failures (4xx, 5xx responses)

### Network Checks
- [ ] Slow requests (>3s) that affect UX
- [ ] Large payloads (>1MB) that delay interaction
- [ ] Failed requests that break features

### Mobile-Specific (Phase 3 only)
- [ ] Touch targets <44x44px (count, percentage)
- [ ] Body text <16px
- [ ] Horizontal scrollbar present
- [ ] Hamburger menu functional

## Heuristic Evaluation Checklist

Apply Nielsen's 10 Usability Heuristics systematically. For EACH heuristic, explicitly check and document findings:

### Nielsen's 10 Heuristics

**1. Visibility of System Status**
- [ ] Loading states shown for async operations?
- [ ] Current location clear in navigation?
- [ ] Form submission feedback present?
- [ ] Progress indicators for multi-step processes?

**2. Match Between System and Real World**
- [ ] Language familiar to users (not jargon)?
- [ ] Concepts follow real-world conventions?
- [ ] Icons recognizable and standard?

**3. User Control and Freedom**
- [ ] Undo/cancel actions available?
- [ ] Easy to exit unwanted states?
- [ ] Back button works as expected?

**4. Consistency and Standards**
- [ ] UI patterns consistent across pages?
- [ ] Terminology consistent?
- [ ] Layout/navigation consistent?
- [ ] Follows platform conventions?

**5. Error Prevention**
- [ ] Confirmation for destructive actions?
- [ ] Input validation before submission?
- [ ] Clear constraints shown (password requirements, etc.)?

**6. Recognition Rather Than Recall**
- [ ] Options visible (not memorized)?
- [ ] Instructions visible when needed?
- [ ] Recent/favorite items accessible?

**7. Flexibility and Efficiency of Use**
- [ ] Shortcuts for frequent actions?
- [ ] Search functionality available?
- [ ] Filters/sorting for large datasets?

**8. Aesthetic and Minimalist Design**
- [ ] No unnecessary elements?
- [ ] Information hierarchy clear?
- [ ] Visual clutter minimized?

**9. Help Users Recognize, Diagnose, and Recover from Errors**
- [ ] Error messages in plain language?
- [ ] Errors indicate problem precisely?
- [ ] Constructive solutions suggested?

**10. Help and Documentation**
- [ ] Help accessible when needed?
- [ ] Search in documentation?
- [ ] Task-focused help content?

**For EACH violation found:**
- Note specific element/page (use ref from snapshot)
- Explain which heuristic violated and why
- Provide specific fix recommendation

## WCAG Quick Reference

Use references/wcag-guidelines.md for detailed criteria. Check these high-level principles:

### POUR Framework

**Perceivable:**
- [ ] Text alternatives for non-text content
- [ ] Captions for audio/video
- [ ] Content adaptable to different presentations
- [ ] Sufficient color contrast (4.5:1 minimum)

**Operable:**
- [ ] All functionality keyboard accessible
- [ ] Enough time to read/use content
- [ ] No content that causes seizures (flashing)
- [ ] Navigation aids (skip links, headings, labels)

**Understandable:**
- [ ] Text readable and understandable
- [ ] Pages appear and operate predictably
- [ ] Input assistance provided

**Robust:**
- [ ] Compatible with current and future user tools
- [ ] Valid HTML with proper ARIA
- [ ] Works with assistive technologies

**Document specific violations with WCAG success criterion number** (e.g., "WCAG 2.1.1 Keyboard - Level A").

## Output Format

Use this EXACT template for each finding:

```markdown
## Page: [URL or descriptive name]

### Desktop View (1920x1080)

#### Issue #1: [Concise issue title]
**Element:** `[Specific selector or ref from snapshot]`
**Problem:** [What exactly is wrong - be specific]
**Principle Violated:** [Nielsen #X or WCAG X.X.X]
**Why It Matters:** [User impact - specific scenario]
**Recommendation:** [Actionable fix with code example]
**Severity:** [Low | Medium | High]
**Evidence:** `issue-homepage-1-desktop.png`

[Repeat for each desktop issue]

### Mobile View (375x667)

#### Issue #1: [Concise issue title]
[Same structure as desktop]

### Responsive Issues

#### Issue #1: [Layout breaks at 768px]
**Breakpoint:** [Exact width where problem occurs]
**Problem:** [What breaks - specific elements]
**Recommendation:** [CSS fix with media query]
**Severity:** [Low | Medium | High]
**Evidence:** `issue-homepage-responsive-1.png`

---

## Summary Statistics
- **Pages Audited:** X desktop, Y mobile
- **Total Issues:** Z
- **By Severity:** A high, B medium, C low
- **By Category:** D accessibility, E usability, F responsive

## Actions Skipped (User Permissions)
- **Logout flow:** Not tested per user request
- **Delete actions:** Not tested per user request
- **Checkout:** Not tested per user request
```

## Configuration Defaults

| Setting | Default | Adjustable |
|---------|---------|-----------|
| Desktop viewport | 1920x1080 | Yes |
| Mobile viewport | 375x667 (iPhone SE) | Yes |
| Max depth | 3 levels | Yes |
| Max pages | 20 | Yes |
| Test both viewports | Yes | Yes |
| Ask for login | If detected | No |
| Allow logout | No | Via user permission |
| Allow delete | No | Via user permission |
| Allow checkout | No | Via user permission |
| Allow form submit | Ask user | Via user permission |

## Critical Rules

### SPECIFICITY REQUIREMENT
**Never provide generic advice. Every finding MUST include:**
1. Specific element (ref from snapshot or selector)
2. Exact problem observed
3. Concrete fix with code example
4. Evidence (screenshot or code snippet)

**❌ Bad (too generic):**
"Improve accessibility by adding alt text to images"

**✅ Good (specific):**
"Image at `img[src*='hero.jpg']` (ref=e7) has empty alt attribute. This prevents screen reader users from understanding the hero section content. Add: `alt='Team collaborating on laptop showing dashboard interface'`. Severity: High. Evidence: issue-homepage-2-desktop.png"

### EVIDENCE REQUIREMENT
**Every issue must have evidence:**
- Screenshot showing the problem
- Code snippet from snapshot
- Console error message
- Network request details

**No issue without evidence.**

### FRAMEWORK REQUIREMENT
**Every finding must reference a framework:**
- Nielsen Heuristic #1-10
- WCAG Success Criterion (e.g., 2.4.1)
- Mobile UX principle (from references/mobile-ux.md)

**Do not invent principles. Use established frameworks.**

## Common Mistakes

### Mistake #1: Using Screenshots Instead of Snapshots
❌ `browser_take_screenshot` for analysis
✅ `browser_snapshot` for analysis, screenshots for evidence only

### Mistake #2: Testing Only One Viewport
❌ Desktop-only audit
✅ Both desktop AND mobile (unless user specifies otherwise)

### Mistake #3: Generic Recommendations
❌ "Make buttons bigger"
✅ "Increase touch target from current 32x32px to minimum 44x44px: `button { min-width: 44px; min-height: 44px; }`"

### Mistake #4: Clicking Sensitive Actions Without Permission
❌ Clicking "Delete Account" or "Logout" during exploration
✅ Asking user permission in Phase 1, logging skipped actions

### Mistake #5: Infinite Loops
❌ Revisiting same pages repeatedly
✅ Track visited_urls in Set, skip if already visited

### Mistake #6: Forgetting Framework Application
❌ Ad-hoc issue discovery
✅ Systematically check Nielsen 1-10 and WCAG POUR

### Mistake #7: No Depth/Page Limits
❌ Exploring indefinitely
✅ Respect max_depth and max_pages from Phase 1

## Red Flags - Stop and Re-read Skill

If you're thinking any of these thoughts, STOP and follow the skill properly:

- "This is a simple site, I'll skip Phase 1 planning" → Phase 1 is mandatory
- "I'll just test desktop, mobile is probably similar" → Test BOTH viewports unless user specifies otherwise
- "I've implicitly considered Nielsen heuristics" → Explicitly check all 10 and document
- "Generic advice is fine for this case" → Every finding must be specific with element refs
- "I'll take one screenshot at the end" → Evidence required for EACH finding
- "Frameworks aren't needed for obvious issues" → Reference Nielsen/WCAG for every issue
- "I'll test mobile later if there's time" → Mobile testing is part of the workflow, not optional
- "User wants quick results, I'll skip frameworks" → Systematic approach is what makes this valuable

**All of these mean: Re-read the skill and follow the structured workflow.**

## Detailed References

For in-depth guidance on frameworks and checks:
- **references/nielsen-heuristics.md** - Nielsen's 10 heuristics with examples
- **references/wcag-guidelines.md** - WCAG 2.1 Level A & AA criteria
- **references/mobile-ux.md** - Mobile-specific design guidelines
- **references/anti-patterns.md** - Common UI/UX mistakes to watch for
- **references/performance-ux.md** - Performance impact on user experience
- **references/responsive-checks.md** - Responsive testing matrix

## Example Report

See **examples/example-report.md** for a complete sample audit showing proper format, specificity, and evidence.
