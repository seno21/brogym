<script setup lang="ts">
import { ref, watch } from 'vue'

const isMenuOpen = ref(false)
const isScrolled = ref(false)

const navItems = [
  { label: 'Home', href: '#home' },
  { label: 'Tentang', href: '#about' },
  { label: 'Fasilitas', href: '#facilities' },
  { label: 'Membership', href: '#membership' },
  { label: 'Galeri', href: '#gallery' },
  { label: 'Testimoni', href: '#testimonials' },
  { label: 'Kontak', href: '#contact' },
]

function toggleMenu() {
  isMenuOpen.value = !isMenuOpen.value
}

function closeMenu() {
  isMenuOpen.value = false
}

function handleScroll() {
  isScrolled.value = window.scrollY > 20
}

if (typeof window !== 'undefined') {
  window.addEventListener('scroll', handleScroll)
}

watch(isMenuOpen, (open) => {
  if (open) {
    document.body.style.overflow = 'hidden'
  } else {
    document.body.style.overflow = ''
  }
})
</script>

<template>
  <header :class="['navbar', { 'navbar--scrolled': isScrolled }]">
    <div class="navbar__inner container">
      <a href="#home" class="navbar__logo" @click="closeMenu">
        <span class="navbar__logo-text">BRO <span class="navbar__logo-accent">GYM</span></span>
      </a>

      <nav :class="['navbar__nav', { 'navbar__nav--open': isMenuOpen }]">
        <a
          v-for="item in navItems"
          :key="item.label"
          :href="item.href"
          class="navbar__link"
          @click="closeMenu"
        >
          {{ item.label }}
        </a>
      </nav>

      <div class="navbar__actions">
        <a
          href="https://wa.me/6287772111391?text=Halo%20BRO%20GYM%2C%20saya%20ingin%20daftar%20membership"
          target="_blank"
          rel="noopener noreferrer"
          class="btn btn-primary navbar__cta"
        >
          Daftar Sekarang
        </a>

        <button
          :class="['navbar__hamburger', { 'navbar__hamburger--active': isMenuOpen }]"
          @click="toggleMenu"
          aria-label="Toggle menu"
        >
          <span></span>
          <span></span>
          <span></span>
        </button>
      </div>
    </div>

    <div v-if="isMenuOpen" class="navbar__overlay" @click="closeMenu"></div>
  </header>
</template>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  background: var(--color-black);
  padding: 16px 0;
  transition: var(--transition);
}

.navbar--scrolled {
  padding: 10px 0;
  box-shadow: 0 2px 20px rgba(0, 0, 0, 0.3);
}

.navbar__inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.navbar__logo {
  display: flex;
  align-items: center;
  gap: 8px;
}

.navbar__logo-icon {
  font-size: 1.5rem;
}

.navbar__logo-text {
  font-family: var(--font-heading);
  font-weight: 800;
  font-size: 1.4rem;
  color: var(--color-white);
  letter-spacing: 1px;
}

.navbar__logo-accent {
  color: var(--color-red);
}

.navbar__nav {
  display: flex;
  align-items: center;
  gap: 6px;
}

.navbar__link {
  color: rgba(255, 255, 255, 0.8);
  font-size: 0.88rem;
  font-weight: 500;
  padding: 8px 14px;
  border-radius: var(--radius-sm);
  transition: var(--transition);
}

.navbar__link:hover {
  color: var(--color-white);
  background: rgba(255, 255, 255, 0.08);
}

.navbar__actions {
  display: flex;
  align-items: center;
  gap: 12px;
}

.navbar__cta {
  padding: 10px 22px;
  font-size: 0.88rem;
}

.navbar__hamburger {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
}

.navbar__hamburger span {
  display: block;
  width: 24px;
  height: 2px;
  background: var(--color-white);
  border-radius: 2px;
  transition: var(--transition);
}

.navbar__hamburger--active span:nth-child(1) {
  transform: rotate(45deg) translate(5px, 5px);
}

.navbar__hamburger--active span:nth-child(2) {
  opacity: 0;
}

.navbar__hamburger--active span:nth-child(3) {
  transform: rotate(-45deg) translate(5px, -5px);
}

.navbar__overlay {
  display: none;
}

@media (max-width: 768px) {
  .navbar__nav {
    position: fixed;
    top: 0;
    right: -100%;
    width: 280px;
    height: 100vh;
    flex-direction: column;
    align-items: flex-start;
    background: var(--color-black);
    padding: 80px 24px 24px;
    gap: 4px;
    transition: right 0.35s ease;
    z-index: 998;
  }

  .navbar__nav--open {
    right: 0;
  }

  .navbar__link {
    font-size: 1rem;
    padding: 12px 16px;
    width: 100%;
  }

  .navbar__hamburger {
    display: flex;
  }

  .navbar__overlay {
    display: block;
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.5);
    z-index: 997;
  }

  .navbar__cta {
    display: none;
  }
}
</style>
