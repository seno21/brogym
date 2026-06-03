<script setup lang="ts"></script>

<template>
  <section id="about" class="about section">
    <div class="container">
      <div class="about__inner">
        <div class="about__image">
          <img
            src="https://images.unsplash.com/photo-1571902943202-507ec2618e8f?w=600&q=80"
            alt="Tentang BRO GYM"
            loading="lazy"
          />
          <div class="about__experience">
            <span class="about__experience-number">3+</span>
            <span class="about__experience-label">Tahun Pengalaman</span>
          </div>
        </div>
        <div class="about__content">
          <span class="about__badge">Tentang Kami</span>
          <h2 class="section-title about__title">Lebih dari Sekadar Tempat Gym</h2>
          <p class="about__text">
            BRO GYM adalah pusat kebugaran modern yang berlokasi di
            <strong>Cirebon</strong>. Kami berkomitmen untuk menyediakan lingkungan fitness terbaik
            bagi setiap anggota, baik pemula maupun atlet profesional.
          </p>
          <div class="about__details">
            <div class="about__detail">
              <div class="about__detail-icon">
                <i class="fas fa-eye"></i>
              </div>
              <div>
                <h4>Visi</h4>
                <p>
                  Menjadi pusat kebugaran terdepan yang menginspirasi gaya hidup sehat di Cirebon.
                </p>
              </div>
            </div>
            <div class="about__detail">
              <div class="about__detail-icon">
                <i class="fas fa-bullseye"></i>
              </div>
              <div>
                <h4>Misi</h4>
                <p>
                  Menyediakan fasilitas berkualitas dengan pelatih profesional untuk membantu setiap
                  member mencapai target kebugarannya.
                </p>
              </div>
            </div>
          </div>
          <a
            href="https://wa.me/6287772111391?text=Halo%20BRO%20GYM%2C%20saya%20ingin%20tahu%20lebih%20lanjut"
            target="_blank"
            rel="noopener noreferrer"
            class="btn btn-primary"
          >
            <i class="fab fa-whatsapp"></i>
            Konsultasi Gratis
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about {
  background: var(--color-light-gray);
}

.about__inner {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
}

.about__image {
  position: relative;
}

.about__image img {
  width: 100%;
  border-radius: var(--radius-lg);
  object-fit: cover;
}

.about__experience {
  position: absolute;
  bottom: -20px;
  right: -20px;
  background: var(--color-red);
  color: var(--color-white);
  padding: 20px 28px;
  border-radius: var(--radius-md);
  text-align: center;
  box-shadow: 0 4px 20px rgba(217, 4, 41, 0.35);
}

.about__experience-number {
  display: block;
  font-family: var(--font-heading);
  font-weight: 800;
  font-size: 2rem;
  line-height: 1;
}

.about__experience-label {
  font-size: 0.85rem;
  opacity: 0.9;
  margin-top: 4px;
}

.about__badge {
  display: inline-block;
  font-family: var(--font-heading);
  font-weight: 700;
  font-size: 0.8rem;
  letter-spacing: 2px;
  color: var(--color-red);
  text-transform: uppercase;
  margin-bottom: 12px;
}

.about__title {
  text-align: left;
  margin-bottom: 16px;
}

.about__text {
  color: var(--color-text-gray);
  line-height: 1.8;
  margin-bottom: 32px;
  font-size: 1rem;
}

.about__details {
  display: flex;
  flex-direction: column;
  gap: 20px;
  margin-bottom: 32px;
}

.about__detail {
  display: flex;
  gap: 16px;
  align-items: flex-start;
}

.about__detail-icon {
  width: 48px;
  height: 48px;
  background: rgba(217, 4, 41, 0.1);
  border-radius: var(--radius-sm);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--color-red);
  font-size: 1.2rem;
  flex-shrink: 0;
}

.about__detail h4 {
  font-size: 1rem;
  font-weight: 700;
  margin-bottom: 4px;
}

.about__detail p {
  font-size: 0.9rem;
  color: var(--color-text-gray);
  line-height: 1.6;
}

@media (max-width: 768px) {
  .about__inner {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .about__experience {
    bottom: -16px;
    right: -8px;
    padding: 16px 20px;
  }

  .about__experience-number {
    font-size: 1.6rem;
  }

  .about__title {
    font-size: 1.6rem;
  }
}
</style>
