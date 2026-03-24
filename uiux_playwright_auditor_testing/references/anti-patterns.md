# Common UI/UX Anti-Patterns

Catalog of frequent design mistakes that harm usability.

## Navigation Anti-Patterns

### Mystery Meat Navigation
**Problem**: Navigation items unclear until hovered/clicked
**Example**: Icon-only nav with no labels, unlabeled hamburger menu
**Impact**: Users don't know where links go, exploration required
**Fix**: Add text labels, use standard icons, provide tooltips

### Too Many Navigation Levels
**Problem**: Deep hierarchies (4+ levels) hard to navigate
**Example**: Main Nav → Category → Subcategory → Sub-subcategory → Item
**Impact**: Users get lost, excessive clicking
**Fix**: Flatten hierarchy, use search, mega-menus for complex sites

### Inconsistent Navigation
**Problem**: Nav changes position/content across pages
**Example**: Nav on left on homepage, top on subpages
**Impact**: Disorientation, increased cognitive load
**Fix**: Consistent placement and structure site-wide

---

## Form Anti-Patterns

### Placeholders as Labels
**Problem**: Using placeholder text instead of labels
```html
<!-- ❌ BAD -->
<input type="email" placeholder="Email address">

<!-- ✅ GOOD -->
<label for="email">Email address</label>
<input id="email" type="email" placeholder="you@example.com">
```
**Impact**:
- Disappears when typing (can't verify field)
- Low contrast (accessibility issue)
- Not recognized as label by screen readers

### Required Field Indicators After Submit
**Problem**: Not showing which fields are required until form submitted
**Impact**: User wastes time filling form, then gets errors
**Fix**: Mark required fields upfront with * or "required" label

### Clearing Form on Error
**Problem**: Form data cleared when validation fails
**Impact**: Extreme frustration, users abandon
**Fix**: Preserve all entered data, highlight only errors

### No Inline Validation
**Problem**: Waiting until submit to show validation errors
**Impact**: User fills entire form, then gets 10 errors at once
**Fix**: Validate as user types (debounced), show errors immediately

### Unclear Error Messages
**Problem**: Generic errors that don't help user fix problem
**Example**: "Invalid input" (which field? what's wrong?)
**Fix**: Specific errors next to fields: "Email must include @"

---

## Content Anti-Patterns

### Wall of Text
**Problem**: Long paragraphs with no visual breaks
**Impact**: Overwhelming, users skip reading
**Fix**: Short paragraphs, headings, bullet lists, white space

### Auto-Playing Media
**Problem**: Video/audio starts without user action
**Impact**: Startling, bandwidth waste, accessibility issue
**Fix**: Require click to play, provide controls

### Popup Overload
**Problem**: Multiple popups/modals (newsletter, cookie, chat, etc.)
**Impact**: Frustration, obscures content, feels pushy
**Fix**: Minimize interruptions, consolidate requests, timing matters

### Infinite Scroll Without Pagination
**Problem**: No way to return to specific item or reach footer
**Impact**: Can't bookmark specific position, footer unreachable
**Fix**: Hybrid approach (load more button) or pagination

---

## Mobile Anti-Patterns

### Hover-Only Interactions
**Problem**: Functionality only works on hover (no touch equivalent)
**Example**: Dropdown menus that only open on hover
**Impact**: Completely broken on touch devices
**Fix**: Click/tap triggers, not hover

### Tiny Touch Targets
**Problem**: Buttons/links <44×44px
**Impact**: Mis-taps, frustration, accessibility fail
**Fix**: Minimum 44×44px with adequate spacing

### Forced Desktop View
**Problem**: Blocking mobile devices, forcing desktop site
**Impact**: Poor experience, zooming/panning required
**Fix**: Responsive design that works on all devices

### Fixed Position Overload
**Problem**: Fixed header + footer + chat + cookie banner = no content visible
**Impact**: Usable viewport reduced to sliver
**Fix**: Minimize fixed elements, use sticky (less aggressive)

---

## Accessibility Anti-Patterns

### Poor Color Contrast
**Problem**: Light text on light background, low contrast
**Impact**: Unreadable for users with vision impairments
**Fix**: 4.5:1 minimum contrast ratio for text

### Keyboard Traps
**Problem**: Focus enters element but can't exit with keyboard
**Example**: Modal with no Esc handler, tab loops within modal forever
**Impact**: Keyboard users stuck
**Fix**: Esc closes modals, tab escapes components

### Missing Alt Text
**Problem**: Images without alt attributes
**Impact**: Screen reader users miss content
**Fix**: Descriptive alt for meaningful images, alt="" for decorative

### Click Here Links
**Problem**: Links with generic text out of context
**Example**: "Click here to read more" (read more about what?)
**Impact**: Screen reader users hear list of "click here" links with no context
**Fix**: Descriptive link text: "Read more about WCAG 2.1 updates"

---

## Performance Anti-Patterns

### No Loading States
**Problem**: No feedback during async operations
**Impact**: Users think app is broken, click repeatedly
**Fix**: Spinners, skeleton screens, progress indicators

### Blocking UI
**Problem**: Entire interface freezes during operations
**Impact**: User can't do anything, feels sluggish
**Fix**: Asynchronous operations, show progress, allow cancellation

### Invisible Errors
**Problem**: Errors fail silently, no user feedback
**Impact**: User doesn't know something went wrong
**Fix**: Show error messages with clear explanation

---

## Trust & Security Anti-Patterns

### Fake Urgency
**Problem**: "Only 2 left!" (always shows 2), countdown timers that reset
**Impact**: Damages trust when users realize it's fake
**Fix**: Real scarcity only, honest messaging

### Hidden Costs
**Problem**: Showing low price, adding fees at checkout
**Impact**: Cart abandonment, distrust
**Fix**: Show full price upfront, itemize fees early

### Hard to Cancel
**Problem**: Easy to sign up, impossible to cancel (dark pattern)
**Impact**: Angry users, chargebacks, legal issues
**Fix**: Cancellation as easy as signup

### Checkbox Tricks
**Problem**: Pre-checked boxes for newsletters, opt-in buried in terms
**Impact**: Unwanted subscriptions, GDPR violations
**Fix**: Opt-in (not opt-out), clear separate checkboxes

---

## Search Anti-Patterns

### No Search on Content-Heavy Site
**Problem**: Site with 100s of pages but no search
**Impact**: Users can't find what they need
**Fix**: Implement search, especially for >50 pages

### Search That Returns Nothing
**Problem**: Exact match only, no fuzzy search, no suggestions
**Example**: "Accessability" finds nothing (should suggest "Accessibility")
**Impact**: User thinks content doesn't exist
**Fix**: Fuzzy matching, typo tolerance, "Did you mean...?"

### Search Box Too Small
**Problem**: Input field only shows 10-15 characters
**Impact**: Can't see full query, hard to edit
**Fix**: Wider field (40+ characters visible) or expands on focus

---

## Error Prevention Anti-Patterns

### No Confirmation on Destructive Actions
**Problem**: Delete/remove with one click, no undo
**Impact**: Accidental deletions, data loss
**Fix**: Confirmation dialog or undo option

### Ambiguous Buttons
**Problem**: "OK" vs "Cancel" unclear which does what
**Example**: "Delete this item? [OK] [Cancel]" (does OK mean delete or cancel?)
**Fix**: Descriptive buttons: [Cancel] [Delete Item]

---

## Visual Design Anti-Patterns

### Low Information Density
**Problem**: Excessive white space, only 1-2 items visible per screen
**Impact**: Excessive scrolling, hard to compare options
**Fix**: Balance white space with information density

### Everything Looks Clickable
**Problem**: All elements have hover effects, unclear what's interactive
**Impact**: Users click non-interactive elements
**Fix**: Clear distinction between interactive and static

### Banner Blindness
**Problem**: Important info styled like ads (banners, sidebars)
**Impact**: Users ignore it (trained to ignore ads)
**Fix**: Integrate important info into main content flow

---

## Testing for Anti-Patterns

### Automated Checks
```javascript
// Check for placeholder-as-label
const inputsWithoutLabels = Array.from(
  document.querySelectorAll('input[placeholder]')
).filter(input => !input.labels.length);

// Check for auto-playing media
const autoplayMedia = document.querySelectorAll(
  'video[autoplay], audio[autoplay]'
);

// Check touch target sizes
const smallTargets = Array.from(
  document.querySelectorAll('a, button, [onclick]')
).filter(el => {
  const rect = el.getBoundingClientRect();
  return rect.width < 44 || rect.height < 44;
});
```

### Manual Checks
- Try using site with keyboard only
- Try on mobile device
- Fill out forms (do errors help?)
- Try to cancel/unsubscribe (is it easy?)
- Look for dark patterns (tricky checkboxes, hidden costs)

---

## References

- Dark Patterns: https://www.deceptive.design/
- Nielsen Norman Group Anti-Patterns: https://www.nngroup.com/articles/
- A11y Anti-Patterns: https://www.a11yproject.com/posts/
