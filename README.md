# CI/CD Landing Page

A modern, single-page application landing page about CI/CD (Continuous Integration & Continuous Deployment) built with Vue.js.

## Features

- 🎨 Modern, responsive design
- 🚀 Built with Vue 3 and Vite
- 📱 Mobile-friendly layout
- ✨ Smooth animations and transitions
- 🎯 Focused on CI/CD concepts and benefits

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:5173`

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
cicdDemo/
├── src/
│   ├── components/
│   │   ├── HeroSection.vue
│   │   ├── FeaturesSection.vue
│   │   ├── BenefitsSection.vue
│   │   ├── HowItWorksSection.vue
│   │   ├── CTASection.vue
│   │   └── FooterSection.vue
│   ├── App.vue
│   ├── main.js
│   └── style.css
├── index.html
├── vite.config.js
└── package.json
```

## Technologies Used

- **Vue.js 3** - Progressive JavaScript framework
- **Vite** - Next-generation frontend build tool
- **CSS3** - Modern styling with gradients and animations

## Sections

1. **Hero Section** - Eye-catching introduction with key statistics
2. **Features Section** - Overview of CI/CD capabilities
3. **Benefits Section** - Why choose CI/CD with visual pipeline
4. **How It Works** - Step-by-step explanation of the CI/CD process
5. **CTA Section** - Call-to-action for getting started
6. **Footer** - Links and company information

## Customization

You can easily customize:
- Colors in `src/style.css` (CSS variables)
- Content in each component file
- Styling in component `<style>` sections
- Fonts in `index.html`

## License

This project is open source and available for use.
