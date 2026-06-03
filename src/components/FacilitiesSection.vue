<template>
  <section id="facilities" class="facilities section">
    <div class="container">
      <h2 class="section-title">Fasilitas Gym</h2>
      <p class="section-subtitle">
        Nikmati berbagai fasilitas modern yang kami sediakan untuk menunjang
        perjalanan fitnessmu.
      </p>
      <div class="facilities__grid">
        <div
          v-for="item in facilities"
          :key="item.title"
          class="facilities__card card"
        >
          <div class="facilities__card-image">
            <img :src="item.image" :alt="item.title" loading="lazy" @error="onImageError" />
          </div>
          <div class="facilities__card-body">
            <div class="facilities__card-icon">
              <i :class="item.icon"></i>
            </div>
            <h3 class="facilities__card-title">{{ item.title }}</h3>
            <p class="facilities__card-text">{{ item.text }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script lang="ts">
export default {
  data() {
    return {
      facilities: [
        {
          image: 'https://images.unsplash.com/photo-1581009146145-b5ef050c2e1e?w=400&q=80',
          icon: 'fas fa-dumbbell',
          title: 'Free Weight Area',
          text: 'Dumbbell, barbell, dan rack lengkap untuk latihan beban bebas.',
        },
        {
          image: 'https://images.unsplash.com/photo-1534258936925-c58bed479fcb?w=400&q=80',
          icon: 'fas fa-heartbeat',
          title: 'Cardio Area',
          text: 'Treadmill, sepeda statis, dan elliptical untuk latihan kardio.',
        },
        {
          image: 'https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?w=400&q=80',
          icon: 'fas fa-cogs',
          title: 'Strength Machine',
          text: 'Mesin kekuatan lengkap untuk latihan otot terisolasi.',
        },
        {
          image: 'https://images.unsplash.com/photo-1590490360182-c33d57733427?w=400&q=80',
          icon: 'fas fa-lock',
          title: 'Locker Room',
          text: 'Ruang ganti dan loker aman untuk menyimpan barang.',
        },
        {
          image: 'https://images.unsplash.com/photo-1552321554-5fefe8c9ef14?w=400&q=80',
          icon: 'fas fa-shower',
          title: 'Shower Room',
          text: 'Fasilitas shower bersih dan nyaman setelah latihan.',
        },
        {
          image: 'https://images.unsplash.com/photo-1576678927484-cc907957088c?w=400&q=80',
          icon: 'fas fa-user-check',
          title: 'Personal Training',
          text: 'Sesi latihan pribadi dengan pelatih profesional.',
        },
      ],
    }
  },
  methods: {
    onImageError(e: Event) {
      const img = e.target as HTMLImageElement
      img.src = 'data:image/svg+xml,%3Csvg xmlns="http://www.w3.org/2000/svg" width="400" height="200" viewBox="0 0 400 200"%3E%3Crect fill="%23ddd" width="400" height="200"/%3E%3Cpath d="M180 70h40l10-15h-60l10 15z" fill="%23999"/%3E%3Ccircle cx="200" cy="105" r="25" fill="%23999"/%3E%3C/svg%3E'
    },
  },
}
</script>

<style scoped>
.facilities {
  background: var(--color-light-gray);
}

.facilities__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.facilities__card {
  overflow: hidden;
}

.facilities__card:hover {
  transform: translateY(-6px);
}

.facilities__card-image {
  position: relative;
  height: 200px;
  overflow: hidden;
}

.facilities__card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.facilities__card:hover .facilities__card-image img {
  transform: scale(1.08);
}

.facilities__card-body {
  padding: 20px;
  position: relative;
}

.facilities__card-icon {
  width: 44px;
  height: 44px;
  background: rgba(217, 4, 41, 0.1);
  border-radius: var(--radius-sm);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--color-red);
  font-size: 1.1rem;
  margin-bottom: 12px;
}

.facilities__card-title {
  font-size: 1.05rem;
  font-weight: 700;
  margin-bottom: 6px;
}

.facilities__card-text {
  font-size: 0.85rem;
  color: var(--color-text-gray);
  line-height: 1.5;
}

@media (max-width: 768px) {
  .facilities__grid {
    grid-template-columns: 1fr;
    gap: 16px;
  }
}

@media (min-width: 769px) and (max-width: 1024px) {
  .facilities__grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>
