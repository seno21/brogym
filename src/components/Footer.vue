<script setup lang="ts"></script>

<template>
  <footer class="footer">
    <div class="container">
      <div class="footer__inner">
        <div class="footer__brand">
          <div class="footer__logo">
            <span class="footer__logo-text">BRO <span class="footer__logo-accent">GYM</span></span>
          </div>
          <p class="footer__description">
            Pusat kebugaran modern di Cirebon dengan fasilitas lengkap dan pelatih profesional.
            Transformasikan tubuhmu bersama kami.
          </p>
          <div class="footer__social">
            <a
              href="https://www.instagram.com/brogym.id"
              target="_blank"
              rel="noopener noreferrer"
              class="footer__social-link"
              aria-label="Instagram"
            >
              <i class="fab fa-instagram"></i>
            </a>
            <a
              href="https://tiktok.com/@brogym"
              target="_blank"
              rel="noopener noreferrer"
              class="footer__social-link"
              aria-label="TikTok"
            >
              <i class="fab fa-tiktok"></i>
            </a>
            <a
              href="https://wa.me/6287772111391"
              target="_blank"
              rel="noopener noreferrer"
              class="footer__social-link"
              aria-label="WhatsApp"
            >
              <i class="fab fa-whatsapp"></i>
            </a>
          </div>
        </div>

        <div class="footer__links">
          <h4 class="footer__links-title">Menu</h4>
          <a href="#home" class="footer__link">Home</a>
          <a href="#about" class="footer__link">Tentang</a>
          <a href="#facilities" class="footer__link">Fasilitas</a>
          <a href="#membership" class="footer__link">Membership</a>
          <a href="#gallery" class="footer__link">Galeri</a>
          <a href="#contact" class="footer__link">Kontak</a>
        </div>

        <div class="footer__contact">
          <h4 class="footer__links-title">Kontak</h4>
          <div class="footer__contact-item">
            <i class="fas fa-map-marker-alt"></i>
            <span>Jl. Fatahillah, Weru, Cirebon</span>
          </div>
          <div class="footer__contact-item">
            <i class="fas fa-phone-alt"></i>
            <a href="tel:087772111391">0877-7211-1391</a>
          </div>
          <div class="footer__contact-item">
            <i class="fas fa-clock"></i>
            <span>Sen-Ming: 06:00 - 22:00</span>
          </div>
        </div>
      </div>

      <div class="footer__bottom">
        <p>&copy; {{ new Date().getFullYear() }} BRO GYM. All rights reserved.</p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background: var(--color-black);
  color: var(--color-white);
  padding: 60px 0 0;
}

.footer__inner {
  display: grid;
  grid-template-columns: 1.5fr 1fr 1fr;
  gap: 48px;
  padding-bottom: 40px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.footer__logo {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 16px;
}

.footer__logo-icon {
  font-size: 1.5rem;
}

.footer__logo-text {
  font-family: var(--font-heading);
  font-weight: 800;
  font-size: 1.4rem;
  letter-spacing: 1px;
}

.footer__logo-accent {
  color: var(--color-red);
}

.footer__description {
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.6);
  line-height: 1.7;
  margin-bottom: 20px;
  max-width: 360px;
}

.footer__social {
  display: flex;
  gap: 10px;
}

.footer__social-link {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 1px solid rgba(255, 255, 255, 0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  color: rgba(255, 255, 255, 0.7);
  font-size: 1rem;
  transition: var(--transition);
}

.footer__social-link:hover {
  border-color: var(--color-red);
  color: var(--color-red);
  background: rgba(217, 4, 41, 0.1);
}

.footer__links-title {
  font-size: 1rem;
  font-weight: 700;
  margin-bottom: 16px;
  color: var(--color-white);
}

.footer__link {
  display: block;
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.6);
  padding: 6px 0;
  transition: var(--transition);
}

.footer__link:hover {
  color: var(--color-red);
}

.footer__contact-item {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.6);
  margin-bottom: 12px;
}

.footer__contact-item i {
  color: var(--color-red);
  width: 16px;
  text-align: center;
  flex-shrink: 0;
}

.footer__contact-item a {
  color: rgba(255, 255, 255, 0.6);
  transition: var(--transition);
}

.footer__contact-item a:hover {
  color: var(--color-red);
}

.footer__bottom {
  text-align: center;
  padding: 24px 0;
  font-size: 0.85rem;
  color: rgba(255, 255, 255, 0.4);
}

@media (max-width: 768px) {
  .footer__inner {
    grid-template-columns: 1fr;
    gap: 32px;
  }
}
</style>
