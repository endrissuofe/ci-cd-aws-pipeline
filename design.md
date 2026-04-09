# Windcrest Specialist Hospital — Design Specification
### Google Stitch UI Design Document

---

## 1. Brand Identity

**Hospital Name:** Windcrest Specialist Hospital  
**Tagline:** "Advanced Care. Trusted Specialists. Lagos."  
**Tone:** Professional, calm, trustworthy, modern Nigerian healthcare  
**Target Audience:** Middle-to-upper-income Lagosians, families, corporate employees, diaspora

---

## 2. Color Palette

### Primary Colors
| Name | Hex | Usage |
|---|---|---|
| Medical Blue | `#1B4F8A` | Primary CTA buttons, nav bar, section headings, links |
| Medical Blue Light | `#2D6DB5` | Hover states on primary buttons |
| Medical Blue Tint | `#EBF4FF` | Alternate section backgrounds, card accents |

### Secondary Colors
| Name | Hex | Usage |
|---|---|---|
| Healing Green | `#1E8A5E` | Secondary buttons, WhatsApp button, success states, checkmarks |
| Healing Green Light | `#27A871` | Hover states on green elements |
| Healing Green Tint | `#E8F7F0` | Alt section backgrounds (testimonials, stats) |

### Accent / Utility Colors
| Name | Hex | Usage |
|---|---|---|
| Emergency Red | `#C0392B` | Emergency banner, emergency CTA button, urgent alerts |
| Emergency Red Light | `#D44030` | Hover state on emergency button |
| Emergency Red Tint | `#FDECEA` | Emergency section background |
| Gold Accent | `#D4A017` | Star ratings, award badges |

### Neutral Colors
| Name | Hex | Usage |
|---|---|---|
| Background Light | `#F7FAFC` | Main page background |
| White | `#FFFFFF` | Cards, nav, modals |
| Border Light | `#E2E8F0` | Dividers, card borders, input borders |
| Border Medium | `#CBD5E0` | Focused input borders |
| Text Dark | `#1A2332` | Primary body text, headings |
| Text Medium | `#4A5568` | Secondary body text, subheadings |
| Text Light | `#718096` | Captions, placeholder text, meta info |

---

## 3. Typography

### Font Family
- **Primary:** Inter (Google Fonts)
- **Fallback:** `ui-sans-serif, system-ui, -apple-system, sans-serif`

### Type Scale
| Token | Size | Weight | Line Height | Usage |
|---|---|---|---|---|
| Hero | 60px / 3.75rem | 700 (Bold) | 1.1 | Hero section main headline |
| H1 | 48px / 3rem | 700 (Bold) | 1.15 | Page titles |
| H2 | 36px / 2.25rem | 600 (SemiBold) | 1.2 | Section headings |
| H3 | 24px / 1.5rem | 600 (SemiBold) | 1.3 | Card titles, sub-sections |
| H4 | 20px / 1.25rem | 600 (SemiBold) | 1.35 | Small card headers, sidebar titles |
| Body Large | 18px / 1.125rem | 400 (Regular) | 1.7 | Lead paragraphs, intro text |
| Body | 16px / 1rem | 400 (Regular) | 1.6 | Default body text |
| Small | 14px / 0.875rem | 400 (Regular) | 1.5 | Captions, meta, labels |
| XSmall | 12px / 0.75rem | 500 (Medium) | 1.4 | Badges, tags, fine print |

### Responsive Scaling (Mobile)
- Hero: 36px on mobile, 48px on tablet, 60px on desktop
- H1: 28px on mobile, 36px on tablet, 48px on desktop
- H2: 24px on mobile, 30px on tablet, 36px on desktop

---

## 4. Spacing System

Uses an 8px base grid:

| Token | Value | Usage |
|---|---|---|
| xs | 4px | Inline gaps, icon spacing |
| sm | 8px | Tight spacing within components |
| md | 16px | Default padding, between related elements |
| lg | 24px | Between components within a section |
| xl | 32px | Between sections within a page |
| 2xl | 48px | Major section gaps (mobile) |
| 3xl | 64px | Section padding (tablet) |
| 4xl | 96px | Section padding (desktop) |

**Section Padding:** `py-16 md:py-20 lg:py-24` (64px → 80px → 96px)  
**Container Max Width:** 1200px, centered with horizontal padding of 16px (mobile) → 32px (desktop)

---

## 5. Border Radius & Shadows

### Border Radius
| Token | Value | Usage |
|---|---|---|
| Button | 8px | All buttons |
| Card | 12px | Cards, modals, form fields |
| Pill | 9999px | Badges, tags, chips |
| Circle | 50% | Avatar/doctor photos |
| Input | 8px | Form inputs, selects |

### Shadows
| Token | Value | Usage |
|---|---|---|
| card | `0 2px 12px rgba(27,79,138,0.08)` | Default card shadow |
| card-hover | `0 6px 24px rgba(27,79,138,0.14)` | Card on hover/focus |
| emergency | `0 4px 16px rgba(192,57,43,0.30)` | Emergency button glow |
| nav | `0 1px 8px rgba(0,0,0,0.08)` | Navbar drop shadow |
| modal | `0 20px 60px rgba(0,0,0,0.15)` | Modal overlay |

---

## 6. Iconography

**Library:** Heroicons v2 (outline style by default, solid for active/filled states)

Key icons used:
- Heart pulse → Cardiology
- Bone → Orthopedics
- Baby → Pediatrics
- Female circle → Gynecology
- Ambulance / Lightning bolt → Emergency
- Scissors / Scalpel → General Surgery
- Brain → Neurology
- Stethoscope → Internal Medicine
- Camera / X-ray → Radiology
- Flask / Test tube → Laboratory
- Phone → Contact / Emergency
- Calendar → Appointments
- Location pin → Address / Map
- Clock → Hours
- WhatsApp logo (custom SVG) → WhatsApp button
- Shield check → Accreditations / NHIS
- Star → Ratings / Awards
- ChevronDown → Accordion / Dropdown
- ArrowRight → CTA links
- Check circle → Success states / Features list

---

## 7. Component Specifications

---

### 7.1 Button Component

Three primary variants + one ghost:

#### Primary Button
```
Background:   #1B4F8A
Text:         #FFFFFF
Font:         Inter 16px / SemiBold
Padding:      12px 24px (medium), 10px 16px (small), 16px 32px (large)
Border Radius: 8px
Hover:        background → #2D6DB5, transform: translateY(-1px)
Active:       background → #163F6E
Focus:        outline 2px offset 2px #1B4F8A
Disabled:     opacity 0.5, cursor not-allowed
Icon slot:    left-aligned, gap 8px
```

#### Secondary Button
```
Background:   transparent
Border:       2px solid #1B4F8A
Text:         #1B4F8A
Hover:        background → #EBF4FF
Active:       background → #C8DEFF
```

#### Emergency Button
```
Background:   #C0392B
Text:         #FFFFFF
Border Radius: 8px
Box Shadow:   0 4px 16px rgba(192,57,43,0.30)
Animation:    subtle pulse on idle (1.5s infinite)
Hover:        background → #D44030, shadow intensifies
Icon:         phone icon left
```

#### Ghost Button
```
Background:   transparent
Text:         #1B4F8A
Underline:    on hover
Used for:     "Learn More", "View All" inline links
```

---

### 7.2 Card Component

```
Background:     #FFFFFF
Border:         1px solid #E2E8F0
Border Radius:  12px
Padding:        24px
Shadow:         0 2px 12px rgba(27,79,138,0.08)
Hover Shadow:   0 6px 24px rgba(27,79,138,0.14)
Hover Transform: translateY(-4px)
Transition:     all 200ms ease
```

**Variants:**
- **Default:** Standard card with padding
- **Elevated:** Larger shadow, used for featured content
- **Accent Left Border:** 4px left border in Medical Blue or Healing Green (used for feature lists)
- **Full-bleed Image:** Image fills top portion, content below with padding

---

### 7.3 Form Elements

#### Text Input / Textarea
```
Background:     #FFFFFF
Border:         1.5px solid #E2E8F0
Border Radius:  8px
Padding:        12px 16px
Font:           Inter 16px
Color:          #1A2332
Placeholder:    #A0AEC0
Focus Border:   2px solid #1B4F8A
Focus Shadow:   0 0 0 3px rgba(27,79,138,0.12)
Error Border:   2px solid #C0392B
Error Shadow:   0 0 0 3px rgba(192,57,43,0.12)
Success Border: 2px solid #1E8A5E
```

#### Select Dropdown
Same styling as text input. Custom arrow icon (ChevronDown in #4A5568).

#### Radio / Checkbox
Custom-styled: 16px circle/square, Medical Blue fill when selected, animated check mark.

#### Form Label
```
Font:   Inter 14px / SemiBold
Color:  #4A5568
Margin: 0 0 6px 0
```

#### Error Message
```
Font:   Inter 13px / Regular
Color:  #C0392B
Icon:   ExclamationCircle (12px, inline)
Margin: 4px 0 0 0
```

---

### 7.4 Badge / Chip
```
Border Radius:  9999px
Padding:        4px 12px
Font:           Inter 12px / 500
Variants:
  - blue:    bg #EBF4FF, text #1B4F8A
  - green:   bg #E8F7F0, text #1E8A5E
  - red:     bg #FDECEA, text #C0392B
  - gray:    bg #EDF2F7, text #4A5568
  - gold:    bg #FEF9E7, text #B7860A
```

---

### 7.5 Accordion (FAQ)
```
Container:    border-bottom 1px solid #E2E8F0
Question:     Inter 16px / SemiBold, color #1A2332, padding 20px 0
Icon:         ChevronDown, rotates 180° when open (transition 300ms)
Answer:       Inter 16px / Regular, color #4A5568, padding 0 0 20px 0
Background:   transparent (no card wrapper)
Hover:        question text → #1B4F8A
Animate:      height transition 300ms ease, opacity transition 200ms
```

---

### 7.6 Section Heading Pattern
```
Eyebrow text (above heading):
  - Font: Inter 13px / 600
  - Color: #1E8A5E
  - Text transform: uppercase
  - Letter spacing: 0.1em

Main Heading:
  - Font: Inter H2 size / SemiBold
  - Color: #1A2332

Sub-description:
  - Font: Inter 18px / Regular
  - Color: #4A5568
  - Max width: 640px
  - Centered for centered layouts, left-aligned for left layouts

Decorative underline accent:
  - 48px wide, 3px tall, bg #1E8A5E
  - Positioned below heading, 8px margin
```

---

## 8. Page-by-Page Design

---

### 8.1 Navigation Bar

**Layout:** Fixed sticky top, full width
**Height:** 72px desktop, 64px mobile
**Background:** `rgba(255,255,255,0.95)` with `backdrop-blur: 8px`
**Border:** `1px solid #E2E8F0` (bottom)
**Shadow:** `0 1px 8px rgba(0,0,0,0.06)`

**Desktop Layout (left → right):**
```
[Logo SVG + "Windcrest" text] [spacer] [Home] [About] [Services ▾] [Doctors] [Gallery] [FAQ] [Contact] [spacer] [📞 Emergency (red pill button)] [Book Appointment (primary button)]
```

**Services Dropdown:**
- Mega dropdown, 2-column grid of 10 department links
- Each link: icon + department name + short tagline
- Background: white, shadow-modal, border-radius 12px
- Opens on hover/click

**Mobile Layout:**
- Logo left, hamburger menu right (three lines → X on open)
- Drawer: slides down from top or slides in from right
- Full-screen overlay, all nav links stacked vertically
- Emergency number and Book Appointment as large full-width buttons at bottom of drawer

**Active State:** Medical Blue underline (2px) under active nav link

---

### 8.2 Home Page

#### Section 1 — Hero
```
Height:         100vh (min 600px)
Background:     Full-bleed medical team image with dark overlay gradient
                (linear-gradient: 55% black opacity left, 0% right)
Layout:         Left-aligned content, max-width 650px

Content (top to bottom):
  1. Badge chip: "Trusted Healthcare in Lagos Since 2008" [green chip]
  2. H1 Headline: "Expert Care,\nCompassionate Hearts"
     Font: Hero size (60px desktop / 36px mobile)
     Color: #FFFFFF
  3. Subtext paragraph (Body Large, white, 70% opacity)
     "Windcrest Specialist Hospital offers world-class medical care
      with over 35 trusted specialists across 10 departments."
  4. CTA Row (gap 16px):
     [Book Appointment →] (primary button, large)
     [Our Services]       (secondary button, large, white border/text)
  5. Emergency Banner (below hero content, within hero):
     Full-width strip, bg #C0392B, white text
     "🚨  24/7 Emergency Line:  +234 800 WINDCREST  |  Ambulance Available"
     Font: 16px SemiBold, centered
```

#### Section 2 — Stats Bar
```
Background:     #1B4F8A (Medical Blue)
Padding:        40px 0
Layout:         4 equal columns, centered text

Each stat:
  Number:   48px / 700, color #FFFFFF
  Label:    14px / 500, color rgba(255,255,255,0.75)

Stats:
  [50,000+]    [35+]         [10]          [16+]
  Patients Served  Specialists   Departments   Years of Service

Dividers: 1px vertical, rgba(255,255,255,0.2), hidden on mobile
```

#### Section 3 — Our Medical Specialties
```
Background:     #EBF4FF
Section Heading: centered, eyebrow "What We Offer"
Layout:         5-column grid (desktop), 2-column (tablet), 1-column (mobile)

Department Card (5 shown on home):
  - Icon (24px, Medical Blue) in a 48px circle bg #FFFFFF
  - Department name: H4 / SemiBold
  - Tagline: Small / Regular / Text Medium
  - NHIS badge (if applicable): small green chip
  - "Learn More →" link: Medical Blue, no underline, arrow animates right on hover
  - Card: white, shadow-card, rounded-card
  - Hover: shadow-card-hover, translateY(-4px)

Below grid:
  "View All 10 Departments →" (ghost button, centered)
```

#### Section 4 — Why Choose Windcrest
```
Background:     #FFFFFF
Layout:         2 columns (50/50 desktop, stacked mobile)

Left:           Medical team photo (rounded-card, shadow-card)
Right:
  Eyebrow:      "Why Windcrest"
  H2:           "Modern Medicine,\nHuman Compassion"
  Body:         2-sentence description
  NHIS Badge:   "✓ NHIS-Accepted Facility — Major HMOs Welcome"
  
  Feature list (4 items with green checkmarks):
    ✓ 24/7 Emergency & Trauma Care
    ✓ MDCN-Registered Specialists
    ✓ State-of-the-Art Diagnostic Equipment
    ✓ Dedicated Patient Support Team
  
  CTA: "About Our Hospital →" (ghost button)
```

#### Section 5 — Patient Testimonials
```
Background:     #E8F7F0
Section Heading: centered, eyebrow "Patient Stories"

3-column card grid (stacked on mobile):
Each card:
  - Quote icon (large, Healing Green, top-left, decorative)
  - Testimonial text (italic, Body, Text Medium)
  - Divider
  - Patient avatar (40px circle placeholder)
  - Patient name (SemiBold) + "Verified Patient" chip (gray)
  - Star rating (5 gold stars)
```

#### Section 6 — Find Us (Map + Contact)
```
Background:     #FFFFFF
Layout:         2 columns (60% map / 40% info, stacked mobile)

Left:           Google Maps iframe embed (rounded-card, shadow-card, height 450px)

Right:
  H3:           "Visit Windcrest Hospital"
  Address:      14B Admiralty Way, Lekki Phase 1, Lagos
  Phone:        +234 812 345 6789 (tel: link)
  Emergency:    +234 800 WINDCREST (red text, tel: link)
  Email:        info@windcresthospital.com.ng

  Opening Hours table:
    Weekdays:   7:00 AM – 9:00 PM
    Saturday:   8:00 AM – 6:00 PM
    Sunday:     10:00 AM – 4:00 PM
    Emergency:  24 Hours / 7 Days (red text)

  Buttons (stacked):
    [Get Directions →]       (primary)
    [WhatsApp Us]            (green, WhatsApp icon)
```

---

### 8.3 About Us Page

#### Page Hero (reused pattern for all inner pages)
```
Background:     Medical Blue gradient (left) + subtle medical pattern (right)
                or background image with dark overlay
Height:         320px desktop, 240px mobile
Content:        centered
  - Breadcrumb: Home > About (small, white 70% opacity)
  - H1: "About Windcrest Hospital" (white)
  - Subtext: one line description (white 80% opacity)
```

#### Section 1 — Mission, Vision, Values
```
3-column card grid:
  Mission card:  icon (Target) + H3 + paragraph
  Vision card:   icon (Eye) + H3 + paragraph
  Values card:   icon (Heart) + H3 + 5 bullet values list
Background: white
```

#### Section 2 — Our Story (Timeline)
```
Background:     #F7FAFC
Vertical timeline, alternating left/right (desktop), left-only (mobile):
  2008: Hospital founded in Lekki Phase 1
  2012: Expansion to 80-bed capacity
  2016: NHIS accreditation received
  2020: New Radiology & Imaging wing opens
  2024: ICU upgrade with critical care specialists

Each milestone: year chip (Medical Blue) + title + description
```

#### Section 3 — Leadership Team
```
4-column grid:
Each leader:
  - Square photo with rounded corners (not circular for leadership)
  - Name (H4)
  - Title (Small, Text Medium)
  - Short bio (2 lines, clipped)

Leaders: CMO, COO, Director of Nursing, CFO
```

#### Section 4 — Accreditations Strip
```
Background:     #EBF4FF
Centered row of 4 accreditation logos/badges:
  MDCN | NHIS | NHF | ISO 9001 (grayscale, opacity 0.7, hover: full color)
Label below each: accreditation name
```

---

### 8.4 Services / Departments Page

#### Overview Page (`/services`)

```
After PageHero:

NHIS Callout Banner:
  Background: #E8F7F0, border-left 4px #1E8A5E
  Text: "Windcrest is an NHIS-accredited facility. We accept NHIS enrollees
         and work with major HMO providers including Hygeia, Leadway, and AXA Mansard."

Department Grid:
  10 cards, 3-column (desktop) / 2-column (tablet) / 1-column (mobile)
  Each DepartmentCard:
    - Colored icon circle (department color) at top
    - Department name (H3)
    - Tagline (Body, Text Medium)
    - Feature pills row (2-3 key features, gray chips)
    - Badge row: [NHIS ✓] (green) and/or [24/7] (red) where applicable
    - "View Department →" (primary button, small)
    - Card hover: shadow-card-hover + translateY(-4px)
```

#### Department Detail Page (`/services/[slug]`)

```
Layout sections:
1. PageHero with department background image + name + tagline

2. Overview:
   2-column: left paragraph, right at-a-glance card
   At-a-glance: NHIS badge, Emergency badge, lead doctor name,
                consultation hours, appointment link

3. Features grid:
   4–6 feature cards (2-column grid):
   Each: small icon + feature title + 1-sentence description

4. Two-column detail:
   Left: "Conditions We Treat" — bulleted list with check icons
   Right: "Our Equipment & Technology" — bulleted list with icons

5. Doctors in this department:
   Horizontal scroll row (1–2 DoctorCards)
   "Meet All Our Specialists →"

6. Appointment CTA Banner:
   Blue background, "Ready to consult our [Dept] specialist?"
   [Book Appointment] button (white text on Medical Blue)
```

---

### 8.5 Our Doctors Page

```
PageHero: "Meet Our Specialists"

Filter bar (client-side, sticky below hero):
  All | Cardiology | Orthopedics | Pediatrics | Gynecology | Emergency
  | Surgery | Neurology | Internal Medicine | Radiology | Laboratory
  
  Style: pill tabs, active: Medical Blue filled, inactive: gray outline

DoctorGrid:
  3-column (desktop) / 2-column (tablet) / 1-column (mobile)

DoctorCard:
  - Circular photo (200×200, object-fit: cover)
  - Name (H3)
  - Specialty (Small, Healing Green, uppercase letter-spacing)
  - Qualification (Small, Text Light, 1 line truncated)
  - Divider
  - Available Days row: day chips (Mon Wed Fri etc. in gray pills)
  - Consultation hours (Small, clock icon)
  - [Book Appointment] (primary button, full-width)
```

---

### 8.6 Gallery / Facilities Page

```
PageHero: "Our Facilities & Environment"

Filter tabs (client-side):
  All Facilities | Wards & Rooms | Equipment | Our Team | Exterior & Reception

Gallery Grid:
  CSS columns masonry layout: 4 columns (desktop), 3 (tablet), 2 (mobile)
  Gap: 12px

Each image:
  - next/image with rounded corners (8px)
  - Hover overlay: dark semi-transparent overlay slides up
  - Caption text slides up on hover (white, Inter 14px)
  - Transition: 300ms ease
  
12 images covering: ICU ward, operating theatre, reception, private rooms,
radiology suite, laboratory, pediatric ward, pharmacy, physiotherapy,
admin building exterior, consultation rooms, emergency bay
```

---

### 8.7 Contact & Location Page

```
PageHero: "Contact Us"

2-column layout (stacked on mobile):

LEFT COLUMN:
  ContactInfo block:
    - Full address with map pin icon
    - Phone numbers (general + emergency, with tel: links)
    - Email (with mailto: link)
    - Opening hours table
    - NHIS info line: "NHIS queries: nhis@windcresthospital.com.ng"
  
  Social links row: Facebook | Instagram | Twitter icons (Medical Blue)
  
  Google Maps iframe:
    Width: 100%
    Height: 400px
    Border-radius: 12px
    Loading: lazy

RIGHT COLUMN:
  ContactForm:
    Heading: "Send Us a Message"
    Fields:
      Full Name (text, required)
      Email Address (email, required)
      Phone Number (tel, required, Nigerian format hint)
      Subject (select): General Inquiry / Medical Records / Complaints / Partnership / Other
      Message (textarea, 5 rows, required, 20–1000 chars)
    
    Privacy note: "Your information is safe with us."
    
    Submit button: [Send Message →] (primary, full-width)
    
    Success state: Green card replaces form
      ✓ icon + "Message sent! We'll respond within 24 hours."
    
    Error state: Red banner above form
      "Something went wrong. Please try again or call us directly."
```

---

### 8.8 FAQ Page

```
PageHero: "Frequently Asked Questions"

Category Tab Strip:
  [All] [General] [Appointments] [Insurance & NHIS] [Emergency] [Billing]
  Underline-style tabs, active: Medical Blue underline + text

FaqList:
  Each category section has a subtle H3 category heading
  Below: list of Accordion items
  
  Accordion item:
    Question: H4, Text Dark
    Answer: Body, Text Medium, prose formatting
  
  Separator: border-bottom between items

CTA Banner (bottom):
  "Still have questions?"
  [Contact Us] [Chat on WhatsApp] buttons side by side
```

---

### 8.9 Appointment Booking Page

```
PageHero: "Book an Appointment"

2-column layout (stacked on mobile):

LEFT (main form area):
  
  Multi-step form with progress indicator:
  
  Progress Bar:
    3 steps shown as circles connected by a line
    Active step: Medical Blue filled
    Completed step: Healing Green filled with check
    Pending step: gray outline
    Labels: "1. Your Info" | "2. Appointment" | "3. Confirm"
  
  ---- STEP 1: Patient Information ----
  Full Name         [text input]
  Email Address     [email input]
  Phone Number      [tel input, +234 prefix hint]
  Date of Birth     [date input]
  Gender            [radio: Male / Female / Prefer not to say]
  NHIS Number       [text, optional] with info tooltip icon
  HMO Provider      [select: NHIS | Hygeia | Leadway | AXA Mansard | Self-Pay | Other]
  
  [Next: Appointment Details →] (primary, full-width)
  
  ---- STEP 2: Appointment Details ----
  [← Back]
  
  Department        [select — 10 options]
  Preferred Doctor  [select — filters by department via JS, "Any Available" option]
  Preferred Date    [date, min=tomorrow, Sunday disabled]
  Preferred Time    [select: 9:00 AM | 10:00 AM | 11:00 AM | 12:00 PM | 2:00 PM | 3:00 PM | 4:00 PM]
  Visit Type        [radio: First Visit | Follow-up | Referral]
  Reason / Notes    [textarea, optional, placeholder: "Briefly describe your symptoms or reason"]
  
  [← Back]  [Next: Review →] (primary, right-aligned)
  
  ---- STEP 3: Review & Confirm ----
  [← Back]
  
  Summary card (bg #EBF4FF):
    Patient:     [Name]
    Contact:     [Email] | [Phone]
    Department:  [Dept name]
    Doctor:      [Doctor name] or "Any Available"
    Date & Time: [Date] at [Time]
    Visit Type:  [Type]
    Notes:       [truncated]
  
  Checkbox: [ ] I confirm the above information is correct
  
  Note: "We will call you to confirm your appointment within 2 hours."
  
  [← Edit Details]  [Confirm Booking ✓] (primary large, full-width)
  
  Success State (replaces form):
    ✓ Large Healing Green check animation
    H3: "Appointment Request Submitted!"
    Body: "Thank you, [Name]. Our team will contact you at [Phone] to confirm."
    [Back to Home] [Book Another]

RIGHT COLUMN (sidebar info):
  Card: "What to Bring"
    - Valid ID (National ID, Driver's Licence, International Passport)
    - NHIS card / HMO card (if applicable)
    - Previous medical records or test results
    - List of current medications
  
  Card: "Consultation Hours"
    Table: Mon–Fri 7 AM–9 PM | Sat 8 AM–6 PM | Sun 10 AM–4 PM
  
  Emergency Note (red bordered card):
    "For emergencies, DO NOT book online. Call: +234 800 WINDCREST immediately."
```

---

## 9. Layout Grid & Breakpoints

| Breakpoint | Width | Columns | Gutter |
|---|---|---|---|
| Mobile (xs) | 375px+ | 4 | 16px |
| Mobile (sm) | 480px+ | 4 | 16px |
| Tablet (md) | 768px+ | 8 | 24px |
| Desktop (lg) | 1024px+ | 12 | 32px |
| Wide (xl) | 1280px+ | 12 | 32px |
| Max container | 1200px | 12 | — |

---

## 10. Navigation Structure (Full Sitemap)

```
├── / (Home)
├── /about
├── /services
│   ├── /services/cardiology
│   ├── /services/orthopedics
│   ├── /services/pediatrics
│   ├── /services/gynecology
│   ├── /services/emergency
│   ├── /services/general-surgery
│   ├── /services/neurology
│   ├── /services/internal-medicine
│   ├── /services/radiology
│   └── /services/laboratory
├── /doctors
├── /gallery
├── /contact
├── /faq
└── /appointment
```

---

## 11. Floating UI Elements

### WhatsApp Button
```
Position:   fixed, bottom 24px, right 24px
Z-index:    50
Size:       56px × 56px circle
Background: #25D366 (WhatsApp green)
Icon:       WhatsApp SVG (white, 28px)
Shadow:     0 4px 16px rgba(37,211,102,0.40)
Hover:      scale(1.1), shadow intensifies
Animation:  subtle bounce pulse every 5 seconds
Tooltip:    "Chat on WhatsApp" — appears on hover, left side of button
```

---

## 12. Footer

```
Background:   #1A2332 (near-black)
Top border:   4px solid #1B4F8A

4-column grid (desktop), 2-column (tablet), 1-column (mobile):

Col 1 — Brand:
  Logo (white version) + Hospital name
  Tagline (Text Light)
  Short description (Text Medium, 14px)
  Social icons: Facebook | Instagram | Twitter (white, 24px)
  NHIS code: "NHIS Code: WCH-NHIS-0012" (small, green chip)
  "Regulated by the Medical & Dental Council of Nigeria" (XSmall, gray)

Col 2 — Quick Links:
  Heading: "Quick Links" (H4, white)
  Links: Home | About | Services | Doctors | Gallery | FAQ | Contact | Book Appointment
  Style: 14px, Text Light, hover: Text White, transition

Col 3 — Our Services:
  Heading: "Our Departments" (H4, white)
  Links: all 10 departments
  Style: 14px, Text Light, hover: Text White

Col 4 — Contact:
  Heading: "Contact Us" (H4, white)
  Address: icon + address
  Phone: icon + number (tel: link)
  Emergency: phone icon (red) + number (red text, tel: link)
  Email: icon + email
  Hours mini-table (Weekdays / Sat / Sun / Emergency)

Bottom strip (border-top, 1px, rgba(255,255,255,0.1)):
  "© 2024 Windcrest Specialist Hospital. All rights reserved."  |  Privacy Policy  |  Terms
  Both left and right aligned, space-between
```

---

## 13. Animation & Micro-interactions

| Element | Animation | Trigger | Duration |
|---|---|---|---|
| Stats numbers | Count up from 0 | Scroll into viewport | 1.5s ease-out |
| Cards | translateY(-4px) + shadow | Hover | 200ms ease |
| WhatsApp button | scale(1.1) | Hover | 200ms ease |
| WhatsApp button | bounce pulse | Every 5s | 500ms |
| Emergency button | opacity pulse | Idle | 1.5s infinite |
| Navbar | solid bg on scroll | Window scroll > 50px | 200ms ease |
| Accordion | height + opacity | Click | 300ms ease |
| Gallery overlay | opacity 0 → 1 | Hover | 300ms ease |
| Form step | slide left/right | Next/Back click | 300ms ease |
| Success state | scale(0.8) → 1 + fade | Form submit | 400ms spring |
| Department cards | Icon color fill | Hover | 200ms ease |

---

## 14. Accessibility Requirements

- All images: descriptive `alt` text
- All icon-only buttons: `aria-label` attribute
- Form fields: `<label>` + `aria-describedby` for error messages
- Color contrast: minimum WCAG AA (4.5:1 for text, 3:1 for large text)
- Keyboard navigation: all interactive elements focusable and operable
- Focus rings: visible, 2px offset, Medical Blue color
- Accordion: proper `aria-expanded`, `aria-controls` attributes
- Modal/drawer: focus trap when open, `aria-modal`, `role="dialog"`
- Skip navigation link: `#main-content` at top of page
- Landmark regions: `<nav>`, `<main>`, `<footer>`, `<aside>`, `<header>`

---

## 15. SEO Checklist Per Page

Each page must include:
- `<title>` — unique, 50–60 chars, "Page Name | Windcrest Specialist Hospital"
- `<meta name="description">` — unique, 150–160 chars
- `<meta property="og:title">`, `og:description`, `og:image` (1200×630px)
- `<link rel="canonical">` — absolute URL
- H1 tag — one per page, contains primary keyword
- Alt text — all images
- Structured data:
  - Home: `Hospital` + `LocalBusiness` JSON-LD
  - Department pages: `MedicalClinic` JSON-LD
  - Doctor pages: `Physician` JSON-LD
- `robots.txt` — Allow all + Sitemap pointer
- `sitemap.xml` — all 19 routes

---

*End of Design Specification — Windcrest Specialist Hospital*
*Last updated: April 2026*
*Version: 1.0*
