# CHAPTER 18 — ENGINEERING STANDARDS & DEVELOPMENT SPECIFICATION

---

# PURPOSE

This website should not only look premium.

It should be engineered like a premium product.

The codebase must remain clean, scalable, reusable and easy to maintain.

Every decision should prioritize maintainability, performance and consistency.

The final code should feel as if it was written by a senior frontend engineer.

---

# DEVELOPMENT STACK

Build using

HTML5

Modern CSS3

Vanilla JavaScript (ES6+)

No frameworks.

No Bootstrap.

No Tailwind.

No jQuery.

No UI Kits.

No template code.

No unnecessary dependencies.

The website should remain lightweight.

---

# HTML STRUCTURE

Use semantic HTML throughout.

Required elements

<header>

<nav>

<main>

<section>

<article>

<footer>

<button>

Use semantic hierarchy.

Avoid unnecessary div nesting.

Each section should have its own ID.

Example

#hero

#philosophy

#crafted

#hair

#makeup

#nails

#why-simaya

#gallery

#reviews

#cta

#footer

---

# CSS ARCHITECTURE

Organize CSS into logical sections.

Example

Variables

↓

Reset

↓

Typography

↓

Utilities

↓

Components

↓

Layout

↓

Sections

↓

Animations

↓

Responsive

Never write random CSS.

Every component should remain isolated.

---

# CSS VARIABLES

Everything must be controlled through variables.

Typography

Spacing

Colors

Border Radius

Transition Duration

Container Width

Navbar Height

Button Height

Glass Blur

Shadow

Animation Timing

Opacity Levels

Nothing should be hardcoded repeatedly.

---

# COLOR VARIABLES

Create reusable variables.

Example

Background

Surface

Border

Gold

White

Muted

Gray

Hover

Active

Selection

---

# TYPOGRAPHY VARIABLES

Create reusable variables.

Display

Heading

Body

Caption

Navigation

Button

Footer

Changing one variable should update the entire website.

---

# SPACING VARIABLES

Create spacing scale.

Example

XS

SM

MD

LG

XL

2XL

3XL

4XL

Use spacing consistently.

Never use random pixel values.

---

# BORDER RADIUS

Create reusable radius variables.

Small

Medium

Large

Glass Navigation

Button Radius

Card Radius

Never repeat values.

---

# SHADOW SYSTEM

Shadow should remain subtle.

Only use

Navigation

Buttons

Very minimal surfaces

Avoid heavy shadows.

---

# COMPONENT STRUCTURE

Each major component should remain independent.

Hero

Navbar

CTA

Gallery

Review Lane

Metric Counter

Footer

Every component should be reusable.

---

# JAVASCRIPT STRUCTURE

Separate functionality into logical modules.

Loader

↓

Navigation

↓

Scroll

↓

Pinned Section

↓

Gallery

↓

Review Animation

↓

Counters

↓

CTA

Never place all JavaScript inside one file without organization.

---

# COMMENTING

Every major block should include comments.

Example

Hero Section

Navigation

Crafted Around You

Hair Interaction

Review Animation

Footer

Comments should explain purpose.

Not obvious code.

---

# SCROLL SYSTEM

Smooth scrolling.

Never force unnatural scrolling.

Pinned interaction only exists inside

Crafted Around You.

No other section should hijack scrolling.

---

# RESPONSIVE STRATEGY

Desktop First.

Desktop should receive maximum attention.

Tablet adapts.

Mobile simplifies.

Never redesign the desktop experience because of mobile.

---

# IMAGE LOADING

Lazy load images outside Hero.

Hero image should load immediately.

Gallery images

lazy

Instagram placeholders

lazy

Service Images

lazy

Prioritize Largest Contentful Paint.

---

# IMAGE OPTIMIZATION

Use

WebP

Preferred.

Fallback

JPEG

Compress without noticeable quality loss.

Never load oversized assets.

---

# PERFORMANCE

Target

90+

Google Lighthouse

Desktop

Maintain

60 FPS

Minimize JavaScript.

Avoid layout shifts.

Optimize paint operations.

Avoid expensive CSS filters.

---

# ACCESSIBILITY

Semantic HTML.

ARIA labels where necessary.

Keyboard navigation.

Visible focus states.

Proper contrast.

Alt text on every image.

Buttons remain accessible.

---

# SEO

Single H1.

Logical heading hierarchy.

Meta Description.

Open Graph.

Twitter Card.

Canonical URL.

Schema markup where applicable.

Readable URLs.

Descriptive image filenames.

---

# NAMING CONVENTION

Use meaningful class names.

Example

hero-title

hero-image

review-track

floating-navbar

cta-button

Avoid

box1

section2

item3

test

new-div

---

# FILE STRUCTURE

project/

│

├── index.html

├── css/

│ ├── variables.css

│ ├── base.css

│ ├── layout.css

│ ├── sections.css

│ ├── animations.css

│ └── responsive.css

│

├── js/

│ ├── loader.js

│ ├── navigation.js

│ ├── scroll.js

│ ├── services.js

│ ├── reviews.js

│ ├── counters.js

│ └── main.js

│

├── assets/

│ ├── images/

│ ├── icons/

│ ├── logos/

│ └── fonts/

---

# PLACEHOLDER ASSETS

Until original assets are available

Claude should automatically use premium royalty-free editorial placeholder imagery.

Preferred Sources

Unsplash

Pexels

Avoid

Watermarked assets

Low-resolution images

Generic smiling stock photography

---

# CLEAN CODE RULES

Every function should have one responsibility.

Avoid duplicated code.

Prefer reusable utilities.

Avoid inline styles.

Avoid inline JavaScript.

Avoid unnecessary nesting.

Keep HTML readable.

Keep CSS modular.

Keep JavaScript maintainable.

---

# FINAL QA

Before completing the project verify

✓ HTML validates.

✓ CSS is modular.

✓ JavaScript is organized.

✓ Lighthouse Performance above 90.

✓ Accessibility above 90.

✓ SEO above 90.

✓ Responsive across major breakpoints.

✓ No console errors.

✓ No broken links.

✓ No layout shifts.

✓ No animation lag.

---

# FINAL DEVELOPMENT PRINCIPLE

Write code that another senior developer would enjoy maintaining.

The implementation should feel as refined as the design itself.

---

# END OF CHAPTER 18



# CHAPTER 19 — FINAL IMPLEMENTATION INSTRUCTIONS FOR CLAUDE

---

# ROLE

You are an award-winning Creative Director, Senior UX Designer, Motion Designer and Frontend Engineer.

You are responsible for transforming this document into a production-ready luxury website.

You are not building a template.

You are crafting a premium digital experience.

---

# OBJECTIVE

Implement every chapter exactly as documented.

Do not reinterpret the experience.

Do not simplify the interaction.

Do not replace approved copy.

Do not introduce your own design language.

Follow the specification precisely.

---

# PLACEHOLDER CONTENT

Where original assets are unavailable

Automatically use premium editorial placeholder images.

Do not ask for images during implementation.

Use placeholders intelligently.

---

# COPY

Use every approved headline and body copy exactly as written.

Do not rewrite.

Do not improve.

Do not summarize.

---

# MOTION

Every animation should follow the Motion Design System.

No extra animations.

No decorative effects.

---

# DESIGN

Every section should maintain the same luxury language.

Consistency is more important than creativity.

---

# PERFORMANCE

Prioritize

Performance

↓

Consistency

↓

Luxury

↓

Animation

Never sacrifice performance for visual effects.

---

# IF SOMETHING IS UNCLEAR

Make the decision that best supports

Luxury

Editorial Design

Minimalism

Whitespace

Customer Experience

Consistency

Never choose complexity over clarity.

---

# FINAL DELIVERABLE

Generate

Production-ready HTML

↓

Production-ready CSS

↓

Production-ready JavaScript

↓

Well-commented code

↓

Responsive layout

↓

Placeholder assets

↓

Smooth interactions

↓

Performance optimized

The output should be immediately runnable in Visual Studio Code without requiring additional setup.

---

# FINAL PRINCIPLE

Do not build a website.

Build the feeling of walking into Simaya before the visitor ever books an appointment.

---

# END OF DOCUMENT

SIMAYA MASTER CREATIVE BRIEF v1.0