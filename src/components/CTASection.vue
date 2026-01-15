<template>
  <section class="cta section">
    <div class="container">
      <div class="cta-content">
        <h2 class="cta-title">Ready to Transform Your Development Workflow?</h2>
        <p class="cta-subtitle">
          Start automating your CI/CD pipeline today and experience the difference
        </p>
        <div class="cta-buttons">
          <button class="btn btn-primary-large" @click="handleGetStarted">
            Get Started Free
          </button>
          <button class="btn btn-secondary-large" @click="handleContact">
            Contact Sales
          </button>
        </div>
        <div class="cta-features">
          <div class="cta-feature">✓ No credit card required</div>
          <div class="cta-feature">✓ Free 14-day trial</div>
          <div class="cta-feature">✓ Cancel anytime</div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const handleGetStarted = () => {
  alert('Get Started clicked! This would typically redirect to a signup page.')
}

const handleContact = () => {
  alert('Contact Sales clicked! This would typically open a contact form.')
}
</script>

<style scoped>
.cta {
  background: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 100%);
  color: white;
  position: relative;
  overflow: hidden;
}

.cta::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23ffffff' fill-opacity='0.05'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
  opacity: 0.3;
  z-index: 0;
}

.cta-content {
  position: relative;
  z-index: 1;
  text-align: center;
  max-width: 800px;
  margin: 0 auto;
}

.cta-title {
  font-size: 3.5rem;
  font-weight: 800;
  margin-bottom: 1.5rem;
  letter-spacing: -0.02em;
  line-height: 1.2;
}

.cta-subtitle {
  font-size: 1.5rem;
  margin-bottom: 3rem;
  opacity: 0.95;
  line-height: 1.6;
}

.cta-buttons {
  display: flex;
  gap: 1.5rem;
  justify-content: center;
  margin-bottom: 3rem;
  flex-wrap: wrap;
}

.btn {
  padding: 1.25rem 3rem;
  font-size: 1.2rem;
  font-weight: 600;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: inherit;
}

.btn-primary-large {
  background: white;
  color: var(--primary-color);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
}

.btn-primary-large:hover {
  transform: translateY(-3px);
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.3);
}

.btn-secondary-large {
  background: rgba(255, 255, 255, 0.1);
  color: white;
  border: 2px solid rgba(255, 255, 255, 0.3);
  backdrop-filter: blur(10px);
}

.btn-secondary-large:hover {
  background: rgba(255, 255, 255, 0.2);
  border-color: rgba(255, 255, 255, 0.5);
}

.cta-features {
  display: flex;
  justify-content: center;
  gap: 2rem;
  flex-wrap: wrap;
  font-size: 1rem;
  opacity: 0.9;
}

.cta-feature {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

@media (max-width: 768px) {
  .cta-title {
    font-size: 2.5rem;
  }
  
  .cta-subtitle {
    font-size: 1.2rem;
  }
  
  .btn {
    padding: 1rem 2rem;
    font-size: 1.1rem;
  }
  
  .cta-features {
    flex-direction: column;
    gap: 1rem;
  }
}
</style>
