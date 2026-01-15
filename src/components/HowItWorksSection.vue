<template>
  <section class="how-it-works section">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">How It Works</h2>
        <p class="section-subtitle">
          A simple, automated workflow that fits your development process
        </p>
      </div>
      <div class="steps-container">
        <div 
          v-for="(step, index) in steps" 
          :key="step.id"
          class="step-card"
          :class="{ 'step-reverse': index % 2 === 1 }"
        >
          <div class="step-number">{{ step.number }}</div>
          <div class="step-content">
            <h3 class="step-title">{{ step.title }}</h3>
            <p class="step-description">{{ step.description }}</p>
          </div>
          <div class="step-visual">
            <div class="step-icon-large">{{ step.icon }}</div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const steps = [
  {
    id: 1,
    number: '01',
    title: 'Commit Your Code',
    description: 'Developers push code to the repository. The CI/CD system automatically detects changes and triggers the pipeline.',
    icon: '💻'
  },
  {
    id: 2,
    number: '02',
    title: 'Automated Build',
    description: 'The system automatically builds your application, compiling code, installing dependencies, and preparing artifacts.',
    icon: '🔨'
  },
  {
    id: 3,
    number: '03',
    title: 'Run Tests',
    description: 'Automated test suites run to validate code quality, functionality, and performance. Failures stop the pipeline.',
    icon: '🧪'
  },
  {
    id: 4,
    number: '04',
    title: 'Deploy Automatically',
    description: 'Upon successful tests, the system automatically deploys to staging or production environments based on your configuration.',
    icon: '🚀'
  }
]
</script>

<style scoped>
.how-it-works {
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

.steps-container {
  display: flex;
  flex-direction: column;
  gap: 3rem;
}

.step-card {
  display: grid;
  grid-template-columns: auto 1fr auto;
  gap: 3rem;
  align-items: center;
  padding: 2.5rem;
  background: var(--bg-light);
  border-radius: 20px;
  transition: all 0.3s ease;
}

.step-card:hover {
  transform: translateX(10px);
  box-shadow: 0 10px 30px rgba(99, 102, 241, 0.1);
}

.step-reverse {
  direction: rtl;
}

.step-reverse .step-content {
  direction: ltr;
}

.step-number {
  font-size: 4rem;
  font-weight: 800;
  color: var(--primary-color);
  opacity: 0.2;
  line-height: 1;
}

.step-content {
  flex: 1;
}

.step-title {
  font-size: 1.75rem;
  font-weight: 700;
  margin-bottom: 1rem;
  color: var(--text-primary);
}

.step-description {
  font-size: 1.1rem;
  color: var(--text-secondary);
  line-height: 1.7;
}

.step-visual {
  display: flex;
  align-items: center;
  justify-content: center;
}

.step-icon-large {
  font-size: 4rem;
  width: 6rem;
  height: 6rem;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
  border-radius: 16px;
  box-shadow: 0 8px 20px rgba(99, 102, 241, 0.3);
}

@media (max-width: 968px) {
  .step-card {
    grid-template-columns: 1fr;
    gap: 2rem;
    text-align: center;
  }
  
  .step-reverse {
    direction: ltr;
  }
  
  .step-number {
    font-size: 3rem;
  }
  
  .step-icon-large {
    font-size: 3rem;
    width: 5rem;
    height: 5rem;
  }
}

@media (max-width: 768px) {
  .section-title {
    font-size: 2rem;
  }
  
  .section-subtitle {
    font-size: 1.1rem;
  }
  
  .step-card {
    padding: 2rem;
  }
  
  .step-title {
    font-size: 1.5rem;
  }
  
  .step-description {
    font-size: 1rem;
  }
}
</style>
