# Mobile UX Guidelines

Mobile-specific design patterns and best practices for touch interfaces.

## Touch Target Sizing

### Minimum Sizes
- **Apple Human Interface Guidelines**: 44×44 pt (physical pixels)
- **Material Design**: 48×48 dp (density-independent pixels)
- **WCAG 2.1 Level AAA**: 44×44 CSS pixels
- **Recommended minimum**: 44×44px (safest across platforms)

### Implementation
```css
/* Ensure minimum touch targets */
a, button, input, select, textarea,
[role="button"], [onclick] {
  min-width: 44px;
  min-height: 44px;
  padding: 12px; /* Adds comfortable tap area */
}
```

### Testing
```javascript
// Check touch target sizes
const interactive = document.querySelectorAll(
  'a, button, input, select, [role="button"], [onclick]'
);

const tooSmall = Array.from(interactive).filter(el => {
  const rect = el.getBoundingClientRect();
  return rect.width < 44 || rect.height < 44;
});

console.log(`${tooSmall.length} elements below 44px minimum`);
```

### Common Violations
- Icon buttons: 32×32px (too small)
- Close buttons on modals: 24×24px (too small)
- Pagination numbers: 30×30px (barely tappable)
- Dropdown arrows: 16×16px (can't tap accurately)

### Spacing
- **Minimum spacing between targets**: 8px
- **Comfortable spacing**: 16px
- Prevents "fat finger" mistakes

---

## Typography

### Font Sizes
- **Body text**: 16px minimum (prevents zoom-in on iOS)
- **Headings**: Scale up from 16px (18px, 20px, 24px, 32px)
- **Captions/metadata**: 14px minimum
- **Never below 12px**: Unreadable on mobile

### Line Height
- **Body text**: 1.5 (24px for 16px font)
- **Headings**: 1.2-1.3
- **Buttons**: 1.0-1.2 (centered text)

### Line Length
- **Optimal**: 45-75 characters per line
- **Mobile**: 35-50 characters (narrower screen)
- Use padding to control line length

```css
.content {
  font-size: 16px;
  line-height: 1.5;
  max-width: 65ch; /* 65 characters */
  padding: 0 16px;
}
```

---

## Navigation Patterns

### Hamburger Menu
**When to use**: Secondary navigation, tools, settings
**When NOT to use**: Primary navigation (keep visible)

**Best practices**:
- Icon + "Menu" label (don't rely on icon alone)
- Opens to full overlay or slide-in panel
- Close button visible (X in corner)
- Keyboard accessible (Esc to close)

```html
<button aria-expanded="false" aria-controls="mobile-menu" aria-label="Open menu">
  <svg><!-- hamburger icon --></svg>
  <span>Menu</span>
</button>
```

### Bottom Navigation (Tab Bar)
**When to use**: 3-5 primary destinations
**Best for**: Apps with distinct sections

**Best practices**:
- 3-5 items only (more = cramped)
- Icons + labels
- Active state clearly indicated
- Fixed position (always visible)

### Top Navigation
**When to use**: Few items (2-4) that fit on screen
**Avoid**: Horizontal scrolling nav (hidden options = forgotten)

---

## Forms

### Input Types
Use appropriate types for better keyboards:
```html
<input type="email">    <!-- @ key readily available -->
<input type="tel">      <!-- Numeric keypad -->
<input type="url">      <!-- .com shortcuts -->
<input type="number">   <!-- Numeric with +/- -->
<input type="date">     <!-- Native date picker -->
<input type="search">   <!-- "Go" instead of "Enter" -->
```

### Autocomplete
Enable autofill for faster completion:
```html
<input type="email" autocomplete="email">
<input type="text" autocomplete="name">
<input type="tel" autocomplete="tel">
<input autocomplete="address-line1">
```

### Zoom Prevention
```html
<!-- Prevents zoom on input focus (iOS) -->
<input type="text" style="font-size: 16px;">
```
**Note**: Don't use `user-scalable=no` in viewport meta (accessibility violation)

### Validation
- Inline validation as user types (not after submit)
- Clear error messages next to field
- Don't clear form on error

---

## Viewport Configuration

### Required Meta Tag
```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

### DON'T Disable Zoom
```html
<!-- ❌ BAD: Prevents accessibility zooming -->
<meta name="viewport" content="user-scalable=no, maximum-scale=1">

<!-- ✅ GOOD: Allows user to zoom -->
<meta name="viewport" content="width=device-width, initial-scale=1">
```

---

## Gestures

### Standard Gestures
- **Tap**: Primary action (like mouse click)
- **Double-tap**: Zoom in (system behavior)
- **Pinch**: Zoom (don't disable)
- **Swipe**: Navigate, dismiss, reveal actions
- **Long-press**: Context menu, rearrange

### Implementation Considerations
- Don't override system gestures (pinch-zoom, swipe-back)
- Provide alternatives (gesture + button)
- Make gestures discoverable (show hint on first use)

---

## Horizontal Scrolling

### DON'T: Page-level horizontal scroll
```javascript
// Check for accidental horizontal scroll
const hasHScroll = document.documentElement.scrollWidth >
                   document.documentElement.clientWidth;
```

**Common causes**:
- Fixed-width content > viewport width
- Images without `max-width: 100%`
- Text with `white-space: nowrap`
- Negative margins pushing content outside viewport

### DO: Intentional horizontal scrolling
**Acceptable for**:
- Carousels with indicators
- Horizontal lists (with scroll hint)
- Data tables (too wide for mobile)

```css
.carousel {
  overflow-x: auto;
  scroll-snap-type: x mandatory; /* Smooth snapping */
  -webkit-overflow-scrolling: touch; /* iOS momentum */
}
```

---

## Performance on Mobile

### Loading States
Mobile users on slow connections need clear feedback:
- Skeleton screens (better than spinners)
- Progress bars for long operations
- "Loading..." text
- Optimistic UI (show result immediately, sync in background)

### Perceived Performance
- Load critical content first (above fold)
- Defer images below fold
- Show UI immediately, load data async
- Cache when possible (service workers)

---

## Testing Checklist

### Run these checks on mobile viewport (375×667 or similar):

**Touch Targets**:
- [ ] All interactive elements ≥44×44px
- [ ] Adequate spacing between targets (8px minimum)

**Typography**:
- [ ] Body text ≥16px (no zoom on input focus)
- [ ] Line height ≥1.5 for body text
- [ ] Text doesn't require horizontal scroll

**Navigation**:
- [ ] Primary navigation accessible (not buried)
- [ ] Hamburger menu opens/closes smoothly
- [ ] All menu items tappable

**Forms**:
- [ ] Appropriate input types (email, tel, url)
- [ ] Autocomplete enabled for personal info
- [ ] No zoom on input focus (16px font minimum)
- [ ] Labels visible (not just placeholders)

**Layout**:
- [ ] No horizontal scrollbar
- [ ] Images scale to fit (max-width: 100%)
- [ ] Text wraps appropriately
- [ ] No overlapping elements

**Interactions**:
- [ ] Buttons/links respond to tap
- [ ] No hover-only interactions
- [ ] Pinch-zoom works (not disabled)
- [ ] Swipe-back works (browser navigation)

**Performance**:
- [ ] Loading indicators shown
- [ ] Page interactive quickly (<3s on 3G)
- [ ] Images optimized for mobile

---

## Common Mobile Mistakes

| Mistake | Impact | Fix |
|---------|--------|-----|
| Tiny tap targets | Mis-taps, frustration | Minimum 44×44px |
| Text <16px | Forced zoom, poor readability | 16px minimum for body |
| Horizontal scroll | Confusing, awkward | Responsive layout, max-width: 100% |
| Hover-only interactions | Inaccessible on touch | Add tap equivalent |
| Disabled zoom | Accessibility violation | Never use user-scalable=no |
| Desktop-only layout | Broken on mobile | Mobile-first responsive design |
| Hamburger-only nav | Hidden primary actions | Keep primary nav visible |
| Wrong input types | Awkward keyboard | Use email, tel, url types |

---

## Responsive Breakpoints

Common breakpoints for mobile-first design:

```css
/* Mobile first (default: 320px+) */
body { font-size: 16px; }

/* Larger phones (375px+) */
@media (min-width: 375px) {
  body { font-size: 16px; }
}

/* Tablets (768px+) */
@media (min-width: 768px) {
  body { font-size: 18px; }
  /* Switch hamburger to full nav */
}

/* Desktop (1024px+) */
@media (min-width: 1024px) {
  /* Desktop-specific layouts */
}
```

---

## References

- Apple Human Interface Guidelines: https://developer.apple.com/design/human-interface-guidelines/
- Material Design: https://m3.material.io/
- WCAG 2.1 - Target Size: https://www.w3.org/WAI/WCAG21/Understanding/target-size.html
