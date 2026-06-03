<script setup lang="ts"></script>

<template>
  <section class="contact section">
    <div class="container">
      <div class="contact__inner">
        <div class="contact__info">
          <span class="contact__badge">Hubungi Kami</span>
          <h2 class="section-title contact__title">
            Ada Pertanyaan?
          </h2>
          <p class="contact__text">
            Jangan ragu untuk menghubungi kami. Tim BRO GYM siap membantu
            menjawab pertanyaanmu seputar membership, jadwal, atau konsultasi
            fitness.
          </p>

          <div class="contact__details">
            <div class="contact__detail">
              <div class="contact__detail-icon">
                <i class="fas fa-phone-alt"></i>
              </div>
              <div>
                <span class="contact__detail-label">Telepon</span>
                <a href="tel:087772111391" class="contact__detail-value">0877-7211-1391</a>
              </div>
            </div>
            <div class="contact__detail">
              <div class="contact__detail-icon">
                <i class="fas fa-map-marker-alt"></i>
              </div>
              <div>
                <span class="contact__detail-label">Lokasi</span>
                <span class="contact__detail-value">Jl. Fatahillah, Weru, Cirebon</span>
              </div>
            </div>
          </div>

          <a
            href="https://wa.me/6287772111391?text=Halo%20BRO%20GYM%2C%20saya%20ingin%20bertanya"
            target="_blank"
            rel="noopener noreferrer"
            class="btn btn-primary contact__wa-btn"
          >
            <i class="fab fa-whatsapp"></i>
            Chat via WhatsApp
          </a>
        </div>

        <div class="contact__image">
          <img
            src="https://images.unsplash.com/photo-1526506118085-60ce8714f8c5?w=600&q=80"
            alt="Hubungi BRO GYM"
            loading="lazy"
          />
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact {
  background: var(--color-white);
}

.contact__inner {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
}

.contact__badge {
  display: inline-block;
  font-family: var(--font-heading);
  font-weight: 700;
  font-size: 0.8rem;
  letter-spacing: 2px;
  color: var(--color-red);
  text-transform: uppercase;
  margin-bottom: 12px;
}

.contact__title {
  text-align: left;
  margin-bottom: 16px;
}

.contact__text {
  color: var(--color-text-gray);
  line-height: 1.7;
  margin-bottom: 32px;
}

.contact__details {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-bottom: 32px;
}

.contact__detail {
  display: flex;
  gap: 16px;
  align-items: center;
}

.contact__detail-icon {
  width: 48px;
  height: 48px;
  background: rgba(217, 4, 41, 0.1);
  border-radius: var(--radius-sm);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--color-red);
  font-size: 1.1rem;
  flex-shrink: 0;
}

.contact__detail-label {
  display: block;
  font-size: 0.8rem;
  color: var(--color-text-gray);
  margin-bottom: 2px;
}

.contact__detail-value {
  font-weight: 600;
  color: var(--color-text-dark);
  font-size: 0.95rem;
}

.contact__wa-btn {
  font-size: 1rem;
  padding: 14px 32px;
}

.contact__image img {
  width: 100%;
  border-radius: var(--radius-lg);
  object-fit: cover;
}

@media (max-width: 768px) {
  .contact__inner {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .contact__image {
    order: -1;
  }

  .contact__title {
    font-size: 1.6rem;
  }
}
</style>
