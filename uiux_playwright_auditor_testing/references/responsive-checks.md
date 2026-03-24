# Responsive Design Testing Matrix

Systematic approach to testing responsive layouts across breakpoints.

## Common Breakpoints

| Device Category | Viewport Width | Common Devices |
|----------------|----------------|----------------|
| Mobile (Portrait) | 320px - 430px | iPhone SE (375px), iPhone 14 Pro (393px), iPhone 14 Pro Max (430px) |
| Mobile (Landscape) | 568px - 926px | iPhone SE landscape (667px), iPhone 14 Pro landscape (852px) |
| Tablet (Portrait) | 768px - 834px | iPad Mini (768px), iPad (810px), iPad Air (820px) |
| Tablet (Landscape) | 1024px - 1180px | iPad Mini landscape (1024px), iPad Air landscape (1180px) |
| Laptop | 1280px - 1440px | MacBook Air (1280px), standard laptop (1366px) |
| Desktop | 1920px+ | Full HD (1920px), 4K scaled (2560px) |

## Key Test Viewports

**Minimum set** (test these at minimum):
- **375×667**: iPhone SE (smallest modern mobile)
- **1920×1080**: Standard desktop

**Recommended set**:
- **375×667**: iPhone SE (mobile portrait)
- **768×1024**: iPad (tablet portrait)
- **1920×1080**: Desktop

**Comprehensive set**:
- **320×568**: iPhone SE (1st gen) - edge case
- **375×667**: iPhone SE (current)
- **393×852**: iPhone 14 Pro
- **768×1024**: iPad Mini
- **1024×768**: iPad landscape
- **1280×720**: Small laptop
- **1920×1080**: Desktop

---

## Responsive Testing Checklist

### Layout Integrity

- [ ] **No horizontal scrolling** (document width <= viewport width)
- [ ] **Content reflows appropriately** (no overlapping)
- [ ] **Readable text at all sizes** (line length 45-75 chars)
- [ ] **Images scale properly** (max-width: 100%, height: auto)
- [ ] **White space appropriate** for viewport
- [ ] **Grids collapse properly** (3-column → 2-column → 1-column)

### Navigation

- [ ] **Primary nav always accessible**
  - Mobile: Hamburger or bottom nav
  - Tablet: Full nav or hybrid
  - Desktop: Full navigation bar
- [ ] **Nav items don't wrap awkwardly**
- [ ] **Hamburger menu (if used) functions correctly**
- [ ] **Breadcrumbs remain usable** (truncate long paths on mobile)

### Content Parity

- [ ] **Critical content visible on all viewports** (not hidden on mobile)
- [ ] **Images meaningful** (not decorative-only on mobile)
- [ ] **No "desktop-only" features** without mobile alternative
- [ ] **Forms equally usable** (appropriate input types on mobile)

### Interactive Elements

- [ ] **Touch targets ≥44×44px** (mobile/tablet)
- [ ] **Buttons full-width or adequate size** (mobile)
- [ ] **Dropdowns accessible** (native select on mobile, or custom with touch support)
- [ ] **Modals/dialogs scale properly**
- [ ] **Tables accessible** (horizontal scroll OK if inevitable, or collapse to cards)

### Typography

- [ ] **Font sizes appropriate**
  - Mobile: 16px min body text
  - Tablet: 16-18px
  - Desktop: 16-20px
- [ ] **Line height comfortable** (1.5 for body)
- [ ] **Headings scale proportionally**
- [ ] **No tiny text** (<14px warning, <12px never)

### Forms

- [ ] **Labels visible** (not placeholder-only)
- [ ] **Input fields appropriately sized** (not truncated)
- [ ] **Buttons easy to tap** (full-width on mobile often better)
- [ ] **Error messages visible** without horizontal scroll
- [ ] **Multi-column forms collapse** to single column on mobile

### Media

- [ ] **Images responsive** (srcset for different resolutions)
- [ ] **Videos scale** (no fixed pixel widths)
- [ ] **Embeds (maps, iframes) responsive**
- [ ] **Background images appropriate** for viewport (don't crop critical parts)

---

## Breakpoint-Specific Checks

### Mobile (375px)

**Must-haves**:
- Hamburger menu OR bottom nav (if many items)
- Single-column layout
- Full-width buttons
- Touch targets ≥44px
- No horizontal scroll
- Readable text (16px min)

**Common issues**:
- Desktop navigation breaks layout
- Multi-column grids don't collapse
- Images overflow container
- Text too small (requires zoom)
- Touch targets too close together

### Tablet (768px)

**Must-haves**:
- Hybrid layout (between mobile and desktop)
- May keep hamburger or show full nav (depends on items)
- 1-2 column layouts
- Touch-friendly targets (same as mobile)

**Common issues**:
- Treated same as desktop (too much white space)
- OR treated same as mobile (unnecessarily cramped)
- Navigation awkward (too many items for hamburger, too few for full)

### Desktop (1920px+)

**Must-haves**:
- Multi-column layouts
- Full navigation visible
- Max-width on content (not stretching across entire 1920px)
- Efficient use of space

**Common issues**:
- No max-width (text spans entire screen, unreadable)
- Too much white space (huge margins)
- Images pixelated (not high enough resolution)

---

## Testing Methodology

### 1. Viewport Resize Method

```javascript
// Playwright: Test specific widths
const widths = [375, 768, 1024, 1920];
for (const width of widths) {
  await page.setViewportSize({ width, height: 1080 });
  await page.screenshot({ path: `screenshot-${width}.png` });
  // Check for horizontal scroll
  const hasHScroll = await page.evaluate(() =>
    document.documentElement.scrollWidth > window.innerWidth
  );
  // Check layout
}
```

### 2. Find Breaking Point Method

```javascript
// Binary search for exact breakpoint where layout breaks
async function findBreakpoint(page, startWidth, endWidth) {
  let low = startWidth;
  let high = endWidth;

  while (low < high) {
    const mid = Math.floor((low + high) / 2);
    await page.setViewportSize({ width: mid, height: 1080 });
    const broken = await checkIfLayoutBroken(page);

    if (broken) {
      low = mid + 1;
    } else {
      high = mid;
    }
  }

  return low; // Width where layout breaks
}
```

### 3. Compare Screenshots Method

- Take screenshots at different viewports
- Visually compare layouts
- Identify: missing content, broken layouts, poor spacing

---

## Media Queries Reference

### Mobile-First Approach (Recommended)

```css
/* Default: Mobile (375px+) */
body {
  font-size: 16px;
  padding: 16px;
}

.grid {
  display: grid;
  grid-template-columns: 1fr; /* Single column */
  gap: 16px;
}

/* Tablet (768px+) */
@media (min-width: 768px) {
  body {
    font-size: 18px;
    padding: 24px;
  }

  .grid {
    grid-template-columns: repeat(2, 1fr); /* 2 columns */
    gap: 24px;
  }
}

/* Desktop (1024px+) */
@media (min-width: 1024px) {
  body {
    font-size: 18px;
    padding: 32px;
  }

  .grid {
    grid-template-columns: repeat(3, 1fr); /* 3 columns */
    gap: 32px;
  }

  .container {
    max-width: 1200px; /* Prevent stretching */
    margin: 0 auto;
  }
}
```

### Container Queries (Modern)

```css
/* Layout adapts to container size, not viewport */
.card-container {
  container-type: inline-size;
}

@container (min-width: 400px) {
  .card {
    display: grid;
    grid-template-columns: 1fr 2fr;
  }
}
```

---

## Common Responsive Issues

| Issue | Symptom | Fix |
|-------|---------|-----|
| Horizontal scroll | Page wider than viewport | max-width: 100% on images, check fixed widths |
| Overlapping content | Elements on top of each other | Check z-index, positioning, collapsing grids |
| Tiny text | Text <16px on mobile | font-size: 16px minimum, scale up with breakpoints |
| Huge whitespace | Excessive margins on large screens | max-width on containers |
| Broken grid | 3 columns become 0.5 column | Use proper media queries for grid-template-columns |
| Nav items wrap | Navigation wraps to 2-3 lines | Use hamburger menu at smaller breakpoints |
| Image overflow | Image breaks out of container | max-width: 100%; height: auto; |
| Fixed positioning issues | Header/footer cover content | Check fixed heights, adjust with @media queries |

---

## Responsive Report Format

```markdown
### Responsive Issue: Navigation Breaks at 850px

**Breakpoint Affected:** 768px - 900px
**Problem:** Navigation items wrap to second line, covering hero section
**Specific Elements:** `nav.main-nav` with 7 items
**Evidence:** `responsive-nav-break-850px.png`
**Recommendation:**
```css
@media (max-width: 900px) {
  .main-nav {
    display: none; /* Hide desktop nav */
  }
  .hamburger-menu {
    display: block; /* Show mobile menu */
  }
}
```
**Severity:** Medium
```

---

## Testing Tools

### Browser DevTools
- Responsive design mode (Cmd+Opt+M in Chrome)
- Device presets (iPhone, iPad, etc.)
- Custom viewport sizes
- Screenshot each viewport

### Playwright
```javascript
// Test multiple viewports
const devices = playwright.devices;
for (const deviceName of ['iPhone 12', 'iPad Pro', 'Desktop Chrome']) {
  const device = devices[deviceName];
  await page.emulate(device);
  // Run tests
}
```

### Visual Regression
- Percy, Chromatic, BackstopJS
- Compare screenshots across breakpoints
- Detect unintended layout changes

---

## References

- Responsive Design Patterns: https://web.dev/patterns/layout/
- Media Queries: https://developer.mozilla.org/en-US/docs/Web/CSS/Media_Queries
- Container Queries: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Container_Queries
