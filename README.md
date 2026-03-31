# 🍽️ La Maison — Restaurant Website

A modern, elegant restaurant website built with React, TypeScript, and Tailwind CSS.

![Tech Stack](https://img.shields.io/badge/React-18-blue) ![TypeScript](https://img.shields.io/badge/TypeScript-5.8-blue) ![Tailwind](https://img.shields.io/badge/Tailwind_CSS-3.4-blue) ![Framer Motion](https://img.shields.io/badge/Framer_Motion-11-purple)

---

## ✨ Features

- **Responsive Design** — Mobile-first layout that works on all devices
- **Scroll Animations** — Smooth reveal effects powered by Framer Motion
- **Interactive Navbar** — Transparent-to-solid background on scroll
- **Tabbed Menu** — Browse Starters, Mains & Desserts with animated transitions
- **Image Gallery** — Hover-zoom grid with lazy loading
- **Reservation Form** — Date picker, time slots, guest count & toast notifications
- **Dark Luxury Theme** — Charcoal & gold design system with custom CSS tokens

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| React 18 | UI framework |
| TypeScript 5.8 | Type safety |
| Tailwind CSS 3.4 | Styling |
| Framer Motion 11 | Animations |
| Vite 5.4 | Build tool |
| Radix UI | Accessible primitives |
| Lucide React | Icons |
| date-fns | Date formatting |
| Sonner | Toast notifications |
| React Router 6 | Routing |

---

## 📁 Project Structure

```
src/
├── assets/              # Images (hero, dishes, gallery)
├── components/
│   ├── Navbar.tsx        # Fixed nav with scroll animation
│   ├── HeroSection.tsx   # Full-screen hero with CTAs
│   ├── AboutSection.tsx  # Story & statistics
│   ├── MenuSection.tsx   # Tabbed menu display
│   ├── GallerySection.tsx# Image grid with hover effects
│   ├── ReservationSection.tsx # Booking form
│   ├── FooterSection.tsx # Contact & hours
│   └── ui/              # Reusable UI components (shadcn)
├── pages/
│   ├── Index.tsx         # Main page
│   └── NotFound.tsx      # 404 page
├── index.css             # Design tokens & theme
├── App.tsx               # Root with routing
└── main.tsx              # Entry point
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- npm or bun

### Installation

```bash
# Clone the repository
git clone <repo-url>
cd la-maison

# Install dependencies
npm install

# Start development server
npm run dev
```

The app will be available at `http://localhost:5173`

### Build for Production

```bash
npm run build
npm run preview
```

---

## 🎨 Design System

### Colors (HSL)
| Token | Value | Usage |
|-------|-------|-------|
| `--background` | `30 10% 8%` | Dark charcoal base |
| `--primary` | `40 70% 50%` | Gold accent |
| `--secondary` | `30 8% 18%` | Elevated surfaces |
| `--accent` | `0 50% 35%` | Deep red |

### Typography
- **Headings:** Playfair Display (serif)
- **Body:** Lato (sans-serif)

---

## 🧪 Testing

```bash
# Unit tests
npm run test

# E2E tests
npx playwright test
```

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
