<template>
  <section class="why section">
    <div class="container">
      <h2 class="section-title">Kenapa Memilih BRO GYM?</h2>
      <p class="section-subtitle">
        Kami memberikan pengalaman fitness terbaik dengan berbagai keunggulan
        yang membedakan kami dari yang lain.
      </p>
      <div class="why__grid">
        <div v-for="item in benefits" :key="item.title" class="why__card card">
          <div class="why__card-icon">
            <i :class="item.icon"></i>
          </div>
          <h3 class="why__card-title">{{ item.title }}</h3>
          <p class="why__card-text">{{ item.text }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script lang="ts">
export default {
  data() {
    return {
      benefits: [
        {
          icon: 'fas fa-dumbbell',
          title: 'Alat Lengkap',
          text: 'Dilengkapi berbagai alat fitness modern dari free weight hingga mesin kekuatan terkini.',
        },
        {
          icon: 'fas fa-user-tie',
          title: 'Pelatih Berpengalaman',
          text: 'Didampingi pelatih profesional dan tersertifikasi yang siap membimbing latihanmu.',
        },
        {
          icon: 'fas fa-leaf',
          title: 'Lingkungan Nyaman',
          text: 'Suasana gym yang bersih, nyaman, dan mendukung fokus latihanmu.',
        },
        {
          icon: 'fas fa-wallet',
          title: 'Harga Terjangkau',
          text: 'Biaya membership yang kompetitif dengan kualitas fasilitas terbaik.',
        },
        {
          icon: 'fas fa-expand-arrows-alt',
          title: 'Area Luas',
          text: 'Ruang latihan yang luas dan lega, tidak perlu antre alat favoritmu.',
        },
        {
          icon: 'fas fa-parking',
          title: 'Parkir Mudah',
          text: 'Area parkir luas dan aman untuk motor maupun mobil member.',
        },
      ],
    }
  },
}
</script>

<style scoped>
.why {
  background: var(--color-white);
}

.why__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.why__card {
  padding: 32px 24px;
  text-align: center;
}

.why__card:hover {
  transform: translateY(-4px);
}

.why__card-icon {
  width: 64px;
  height: 64px;
  margin: 0 auto 20px;
  background: rgba(217, 4, 41, 0.08);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  color: var(--color-red);
}

.why__card-title {
  font-size: 1.1rem;
  font-weight: 700;
  margin-bottom: 8px;
}

.why__card-text {
  font-size: 0.9rem;
  color: var(--color-text-gray);
  line-height: 1.6;
}

@media (max-width: 768px) {
  .why__grid {
    grid-template-columns: 1fr;
    gap: 16px;
  }
}

@media (min-width: 769px) and (max-width: 1024px) {
  .why__grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>
