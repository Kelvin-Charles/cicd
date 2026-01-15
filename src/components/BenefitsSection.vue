<template>
  <section class="benefits section">
    <div class="container">
      <div class="benefits-content">
        <div class="benefits-text">
          <h2 class="section-title">Why Choose CI/CD?</h2>
          <p class="section-subtitle">
            Transform your development process and deliver better software faster
          </p>
          <div class="benefits-list">
            <div 
              v-for="benefit in benefits" 
              :key="benefit.id"
              class="benefit-item"
            >
              <div class="benefit-icon">✓</div>
              <div class="benefit-content">
                <h3 class="benefit-title">{{ benefit.title }}</h3>
                <p class="benefit-description">{{ benefit.description }}</p>
              </div>
            </div>
          </div>
        </div>
        <div class="benefits-visual">
          <div class="pipeline-visualization">
            <div class="pipeline-step">
              <div class="step-icon">📝</div>
              <div class="step-label">Code</div>
              <div class="step-arrow">→</div>
            </div>
            <div class="pipeline-step">
              <div class="step-icon">🔨</div>
              <div class="step-label">Build</div>
              <div class="step-arrow">→</div>
            </div>
            <div class="pipeline-step">
              <div class="step-icon">🧪</div>
              <div class="step-label">Test</div>
              <div class="step-arrow">→</div>
            </div>
            <div class="pipeline-step">
              <div class="step-icon">🚀</div>
              <div class="step-label">Deploy</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const benefits = [
  {
    id: 1,
    title: 'Faster Time to Market',
    description: 'Deploy new features and fixes in minutes instead of days. Accelerate your release cycle and stay ahead of the competition.'
  },
  {
    id: 2,
    title: 'Higher Code Quality',
    description: 'Automated testing catches bugs before they reach production. Maintain high standards with every deployment.'
  },
  {
    id: 3,
    title: 'Reduced Risk',
    description: 'Small, frequent deployments are easier to roll back. Minimize the impact of issues and recover quickly.'
  },
  {
    id: 4,
    title: 'Better Collaboration',
    description: 'Automated processes reduce friction between teams. Developers can focus on building, not deploying.'
  },
  {
    id: 5,
    title: 'Cost Efficiency',
    description: 'Reduce manual work and eliminate deployment errors. Save time and resources while improving reliability.'
  }
]
</script>

<style scoped>
.benefits {
  background: linear-gradient(135deg, #f9fafb 0%, #ffffff 100%);
}

.benefits-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
}

.benefits-text {
  max-width: 100%;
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
  margin-bottom: 3rem;
}

.benefits-list {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.benefit-item {
  display: flex;
  gap: 1.5rem;
  align-items: flex-start;
}

.benefit-icon {
  flex-shrink: 0;
  width: 2.5rem;
  height: 2.5rem;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 1.2rem;
}

.benefit-content {
  flex: 1;
}

.benefit-title {
  font-size: 1.25rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
  color: var(--text-primary);
}

.benefit-description {
  font-size: 1rem;
  color: var(--text-secondary);
  line-height: 1.7;
}

.benefits-visual {
  display: flex;
  align-items: center;
  justify-content: center;
}

.pipeline-visualization {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 2rem;
  background: white;
  border-radius: 20px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
}

.pipeline-step {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.75rem;
}

.step-icon {
  font-size: 2.5rem;
  width: 4rem;
  height: 4rem;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
}

.step-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: var(--text-primary);
}

.step-arrow {
  font-size: 1.5rem;
  color: var(--primary-color);
  font-weight: 700;
}

@media (max-width: 968px) {
  .benefits-content {
    grid-template-columns: 1fr;
    gap: 3rem;
  }
  
  .pipeline-visualization {
    flex-direction: column;
    width: 100%;
  }
  
  .step-arrow {
    transform: rotate(90deg);
  }
}

@media (max-width: 768px) {
  .section-title {
    font-size: 2rem;
  }
  
  .section-subtitle {
    font-size: 1.1rem;
  }
  
  .benefits-list {
    gap: 1.5rem;
  }
}
</style>
