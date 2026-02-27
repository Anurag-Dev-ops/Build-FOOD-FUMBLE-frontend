# 🚀 FOOD FUMBLE - Quick Start Guide

## Installation

```bash
# Install dependencies
pnpm install

# Start development server
pnpm dev

# Build for production
pnpm build
```

## File Tree

```
FOOD FUMBLE/
│
├── src/
│   ├── app/
│   │   ├── components/
│   │   │   ├── ui/              # 40+ Radix UI components
│   │   │   ├── figma/
│   │   │   │   └── ImageWithFallback.tsx
│   │   │   ├── HeroSection.tsx
│   │   │   ├── WorldDishShowcase.tsx
│   │   │   ├── LocalDiscovery.tsx
│   │   │   ├── ChefExperience.tsx
│   │   │   ├── BlogHub.tsx
│   │   │   ├── DishRanking.tsx
│   │   │   ├── Navigation.tsx
│   │   │   └── Footer.tsx
│   │   ├── pages/
│   │   │   ├── Home.tsx
│   │   │   ├── BlogArticle.tsx
│   │   │   └── DishDetail.tsx
│   │   ├── App.tsx
│   │   └── routes.tsx
│   ├── lib/
│   │   └── data.ts              # All mock data
│   └── styles/
│       ├── fonts.css
│       ├── index.css
│       ├── tailwind.css
│       └── theme.css            # Dark luxury theme
│
├── package.json
├── README.md
└── SETUP.md
```

## Key Components Overview

### 1. HeroSection.tsx
- Full-screen cinematic hero
- Smart search with 4 inputs (location, dish, cuisine, health goal)
- Parallax background layers
- Falling ingredients animation (GSAP)
- Smooth scroll indicator

### 2. WorldDishShowcase.tsx
- 4 world-famous dishes (Italy, Japan, Mexico, India)
- GSAP ScrollTrigger reveal animations
- Stats display (global rank, popularity, health index)
- Glassmorphism cards with hover effects
- "Order Now" CTA buttons

### 3. LocalDiscovery.tsx
- Location-based dish discovery
- Origin timeline visualization
- Recipe secrets panel
- Nearby restaurant offers
- Best ordering platform recommendation

### 4. ChefExperience.tsx
- Chef profile cards with availability
- Live chat interface (fixed panel)
- Video call scheduling modal
- AI assistant panel
- Real-time message simulation

### 5. BlogHub.tsx
- 6 blog posts across 5 categories
- Category filter buttons
- Stagger entrance animations
- Links to full article pages

### 6. DishRanking.tsx
- Top dishes ranking table
- Health index progress bars
- Popularity heatmap grid
- Animated stat transitions

### 7. Navigation.tsx
- Sticky header with glassmorphism
- Smooth scroll to sections
- Mobile responsive menu

### 8. Footer.tsx
- Brand information
- Quick links & legal
- Social media icons

## Data Structure

All data is centralized in `/src/lib/data.ts`:

```typescript
// Interfaces
- Dish
- LocalDish
- Chef
- BlogPost

// Data Arrays
- worldDishes[] (4 items)
- chefs[] (4 items)
- blogPosts[] (6 items)

// Functions
- getLocalDish(location)
```

## Color Palette

```css
Dark Base:     #0E0E10
Crimson:       #3B0F1B
Luxury Gold:   #D4AF37
Cream White:   #F5F3EE
```

## Typography

```
Serif (Headings): Playfair Display
Sans (Body):      Inter
```

## Animations

1. **Motion (Framer Motion)**
   - Page transitions
   - Entrance animations (fade, slide)
   - Modal animations
   - Stagger effects on lists

2. **GSAP**
   - ScrollTrigger on dish cards
   - Falling ingredients effect
   - Parallax scrolling

3. **CSS Transitions**
   - Hover states (300-500ms)
   - Border glow effects
   - Scale transforms

## Routing

```
/                  → Home page (all sections)
/blog/:id          → Individual blog article
/dish/:id          → Individual dish detail page
```

## Features Checklist

✅ Hero with smart search  
✅ Parallax & falling ingredients  
✅ World dish showcase (4 countries)  
✅ Local discovery panel  
✅ Chef profiles with chat/video  
✅ Blog hub with 5 categories  
✅ Dish ranking & analytics  
✅ Responsive navigation  
✅ Mobile responsive  
✅ Dark luxury theme  
✅ Glassmorphism design  
✅ Motion animations  
✅ GSAP ScrollTrigger  
✅ Full routing system  

## Next Steps to Production

### 1. Connect Real APIs
- Replace mock data in `/src/lib/data.ts`
- Add environment variables
- Implement error handling

### 2. Add Backend
- User authentication
- Chef booking system
- Live chat (WebSocket)
- Video call integration
- Order processing

### 3. Optimize
- Image optimization (next/image equivalent)
- Lazy loading components
- Code splitting
- SEO meta tags

### 4. Deploy
- Build: `pnpm build`
- Deploy to Vercel, Netlify, or custom hosting
- Set up CI/CD pipeline

## Notes

- All images are from Unsplash (included in components)
- Mock data allows immediate preview
- Fully typed with TypeScript
- Accessible with proper ARIA labels
- Performance optimized with Motion layout animations

---

Ready to explore! Start with `pnpm dev` and navigate to `http://localhost:5173`
