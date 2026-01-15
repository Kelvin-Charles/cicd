<template>
  <section class="training section">
    <div class="container">
      <div class="training-content">
        <div class="training-header">
          <div class="training-badge">🎓 Training Program</div>
          <h2 class="section-title">Dropzone Developer Training</h2>
          <p class="section-subtitle">
            Master CI/CD and modern development practices with our comprehensive 
            training program, expertly mentored by MicroSkills
          </p>
        </div>
        
        <div class="training-details">
          <div class="training-info">
            <div class="mentor-info">
              <div class="mentor-badge">
                <span class="mentor-icon">👨‍🏫</span>
                <div class="mentor-text">
                  <div class="mentor-label">Mentored by</div>
                  <div class="mentor-name">MicroSkills</div>
                </div>
              </div>
            </div>
            
            <div class="training-features">
              <h3 class="training-features-title">What You'll Learn</h3>
              <div class="training-features-grid">
                <div 
                  v-for="feature in trainingFeatures" 
                  :key="feature.id"
                  class="training-feature-item"
                >
                  <div class="training-feature-icon">{{ feature.icon }}</div>
                  <div class="training-feature-content">
                    <h4 class="training-feature-title">{{ feature.title }}</h4>
                    <p class="training-feature-description">{{ feature.description }}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
          
          <div class="training-benefits">
            <h3 class="training-benefits-title">Program Benefits</h3>
            <ul class="training-benefits-list">
              <li 
                v-for="benefit in programBenefits" 
                :key="benefit.id"
                class="training-benefit-item"
              >
                <span class="benefit-check">✓</span>
                <span>{{ benefit.text }}</span>
              </li>
            </ul>
            
            <div class="training-cta">
              <button class="btn btn-training" @click="handleEnroll">
                Enroll in Training
              </button>
              <p class="training-cta-note">
                Limited seats available. Start your journey to becoming a CI/CD expert today.
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const trainingFeatures = [
  {
    id: 1,
    icon: '🔧',
    title: 'CI/CD Fundamentals',
    description: 'Learn the core concepts of Continuous Integration and Continuous Deployment'
  },
  {
    id: 2,
    icon: '⚙️',
    title: 'Pipeline Configuration',
    description: 'Master GitHub Actions, Jenkins, and other CI/CD tools'
  },
  {
    id: 3,
    icon: '🚀',
    title: 'Deployment Strategies',
    description: 'Understand blue-green, canary, and rolling deployment techniques'
  },
  {
    id: 4,
    icon: '📊',
    title: 'Monitoring & Analytics',
    description: 'Learn to monitor deployments and analyze pipeline performance'
  }
]

const programBenefits = [
  { id: 1, text: 'Expert mentorship from MicroSkills professionals' },
  { id: 2, text: 'Hands-on projects and real-world scenarios' },
  { id: 3, text: 'Industry-recognized certification upon completion' },
  { id: 4, text: 'Career guidance and job placement support' },
  { id: 5, text: 'Access to exclusive learning resources and community' },
  { id: 6, text: 'Flexible learning schedule to fit your needs' }
]

const handleEnroll = () => {
  alert('Enrollment clicked! This would typically redirect to the training registration page.')
}
</script>

<style scoped>
.training {
  background: linear-gradient(135deg, #f9fafb 0%, #ffffff 100%);
  position: relative;
}

.training-content {
  max-width: 1200px;
  margin: 0 auto;
}

.training-header {
  text-align: center;
  margin-bottom: 4rem;
}

.training-badge {
  display: inline-block;
  padding: 0.5rem 1.5rem;
  background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
  color: white;
  border-radius: 50px;
  font-weight: 600;
  font-size: 0.9rem;
  margin-bottom: 1.5rem;
  letter-spacing: 0.5px;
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
  max-width: 700px;
  margin: 0 auto;
  line-height: 1.6;
}

.training-details {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 4rem;
  align-items: start;
}

.mentor-info {
  margin-bottom: 3rem;
}

.mentor-badge {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  padding: 2rem;
  background: white;
  border-radius: 16px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  border: 2px solid var(--border-color);
}

.mentor-icon {
  font-size: 3rem;
  width: 5rem;
  height: 5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
}

.mentor-text {
  flex: 1;
}

.mentor-label {
  font-size: 0.875rem;
  color: var(--text-secondary);
  font-weight: 500;
  margin-bottom: 0.25rem;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.mentor-name {
  font-size: 1.75rem;
  font-weight: 700;
  color: var(--text-primary);
  background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.training-features {
  margin-top: 2rem;
}

.training-features-title {
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 1.5rem;
  color: var(--text-primary);
}

.training-features-grid {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.training-feature-item {
  display: flex;
  gap: 1.25rem;
  align-items: flex-start;
  padding: 1.5rem;
  background: white;
  border-radius: 12px;
  border: 2px solid var(--border-color);
  transition: all 0.3s ease;
}

.training-feature-item:hover {
  transform: translateX(5px);
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.1);
  border-color: var(--primary-color);
}

.training-feature-icon {
  font-size: 2rem;
  flex-shrink: 0;
}

.training-feature-content {
  flex: 1;
}

.training-feature-title {
  font-size: 1.1rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
  color: var(--text-primary);
}

.training-feature-description {
  font-size: 0.95rem;
  color: var(--text-secondary);
  line-height: 1.6;
}

.training-benefits {
  background: white;
  padding: 2.5rem;
  border-radius: 20px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.08);
  border: 2px solid var(--border-color);
  position: sticky;
  top: 2rem;
}

.training-benefits-title {
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 1.5rem;
  color: var(--text-primary);
}

.training-benefits-list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  margin-bottom: 2rem;
}

.training-benefit-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  font-size: 1rem;
  color: var(--text-primary);
  line-height: 1.6;
}

.benefit-check {
  flex-shrink: 0;
  width: 1.5rem;
  height: 1.5rem;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 0.875rem;
}

.training-cta {
  padding-top: 2rem;
  border-top: 2px solid var(--border-color);
}

.btn-training {
  width: 100%;
  padding: 1.25rem 2rem;
  font-size: 1.1rem;
  font-weight: 600;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: inherit;
  background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
  color: white;
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
  margin-bottom: 1rem;
}

.btn-training:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(99, 102, 241, 0.4);
}

.training-cta-note {
  font-size: 0.875rem;
  color: var(--text-secondary);
  text-align: center;
  line-height: 1.5;
}

@media (max-width: 968px) {
  .training-details {
    grid-template-columns: 1fr;
    gap: 3rem;
  }
  
  .training-benefits {
    position: static;
  }
}

@media (max-width: 768px) {
  .section-title {
    font-size: 2rem;
  }
  
  .section-subtitle {
    font-size: 1.1rem;
  }
  
  .mentor-badge {
    flex-direction: column;
    text-align: center;
    padding: 1.5rem;
  }
  
  .training-feature-item {
    padding: 1.25rem;
  }
  
  .training-benefits {
    padding: 2rem;
  }
}
</style>
