# Nielsen's 10 Usability Heuristics

Reference guide for systematic usability evaluation. Developed by Jakob Nielsen (1994), these heuristics represent fundamental principles of user interface design.

## Quick Reference Table

| # | Heuristic | Key Question | Common Violations |
|---|-----------|--------------|-------------------|
| 1 | Visibility of system status | Does user know what's happening? | No loading states, unclear current location |
| 2 | Match real world | Does it speak the user's language? | Technical jargon, unfamiliar icons |
| 3 | User control & freedom | Can user undo mistakes? | No cancel button, no back, trapped in flows |
| 4 | Consistency & standards | Are things the same throughout? | Inconsistent terminology, varying layouts |
| 5 | Error prevention | Does it prevent mistakes? | No confirmation on delete, poor validation |
| 6 | Recognition vs recall | Is information visible? | Hidden options, memorization required |
| 7 | Flexibility & efficiency | Are there shortcuts? | No search, no filters, no keyboard shortcuts |
| 8 | Aesthetic & minimalist | Is it focused? | Visual clutter, unnecessary information |
| 9 | Error recovery | Do errors help users fix problems? | Vague errors, no solutions provided |
| 10 | Help & documentation | Is help available when needed? | No help, hard to find, not task-focused |

---

## 1. Visibility of System Status

**Principle**: System should always keep users informed about what's going on through appropriate feedback within reasonable time.

### What to Check:
- Loading indicators for operations >1 second
- Current page/section highlighted in navigation
- Form submission confirmation
- Progress bars for multi-step processes
- Upload/download progress
- "Saving..." / "Saved" status indicators
- Search in progress indicators
- Disabled states clearly indicated

### Common Violations:
- Button click with no feedback (did it work?)
- Long load with blank screen
- Current page not highlighted in nav
- Form submits with no confirmation
- No indication that background process running
- Unclear if changes have been saved

### Good Examples:
- Spinner during AJAX requests
- Progress bar: "Step 2 of 4"
- Toast notification: "Item added to cart"
- Breadcrumb navigation showing current location
- Active nav item highlighted
- "Saving..." then "All changes saved at 3:42pm"

### Testing in Playwright:
```javascript
// Check for loading states
await page.click('button[type="submit"]');
// Should see loading indicator before result
await page.waitForSelector('[role="status"]', { timeout: 1000 });
```

---

## 2. Match Between System and Real World

**Principle**: System should speak the users' language, with words, phrases, and concepts familiar to the user, rather than system-oriented terms.

### What to Check:
- User-friendly language (not technical jargon)
- Metaphors match real-world concepts
- Icons are recognizable and standard
- Information appears in natural, logical order
- Dates/times in user's format
- Familiar terminology for user's domain

### Common Violations:
- Technical error messages: "Error 0x80004005"
- Jargon: "Flush cache" instead of "Clear saved data"
- Unfamiliar icons with no labels
- Illogical ordering (not alphabetical, chronological, or priority-based)
- US-only date format for international users
- System-centric language: "DB sync failed"

### Good Examples:
- "Trash" icon for delete (familiar metaphor)
- "Shopping cart" instead of "order buffer"
- "Save" not "persist to storage"
- Calendar icon for date picker
- Plain language: "We couldn't find that page" not "404 Not Found"

### Testing Approach:
- Read all visible text - is it user-friendly?
- Check icon meanings - are they standard?
- Review error messages - are they plain language?

---

## 3. User Control and Freedom

**Principle**: Users often choose system functions by mistake and need clearly marked "emergency exit" to leave unwanted state without going through extended dialog.

### What to Check:
- Undo/cancel available for actions
- Easy to exit current state
- Browser back button works
- Can close modals/dialogs easily
- Can exit multi-step flows
- Destructive actions are reversible or have confirmation

### Common Violations:
- No "Cancel" button on forms
- Can't dismiss modal without completing action
- Back button breaks (SPA issue)
- Trapped in wizard/flow with no exit
- Delete with no undo
- Can't stop long-running process

### Good Examples:
- "Cancel" next to "Save" on all forms
- X button on modals
- "Back" button in multi-step flows
- "Undo" after delete
- Confirmation: "Are you sure? This can't be undone"
- Breadcrumbs allow jumping to any previous step

### Testing in Playwright:
```javascript
// Check cancel works
await page.click('button:has-text("Edit")');
await page.click('button:has-text("Cancel")');
// Should return to previous state unchanged

// Check back button
await page.goBack();
// Should work, not throw error
```

---

## 4. Consistency and Standards

**Principle**: Users should not have to wonder whether different words, situations, or actions mean the same thing. Follow platform conventions.

### What to Check:
- Consistent terminology across site
- UI patterns repeat (same button styles, layouts)
- Navigation in same place on every page
- Icons used consistently for same actions
- Colors mean same thing throughout
- Follows platform conventions (web, iOS, Android standards)

### Common Violations:
- "Submit" on one form, "Send" on another, "Go" on third
- Primary button sometimes blue, sometimes green
- Logo links to home on most pages but not all
- "Settings" called "Preferences" in some places
- Search icon top-right on some pages, top-left on others
- Mobile app doesn't follow platform guidelines

### Good Examples:
- All primary actions use same button style
- Navigation identical on all pages
- Consistent icon set (Font Awesome, Material Icons)
- Same terminology in nav, headings, and body
- Follows web standards (logo → home, underlined links, etc.)

### Testing Approach:
- Visit multiple pages, compare layouts
- List all terms for same concept
- Check button styles consistency
- Verify navigation placement

---

## 5. Error Prevention

**Principle**: Even better than good error messages is a careful design which prevents a problem from occurring in the first place.

### What to Check:
- Confirmation for destructive actions
- Input validation before submission
- Constraints clearly shown
- Helpful suggestions/autocomplete
- Disable options that aren't valid
- Defaults that prevent common errors

### Common Violations:
- Delete with no confirmation
- Form submits invalid data, then shows errors
- Password requirements shown AFTER failed attempt
- Can select invalid date ranges
- No warning before leaving unsaved changes
- Allows double-submission

### Good Examples:
- "Delete this item? This can't be undone. [Cancel] [Delete]"
- Inline validation as user types
- Password requirements shown upfront
- Date picker disables past dates (if not valid)
- "You have unsaved changes. Leave anyway?"
- Submit button disabled while processing

### Testing in Playwright:
```javascript
// Check delete confirmation
await page.click('button:has-text("Delete")');
const dialog = await page.waitForSelector('[role="alertdialog"]');
// Should show confirmation before deleting

// Check validation before submit
await page.fill('input[type="email"]', 'invalid-email');
await page.click('button[type="submit"]');
// Should show inline error, not submit
```

---

## 6. Recognition Rather Than Recall

**Principle**: Minimize user's memory load by making objects, actions, and options visible. User should not have to remember information from one part of dialog to another.

### What to Check:
- Options visible, not memorized
- Instructions visible when needed
- Recently used items accessible
- Autocomplete/suggestions available
- Tooltips explain unfamiliar elements
- No need to remember from previous page

### Common Violations:
- Dropdown with no search (100+ options to scan)
- Instructions on Step 1, needed on Step 3
- Must remember email format requirements
- No "recent" or "favorites" for frequent items
- Abbreviations without tooltips
- Need to remember info from previous screen

### Good Examples:
- Autocomplete in search
- Tooltips on icon buttons
- "Recent documents" list
- Instructions remain visible throughout form
- Dropdown with search (not scanning)
- Password requirements shown next to field (not just on signup page)

### Testing Approach:
- Is all needed info visible?
- Are choices clear without memorization?
- Are instructions accessible when needed?

---

## 7. Flexibility and Efficiency of Use

**Principle**: Accelerators—unseen by novice user—may often speed up interaction for expert user such that system can cater to both inexperienced and experienced users.

### What to Check:
- Keyboard shortcuts available
- Search functionality for finding things quickly
- Filters/sorting for long lists
- Bulk actions for common tasks
- Customization options
- Saves user preferences

### Common Violations:
- No keyboard navigation
- No search (must browse to find)
- Can't filter/sort long lists
- Must do repetitive actions one at a time
- No way to customize interface
- Doesn't remember user preferences

### Good Examples:
- Keyboard shortcuts displayed: "Cmd+S to save"
- Search bar for navigation
- Filter controls on data tables
- "Select all" for bulk operations
- Customizable dashboard
- Remembers last used settings

### Testing in Playwright:
```javascript
// Check keyboard navigation
await page.keyboard.press('Tab');
await page.keyboard.press('Enter');
// Should navigate without mouse

// Check search
await page.fill('input[type="search"]', 'query');
// Should filter results quickly
```

---

## 8. Aesthetic and Minimalist Design

**Principle**: Dialogues should not contain information which is irrelevant or rarely needed. Every extra unit of information competes with relevant units and diminishes their relative visibility.

### What to Check:
- No unnecessary elements
- Clear visual hierarchy
- White space used effectively
- Important content stands out
- No visual clutter
- Progressive disclosure (advanced options hidden initially)

### Common Violations:
- Walls of text with no hierarchy
- Too many options shown at once
- Cluttered interface with competing elements
- Equal emphasis on everything (nothing stands out)
- Ads/promos distract from main content
- Advanced settings mixed with basic settings

### Good Examples:
- Clear heading hierarchy (H1 > H2 > body)
- White space separates sections
- Primary action stands out visually
- "Advanced options" collapsed by default
- Focused interface (one main task per page)
- Minimal decorative elements

### Testing Approach:
- What's the first thing you see? (Should be most important)
- Is there visual clutter?
- Is hierarchy clear?
- Can you identify main action quickly?

---

## 9. Help Users Recognize, Diagnose, and Recover from Errors

**Principle**: Error messages should be expressed in plain language (no codes), precisely indicate the problem, and constructively suggest a solution.

### What to Check:
- Error messages in plain language
- Specific problem indicated
- Solution suggested
- Error location highlighted
- Maintains user's data (doesn't clear form)
- Severity clear (warning vs error vs info)

### Common Violations:
- "Error 500" (no explanation)
- "Invalid input" (which field? why?)
- "Please try again" (try what differently?)
- Form cleared on error
- Error message at top of page, problem at bottom
- No suggestion for fixing

### Good Examples:
- "Email address must include @. You entered: user@domain (missing .com)"
- "Password must be at least 8 characters. Currently 6 characters."
- Error next to problem field (not just at top)
- "File too large (5.2MB). Maximum size is 5MB. Try compressing the image."
- Form data preserved after error
- "Did you mean john@example.com?" (for john@exmaple.com)

### Testing in Playwright:
```javascript
// Trigger validation error
await page.fill('input[type="email"]', 'invalid');
await page.click('button[type="submit"]');

// Check error message
const error = await page.textContent('.error-message');
// Should be specific and helpful, not just "Invalid"
```

---

## 10. Help and Documentation

**Principle**: Even though it's better if system can be used without documentation, it may be necessary to provide help. Such information should be easy to search, focused on user's task, list concrete steps, and not be too large.

### What to Check:
- Help accessible (without leaving context)
- Search in help/docs
- Task-focused (not feature-focused)
- Concrete steps provided
- Examples included
- Context-sensitive help

### Common Violations:
- No help available
- Help hidden in buried settings
- No search in documentation
- Docs describe features, not tasks ("The API endpoint..." vs "To export data...")
- No examples, just descriptions
- Must leave page to access help

### Good Examples:
- "?" icon next to complex features
- Help panel slides in (doesn't navigate away)
- Searchable knowledge base
- Task-based articles: "How to export your data"
- Code examples and screenshots
- Contextual help: "What's this?" tooltips

### Testing Approach:
- Is help accessible from every page?
- Can you search help content?
- Are examples provided?
- Is it task-focused?

---

## Using These Heuristics

### Systematic Evaluation Process:
1. For EACH page audited
2. Check EACH of the 10 heuristics explicitly
3. Document specific violations (not generic)
4. Tie to specific elements (ref from snapshot)
5. Explain user impact
6. Provide concrete fix

### Severity Ratings:
- **High**: Prevents task completion or severely impacts usability
- **Medium**: Causes confusion or requires workarounds
- **Low**: Minor annoyance, doesn't block tasks

### Example Finding:
```markdown
#### Issue: No Loading Indicator on Form Submit

**Element:** `form#contact-form button[type="submit"]` (ref=e23)
**Principle Violated:** Nielsen #1 - Visibility of System Status
**Problem:** Submit button provides no feedback when clicked. User waits 2-3 seconds for response with no indication that request is processing.
**Why It Matters:** Users may click multiple times thinking first click didn't work, causing duplicate submissions. Or they may leave the page thinking it's broken.
**Recommendation:**
```javascript
// Add loading state
button.addEventListener('click', async (e) => {
  e.target.disabled = true;
  e.target.textContent = 'Sending...';
  await submitForm();
  e.target.textContent = 'Sent!';
});
```
**Severity:** Medium
**Evidence:** `issue-contact-1-desktop.png`
```

---

## References

- Nielsen, J. (1994). "10 Usability Heuristics for User Interface Design"
- Nielsen Norman Group: https://www.nngroup.com/articles/ten-usability-heuristics/
