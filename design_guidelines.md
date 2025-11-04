# Design Guidelines: Manicure Portfolio Website

## Design Approach
**Reference-Based Approach**: Drawing inspiration from feminine beauty and lifestyle platforms like Pinterest, Glossier, and contemporary salon portfolios. Clean, approachable aesthetic that showcases nail art while maintaining professional credibility.

## Core Design Principles
- **Feminine Elegance**: Soft, welcoming aesthetic that appeals to beauty-conscious clients
- **Work-First Philosophy**: Gallery takes center stage, minimal distractions
- **Seamless Professional Access**: Admin features blend naturally without disrupting public experience

## Typography System

**Primary Font**: Outfit or Plus Jakarta Sans (Google Fonts)
- Headings: 600-700 weight, sizes: 32px (mobile) to 48px (desktop)
- Body text: 400 weight, 16px (mobile) to 18px (desktop)
- UI elements: 500 weight, 14-16px

**Secondary Font**: Inter for small labels and metadata
- Light weight (300-400) for timestamps and descriptions

## Layout System

**Spacing Scale**: Tailwind units of 2, 4, 6, 8, 12, 16, 20, 24
- Section padding: py-16 (mobile), py-24 (desktop)
- Component gaps: gap-6 (mobile), gap-8 (desktop)
- Card padding: p-4 to p-6

**Grid Structure**:
- Gallery: `grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6`
- Max container width: `max-w-7xl mx-auto px-4`

## Color Palette (User-Specified Theme)

**Base**: White (#FFFFFF) backgrounds
**Accent**: Soft pink tones for interactive elements
**Neutrals**: Light grays for borders and secondary elements
**Text**: Charcoal/dark gray for optimal readability

## Component Library

### 1. Gallery Cards
- Aspect ratio: 4:3 or 1:1 for consistency
- Rounded corners: `rounded-lg` (8px)
- Hover effect: Subtle lift with shadow increase (`shadow-md` to `shadow-xl`)
- Optional zoom on hover: `scale-105` transform
- Image overlay on hover: Semi-transparent dark gradient revealing description

### 2. Lightbox Modal
- Full-screen overlay with semi-transparent dark background
- Centered image with max-width constraints
- Close button: Fixed top-right, large touch target (44x44px minimum)
- Navigation arrows: Left/right for multi-image galleries
- Smooth fade-in animation (300ms)

### 3. Authentication Modal (Team Login)
- Centered card: `max-w-md` with generous padding (p-8)
- Soft shadow: `shadow-2xl`
- Input field: Full-width with clear focus states
- Password visibility toggle icon
- Submit button: Full-width, prominent

### 4. Team Upload Panel
- Collapsible/expandable section with smooth height transition
- Upload zone: Dashed border, large drop area with icon
- Image preview grid: `grid-cols-2 md:grid-cols-3` showing thumbnails
- Individual image removal option
- Progress indicator during upload

### 5. Buttons
**Primary CTA**: 
- Rounded: `rounded-full` or `rounded-lg`
- Padding: `px-8 py-3`
- Font weight: 600

**Secondary**: 
- Outline style with border
- Same padding and roundness

**Icon Buttons** (WhatsApp, Instagram):
- Circular (40-48px)
- Icon only with tooltip on hover
- Fixed position or in contact section

### 6. Contact Section
- Two-column layout on desktop: Contact info + Map
- Single column on mobile
- WhatsApp/Instagram buttons with brand colors
- Click-to-call phone numbers

### 7. Location Map
- Embedded Google Maps iframe
- Minimum height: 400px
- Rounded corners matching site aesthetic
- Responsive: Full-width on mobile

### 8. "Entrar como Equipe" Button
- Discrete placement: Bottom-right fixed or footer
- Small, unobtrusive: `text-sm`
- Icon: Lock or user icon
- Subtle appearance to not distract clients

## Navigation & Header
- Sticky header option (optional based on content length)
- Logo/brand name: Left-aligned
- Minimal navigation if needed
- Contact CTAs: Right-aligned

## Animations
**Use Very Sparingly**:
- Gallery card hover: Smooth 200ms transform
- Modal entrance/exit: 300ms fade
- Upload progress: Linear animation
- Success confirmation: Brief checkmark animation

**Avoid**:
- Scroll-triggered animations
- Excessive page transitions
- Distracting background effects

## Responsive Behavior

**Mobile (< 768px)**:
- Single column gallery
- Stack all content vertically
- Larger touch targets (minimum 44x44px)
- Simplified modals (full screen)

**Tablet (768px - 1024px)**:
- Two-column gallery
- Side-by-side contact layout begins

**Desktop (> 1024px)**:
- Three-column gallery
- Maximum content width enforced
- Hover states fully active

## Images

**Hero Section**: NOT REQUIRED
- This is a gallery-first portfolio site
- Jump directly into work showcase after minimal header
- No large hero image needed

**Gallery Images**:
- Professional nail art photography
- Consistent aspect ratios
- High resolution but optimized
- Alt text describing nail art style

**Placeholder Strategy**:
- Initial state: Grid skeleton with shimmer effect
- Empty gallery: Elegant "No trabalhos ainda" message with upload prompt for team members

## Accessibility
- ARIA labels for all interactive elements
- Keyboard navigation for lightbox (ESC to close, arrows to navigate)
- Focus indicators on all form fields
- Sufficient color contrast ratios
- Screen reader friendly upload feedback

## Brand Personality
- Professional yet approachable
- Modern and trendy (beauty industry standards)
- Trustworthy and clean
- Showcases artistry and attention to detail