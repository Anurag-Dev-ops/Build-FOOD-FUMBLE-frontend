# 🍽️ FOOD FUMBLE

A premium dark luxury food discovery web application built with React, TypeScript, Tailwind CSS, Motion (Framer Motion), and GSAP.

## ✨ Features

### 🎯 Core Features

1. **Hero Section** - Full-screen cinematic experience with:
   - Smart search UI with location detection
   - Dish search and cuisine filters
   - Health goal filtering
   - Parallax layers and smooth entrance animations
   - Falling ingredients animation effect

2. **Worldwide Dish Showcase** - Explore iconic dishes:
   - Italy: Pizza Margherita
   - Japan: Sushi
   - Mexico: Tacos al Pastor
   - India: Butter Chicken
   - Each with origin story, why famous, experience, health impact, ratings, and best chefs
   - GSAP ScrollTrigger animations

3. **Smart Local Discovery** - Location-based features:
   - Local famous dish discovery
   - Origin timeline
   - Recipe secrets
   - Health effects analysis
   - Nearby restaurant offers
   - Best ordering platform recommendations

4. **Chef Experience** - Premium chef interaction:
   - Live chat interface
   - Video call scheduling modal
   - AI chef assistant panel
   - Browse world-class chefs by specialty
   - Real-time availability status

5. **Blog Hub** - Culinary stories and insights:
   - 5 Categories: Street Stories, Dessert Diaries, Gourmet Reviews, Healthy Bites, Chef Interviews
   - Category filtering
   - Full article pages with beautiful typography
   - Author, date, and read time metadata

6. **Dish Ranking Panel** - Data visualization:
   - Global dish rankings
   - Health index charts with animated progress bars
   - Popularity heatmap
   - Country-based rankings

### 🎨 Design System

**Colors:**
- Deep Black: `#0E0E10` (Background)
- Deep Crimson: `#3B0F1B` (Secondary)
- Luxury Gold: `#D4AF37` (Accent/Primary)
- Cream: `#F5F3EE` (Foreground/Text)

**Typography:**
- Headings: Playfair Display (serif)
- Body: Inter (sans-serif)

**Components:**
- Glassmorphism cards with backdrop blur
- Smooth hover states with transitions
- Rounded premium components
- Gold accent borders

### 🎬 Motion & Animations

- **Motion (Framer Motion)**: Entrance animations, stagger effects, modal transitions
- **GSAP ScrollTrigger**: Scroll-based reveal animations
- **Parallax Effects**: Multi-layer parallax on hero section
- **Falling Ingredients**: Continuous emoji animation
- **Smooth Transitions**: All interactive elements have smooth state changes

## 📁 Project Structure

```
/
├── src/
│   ├── app/
│   │   ├── components/
│   │   │   ├── figma/
│   │   │   │   └── ImageWithFallback.tsx
│   │   │   ├── ui/                    # Shadcn UI components
│   │   │   ├── HeroSection.tsx        # Cinematic hero with search
│   │   │   ├── WorldDishShowcase.tsx  # Global dish cards
│   │   │   ├── LocalDiscovery.tsx     # Location-based discovery
│   │   │   ├── ChefExperience.tsx     # Chef chat & video calls
│   │   │   ├── BlogHub.tsx            # Blog grid with filtering
│   │   │   ├── DishRanking.tsx        # Rankings & visualizations
│   │   │   ├── Navigation.tsx         # Top navigation
│   │   │   └── Footer.tsx             # Footer with links
│   │   ├── pages/
│   │   │   ├── Home.tsx               # Main landing page
│   │   │   ├── BlogArticle.tsx        # Individual blog post
│   │   │   └── DishDetail.tsx         # Individual dish page
│   │   ├── App.tsx                    # Root component
│   │   └── routes.tsx                 # React Router configuration
│   ├── lib/
│   │   └── data.ts                    # Mock data (dishes, chefs, blogs)
│   └── styles/
│       ├── fonts.css                  # Google Fonts import
│       ├── index.css                  # Global styles
│       ├── tailwind.css               # Tailwind base
│       └── theme.css                  # Custom theme tokens
├── package.json
└── README.md
```

## 🚀 Setup & Installation

### Prerequisites

- Node.js 18+ 
- pnpm (recommended) or npm

### Installation Steps

1. **Install Dependencies**
   ```bash
   pnpm install
   ```

2. **Run Development Server**
   ```bash
   pnpm dev
   ```

3. **Build for Production**
   ```bash
   pnpm build
   ```

## 🔧 Technology Stack

- **Framework**: React 18.3.1
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4
- **Routing**: React Router 7
- **Animations**: 
  - Motion (Framer Motion) 12.23.24
  - GSAP 3.14.2
- **Icons**: Lucide React
- **UI Components**: Radix UI primitives
- **Build Tool**: Vite

## 📱 Responsive Design

The application is fully responsive across:
- Mobile (320px+)
- Tablet (768px+)
- Desktop (1024px+)
- Large Desktop (1280px+)

## 🔌 API Integration (Future)

Currently using mock data in `/src/lib/data.ts`. To connect to real APIs:

1. **Location Detection**: Replace mock geolocation with real Geolocation API or IP-based services
2. **Dish Data**: Connect to food APIs like Spoonacular, Edamam, or custom backend
3. **Chef Profiles**: Integrate with chef database or booking systems
4. **Live Chat**: Implement WebSocket connections (Socket.io, Pusher)
5. **Video Calls**: Integrate video SDK (Twilio, Agora, Daily.co)
6. **Blog Content**: Connect to CMS (Contentful, Sanity, Strapi)
7. **Ordering Platform**: Integrate with delivery APIs (Uber Eats, DoorDash)

### Environment Variables (when adding real APIs)

Create a `.env` file:

```env
VITE_GEOLOCATION_API_KEY=your_key_here
VITE_FOOD_API_KEY=your_key_here
VITE_VIDEO_API_KEY=your_key_here
VITE_MAPS_API_KEY=your_key_here
```

## 🎯 Features to Enhance

1. **User Authentication** - Add user accounts and preferences
2. **Favorites System** - Save favorite dishes and chefs
3. **Review System** - Let users rate and review dishes
4. **Advanced Filters** - More granular search options
5. **Social Sharing** - Share dishes on social media
6. **Meal Planning** - Create weekly meal plans
7. **Nutritional Calculator** - Detailed nutrition breakdowns
8. **Recipe Videos** - Integrate cooking video tutorials
9. **Restaurant Reservations** - Book tables directly
10. **Shopping List** - Generate ingredient shopping lists

## 🎨 Customization

### Change Colors

Edit `/src/styles/theme.css`:

```css
:root {
  --background: #0E0E10;     /* Deep Black */
  --secondary: #3B0F1B;      /* Deep Crimson */
  --primary: #D4AF37;        /* Luxury Gold */
  --foreground: #F5F3EE;     /* Cream */
}
```

### Change Fonts

Edit `/src/styles/fonts.css` and update the Google Fonts import.

### Add More Dishes

Edit `/src/lib/data.ts` and add to the `worldDishes` array.

## 📄 License

This project is for demonstration purposes. All images are from Unsplash.

## 🙏 Credits

- **Images**: Unsplash (https://unsplash.com)
- **Icons**: Lucide Icons (https://lucide.dev)
- **Fonts**: Google Fonts (Playfair Display, Inter)
- **UI Components**: Radix UI & Shadcn

---

Built with ❤️ for food lovers worldwide 🌍🍕🍣🌮🍛
