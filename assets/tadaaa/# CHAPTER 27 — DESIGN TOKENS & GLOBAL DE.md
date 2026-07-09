# CHAPTER 27 — DESIGN TOKENS & GLOBAL DESIGN VARIABLES

---

# PURPOSE

This chapter establishes the foundation of the entire design system.

Every visual decision should originate from centralized Design Tokens.

Nothing should be hardcoded.

Nothing should be repeated.

Changing one Design Token should automatically update every related component across the website.

This creates consistency, scalability and maintainability.

---

# DESIGN TOKEN PHILOSOPHY

The website should behave like a design system.

Not like individual pages.

Every value should exist only once.

Everything else references it.

---

# TOKEN HIERARCHY

Foundation Tokens

↓

Semantic Tokens

↓

Component Tokens

↓

Section Tokens

↓

Responsive Tokens

---

# FOUNDATION TOKENS

These never reference UI.

They only define primitive values.

Example

Colors

Spacing

Typography

Radius

Shadow

Blur

Opacity

Animation

Grid

Container

---

# COLOR TOKENS

Global Variables

--color-black

--color-charcoal

--color-white

--color-muted

--color-gold

--color-border

--color-divider

--color-hover

--color-shadow

--color-overlay

Never use HEX values inside components.

Always reference tokens.

---

# TYPOGRAPHY TOKENS

Display

--font-display

Body

--font-body

Hero XL

--text-display-xl

Display Large

--text-display-lg

Heading XL

--text-heading-xl

Heading Large

--text-heading-lg

Heading Medium

--text-heading-md

Body Large

--text-body-lg

Body

--text-body

Caption

--text-caption

Button

--text-button

Navigation

--text-nav

---

# FONT WEIGHT TOKENS

Light

Regular

Medium

SemiBold

Bold

Never hardcode

400

500

600

700

Reference variables instead.

---

# SPACING TOKENS

Space XS

8px

Space SM

16px

Space MD

24px

Space LG

40px

Space XL

64px

Space 2XL

96px

Space 3XL

140px

Space 4XL

180px

Every layout uses these values.

---

# SECTION SPACING TOKENS

Hero

100vh

Section Top

Variable

Section Bottom

Variable

Content Gap

Variable

Heading Gap

Variable

Body Gap

Variable

Button Gap

Variable

No arbitrary spacing.

---

# GRID TOKENS

Container Width

Content Width

Grid Columns

Grid Gap

Side Margin

Everything references tokens.

---

# RADIUS TOKENS

Small

Medium

Large

Extra Large

Pill

No random radius values.

---

# SHADOW TOKENS

Navigation

Button

Floating

Card

Overlay

Keep shadows subtle.

---

# BLUR TOKENS

Glass Navigation

Glass Overlay

Future Modal

Never invent new blur values.

---

# OPACITY TOKENS

100%

90%

80%

60%

40%

20%

10%

Maintain consistency.

---

# BORDER TOKENS

Hairline

Thin

Standard

Gold Border

Hover Border

Never hardcode border thickness.

---

# ICON TOKENS

Default Size

Hover Size

Stroke Width

Color

Spacing

Maintain one icon language.

---

# BUTTON TOKENS

Height

Padding

Radius

Border

Hover

Typography

Everything controlled globally.

---

# NAVIGATION TOKENS

Height

Padding

Gap

Blur

Radius

Shadow

Opacity

Transition

---

# IMAGE TOKENS

Hero Ratio

Gallery Ratio

Service Ratio

Border Radius

Lazy Loading

Object Fit

Everything standardized.

---

# MOTION TOKENS

Fast

Normal

Slow

Extra Slow

Hero

Section

Hover

Review Loop

Counter

Reference tokens instead of raw values.

---

# Z-INDEX TOKENS

Base

Content

Sticky

Navigation

Overlay

Loader

Future Modal

Never use arbitrary z-index values.

---

# BREAKPOINT TOKENS

Desktop XL

Desktop

Laptop

Tablet

Mobile

Small Mobile

Maintain one breakpoint system.

---

# COMPONENT TOKENS

Hero

Navbar

Button

Gallery

Reviews

Footer

Every component references foundation tokens.

Never duplicates values.

---

# RESPONSIVE TOKENS

Typography

Spacing

Container

Images

Grid

Navigation

Controlled centrally.

---

# TOKEN NAMING RULES

Use descriptive names.

Good

--color-gold

--space-xl

--radius-pill

--shadow-navbar

Bad

--gold1

--space5

--button-radius-final

--new-shadow

---

# IMPLEMENTATION RULES

Every component

↓

References Tokens

↓

Never raw values

↓

Never duplicate values

↓

Never invent values

---

# SUCCESS CHECKLIST

✓ Every value centralized.

✓ No duplicate values.

✓ Easy maintenance.

✓ Consistent design language.

✓ Scalable architecture.

✓ Future-proof.

---

# FINAL PRINCIPLE

A premium website is not created by beautiful components.

It is created by a disciplined system behind those components.

Every pixel should originate from a reusable design token.

---

# END OF CHAPTER 27