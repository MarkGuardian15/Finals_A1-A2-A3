# Finals Assignment - Personal Website (A1, A2, A3)

A progressive series of React + TypeScript personal website projects built with Vite.

## Projects

### Finals_A1 - Personal Website Infrastructure
- 3 pages: Home, About Me, Contact Me + 404
- Persistent Navbar with active NavLink styling
- Modular components: Navbar, Header, Footer, HeroSection, BioContent, ContactForm
- Form validation with react-hook-form

### Finals_A2 - Dynamic Multi-Theme Context
- Everything from Finals_A1
- 3 themes: 🌙 Midnight, 🌿 Emerald, ☀️ Solarized
- Global theme switching via React Context API
- Theme switcher in Navbar

### Finals_A3 - Advanced Form Orchestration
- Everything from Finals_A2
- Contact form shows a styled Modal on submit (no alert())
- Modal respects active theme via CSS variables

## Tech Stack
- React 18 + TypeScript
- Vite
- React Router DOM v6
- React Hook Form
- React Context API

## Run Any Project
```bash
cd Finals_A1   # or Finals_A2 / Finals_A3
npm install
npm run dev
```

## Branch Strategy
| Branch     | Description              |
|------------|--------------------------|
| main       | Root repository          |
| finals_a1  | Personal Website         |
| finals_a2  | Multi-Theme Context      |
| finals_a3  | Advanced Form + Modal    |
