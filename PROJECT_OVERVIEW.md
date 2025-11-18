# FEAL Electrical Automotive Ltd - Project Overview

## Table of Contents
1. [Project Summary](#project-summary)
2. [Business Context](#business-context)
3. [Technical Stack](#technical-stack)
4. [Project Structure](#project-structure)
5. [Key Features](#key-features)
6. [Pages & Routes](#pages--routes)
7. [Component Architecture](#component-architecture)
8. [Styling & Design System](#styling--design-system)
9. [SEO & Metadata](#seo--metadata)
10. [Development Workflow](#development-workflow)
11. [Deployment](#deployment)

---

## Project Summary

**Project Name**: FEAL Electrical Automotive Ltd Website
**Type**: Next.js 15 Application (React 19)
**Purpose**: Professional business website for auto-electrical services
**Company Location**: Haslingden, Lancashire, UK
**Website URL**: https://www.fealelectricalautomotiveltd.co.uk

This is a modern, responsive website built for FEAL Electrical Automotive Ltd, a company specializing in fleet electrical installations, vehicle tracking systems, off-grid power solutions, and commercial vehicle electrical services.

---

## Business Context

### Company Overview
FEAL (Fleet Electrical Automotive Ltd) is an auto-electrical company founded by the team behind TruNorth Refrigeration. The company provides:

- **Fleet Electrical Systems**: Professional installations for commercial vehicles and fleets
- **Vehicle Tracking & Telematics**: Advanced tracking and immobilization systems
- **Off-Grid Power Systems**: Solar panels, dual-battery setups, and auxiliary power for motorhomes and leisure vehicles
- **Mobile Fitting Services**: UK-wide on-site installations and maintenance

### Target Audience
1. **Primary**: Fleet operators, commercial vehicle managers, specialist vehicle builders
2. **Secondary**: Individual van owners, tradespeople, motorhome enthusiasts

### Key Clients
- Wellocks
- Sainsbury's
- Brakes
- Solomon Commercials

### Company Values (FEAL)
- **F**airness: Honest pricing and transparent service
- **E**fficiency: Fast turnaround without compromising quality
- **A**ccuracy: Precision installations with full documentation
- **L**oyalty: Long-term partnerships built on trust

---

## Technical Stack

### Core Framework & Libraries
```json
{
  "next": "15.5.4",
  "react": "19.1.0",
  "react-dom": "19.1.0"
}
```

### UI & Animation Libraries
- **Tailwind CSS v4**: Utility-first CSS framework with custom design tokens
- **Framer Motion v12.23.22**: Advanced animation library for smooth transitions and interactions
- **Lucide React v0.545.0**: Icon library for consistent visual elements

### Fonts
- **Montserrat**: Headings (weights: 500, 600, 700)
- **Open Sans**: Body text (weights: 400, 500)

### Development Dependencies
- **ESLint v9**: Code linting with Next.js config
- **PostCSS**: CSS processing with Tailwind v4

### Node.js & Package Manager
- Package manager: npm
- Node version: Compatible with Next.js 15

---

## Project Structure

```
feal-site/
├── public/                          # Static assets
│   ├── images/                      # Image assets
│   │   └── hero-van.jpg            # Hero section background
│   ├── Logo-nobg.png               # Main logo (no background)
│   ├── FullLogo_resized.png        # Full logo with text
│   ├── FEAL_SOCIAL_SHARE.png       # Social media share image (1200x630)
│   ├── Scorpion.png                # Scorpion tracking system logo
│   ├── favicon.ico                 # Browser favicon
│   ├── favicon-16x16.png           # Small favicon
│   ├── favicon-32x32.png           # Medium favicon
│   ├── apple-touch-icon.png        # iOS home screen icon
│   ├── android-chrome-192x192.png  # Android icon (small)
│   ├── android-chrome-512x512.png  # Android icon (large)
│   └── site.webmanifest            # Web app manifest
│
├── src/
│   ├── app/                        # Next.js App Router
│   │   ├── layout.js               # Root layout with Header/Footer
│   │   ├── page.js                 # Homepage
│   │   ├── globals.css             # Global styles & Tailwind config
│   │   ├── sitemap.js              # SEO sitemap generation
│   │   ├── about/                  # About page
│   │   │   ├── page.js
│   │   │   └── layout.js
│   │   ├── contact/                # Contact page
│   │   │   ├── page.js
│   │   │   └── layout.js
│   │   ├── fleet/                  # FEAL Fleet service page
│   │   │   ├── page.js
│   │   │   └── layout.js
│   │   ├── off-grid/               # FEAL Off-Grid service page
│   │   │   ├── page.js
│   │   │   └── layout.js
│   │   ├── trackers/               # FEAL Trackers service page
│   │   │   ├── page.js
│   │   │   └── layout.js
│   │   ├── projects/               # Projects/Gallery page
│   │   │   ├── page.js
│   │   │   └── layout.js
│   │   ├── services/               # Services overview page
│   │   │   └── page.js
│   │   └── process/                # Process/How We Work page
│   │       └── page.js
│   │
│   ├── components/                 # Reusable React components
│   │   ├── Header.jsx              # Site navigation with mobile menu
│   │   ├── Footer.jsx              # Site footer
│   │   ├── Hero.jsx                # Reusable hero section component
│   │   ├── Container.jsx           # Content width container wrapper
│   │   ├── FeatureBox.jsx          # Feature card component
│   │   ├── ServiceCard.jsx         # Service card component
│   │   └── ContactForm.jsx         # Contact form component
│   │
│   └── lib/                        # Utility functions & data
│       └── data.js                 # Centralized data (features, services, partners)
│
├── next.config.mjs                 # Next.js configuration
├── tailwind.config.js              # Tailwind CSS configuration (v4 inline)
├── postcss.config.mjs              # PostCSS configuration
├── eslint.config.mjs               # ESLint configuration
├── jsconfig.json                   # JavaScript path aliases
├── package.json                    # Project dependencies & scripts
├── package-lock.json               # Locked dependency versions
└── README.md                       # Basic Next.js starter readme
```

---

## Key Features

### 1. Responsive Design
- Mobile-first approach with responsive breakpoints
- Animated mobile menu with slide-in navigation
- Touch-friendly interactions with Framer Motion
- Optimized for all device sizes (mobile, tablet, desktop)

### 2. Advanced Animations
- Scroll-triggered animations using Framer Motion's `whileInView`
- Hover effects on cards, buttons, and navigation items
- Smooth page transitions and element animations
- Animated background decorations (gradient orbs)
- Loading animations with staggered delays for visual hierarchy

### 3. SEO Optimization
- Comprehensive metadata configuration in layout.js:63
  - Open Graph tags for social media sharing
  - Twitter Card integration
  - Structured keywords for search engines
  - Canonical URLs and sitemap
- Dynamic sitemap generation in sitemap.js:1
- Semantic HTML structure
- Optimized images with Next.js Image component
- Fast page load times with Next.js optimization

### 4. Contact Information
Multiple contact methods prominently displayed:
- Phone: 07702 071515
- Phone: 07850 172376
- Email: fealelectricalautomotiveltd@gmail.com
- Address: Unit 4 & 5, The Courtyard, Haslingden, BB4 4QN

### 5. Brand Identity
- Custom color palette aligned with brand values
- Professional logo integration (compass symbolizing direction & dependability)
- Consistent typography with Google Fonts
- Cohesive visual language across all pages

---

## Pages & Routes

### Homepage (`/`)
**Purpose**: Primary landing page showcasing company overview and value proposition

**Key Sections**:
- Hero section with background image and company tagline
- "Why Choose FEAL?" features grid (3 columns)
- Trusted partners showcase (Wellocks, Sainsbury's, Brakes, Solomon)
- "Supporting All Vehicle Owners" message
- Call-to-action section with contact link

**File**: src/app/page.js:1

---

### About Page (`/about`)
**Purpose**: Company background, mission, and values

**Key Sections**:
- Hero section
- Company introduction and specialist services overview
- Mission statement with visual emphasis
- Background story (connection to TruNorth Refrigeration)
- "What FEAL Stands For" - explanation of company acronym with value cards
- Workshop location and facilities
- "Quality as Procedure" - process guarantees
- Call-to-action

**File**: src/app/about/page.js:1

---

### FEAL Fleet (`/fleet`)
**Purpose**: Dedicated page for commercial fleet services

**Key Sections**:
- Hero section with fleet-specific messaging
- Fleet electrical solutions overview
- "Built for Fleet Accountability" features (6-grid layout):
  - Job tracking per vehicle
  - Dual technician sign-off
  - Photographic documentation
  - Preventative servicing
  - Flexible installations (on-site/workshop)
  - Fast turnaround
- Trusted by fleet operators & bodybuilders
- Target audience breakdown (Fleet Managers, Bodybuilders, Specialist Operators)
- Flexible service options (Workshop, Mobile, Depot, Bodybuilder Integration)
- Comprehensive systems & servicing lists
- Contact CTA

**File**: src/app/fleet/page.js:1

---

### FEAL Off-Grid (`/off-grid`)
**Purpose**: Off-grid power systems for motorhomes and leisure vehicles

**Key Sections**:
- Hero section
- Off-grid solutions overview
- Service details for motorhome/campervan electrical systems

**File**: src/app/off-grid/page.js:1

---

### FEAL Trackers (`/trackers`)
**Purpose**: Vehicle tracking and telematics services

**Key Sections**:
- Hero section
- Tracking system benefits
- Installation and support details

**File**: src/app/trackers/page.js:1

---

### Projects (`/projects`)
**Purpose**: Gallery of completed projects and case studies

**File**: src/app/projects/page.js:1

---

### Services (`/services`)
**Purpose**: Comprehensive list of all services offered

**Key Sections**:
- Hero section
- "Complete Electrical Solutions" introduction
- Services grid (10 services):
  1. Fleet & Commercial Electrical Systems
  2. Specialist Vehicle Wiring & Conversions
  3. 360° Camera & DVR Installations
  4. Reverse & Side Marker Lighting
  5. Interior & Load-Area LED Lighting
  6. Solar Panel & Auxiliary Power Systems
  7. Dual-Battery & Split-Charge Setups
  8. Diagnostics, Fault-Finding & Repairs
  9. Electrical Servicing & Preventative Maintenance
  10. Custom Electrical Builds & Retrofits
- "Who We Work With" section
- "Professional Installation, Every Time" benefits
- Fleet managers & bodybuilders special section
- Custom solutions CTA

**File**: src/app/services/page.js:1

---

### Contact (`/contact`)
**Purpose**: Contact form and company contact details

**Key Sections**:
- Contact form (ContactForm component)
- Direct contact information
- Workshop location

**File**: src/app/contact/page.js:1

---

### Process (`/process`)
**Purpose**: Explanation of the FEAL installation and quality assurance process

**File**: src/app/process/page.js:1

---

## Component Architecture

### Layout Components

#### Header (`src/components/Header.jsx`)
**Purpose**: Site-wide navigation with responsive mobile menu

**Features**:
- Sticky positioning for persistent navigation
- Desktop navigation with 7 main links
- Animated mobile menu (slide-in from right)
- Logo with hover animation
- Mobile backdrop overlay
- Contact information in mobile menu
- Smooth transitions with Framer Motion

**Navigation Links**:
1. Home → `/`
2. About → `/about`
3. FEAL Fleet → `/fleet`
4. FEAL Off-Grid → `/off-grid`
5. FEAL Trackers → `/trackers`
6. Projects → `/projects`
7. Contact → `/contact`

**File Reference**: src/components/Header.jsx:1

---

#### Footer (`src/components/Footer.jsx`)
**Purpose**: Site-wide footer with additional information

**Features**:
- Company information
- Links to important pages
- Contact details
- Copyright notice

**File Reference**: src/components/Footer.jsx:1

---

#### Container (`src/components/Container.jsx`)
**Purpose**: Consistent max-width wrapper for content sections

**Features**:
- Responsive padding
- Max-width constraint (80rem)
- Horizontal centering
- Reusable across all pages

**File Reference**: src/components/Container.jsx:1

---

### Content Components

#### Hero (`src/components/Hero.jsx`)
**Purpose**: Reusable hero section component for page headers

**Props**:
- `title`: Main heading text
- `subtitle`: Supporting text
- `image`: Background image path
- `height`: Custom height class (default: h-[400px])

**Features**:
- Background image with dark overlay
- Centered content layout
- Responsive typography
- Consistent styling across pages

**File Reference**: src/components/Hero.jsx:1

---

#### FeatureBox (`src/components/FeatureBox.jsx`)
**Purpose**: Display feature cards with icons on homepage

**Props**:
- `icon`: Emoji or icon character
- `title`: Feature heading
- `description`: Feature description text
- `index`: For staggered animation delays

**Features**:
- Hover effects with Framer Motion
- Scroll-triggered animations
- Consistent card styling
- Gradient accents on hover

**File Reference**: src/components/FeatureBox.jsx:1

---

#### ServiceCard (`src/components/ServiceCard.jsx`)
**Purpose**: Display service offerings in grid layout

**Props**:
- `icon`: Service icon (emoji)
- `title`: Service name
- `description`: Service description
- `index`: For animation timing

**Features**:
- Animated card appearance
- Hover state interactions
- Border accent styling
- Responsive grid layout

**File Reference**: src/components/ServiceCard.jsx:1

---

#### ContactForm (`src/components/ContactForm.jsx`)
**Purpose**: Handle user inquiries and contact requests

**Features**:
- Form validation
- User-friendly input fields
- Submit handling
- Responsive layout

**File Reference**: src/components/ContactForm.jsx:1

---

### Data Management

#### Data Library (`src/lib/data.js`)
**Purpose**: Centralized data storage for dynamic content

**Exports**:

1. **features** (Array of 3):
   - Fleet & Specialist Vehicle Experts
   - Vehicle Tracking & Telematics
   - Mobile Fitters & Servicing

2. **partners** (Array of 4):
   - Wellocks
   - Sainsbury's
   - Brakes
   - Solomon

3. **services** (Array of 10):
   - All service offerings with icons, titles, and descriptions

**Benefits**:
- Single source of truth for content
- Easy content updates
- Consistent data structure
- Separation of concerns (data vs. presentation)

**File Reference**: src/lib/data.js:1

---

## Styling & Design System

### Tailwind CSS v4 Configuration

The project uses Tailwind CSS v4 with custom design tokens defined inline in globals.css.

**File Location**: src/app/globals.css:1

### Color Palette

```css
--color-bg: #f8f7f3;       /* Baby Powder - Light background */
--color-text: #1e2326;     /* Eerie Black - Primary text */
--color-primary: #2d94cf;  /* Celestial Blue - Brand primary */
--color-accent: #e29e1a;   /* Harvest Gold - Accent color */
--color-muted: #868e8f;    /* Battleship Gray - Secondary text */
```

**Usage in Tailwind**:
- `bg-bg`: Light background color
- `text-text`: Primary text color
- `bg-primary`: Brand blue background
- `text-primary`: Brand blue text
- `bg-accent`: Harvest gold background
- `text-accent`: Harvest gold text
- `text-muted`: Gray secondary text

### Typography

**Font Families**:
```css
--font-heading: var(--font-montserrat);  /* Headings (h1-h4) */
--font-body: var(--font-open-sans);      /* Body text */
```

**Font Configuration** (src/app/layout.js:6-22):
- **Montserrat**: Weights 500, 600, 700 for headings
- **Open Sans**: Weights 400, 500 for body text
- Font display strategy: "optional" for better performance
- Fallback fonts: system-ui, arial

### Responsive Design

**Container Helper Class**:
```css
.container-default {
  max-width: 80rem;           /* 1280px */
  margin-inline: auto;
  padding-inline: 1rem;       /* Mobile: 16px */
}

@media (min-width: 640px) {   /* sm: */
  padding-inline: 1.5rem;     /* 24px */
}

@media (min-width: 1024px) {  /* lg: */
  padding-inline: 2rem;       /* 32px */
}
```

### Animation Patterns

**Common Framer Motion Patterns**:

1. **Scroll-triggered fade-in**:
```jsx
initial={{ opacity: 0, y: 20 }}
whileInView={{ opacity: 1, y: 0 }}
viewport={{ once: true }}
transition={{ duration: 0.5 }}
```

2. **Staggered grid animations**:
```jsx
transition={{
  duration: 0.4,
  delay: index * 0.08
}}
```

3. **Hover effects**:
```jsx
whileHover={{
  scale: 1.05,
  y: -5
}}
```

4. **Animated background decorations**:
```jsx
animate={{
  scale: [1, 1.2, 1],
  opacity: [0.3, 0.5, 0.3]
}}
transition={{
  duration: 8,
  repeat: Infinity,
  ease: "easeInOut"
}}
```

---

## SEO & Metadata

### Global Metadata (src/app/layout.js:24-105)

**Base Configuration**:
- `metadataBase`: http://www.fealelectricalautomotiveltd.co.uk
- Default title: "FEAL Electrical Automotive Ltd | Fleet, Off-Grid & Vehicle Tracking Specialists"
- Default description: Professional electrical, tracking, and off-grid solutions

**Keywords**:
- fleet electrical installations
- vehicle tracking UK
- off-grid power systems
- motorhome electrical
- commercial vehicle electrics
- Haslingden auto electrician
- telematics systems
- campervan electrical installation

**Open Graph (Social Media)**:
- Type: website
- Locale: en_GB
- Share image: /FEAL_SOCIAL_SHARE.png (1200x630px)

**Twitter Card**:
- Card type: summary_large_image
- Same image and content as Open Graph

**Robots Configuration**:
- Index: true (allow search engine indexing)
- Follow: true (follow links on pages)
- Max video/image preview settings
- Google Bot specific settings

### Sitemap (src/app/sitemap.js:1)

**Dynamic Sitemap Generation**:
- Homepage: Priority 1.0, Monthly updates
- Fleet: Priority 0.9, Monthly updates
- Off-Grid: Priority 0.9, Monthly updates
- Trackers: Priority 0.9, Monthly updates
- About: Priority 0.8, Monthly updates
- Projects: Priority 0.8, Weekly updates
- Contact: Priority 0.7, Yearly updates

**File Reference**: src/app/sitemap.js:1

### Favicons & Icons

**Complete Icon Set**:
- Standard favicon.ico
- PNG favicons (16x16, 32x32)
- Apple touch icon (180x180)
- Android Chrome icons (192x192, 512x512)
- Web app manifest (site.webmanifest)

**Configuration Location**: src/app/layout.js:48-60

---

## Development Workflow

### Available Scripts (package.json:5-10)

```bash
# Development server (hot reload)
npm run dev
# Runs on http://localhost:3000

# Production build
npm run build
# Creates optimized production build in .next/

# Production server
npm start
# Serves the production build

# Linting
npm run lint
# Runs ESLint to check code quality
```

### Path Aliases (jsconfig.json)

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

**Usage**: Import components/utilities with `@/` prefix
```javascript
import Header from '@/components/Header'
import { features } from '@/lib/data'
```

### Development Best Practices

1. **Component Organization**:
   - Place reusable components in `src/components/`
   - Use "use client" directive for client-side interactivity
   - Keep page components in respective app router folders

2. **Data Management**:
   - Centralize static data in `src/lib/data.js`
   - Use TypeScript/JSDoc for better documentation (future improvement)

3. **Styling**:
   - Use Tailwind utility classes for consistent styling
   - Define custom colors in globals.css theme
   - Leverage Framer Motion for animations

4. **Performance**:
   - Use Next.js Image component for optimized images
   - Implement font display strategies (optional/swap)
   - Enable viewport-triggered animations with `viewport={{ once: true }}`

---

## Deployment

### Production Considerations

**Recommended Platforms**:
1. **Vercel** (Recommended - built by Next.js creators)
   - Automatic deployments from Git
   - Edge network CDN
   - Serverless functions support
   - Environment variable management

2. **Netlify**
   - Git-based deployments
   - CDN distribution
   - Form handling built-in

3. **Custom Server**
   - Node.js hosting required
   - Run `npm run build && npm start`
   - Configure reverse proxy (nginx/Apache)

### Environment Variables

Currently, the project doesn't use environment variables. If adding backend integrations (contact forms, CMS, analytics), create a `.env.local` file:

```bash
# Example environment variables (not currently in use)
NEXT_PUBLIC_SITE_URL=https://www.fealelectricalautomotiveltd.co.uk
NEXT_PUBLIC_GA_ID=G-XXXXXXXXXX
CONTACT_FORM_API=https://api.example.com/contact
```

### Build Output

```bash
npm run build
```

**Generated Files**:
- `.next/`: Optimized production build
- `.next/static/`: Static assets with cache hashing
- `.next/server/`: Server-side rendering bundles

### Performance Optimization

**Current Optimizations**:
- Next.js automatic code splitting
- Image optimization with next/image
- Font optimization with next/font
- Static page generation where possible
- Viewport-based animation loading (only animate visible elements)

**Lighthouse Scores** (Target):
- Performance: 90+
- Accessibility: 95+
- Best Practices: 90+
- SEO: 95+

---

## Future Enhancement Opportunities

### 1. Content Management
- Integrate Headless CMS (Sanity, Contentful, Strapi)
- Enable non-technical content updates
- Manage project gallery dynamically

### 2. Form Handling
- Implement backend for ContactForm component
- Email notifications for new inquiries
- Form submission tracking and analytics

### 3. Analytics & Tracking
- Google Analytics 4 integration
- Conversion tracking for contact form
- Heat mapping for user behavior analysis

### 4. Additional Features
- Blog/news section for SEO content
- Client testimonials and reviews
- Before/after project photo galleries
- Service area map with coverage visualization
- Online booking/quote request system

### 5. Technical Improvements
- Convert to TypeScript for type safety
- Add unit tests (Jest, React Testing Library)
- Implement E2E tests (Playwright, Cypress)
- Add Storybook for component documentation
- Progressive Web App (PWA) capabilities

### 6. Performance
- Implement ISR (Incremental Static Regeneration) for projects
- Add loading skeletons for better perceived performance
- Lazy load images below the fold
- Optimize bundle size with dynamic imports

---

## Key Development Notes

### Client-Side Components
Most components use `"use client"` directive due to:
- Framer Motion animations (client-side)
- Interactive elements (hover, click handlers)
- State management (mobile menu toggle)

### Animation Performance
- All animations use `viewport={{ once: true }}` to prevent re-triggering on scroll
- Staggered animations use index-based delays for visual hierarchy
- Hover animations are GPU-accelerated (transform, opacity)

### Mobile-First Approach
- All sections designed for mobile first
- Progressive enhancement for larger screens
- Touch-friendly target sizes (minimum 44x44px)

### Accessibility
- Semantic HTML structure
- Proper heading hierarchy (h1 → h2 → h3)
- Alt text for images (via Next.js Image component)
- ARIA labels on interactive elements (Header mobile menu)
- Focus states on interactive elements

---

## Contact & Support

**Company Contact**:
- Phone: 07702 071515 / 07850 172376
- Email: fealelectricalautomotiveltd@gmail.com
- Address: Unit 4 & 5, The Courtyard, Haslingden, BB4 4QN

**Technical Documentation**:
- Next.js Docs: https://nextjs.org/docs
- Tailwind CSS v4: https://tailwindcss.com/docs
- Framer Motion: https://www.framer.com/motion/

---

## Version History

**Current Version**: 0.1.0 (as per package.json)

**Recent Updates** (based on git log):
- Mission statement added to About page
- Sitemap implementation
- Gallery content additions
- Responsive design improvements

---

## License & Copyright

**Project**: Private/Proprietary
**Copyright**: FEAL Electrical Automotive Ltd
**All Rights Reserved**

---

*Documentation Last Updated: November 18, 2025*
*Project Analysis Date: November 18, 2025*
