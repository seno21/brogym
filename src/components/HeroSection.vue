<script setup lang="ts"></script>

<template>
  <section id="home" class="hero">
    <div class="hero__bg"></div>
    <div class="hero__inner container">
      <div class="hero__content">
        <span class="hero__badge">#siapmenyehatkancirebon</span>
        <h1 class="hero__title">
          Transformasikan Tubuhmu<br />
          <span class="hero__title-accent">Bersama BRO GYM</span>
        </h1>
        <p class="hero__subtitle">
          Tempat fitness modern dengan fasilitas lengkap dan suasana nyaman untuk membantu mencapai
          target kebugaranmu.
        </p>
        <div class="hero__actions">
          <a
            href="https://wa.me/6287772111391?text=Halo%20BRO%20GYM%2C%20saya%20ingin%20daftar%20membership"
            target="_blank"
            rel="noopener noreferrer"
            class="btn btn-primary hero__btn"
          >
            <i class="fas fa-dumbbell"></i>
            Daftar Sekarang
          </a>
          <a href="#membership" class="btn btn-secondary hero__btn"> Lihat Membership </a>
        </div>
      </div>
      <div class="hero__image">
        <img
          src="https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=700&q=80"
          alt="BRO GYM Interior"
          loading="lazy"
        />
        <div class="hero__image-badge">
          <i class="fas fa-star"></i>
          Gym Terbaik di Cirebon
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  padding: 120px 0 80px;
  background: var(--color-black);
  overflow: hidden;
}

.hero__bg {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(ellipse at 80% 50%, rgba(217, 4, 41, 0.08) 0%, transparent 60%),
    radial-gradient(ellipse at 20% 80%, rgba(217, 4, 41, 0.05) 0%, transparent 50%);
  pointer-events: none;
}

.hero__inner {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
  position: relative;
  z-index: 1;
}

.hero__content {
  color: var(--color-white);
}

.hero__badge {
  display: inline-block;
  font-family: var(--font-heading);
  font-weight: 700;
  font-size: 0.8rem;
  letter-spacing: 3px;
  color: var(--color-red);
  border: 1px solid var(--color-red);
  padding: 6px 16px;
  border-radius: 50px;
  margin-bottom: 24px;
  text-transform: uppercase;
}

.hero__title {
  font-size: 3rem;
  font-weight: 800;
  line-height: 1.15;
  margin-bottom: 20px;
}

.hero__title-accent {
  color: var(--color-red);
}

.hero__subtitle {
  font-size: 1.05rem;
  color: rgba(255, 255, 255, 0.7);
  line-height: 1.7;
  max-width: 520px;
  margin-bottom: 32px;
}

.hero__actions {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
  margin-bottom: 48px;
}

.hero__btn {
  padding: 14px 32px;
  font-size: 1rem;
}

.hero__stats {
  display: flex;
  gap: 40px;
}

.hero__stat {
  display: flex;
  flex-direction: column;
}

.hero__stat-number {
  font-family: var(--font-heading);
  font-weight: 800;
  font-size: 1.8rem;
  color: var(--color-white);
}

.hero__stat-label {
  font-size: 0.85rem;
  color: rgba(255, 255, 255, 0.5);
  margin-top: 2px;
}

.hero__image {
  position: relative;
}

.hero__image img {
  width: 100%;
  border-radius: var(--radius-lg);
  object-fit: cover;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.4);
}

.hero__image-badge {
  position: absolute;
  bottom: -16px;
  left: -16px;
  background: var(--color-red);
  color: var(--color-white);
  padding: 12px 20px;
  border-radius: var(--radius-md);
  font-weight: 600;
  font-size: 0.85rem;
  display: flex;
  align-items: center;
  gap: 8px;
  box-shadow: 0 4px 16px rgba(217, 4, 41, 0.4);
}

@media (max-width: 1024px) {
  .hero__title {
    font-size: 2.4rem;
  }
}

@media (max-width: 768px) {
  .hero {
    padding: 100px 0 60px;
    min-height: auto;
  }

  .hero__inner {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .hero__title {
    font-size: 2rem;
  }

  .hero__stats {
    gap: 24px;
  }

  .hero__stat-number {
    font-size: 1.4rem;
  }

  .hero__image-badge {
    bottom: -12px;
    left: -8px;
    font-size: 0.8rem;
    padding: 10px 16px;
  }
}
</style>
