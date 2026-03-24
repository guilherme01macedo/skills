# Performance Impact on UX

How performance metrics translate to user experience quality.

## Core Web Vitals → UX Impact

### Largest Contentful Paint (LCP)
**Measures**: Loading performance - when main content visible
**Target**: <2.5 seconds
**UX Impact**:
- >2.5s: Users perceive site as slow
- >4s: Users may abandon page
- User impression of speed formed in first 2 seconds

**Common Causes**:
- Large unoptimized images
- Slow server response
- Render-blocking resources
- No loading indicators

**UX Fixes**:
- Show skeleton screen immediately
- Load critical content first
- Optimize images (WebP, lazy loading)
- Add progress indicators

### First Input Delay (FID)
**Measures**: Interactivity - how quickly site responds to first interaction
**Target**: <100ms
**UX Impact**:
- >100ms: Feels sluggish
- >300ms: Noticeably laggy
- Users think clicks didn't register, click multiple times

**Common Causes**:
- Heavy JavaScript execution blocking main thread
- Large third-party scripts
- Expensive event handlers

**UX Fixes**:
- Debounce expensive operations
- Use Web Workers for heavy computation
- Provide immediate visual feedback (button state change)
- Break up long tasks

### Cumulative Layout Shift (CLS)
**Measures**: Visual stability - unexpected layout shifts
**Target**: <0.1
**UX Impact**:
- User about to click, element shifts, clicks wrong thing
- Reading text, layout shifts, loses place
- Extremely frustrating, feels broken

**Common Causes**:
- Images without dimensions
- Ads/embeds loading late
- Fonts swapping (FOIT/FOUT)
- Dynamic content injected above fold

**UX Fixes**:
- Reserve space for images: `<img width="800" height="600">`
- Reserve space for ads/embeds
- Use `font-display: swap` carefully
- Load dynamic content below fold or with reserved space

---

## Perceived Performance

**Principle**: Users care about *feeling* of speed more than actual milliseconds.

### Techniques

#### 1. Skeleton Screens
**Instead of**: Blank screen → spinner → content
**Use**: Immediate layout skeleton → content fills in
**Impact**: Feels 2-3x faster even if same actual time

```html
<!-- Show immediately -->
<div class="skeleton-card">
  <div class="skeleton-image"></div>
  <div class="skeleton-text"></div>
  <div class="skeleton-text short"></div>
</div>
```

#### 2. Optimistic UI
**Instead of**: Click → wait → see result
**Use**: Click → show result immediately → sync in background
**Impact**: Feels instant
**Risk**: Must handle failures gracefully (undo if sync fails)

Example: Like button turns blue immediately, API call happens in background

#### 3. Progressive Enhancement
**Instead of**: Nothing until everything loads
**Use**: Show content immediately, enhance with interactivity when JS loads
**Impact**: Site usable faster, graceful degradation

#### 4. Lazy Loading
**Instead of**: Load all images/components upfront
**Use**: Load what's visible, lazy load rest
**Impact**: Faster initial page load, smoother experience

```html
<img loading="lazy" src="image.jpg" alt="...">
```

---

## Loading States

### No Feedback (❌ Worst UX)
```html
<button onclick="submit()">Submit</button>
```
User clicks, nothing happens for 2 seconds → confusion, repeat clicks

### Spinner (✅ Basic)
```html
<button onclick="showSpinner(); submit()">
  <span class="text">Submit</span>
  <span class="spinner hidden">Loading...</span>
</button>
```
Better, but generic

### Specific Feedback (✅✅ Best)
```html
<button onclick="submit()">
  <span class="idle">Submit Application</span>
  <span class="loading hidden">Submitting...</span>
  <span class="success hidden">Submitted!</span>
</button>
```
User knows exactly what's happening

---

## Network Errors → UX

### Silent Failure (❌ Worst)
Error happens, user sees nothing → thinks it worked, but didn't

### Technical Error (❌ Bad)
"Error 500: Internal Server Error" → unhelpful, scary

### Helpful Error (✅ Good)
"We couldn't save your changes. Check your connection and try again."

### Helpful Error + Retry (✅✅ Best)
"We couldn't save your changes. Check your connection and try again. [Retry]"
Plus: Auto-retry in background, notify when succeeded

---

## Timeouts & Long Operations

### Immediate Operations (<100ms)
**UX**: No feedback needed, feels instant
**Examples**: Button state change, dropdown open

### Fast Operations (100ms - 1s)
**UX**: Show loading indicator
**Examples**: Form submit, page navigation

### Moderate Operations (1-10s)
**UX**: Progress indicator, percentage if possible
**Examples**: File upload, search with many results

### Long Operations (>10s)
**UX**: Progress bar, time estimate, allow background/cancel
**Examples**: Video export, report generation

---

## Performance Budget → UX Budget

| Metric | Target | UX Impact if Exceeded |
|--------|--------|----------------------|
| Time to Interactive | <3s | Users abandon (53% mobile) |
| LCP | <2.5s | Perceived as slow |
| FID | <100ms | Feels laggy |
| CLS | <0.1 | Mis-clicks, frustration |
| Page Size | <1MB | Slow on mobile, expensive data |
| JS Bundle | <300KB | Slow to interactive |
| Requests | <50 | Slow loading, many points of failure |

---

## Testing Performance Impact

### Playwright Tests

```javascript
// Measure LCP
const lcp = await page.evaluate(() => {
  return new Promise(resolve => {
    new PerformanceObserver(list => {
      const entries = list.getEntries();
      resolve(entries[entries.length - 1].renderTime);
    }).observe({ entryTypes: ['largest-contentful-paint'] });
  });
});

// Check for layout shifts
const cls = await page.evaluate(() => {
  return new Promise(resolve => {
    let clsScore = 0;
    new PerformanceObserver(list => {
      for (const entry of list.getEntries()) {
        if (!entry.hadRecentInput) {
          clsScore += entry.value;
        }
      }
      resolve(clsScore);
    }).observe({ entryTypes: ['layout-shift'] });

    // Wait 5s then resolve
    setTimeout(() => resolve(clsScore), 5000);
  });
});

// Check for slow network requests
const slowRequests = requests.filter(req => req.timing().responseEnd > 3000);
```

### UX Evaluation

- **LCP >2.5s**: Rate as High severity (users perceive as slow)
- **No loading states**: Rate as Medium severity (confusing)
- **CLS >0.1**: Rate as High severity (extremely frustrating)
- **FID >100ms**: Rate as Medium severity (feels laggy)

---

## Common Performance UX Issues

| Issue | UX Impact | Recommendation |
|-------|-----------|----------------|
| No loading indicator | User confused, clicks multiple times | Show spinner/skeleton immediately |
| Blank screen during load | Feels slow, users leave | Show skeleton screen or instant UI shell |
| Layout shifts | Mis-clicks, lost reading position | Reserve space for dynamic content |
| Slow form submit | User unsure if it worked | Disable button + "Submitting..." text |
| Heavy JS blocking | Delayed interactivity, frustration | Code split, lazy load, Web Workers |
| Images without dimensions | Layout shift when loading | Add width/height attributes |
| Long operation with no progress | User thinks it froze | Progress bar with percentage |

---

## References

- Web Vitals: https://web.dev/vitals/
- Perceived Performance: https://developer.mozilla.org/en-US/docs/Learn/Performance/Perceived_performance
- Core Web Vitals UX Impact: https://web.dev/vitals-business-impact/
