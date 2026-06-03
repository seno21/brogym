<script setup lang="ts"></script>

<template>
  <section class="cta">
    <div class="container">
      <div class="cta__inner">
        <h2 class="cta__title">Siap Memulai Perjalanan Fitness Anda?</h2>
        <p class="cta__text">
          Jangan tunda lagi. Bergabunglah dengan BRO GYM sekarang dan
          rasakan perubahan positif pada tubuh dan kesehatanmu.
        </p>
        <a
          href="https://wa.me/6287772111391?text=Halo%20BRO%20GYM%2C%20saya%20ingin%20daftar%20sekarang"
          target="_blank"
          rel="noopener noreferrer"
          class="btn btn-primary cta__btn"
        >
          <i class="fab fa-whatsapp"></i>
          Daftar Sekarang
        </a>
      </div>
    </div>
  </section>
</template>

<style scoped>
.cta {
  background: var(--color-black);
  padding: 80px 0;
}

.cta__inner {
  text-align: center;
  max-width: 600px;
  margin: 0 auto;
}

.cta__title {
  font-size: 2rem;
  font-weight: 800;
  color: var(--color-white);
  margin-bottom: 16px;
}

.cta__text {
  font-size: 1.05rem;
  color: rgba(255, 255, 255, 0.7);
  line-height: 1.7;
  margin-bottom: 32px;
}

.cta__btn {
  font-size: 1.05rem;
  padding: 16px 36px;
}

@media (max-width: 768px) {
  .cta {
    padding: 60px 0;
  }

  .cta__title {
    font-size: 1.6rem;
  }

  .cta__text {
    font-size: 0.95rem;
  }
}
</style>
