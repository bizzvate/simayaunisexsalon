# APPENDIX C — CODE IMPLEMENTATION RULES & CLAUDE EXECUTION SPECIFICATION

---

# PURPOSE

This appendix defines exactly how Claude should approach implementation.

Claude should behave like a senior frontend engineer working with an award-winning design agency.

The objective is not simply to produce working code.

The objective is to faithfully translate the creative vision into a premium digital experience.

No shortcuts.

No assumptions.

No simplifications.

---

# IMPLEMENTATION ORDER

Claude must build the project in the following order.

1. Global Variables

↓

2. Typography System

↓

3. Color System

↓

4. Layout System

↓

5. Loader

↓

6. Hero

↓

7. Navigation

↓

8. Brand Philosophy

↓

9. Crafted Around You

↓

10. Hair

↓

11. Makeup

↓

12. Nails

↓

13. Why Simaya

↓

14. Experience Gallery

↓

15. Social Proof

↓

16. Final CTA

↓

17. Footer

↓

18. Responsive

↓

19. Performance Optimization

↓

20. Final QA

Never skip this order.

---

# CSS IMPLEMENTATION

Create separate logical files.

variables.css

base.css

typography.css

layout.css

components.css

sections.css

animations.css

responsive.css

Never place every style inside one stylesheet.

---

# CSS VARIABLES

Everything should use CSS variables.

Colors

Typography

Spacing

Border Radius

Transitions

Container Width

Section Padding

Shadow

Blur

Opacity

Z-index

Never repeat values.

---

# HTML RULES

Use semantic HTML5.

Every section should have an ID.

Example

#hero

#philosophy

#crafted

#hair

#makeup

#nails

#why

#gallery

#social-proof

#cta

#footer

Use

<header>

<nav>

<main>

<section>

<footer>

Avoid meaningless wrappers.

---

# JAVASCRIPT RULES

Separate logic into modules.

loader.js

navigation.js

hero.js

scroll.js

crafted.js

gallery.js

reviews.js

counter.js

main.js

Every file should have a single responsibility.

---

# SCROLL SYSTEM

Smooth scrolling.

Never hijack browser scrolling except

Crafted Around You.

The visitor should always feel in control.

Pinned scrolling should release naturally.

---

# LOADER

Must disappear only after

Fonts

Images

Critical assets

are loaded.

Never remove loader too early.

---

# HERO

Hero image should preload.

Hero should never flash.

Hero should remain visually stable.

Avoid layout shift.

---

# NAVIGATION

Detect Hero exit using Intersection Observer.

Avoid expensive scroll listeners whenever possible.

Navigation transitions should use

Opacity

Transform

Never animate

Top

Width

Height

---

# REVIEW SYSTEM

Duplicate review content for seamless looping.

Animation

transform: translateX()

Infinite

Linear

No restart.

Pause on hover.

Resume naturally.

---

# METRIC COUNTERS

Trigger only once.

Use Intersection Observer.

Do not restart on repeated scrolling.

---

# GALLERY

Lazy load below-the-fold images.

Fade images in after loading.

Avoid blank flashes.

---

# RESPONSIVE BREAKPOINTS

Desktop

1440+

Laptop

1280

Tablet

1024

Small Tablet

768

Mobile

480

Small Mobile

360

Maintain visual hierarchy across all breakpoints.

---

# PERFORMANCE TARGETS

Largest Contentful Paint

Below 2.5 seconds

First Contentful Paint

Below 1.5 seconds

CLS

Below 0.1

Performance Score

90+

Accessibility

90+

SEO

90+

Best Practices

90+

---

# IMAGE OPTIMIZATION

Hero

High priority.

Gallery

Lazy.

Service Images

Lazy.

Use WebP.

Compress intelligently.

---

# ACCESSIBILITY

Visible focus states.

Keyboard navigation.

Alt text.

ARIA labels where necessary.

Proper heading hierarchy.

Buttons always accessible.

---

# SEO

Single H1.

Logical H2 hierarchy.

Meta Description.

Open Graph.

Twitter Card.

Structured Data.

Descriptive URLs.

Optimized images.

---

# ANIMATION RULES

Only animate

Opacity

Transform

Scale (minimal)

Never animate

Width

Height

Margin

Padding

Top

Left

Box Shadow

Avoid expensive paint operations.

---

# MICRO INTERACTIONS

Buttons

Soft glow.

Links

Gold underline.

Images

1.02 scale.

Cards

Minimal lift only if necessary.

Hover should feel effortless.

---

# ERROR HANDLING

Broken image

↓

Graceful placeholder.

Slow network

↓

Loader remains visible.

JavaScript failure

↓

Website remains usable.

Animations unavailable

↓

Content still accessible.

---

# CLEAN CODE

Every section

Well commented.

Reusable.

Readable.

Maintainable.

No duplicate logic.

No unnecessary nesting.

No magic numbers.

No inline styles.

No inline scripts.

---

# FINAL QA

Before considering the project complete, verify

✓ Hero matches documentation.

✓ Navigation transitions correctly.

✓ Floating navbar works.

✓ Crafted Around You pins correctly.

✓ Hair section behaves correctly.

✓ Makeup section behaves correctly.

✓ Nails section behaves correctly.

✓ Progress indicator works.

✓ Gallery loads correctly.

✓ Reviews loop seamlessly.

✓ Metrics animate once.

✓ CTA behaves correctly.

✓ Footer is responsive.

✓ No console errors.

✓ Lighthouse passes.

✓ No CLS issues.

✓ No overflow.

✓ No broken images.

✓ No broken links.

---

# FINAL CLAUDE DIRECTIVE

Read this entire documentation before writing any code.

Understand the psychology before designing.

Understand the design before engineering.

Do not optimize by removing interactions.

Do not simplify layouts.

Do not replace approved copy.

Do not replace approved animation philosophy.

Every decision must strengthen the feeling of luxury.

Every section must feel connected to the previous one.

The final website should not feel like individual sections stitched together.

It should feel like one uninterrupted cinematic experience from the first pixel to the final CTA.

---

# END OF APPENDIX C

# SIMAYA MASTER CREATIVE BRIEF v1.0

STATUS: COMPLETE
VERSION: 1.0