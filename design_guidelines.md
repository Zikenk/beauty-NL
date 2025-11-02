# BeautyHub Design Guidelines

## Design Approach

**Reference-Based Approach** drawing inspiration from Airbnb's discovery patterns, Booking.com's search functionality, and Instagram's visual presentation. The beauty industry demands visual excellence - this platform must feel premium, trustworthy, and aspirational while maintaining effortless usability.

## Core Design Principles

1. **Visual-First Experience**: Beauty services are inherently visual - imagery drives decision-making
2. **Trust Through Transparency**: Clear information hierarchy, prominent reviews, verified badges
3. **Effortless Discovery**: Intuitive search flows with minimal friction
4. **Mobile-Optimized**: Touch-friendly targets, thumb-zone navigation, quick booking flows

---

## Typography System

**Primary Font**: 'Plus Jakarta Sans' (Google Fonts)
- Modern, friendly, highly legible for UI elements
- Headers: 600-800 weight
- Body: 400-500 weight

**Secondary Font**: 'Urbanist' (Google Fonts)
- Clean sans-serif for data and supporting text
- Use for pricing, metadata, form labels

**Type Scale**:
- Hero Headlines: text-5xl md:text-6xl lg:text-7xl (font-bold)
- Section Headers: text-3xl md:text-4xl (font-semibold)
- Card Titles: text-xl md:text-2xl (font-semibold)
- Body Text: text-base md:text-lg (font-normal)
- Metadata: text-sm md:text-base (font-medium)
- Small Print: text-xs md:text-sm

---

## Layout System

**Spacing Primitives**: Tailwind units of **2, 4, 8, 12, 16**
- Component padding: p-4, p-8
- Section spacing: py-12, py-16, py-24
- Grid gaps: gap-4, gap-8
- Margins: m-2, m-4, m-8

**Container Strategy**:
- Full-width sections with inner `max-w-7xl mx-auto px-4 md:px-8`
- Search/filter bars: `max-w-6xl`
- Content areas: `max-w-prose` for text-heavy sections

**Grid Patterns**:
- Salon cards: `grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8`
- Featured services: `grid-cols-2 md:grid-cols-4 gap-4`
- Reviews: `grid-cols-1 lg:grid-cols-2 gap-8`

---

## Component Library

### Hero Section
**Full-viewport hero with search overlay** (h-screen min-h-[600px])
- Large background image showcasing salon interior or beauty service
- Centered search interface with frosted glass effect (backdrop-blur-xl)
- Headline: "Ontdek Jouw Perfecte Salon in Zoetermeer" 
- Search bar with service type dropdown, location input, date picker
- Quick service category pills below search (Haar • Nagels • Wimpers • Wenkbrauwen)
- Floating cards showing live salon availability/trending services

### Navigation
**Sticky header** (sticky top-0 z-50 backdrop-blur-md)
- Logo left, navigation center, user profile/booking button right
- Links: Home, Services, Salons, About, Contact
- Mobile: Hamburger menu with slide-in drawer
- Search icon in header for quick access

### Salon Discovery Cards
**Rich card design** inspired by Airbnb listings:
- Aspect ratio 4:3 image carousel (multiple salon photos)
- Overlay rating badge (top-right, backdrop-blur)
- Salon name (text-xl font-semibold)
- Service tags as pills (rounded-full px-4 py-1.5 text-sm)
- Starting price "Vanaf €X" with subtle text
- Distance indicator with map pin icon
- Quick view button on hover/tap
- Verified badge for trusted salons

### Filter Sidebar
**Sticky sidebar** (w-80 on desktop, drawer on mobile):
- Service categories with checkboxes and icons
- Price range slider (dual-thumb)
- Distance radius selector (5km, 10km, 15km)
- Availability calendar
- Rating filter (5 stars, 4+, 3+)
- "Open Now" toggle switch
- Clear filters button at bottom

### Salon Profile Pages
**Comprehensive salon showcase**:
- **Gallery Section**: Masonry grid of salon/service photos (grid-cols-2 md:grid-cols-3 gap-2)
- **Info Panel**: 
  - Salon name (text-4xl font-bold)
  - Rating with review count
  - Address with map preview
  - Opening hours expandable
  - Phone/website buttons (rounded-full with icons)
- **Service Menu**: Tabbed interface by category
  - Service name, description, duration, price
  - "Boek Nu" button per service
- **Reviews Section**: Cards with profile photos, ratings, date, verified badge
- **Map Integration**: Interactive Google Maps embed showing location
- **Related Salons**: Horizontal scroll of similar nearby options

### Service Category Pages
**Visual category browsing**:
- Hero with category-specific image
- 2-column layout: filters left, results right
- Category description (max-w-prose)
- Popular services grid (grid-cols-2 md:grid-cols-3 lg:grid-cols-4)
- Salon listings matching category

### Reviews Component
**Trust-building design**:
- 5-star rating with percentage breakdown bars
- Verified review badge (shield icon)
- Customer photo (rounded-full w-12 h-12)
- Service received tags
- Date and helpful count
- Salon response area (nested with indent)

### Footer
**Multi-column comprehensive footer**:
- Column 1: BeautyHub logo, tagline, social links
- Column 2: Service categories quick links
- Column 3: Popular locations (Zoetermeer, Den Haag, Rotterdam, etc.)
- Column 4: Contact info, newsletter signup
- Bottom bar: Copyright, privacy policy, terms, language selector (NL/EN)

### Search Results
**List/Map toggle view**:
- Map view: Split screen with results left, interactive map right
- List view: Full-width salon cards with sort options
- Results count and active filters display
- Infinite scroll or pagination

### Mobile-Specific Components
- **Bottom navigation bar**: Home, Search, Favorites, Profile (fixed bottom-0)
- **Swipeable salon cards**: Horizontal scroll on mobile
- **Tap-to-expand filters**: Modal drawer from bottom
- **Floating booking button**: Sticky on salon profile pages

---

## Images

BeautyHub requires extensive, high-quality photography throughout:

**Hero Section**: 
- Large, aspirational image of modern salon interior or beauty professional at work
- Warm, inviting atmosphere with natural lighting
- Resolution: 1920x1080 minimum, optimized for web

**Salon Cards**: 
- Multiple images per salon (3-5 image carousel)
- Mix of: exterior, interior, service in action, finished results
- Consistent 4:3 aspect ratio

**Category Pages**:
- Hero images specific to each service type (hair styling station, nail care, lash application)

**Salon Profiles**:
- 10-15 photos in masonry gallery
- Before/after transformations
- Team photos
- Ambiance shots

**Testimonials**:
- Customer profile photos (authentic, not stock)
- Small circular images (64x64px displayed)

---

## Accessibility & Interaction

- Touch targets minimum 44x44px (48x48px preferred)
- Skip to content link for keyboard navigation
- Form labels always visible (no placeholder-only inputs)
- ARIA labels on all interactive map elements
- Focus states: Visible ring (ring-2 ring-offset-2) on all focusable elements
- Alt text on all images with descriptive content
- Semantic HTML structure throughout

---

## Performance Considerations

- Lazy load images below fold
- Intersection Observer for scroll animations
- CDN delivery for all assets
- Image srcset for responsive images
- Minimal JavaScript - progressive enhancement approach

This design creates a premium, trustworthy platform that showcases salons beautifully while maintaining exceptional usability for Zoetermeer's beauty service seekers.