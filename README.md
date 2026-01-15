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

## Deployment

This project includes a GitHub Actions workflow for automated deployment to Hostinger via FTP.

### Setting Up GitHub Actions Secrets

Before deploying, you need to configure the following secrets in your GitHub repository:

1. Go to your repository on GitHub
2. Navigate to **Settings** → **Secrets and variables** → **Actions**
3. Click **New repository secret** and add the following:

   - `FTP_SERVER`: Your Hostinger FTP server address (e.g., `ftp.yourdomain.com`)
   - `FTP_USERNAME`: Your FTP username
   - `FTP_PASSWORD`: Your FTP password

### Deployment Workflow

The workflow automatically:
- Triggers on push to `main` or `master` branch
- Can also be triggered manually via GitHub Actions UI
- Builds the Vue.js application
- Deploys the `dist` folder to Hostinger via FTP

### Manual Deployment

If you prefer to deploy manually:

1. Build the application:
```bash
npm run build
```

2. Upload the contents of the `dist` folder to your Hostinger hosting via FTP client

## Project Structure

```
cicdDemo/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── src/
│   ├── components/
│   │   ├── HeroSection.vue
│   │   ├── FeaturesSection.vue
│   │   ├── BenefitsSection.vue
│   │   ├── HowItWorksSection.vue
│   │   ├── TrainingSection.vue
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
- **GitHub Actions** - CI/CD automation for deployment

## Sections

1. **Hero Section** - Eye-catching introduction with key statistics
2. **Features Section** - Overview of CI/CD capabilities
3. **Benefits Section** - Why choose CI/CD with visual pipeline
4. **How It Works** - Step-by-step explanation of the CI/CD process
5. **Training Section** - Dropzone Developer Training program mentored by MicroSkills
6. **CTA Section** - Call-to-action for getting started
7. **Footer** - Links and company information

## Customization

You can easily customize:
- Colors in `src/style.css` (CSS variables)
- Content in each component file
- Styling in component `<style>` sections
- Fonts in `index.html`

## License

This project is open source and available for use.
