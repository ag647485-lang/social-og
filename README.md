# Social OG — Agency Website

A modern, production-grade Next.js website for **Social OG**, a performance marketing agency. Built with agency-level aesthetics, cinematic animations, and a dark luxury design system.

![Social OG](https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=1200&q=80)

---

## ✨ Features

- **Cinematic Hero** — Full-screen hero with animated text reveals, gradient orbs, and parallax image strip
- **Custom Cursor** — Smooth magnetic cursor with link hover effects
- **Grain Texture** — Subtle film grain overlay for premium feel
- **Scroll Animations** — Framer Motion powered reveal animations throughout
- **Animated Counters** — Number counters that fire on scroll into view
- **Case Studies** — Hover-reveal image on desktop, cards on mobile
- **Auto Carousel** — Auto-playing testimonial carousel with stacked card preview
- **Marquee Ticker** — Infinite scrolling platform ticker
- **Service Grid** — Hover gradient and border animation on service cards
- **Filterable Portfolio** — Animated filter tabs on case studies page
- **Contact Form** — Interactive service/budget selectors with submission state
- **Blog** — Featured post + card grid with newsletter signup
- **Smart Nav** — Scroll-aware navbar with blur backdrop
- **Mobile Menu** — Full-screen animated mobile navigation
- **Dark Theme** — Deep black with electric orange accent system

---

## 🛠 Tech Stack

| Layer | Tech |
|---|---|
| Framework | Next.js 14 (App Router) |
| Styling | Tailwind CSS |
| Animations | Framer Motion |
| Typography | Syne + DM Sans (Google Fonts) |
| Icons | Lucide React |
| Images | Next.js Image + Unsplash |
| Language | TypeScript |
| Deploy | Vercel |

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation

```bash
# Clone the repo
git clone https://github.com/yourusername/social-og.git

# Navigate into project
cd social-og

# Install dependencies
npm install

# Start development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📁 Project Structure

```
social-og/
├── app/
│   ├── globals.css          # Global styles, custom cursor, grain, animations
│   ├── layout.tsx           # Root layout with fonts and metadata
│   ├── page.tsx             # Homepage (assembles all sections)
│   ├── about/
│   │   └── page.tsx         # About page — team, values, story
│   ├── services/
│   │   └── page.tsx         # Services page — detailed service breakdown
│   ├── case-studies/
│   │   └── page.tsx         # Case studies with filter tabs
│   ├── contact/
│   │   └── page.tsx         # Contact page with animated form
│   └── blog/
│       └── page.tsx         # Blog with featured post + grid
├── components/
│   ├── Navigation.tsx        # Scroll-aware nav + mobile menu
│   ├── CustomCursor.tsx      # Magnetic custom cursor
│   ├── Hero.tsx              # Full hero section with parallax
│   ├── MarqueeTicker.tsx     # Infinite scrolling ticker
│   ├── ServicesSection.tsx   # Animated services grid
│   ├── StatsSection.tsx      # Animated number counters
│   ├── CaseStudiesSection.tsx # Case studies with hover reveal
│   ├── TestimonialsSection.tsx # Auto-playing testimonial carousel
│   ├── CTASection.tsx        # Full CTA with gradient
│   └── Footer.tsx            # Footer with links and social
├── lib/
│   └── hooks.ts              # Scroll reveal + parallax hooks
├── public/                   # Static assets
├── package.json
├── tailwind.config.ts
├── next.config.mjs
└── tsconfig.json
```

---

## 🎨 Design System

### Color Palette

| Token | Value | Usage |
|---|---|---|
| `--bg` | `#080808` | Main background |
| `--bg-secondary` | `#111111` | Section backgrounds |
| `--bg-card` | `#141414` | Card backgrounds |
| `--primary` | `#FF4500` | Accent, CTAs, highlights |
| `--gold` | `#FFB800` | Secondary accent |
| `--cream` | `#F5F0E8` | Light text |

### Typography

- **Display/Headings**: `Syne` — Angular, futuristic, distinctive
- **Body/UI**: `DM Sans` — Clean, modern, highly legible

### Animation Philosophy

- Hero: Staggered text reveals with spring easing
- Scroll: `IntersectionObserver` + CSS `translate` transitions
- Hover: CSS transforms with `cubic-bezier(0.16, 1, 0.3, 1)`
- Cursor: `requestAnimationFrame` lerp for silky follower

---

## ⚙️ Customization

### 1. Update Brand Info
Edit content directly in each page/component file. All copy is inline — no CMS required.

### 2. Change Colors
Update `tailwind.config.ts` and `app/globals.css`:
```css
:root {
  --primary: #FF4500;  /* Change to your brand color */
  --gold: #FFB800;
}
```

### 3. Replace Images
Images use Unsplash URLs. Replace with your own in each component:
```tsx
<Image src="your-image-url.jpg" alt="..." fill />
```

### 4. Update WhatsApp Number
Search and replace `919727743042` with your number across all files.

### 5. Update GA4 ID
In `app/layout.tsx`, replace `G-SY96S3WCR7` with your GA4 measurement ID.

---

## 📦 Deploy to Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

Or connect your GitHub repo directly at [vercel.com](https://vercel.com).

---

## 📞 Contact

**Social OG**
- WhatsApp: [+91 97277 43042](https://wa.me/919727743042)
- Instagram: [@social.og_](https://www.instagram.com/social.og_/)
- Facebook: [Social OG](https://www.facebook.com/profile.php?id=61585166432019)

---

## 📄 License

MIT — free to use and modify for your own projects.
