<template>
  <div class="app">
    <HeroSection />
    <FeaturesSection />
    <BenefitsSection />
    <HowItWorksSection />
    <TrainingSection />
    <CTASection />
    <FooterSection />
  </div>
</template>

<script setup>
import HeroSection from './components/HeroSection.vue'
import FeaturesSection from './components/FeaturesSection.vue'
import BenefitsSection from './components/BenefitsSection.vue'
import HowItWorksSection from './components/HowItWorksSection.vue'
import TrainingSection from './components/TrainingSection.vue'
import CTASection from './components/CTASection.vue'
import FooterSection from './components/FooterSection.vue'
</script>

<style scoped>
.app {
  min-height: 100vh;
  width: 100%;
}
</style>
