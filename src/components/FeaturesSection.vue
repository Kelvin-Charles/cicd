<template>
  <section class="features section">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">Powerful CI/CD Features</h2>
        <p class="section-subtitle">
          Everything you need to automate your development workflow
        </p>
      </div>
      <div class="features-grid">
        <div 
          v-for="feature in features" 
          :key="feature.id"
          class="feature-card"
        >
          <div class="feature-icon">
            <span v-html="feature.icon"></span>
          </div>
          <h3 class="feature-title">{{ feature.title }}</h3>
          <p class="feature-description">{{ feature.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const features = [
  {
    id: 1,
    icon: '🚀',
    title: 'Automated Builds',
    description: 'Automatically build your application on every commit. Catch issues early and ensure your code is always ready to deploy.'
  },
  {
    id: 2,
    icon: '✅',
    title: 'Automated Testing',
    description: 'Run your test suite automatically with every change. Ensure code quality and prevent regressions before they reach production.'
  },
  {
    id: 3,
    icon: '📦',
    title: 'Automated Deployment',
    description: 'Deploy to staging and production environments automatically. Reduce manual errors and deploy with confidence.'
  },
  {
    id: 4,
    icon: '🔄',
    title: 'Continuous Integration',
    description: 'Integrate code changes frequently. Merge with confidence knowing your code has been tested and validated.'
  },
  {
    id: 5,
    icon: '📊',
    title: 'Real-time Monitoring',
    description: 'Track build status, test results, and deployment progress in real-time. Get instant notifications on failures.'
  },
  {
    id: 6,
    icon: '🔒',
    title: 'Secure Pipelines',
    description: 'Built-in security scanning and secret management. Keep your deployments safe and compliant.'
  }
]
</script>

<style scoped>
.features {
  background: var(--bg-white);
}

.section-header {
  text-align: center;
  margin-bottom: 4rem;
}

.section-title {
  font-size: 3rem;
  font-weight: 800;
  margin-bottom: 1rem;
  color: var(--text-primary);
  letter-spacing: -0.02em;
}

.section-subtitle {
  font-size: 1.25rem;
  color: var(--text-secondary);
  max-width: 600px;
  margin: 0 auto;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 2rem;
}

.feature-card {
  padding: 2.5rem;
  border-radius: 16px;
  background: var(--bg-white);
  border: 2px solid var(--border-color);
  transition: all 0.3s ease;
  cursor: pointer;
}

.feature-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 20px 40px rgba(99, 102, 241, 0.1);
  border-color: var(--primary-color);
}

.feature-icon {
  font-size: 3rem;
  margin-bottom: 1.5rem;
  display: inline-block;
  transition: transform 0.3s ease;
}

.feature-card:hover .feature-icon {
  transform: scale(1.1) rotate(5deg);
}

.feature-title {
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 1rem;
  color: var(--text-primary);
}

.feature-description {
  font-size: 1rem;
  color: var(--text-secondary);
  line-height: 1.7;
}

@media (max-width: 768px) {
  .section-title {
    font-size: 2rem;
  }
  
  .section-subtitle {
    font-size: 1.1rem;
  }
  
  .features-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
  
  .feature-card {
    padding: 2rem;
  }
}
</style>
