# WCAG 2.1 Guidelines - Quick Reference

Web Content Accessibility Guidelines (WCAG) 2.1 are the international standard for web accessibility. This guide focuses on Level A and AA criteria (legal requirements in many jurisdictions).

## POUR Framework

WCAG organizes around four principles: **Perceivable, Operable, Understandable, Robust**.

| Principle | Core Question | Quick Check |
|-----------|---------------|-------------|
| **Perceivable** | Can users perceive the content? | Alt text, captions, color contrast, adaptable layout |
| **Operable** | Can users operate the interface? | Keyboard access, enough time, no seizures, navigation aids |
| **Understandable** | Can users understand the content and interface? | Readable text, predictable behavior, input help |
| **Robust** | Does it work with assistive technologies? | Valid HTML, proper ARIA, compatible markup |

---

## 1. Perceivable

Content must be presentable to users in ways they can perceive.

### 1.1 Text Alternatives

**Success Criteria:**

**1.1.1 Non-text Content (Level A)**
- All images, icons, and graphics have text alternatives (alt attributes)
- Decorative images use alt=""
- Complex graphics have extended descriptions
- Form buttons/inputs have accessible names

**Quick Test:**
```javascript
// Find images without alt
const images = document.querySelectorAll('img');
const noAlt = Array.from(images).filter(img => !img.hasAttribute('alt'));
```

**Common Violations:**
- `<img src="logo.png">` (missing alt)
- `<img src="decorative-line.png" alt="decorative line">` (should be alt="")
- Icon buttons without aria-label
- Image links without descriptive text

**Good Examples:**
- `<img src="chart.png" alt="Sales increased 40% from Q1 to Q2">`
- `<img src="spacer.gif" alt="">` (decorative)
- `<button aria-label="Close"><img src="x-icon.svg" alt=""></button>`

---

### 1.2 Time-based Media

**Success Criteria:**

**1.2.1 Audio-only and Video-only (Level A)**
- Audio-only: Provide transcript
- Video-only (silent): Provide text alternative or audio description

**1.2.2 Captions (Level A)**
- Prerecorded video has captions

**1.2.3 Audio Description or Media Alternative (Level A)**
- Prerecorded video has audio description OR full text transcript

**Quick Test:**
- Check for `<video>` and `<audio>` elements
- Verify `<track kind="captions">` present

---

### 1.3 Adaptable

**Success Criteria:**

**1.3.1 Info and Relationships (Level A)**
- Structure conveyed through markup (headings, lists, tables)
- Visual relationships also in code
- Form labels properly associated

**Quick Test:**
```javascript
// Check form labels
const inputs = document.querySelectorAll('input, select, textarea');
const unlabeled = Array.from(inputs).filter(input => {
  return !input.labels.length &&
         !input.getAttribute('aria-label') &&
         !input.getAttribute('aria-labelledby');
});
```

**Common Violations:**
- Visual headings not using `<h1>-<h6>`
- Lists styled to look like lists but not using `<ul>`/`<ol>`
- Tables used for layout (should use CSS Grid/Flexbox)
- Input without associated `<label>`

**Good Examples:**
- `<h1>Page Title</h1>` (not `<div class="title">`)
- `<ul><li>Item 1</li><li>Item 2</li></ul>` (not `<div>• Item 1<br>• Item 2</div>`)
- `<label for="email">Email:</label><input id="email">`

**1.3.2 Meaningful Sequence (Level A)**
- Reading order in code matches visual order
- Tab order logical

**1.3.3 Sensory Characteristics (Level A)**
- Don't rely solely on shape, size, position, or sound
- "Click the green button" not "Click the button on the right"

---

### 1.4 Distinguishable

**Success Criteria:**

**1.4.1 Use of Color (Level A)**
- Color not the only way to convey information
- Links distinguishable by more than color alone

**Example:**
- ❌ "Required fields in red" (color only)
- ✅ "Required fields marked with *" (symbol + color)

**1.4.2 Audio Control (Level A)**
- Auto-playing audio can be paused/stopped/muted

**1.4.3 Contrast (Minimum) (Level AA)**
- Text has 4.5:1 contrast ratio (3:1 for large text 18pt+)
- UI components and graphics have 3:1 contrast

**Quick Test:**
```javascript
// Check color contrast (simplified - use full library for accuracy)
const element = document.querySelector('.text');
const style = getComputedStyle(element);
const color = style.color;
const bgColor = style.backgroundColor;
// Calculate contrast ratio - should be >= 4.5:1
```

**Common Violations:**
- Light gray text on white background
- Low contrast on buttons/inputs
- Placeholder text too light

**Good Examples:**
- Black text on white: 21:1 (excellent)
- #767676 on white: 4.54:1 (passes)
- #777 on white: 4.47:1 (fails - just barely)

**1.4.4 Resize Text (Level AA)**
- Text can be resized up to 200% without loss of content or functionality

**1.4.5 Images of Text (Level AA)**
- Use actual text, not images of text (except logos)

---

## 2. Operable

User interface components and navigation must be operable.

### 2.1 Keyboard Accessible

**Success Criteria:**

**2.1.1 Keyboard (Level A)**
- All functionality available via keyboard
- No keyboard trap

**Quick Test:**
```javascript
// Tab through entire page
// Can you:
// - Reach all interactive elements?
// - Activate buttons/links with Enter?
// - Escape from modals with Esc?
// - Use forms entirely with keyboard?
```

**Common Violations:**
- Click-only buttons (no keyboard handler)
- Modal can't be dismissed with Esc
- Custom dropdown doesn't respond to arrow keys
- Focus trapped in modal with no exit

**Good Examples:**
- All buttons activatable with Enter/Space
- Modal closes on Esc key
- Arrow keys navigate dropdown options
- Skip to main content link

**2.1.2 No Keyboard Trap (Level A)**
- Focus can be moved away from any component using only keyboard
- If requires more than arrow keys, user is informed

**2.1.4 Character Key Shortcuts (Level A)**
- If single-character shortcuts exist, can be turned off or remapped

---

### 2.2 Enough Time

**Success Criteria:**

**2.2.1 Timing Adjustable (Level A)**
- If time limit, user can turn off, adjust, or extend

**2.2.2 Pause, Stop, Hide (Level A)**
- Moving, blinking, scrolling content that starts automatically and lasts >5 seconds can be paused

**Example:** Carousel with auto-advance must have pause button

---

### 2.3 Seizures and Physical Reactions

**Success Criteria:**

**2.3.1 Three Flashes or Below Threshold (Level A)**
- No content flashes more than 3 times per second

---

### 2.4 Navigable

**Success Criteria:**

**2.4.1 Bypass Blocks (Level A)**
- Skip links to bypass repeated content

**Quick Test:**
- First Tab on page should reveal "Skip to main content"
- Clicking should jump focus to main content

**2.4.2 Page Titled (Level A)**
- Each page has unique, descriptive `<title>`

**2.4.3 Focus Order (Level A)**
- Focus order is logical and intuitive

**2.4.4 Link Purpose (Level A)**
- Link text describes destination
- Avoid "click here" or "read more" without context

**Common Violations:**
- "Click here" (where?)
- "Read more" × 5 on same page (read more about what?)

**Good Examples:**
- "Read more about WCAG 2.1 updates"
- "Download the accessibility report (PDF, 2.3MB)"

**2.4.5 Multiple Ways (Level AA)**
- More than one way to find pages (search, sitemap, nav)

**2.4.6 Headings and Labels (Level AA)**
- Headings and labels descriptive

**2.4.7 Focus Visible (Level AA)**
- Keyboard focus indicator visible (3:1 contrast minimum)

**Quick Test:**
```css
/* Check if focus styles exist and are visible */
:focus {
  outline: 2px solid #0066CC; /* Visible outline */
}
```

---

## 3. Understandable

Information and operation of user interface must be understandable.

### 3.1 Readable

**Success Criteria:**

**3.1.1 Language of Page (Level A)**
- Page language identified: `<html lang="en">`

**3.1.2 Language of Parts (Level AA)**
- Changes in language marked: `<span lang="es">Hola</span>`

---

### 3.2 Predictable

**Success Criteria:**

**3.2.1 On Focus (Level A)**
- Receiving focus doesn't cause unexpected context change
- No auto-submit on focus

**3.2.2 On Input (Level A)**
- Changing a setting doesn't automatically cause context change without warning
- Dropdown selection doesn't auto-navigate

**Common Violations:**
- Select dropdown auto-submits form on change
- Input field auto-advances to next step on fill

**Good Examples:**
- Dropdown changes value, requires clicking "Go" to submit
- Form fields have "Next" button (not auto-advance)

**3.2.3 Consistent Navigation (Level AA)**
- Navigation in same order across pages

**3.2.4 Consistent Identification (Level AA)**
- Components with same functionality labeled consistently

---

### 3.3 Input Assistance

**Success Criteria:**

**3.3.1 Error Identification (Level A)**
- Errors clearly identified and described in text

**Common Violations:**
- Red border only (no text explaining error)
- "Invalid input" (which field? why invalid?)

**Good Examples:**
- "Email address is required"
- "Password must be at least 8 characters. Currently 6 characters."

**3.3.2 Labels or Instructions (Level A)**
- Labels or instructions provided for user input

**3.3.3 Error Suggestion (Level AA)**
- Suggestions provided for fixing errors

**Example:** "Did you mean john@example.com?" for john@exmaple.com

**3.3.4 Error Prevention (Legal, Financial, Data) (Level AA)**
- For important transactions: reversible, verified, or confirmed

**Example:** "Delete account" requires confirmation dialog

---

## 4. Robust

Content must be robust enough to be interpreted reliably by wide variety of user agents, including assistive technologies.

### 4.1 Compatible

**Success Criteria:**

**4.1.1 Parsing (Level A) - Deprecated in WCAG 2.2**
- HTML validates (no duplicate IDs, proper nesting)

**Quick Test:**
```javascript
// Check for duplicate IDs
const ids = Array.from(document.querySelectorAll('[id]')).map(el => el.id);
const duplicates = ids.filter((id, index) => ids.indexOf(id) !== index);
```

**4.1.2 Name, Role, Value (Level A)**
- Custom controls have proper ARIA roles, states, properties
- Name and role determinable for all UI components

**Common Violations:**
- `<div onclick="...">` without role="button"
- Custom checkbox without aria-checked
- Expandable section without aria-expanded

**Good Examples:**
```html
<div role="button" tabindex="0" aria-label="Close">×</div>

<button aria-expanded="false" aria-controls="menu">
  Menu
</button>

<div role="checkbox" aria-checked="true" tabindex="0">
  Accept terms
</div>
```

**4.1.3 Status Messages (Level AA - WCAG 2.1)**
- Status messages can be determined programmatically
- Use aria-live, role="status", role="alert"

**Example:**
```html
<div role="status" aria-live="polite">
  Item added to cart
</div>
```

---

## Automated Check Patterns

### JavaScript Checks to Run

```javascript
// 1. Images without alt
const noAlt = document.querySelectorAll('img:not([alt])');

// 2. Inputs without labels
const unlabeled = Array.from(document.querySelectorAll('input')).filter(
  input => !input.labels.length &&
           !input.getAttribute('aria-label') &&
           !input.getAttribute('aria-labelledby')
);

// 3. Buttons without accessible names
const unnamedButtons = Array.from(document.querySelectorAll('button')).filter(
  btn => !btn.textContent.trim() &&
         !btn.getAttribute('aria-label') &&
         !btn.getAttribute('aria-labelledby')
);

// 4. Heading hierarchy
const headings = Array.from(document.querySelectorAll('h1,h2,h3,h4,h5,h6'))
  .map(h => parseInt(h.tagName[1]));
// Check for skipped levels

// 5. Duplicate IDs
const ids = Array.from(document.querySelectorAll('[id]')).map(el => el.id);
const dupIds = [...new Set(ids.filter((id, i) => ids.indexOf(id) !== i))];

// 6. Links without href or text
const badLinks = document.querySelectorAll('a:not([href]), a:empty');

// 7. Lang attribute
const hasLang = document.documentElement.hasAttribute('lang');

// 8. Landmarks
const hasMain = document.querySelectorAll('main, [role="main"]').length === 1;
const hasNav = document.querySelectorAll('nav, [role="navigation"]').length > 0;

// 9. Form validation
const requiredInputs = document.querySelectorAll('[required]');
// Check if aria-required="true" or aria-invalid used

// 10. Color contrast (needs specialized library)
// Use axe-core or similar for accurate contrast checks
```

---

## Priority Matrix

| Severity | Impact | Examples |
|----------|--------|----------|
| **Critical (Level A)** | Blocks access for disabled users | No alt text, keyboard trap, no form labels |
| **High (Level AA)** | Major barriers | Low contrast, no focus visible, unclear errors |
| **Medium** | Usability impaired | Inconsistent navigation, no skip links |
| **Low** | Minor inconvenience | Decorative images with descriptive alt (should be "") |

---

## Using WCAG in Audits

### Systematic Approach:
1. Run automated checks (JavaScript above)
2. Test keyboard navigation manually
3. Check color contrast with tools
4. Verify heading structure
5. Test with screen reader (if possible)

### Reporting Format:
```markdown
**Issue:** Form inputs lack labels
**WCAG Criterion:** 1.3.1 Info and Relationships (Level A)
**Impact:** Screen reader users cannot determine purpose of form fields
**Elements Affected:** 3 of 5 inputs (email, password, confirm-password)
**Recommendation:**
<label for="email">Email Address</label>
<input id="email" type="email">
**Severity:** Critical (Level A violation)
```

---

## References

- WCAG 2.1: https://www.w3.org/WAI/WCAG21/quickref/
- Understanding WCAG: https://www.w3.org/WAI/WCAG21/Understanding/
- Techniques: https://www.w3.org/WAI/WCAG21/Techniques/
