<script setup lang="ts">
import Navbar from './components/Navbar.vue'
import HeroSection from './components/HeroSection.vue'
import AboutSection from './components/AboutSection.vue'
import WhyChooseUs from './components/WhyChooseUs.vue'
import FacilitiesSection from './components/FacilitiesSection.vue'
import MembershipSection from './components/MembershipSection.vue'
import GallerySection from './components/GallerySection.vue'
import TestimonialSection from './components/TestimonialSection.vue'
import CTASection from './components/CTASection.vue'
import LocationSection from './components/LocationSection.vue'
import ContactSection from './components/ContactSection.vue'
import Footer from './components/Footer.vue'
</script>

<template>
  <Navbar />
  <main>
    <HeroSection />
    <AboutSection />
    <WhyChooseUs />
    <FacilitiesSection />
    <MembershipSection />
    <GallerySection />
    <TestimonialSection />
    <CTASection />
    <LocationSection />
    <ContactSection />
  </main>
  <Footer />
</template>
