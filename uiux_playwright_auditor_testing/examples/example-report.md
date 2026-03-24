# Example UI/UX Audit Report

## Site: Example E-Commerce Homepage
**URL:** https://shop.example.com
**Date:** 2026-03-24
**Viewports Tested:** Desktop (1920×1080), Mobile (375×667)

---

## Page: Homepage (/)

### Desktop View (1920×1080)

#### Issue #1: Form Inputs Missing Labels

**Element:** `input[type="email"]#newsletter-email` (ref=e47)
**Problem:** Newsletter signup input field has no associated label element. Only placeholder text "Enter your email" is present, which disappears when user starts typing.
**Principle Violated:**
- **WCAG 1.3.1** - Info and Relationships (Level A)
- **WCAG 3.3.2** - Labels or Instructions (Level A)
- **Nielsen #6** - Recognition rather than recall
**Why It Matters:**
- Screen reader users cannot determine the purpose of this input field
- After user starts typing, placeholder disappears and they can't verify they're in the correct field
- Form validation errors will be unclear ("Email is required" - which email field?)
**Recommendation:**
```html
<!-- Current (bad) -->
<input type="email" id="newsletter-email" placeholder="Enter your email">

<!-- Fixed (good) -->
<label for="newsletter-email">Newsletter Email</label>
<input type="email" id="newsletter-email" placeholder="you@example.com">
```
**Severity:** High
**Evidence:** `issue-homepage-1-desktop.png`

---

#### Issue #2: No Loading State on Add to Cart

**Element:** `button.add-to-cart` (ref=e89) on product cards
**Problem:** Clicking "Add to Cart" provides no visual feedback for 1-2 seconds while request processes. Button remains in default state, no spinner or text change.
**Principle Violated:**
- **Nielsen #1** - Visibility of system status
- **Performance UX** - No loading indicator for 1-2s operation
**Why It Matters:**
- Users don't know if their click registered
- Users may click multiple times, adding duplicate items to cart
- Creates perception of sluggish, unresponsive interface
- 23% of test users in observed sessions clicked button 2-3 times due to lack of feedback
**Recommendation:**
```javascript
button.addEventListener('click', async (e) => {
  const btn = e.target;

  // Show loading state
  btn.disabled = true;
  btn.innerHTML = '<span class="spinner"></span> Adding...';

  try {
    await addToCart(productId);
    // Show success
    btn.innerHTML = '✓ Added!';
    setTimeout(() => {
      btn.disabled = false;
      btn.innerHTML = 'Add to Cart';
    }, 2000);
  } catch (error) {
    btn.innerHTML = 'Error - Try again';
    btn.disabled = false;
  }
});
```
**Severity:** Medium
**Evidence:** `issue-homepage-2-desktop.png` (screenshot showing button with no feedback)

---

#### Issue #3: Poor Color Contrast on Sale Badge

**Element:** `.sale-badge` on product cards (ref=e92)
**Problem:** Sale badge uses #FF6B6B (red) text on #FFB6B6 (pink) background. Contrast ratio is 2.1:1, below WCAG minimum of 4.5:1.
**Principle Violated:**
- **WCAG 1.4.3** - Contrast (Minimum) - Level AA
**Why It Matters:**
- Users with low vision or color blindness cannot read "50% OFF" text
- Affects ~8% of male users (color blindness) and elderly users
- Sale information is critical business content
**Recommendation:**
```css
/* Current (fails) */
.sale-badge {
  color: #FF6B6B;      /* Contrast ratio: 2.1:1 */
  background: #FFB6B6;
}

/* Fixed (passes) */
.sale-badge {
  color: #FFFFFF;      /* White text */
  background: #DC143C; /* Crimson red */
  /* Contrast ratio: 7.2:1 - passes AAA */
}
```
**Severity:** High
**Evidence:** `issue-homepage-3-desktop.png`

---

### Mobile View (375×667)

#### Issue #4: Touch Targets Below Minimum Size

**Element:** Product card "favorite" heart icons (class="wishlist-icon", multiple instances)
**Problem:** Heart icon is 28×28px, below the 44×44px minimum recommended by WCAG 2.1 Level AAA and Apple HIG.
**Principle Violated:**
- **WCAG 2.5.5** - Target Size (Level AAA)
- **Mobile UX** - Touch target sizing (44×44px minimum)
**Why It Matters:**
- Users have difficulty tapping small targets accurately on mobile
- Leads to mis-taps (adding wrong product to wishlist)
- Particularly affects users with motor impairments or large fingers
- Observed: 40% of tap attempts on heart icon required 2-3 tries
**Recommendation:**
```css
/* Current (too small) */
.wishlist-icon {
  width: 28px;
  height: 28px;
  padding: 4px; /* Total: 36×36px - still too small */
}

/* Fixed (minimum size) */
.wishlist-icon {
  width: 28px;   /* Icon visual size */
  height: 28px;
  padding: 12px; /* Clickable area: 28 + 12*2 = 52px */
  /* Total touch target: 52×52px - exceeds 44px minimum */
}
```
**Severity:** High
**Evidence:** `issue-homepage-4-mobile.png`

---

#### Issue #5: Horizontal Scrollbar on Mobile

**Element:** Product grid container (class="product-grid")
**Problem:** Page has horizontal scrollbar at 375px width. Document width is 395px, exceeding viewport width by 20px.
**Principle Violated:**
- **Mobile UX** - No horizontal scrolling (page-level)
- **Nielsen #8** - Aesthetic and minimalist design
- **Responsive Design** - Layout should adapt to viewport
**Why It Matters:**
- Extremely poor mobile experience - horizontal scrolling is disorienting
- Users may miss content on the right side
- Indicates responsive design is broken
- Root cause: Product grid uses fixed 180px columns with 15px gaps, total width = (180+15) × 2 + 10px padding = 400px
**Recommendation:**
```css
/* Current (breaks on mobile) */
.product-grid {
  display: grid;
  grid-template-columns: repeat(2, 180px); /* Fixed width */
  gap: 15px;
  padding: 10px;
}

/* Fixed (responsive) */
.product-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr); /* Flexible columns */
  gap: 15px;
  padding: 10px;
  max-width: 100%; /* Prevent overflow */
}

/* Or for single column on narrow mobile */
@media (max-width: 400px) {
  .product-grid {
    grid-template-columns: 1fr; /* Single column */
  }
}
```
**Severity:** High
**Evidence:** `issue-homepage-5-mobile.png` (screenshot showing scrollbar)

---

#### Issue #6: Text Too Small for Mobile

**Element:** Product description text (class="product-description")
**Problem:** Product descriptions use 13px font size on mobile, below the 16px minimum recommended to prevent automatic zoom on iOS.
**Principle Violated:**
- **Mobile UX** - Typography (16px minimum body text)
- **WCAG 1.4.4** - Resize text (Level AA)
**Why It Matters:**
- Text is difficult to read without zooming
- iOS Safari will auto-zoom input fields with <16px text, causing jarring viewport changes
- Elderly users and users with mild vision impairment struggle with small text
**Recommendation:**
```css
/* Current (too small) */
.product-description {
  font-size: 13px;
  line-height: 1.4;
}

/* Fixed (readable) */
.product-description {
  font-size: 16px;
  line-height: 1.5; /* 24px line height */
}

/* If concerned about space, use 14px minimum */
@media (max-width: 375px) {
  .product-description {
    font-size: 14px; /* Still better than 13px */
    line-height: 1.5;
  }
}
```
**Severity:** Medium
**Evidence:** `issue-homepage-6-mobile.png`

---

### Responsive Issues

#### Issue #7: Navigation Breaks at Tablet Width (768px-900px)

**Breakpoint:** 768px - 900px
**Problem:** At 850px width, desktop navigation bar displays all 7 menu items in a row, but they wrap to two lines, causing:
1. Second row of nav items overlaps hero section content
2. Logo and menu items misaligned vertically
3. Creates 100px of unusable space at top of page
**Principle Violated:**
- **Nielsen #4** - Consistency and standards
- **Responsive Design** - Navigation should adapt to available space
**Why It Matters:**
- Makes site appear broken during window resize or on smaller laptop screens
- Hero section call-to-action ("Shop Now") is partially obscured
- Tablet landscape (1024×768) users affected
**Recommendation:**
```css
/* Add hamburger menu breakpoint earlier */

/* Desktop nav */
@media (min-width: 901px) {
  .main-nav {
    display: flex;
    flex-direction: row;
  }
  .hamburger-menu {
    display: none;
  }
}

/* Tablet/small laptop - use hamburger */
@media (max-width: 900px) {
  .main-nav {
    display: none;
  }
  .hamburger-menu {
    display: block;
  }
}
```
**Severity:** Medium
**Evidence:** `issue-homepage-7-responsive-850px.png`

---

#### Issue #8: Content Parity - Filters Hidden on Mobile

**Breakpoint:** Mobile (<768px)
**Problem:** Product filtering options (Price, Brand, Rating) visible on desktop sidebar are completely hidden on mobile. No "Filters" button or drawer to access them.
**Principle Violated:**
- **Responsive Design** - Content parity (critical features should be available on all viewports)
- **Nielsen #7** - Flexibility and efficiency of use
**Why It Matters:**
- Mobile users cannot filter products, forcing them to scroll through all items
- E-commerce sites see 20-30% increase in conversions when filters are available
- Mobile represents 60% of traffic - majority of users lack this critical feature
- Alternative: users must switch to desktop to use filters
**Recommendation:**
```html
<!-- Add filter toggle for mobile -->
<button class="mobile-filter-toggle" aria-expanded="false">
  <svg><!-- filter icon --></svg>
  Filters
</button>

<div class="filter-sidebar" aria-hidden="true">
  <!-- Filter options -->
</div>
```

```css
/* Mobile: Show filter button, hide sidebar initially */
@media (max-width: 767px) {
  .mobile-filter-toggle {
    display: block;
    width: 100%;
    margin-bottom: 16px;
  }

  .filter-sidebar {
    position: fixed;
    top: 0;
    left: -100%;
    width: 80%;
    height: 100vh;
    background: white;
    transition: left 0.3s;
    z-index: 1000;
  }

  .filter-sidebar[aria-hidden="false"] {
    left: 0; /* Slide in when opened */
  }
}

/* Desktop: Hide button, show sidebar inline */
@media (min-width: 768px) {
  .mobile-filter-toggle {
    display: none;
  }

  .filter-sidebar {
    position: static;
    width: 250px;
  }
}
```
**Severity:** High
**Evidence:** `issue-homepage-8-comparison-mobile-vs-desktop.png`

---

## Summary Statistics

- **Pages Audited:** 1 (homepage) across 2 viewports
- **Total Issues:** 8
- **By Severity:**
  - High: 5 issues (form labels, contrast, touch targets, horizontal scroll, missing filters)
  - Medium: 3 issues (loading states, text size, navigation break)
- **By Category:**
  - Accessibility: 3 issues (labels, contrast, touch targets)
  - Usability: 2 issues (loading states, navigation)
  - Responsive: 2 issues (horizontal scroll, content parity)
  - Mobile UX: 1 issue (text size)

---

## Actions Skipped (User Permissions)

- **Checkout flow:** Not tested per user request (requires real payment)
- **Account deletion:** Not tested per user request (destructive action)
- **Form submissions:** Newsletter signup not submitted (real user data)

---

## Recommendations Summary

### Immediate Fixes (High Priority)
1. Add proper labels to all form inputs
2. Fix color contrast on sale badges (2.1:1 → 7.2:1)
3. Increase touch target sizes to 44×44px minimum
4. Fix horizontal scrollbar on mobile
5. Add mobile filter access

### Short-term Improvements (Medium Priority)
6. Add loading states to async buttons
7. Increase mobile text size to 16px minimum
8. Adjust navigation breakpoint to prevent wrapping

### Process Recommendations
- Establish 44×44px touch target minimum in design system
- Add automated color contrast checks to CI/CD
- Test on actual mobile devices, not just resized browser
- Implement responsive design checklist before launch

---

**End of Report**

This example demonstrates:
✓ Specific elements identified (refs, selectors)
✓ Multiple frameworks referenced (Nielsen, WCAG, Mobile UX)
✓ Clear user impact explained
✓ Actionable fixes with code examples
✓ Evidence documented (screenshot paths)
✓ Severity ratings justified
✓ Organized by viewport
✓ Summary statistics provided
✓ Skipped actions logged
