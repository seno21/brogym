<script setup lang="ts">
import { ref } from 'vue'

const currentSlide = ref(0)

const testimonials = [
  {
    name: 'Andi Pratama',
    role: 'Member 2 Bulan',
    image: 'https://images.unsplash.com/photo-1568602471122-7832951cc4c5?w=100&q=80',
    rating: 5,
    text: 'Gym-nya bersih, alat lengkap, pelatihnya ramah dan profesional. Recommended banget buat yang mau mulai fitness di Cirebon!',
  },
  {
    name: 'Rizky Firmansyah',
    role: 'Member 6 Bulan',
    image: 'https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?w=100&q=80',
    rating: 5,
    text: 'Suasananya nyaman, ngga terlalu ramai, jadi bisa fokus latihan. Harga membership juga terjangkau. Mantap BRO GYM!',
  },
  {
    name: 'Dimas Ardiansyah',
    role: 'Member Tahunan',
    image: 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=100&q=80',
    rating: 5,
    text: 'Program personal training-nya bagus banget. Dalam 3 bulan sudah lihat perubahan signifikan. Makasih BRO GYM!',
  },
  {
    name: 'Fajar Nugroho',
    role: 'Member 3 Bulan',
    image: 'https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=100&q=80',
    rating: 4,
    text: 'Alat-alatnya baru dan terawat. Parkir luas, lokasi strategis di Cirebon. Pasti balik lagi!',
  },
]

function nextSlide() {
  currentSlide.value = (currentSlide.value + 1) % testimonials.length
}

function prevSlide() {
  currentSlide.value = (currentSlide.value - 1 + testimonials.length) % testimonials.length
}

function goToSlide(index: number) {
  currentSlide.value = index
}
</script>

<template>
  <section id="testimonials" class="testimonials section">
    <div class="container">
      <h2 class="section-title">Apa Kata Member</h2>
      <p class="section-subtitle">
        Dengarkan pengalaman langsung dari para member yang telah bergabung
        bersama BRO GYM.
      </p>

      <div class="testimonials__carousel">
        <button class="testimonials__arrow testimonials__arrow--left" @click="prevSlide">
          <i class="fas fa-chevron-left"></i>
        </button>

        <div class="testimonials__track">
          <div
            v-for="(item, index) in testimonials"
            :key="index"
            :class="['testimonials__card', { 'testimonials__card--active': index === currentSlide }]"
          >
            <div class="testimonials__stars">
              <i
                v-for="star in 5"
                :key="star"
                :class="['fas fa-star', { 'testimonials__star--active': star <= item.rating }]"
              ></i>
            </div>
            <p class="testimonials__text">"{{ item.text }}"</p>
            <div class="testimonials__author">
              <img :src="item.image" :alt="item.name" class="testimonials__avatar" />
              <div>
                <span class="testimonials__name">{{ item.name }}</span>
                <span class="testimonials__role">{{ item.role }}</span>
              </div>
            </div>
          </div>
        </div>

        <button class="testimonials__arrow testimonials__arrow--right" @click="nextSlide">
          <i class="fas fa-chevron-right"></i>
        </button>
      </div>

      <div class="testimonials__dots">
        <button
          v-for="(_, index) in testimonials"
          :key="index"
          :class="['testimonials__dot', { 'testimonials__dot--active': index === currentSlide }]"
          @click="goToSlide(index)"
        ></button>
      </div>
    </div>
  </section>
</template>

<style scoped>
.testimonials {
  background: var(--color-white);
}

.testimonials__carousel {
  display: flex;
  align-items: center;
  gap: 24px;
  max-width: 700px;
  margin: 0 auto;
}

.testimonials__arrow {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  border: 1.5px solid var(--color-border-gray);
  background: var(--color-white);
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  color: var(--color-text-dark);
  transition: var(--transition);
  flex-shrink: 0;
}

.testimonials__arrow:hover {
  border-color: var(--color-red);
  color: var(--color-red);
}

.testimonials__track {
  flex: 1;
  overflow: hidden;
  position: relative;
  min-height: 280px;
}

.testimonials__card {
  position: absolute;
  width: 100%;
  background: var(--color-white);
  border: 1px solid var(--color-border-gray);
  border-radius: var(--radius-lg);
  padding: 36px;
  text-align: center;
  opacity: 0;
  transition: opacity 0.4s ease;
  pointer-events: none;
}

.testimonials__card--active {
  opacity: 1;
  position: relative;
  pointer-events: auto;
}

.testimonials__stars {
  margin-bottom: 16px;
  display: flex;
  justify-content: center;
  gap: 4px;
}

.testimonials__stars i {
  color: var(--color-border-gray);
  font-size: 1rem;
}

.testimonials__star--active {
  color: var(--color-red) !important;
}

.testimonials__text {
  font-size: 1rem;
  line-height: 1.7;
  color: var(--color-text-gray);
  font-style: italic;
  margin-bottom: 24px;
}

.testimonials__author {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
}

.testimonials__avatar {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  object-fit: cover;
}

.testimonials__name {
  display: block;
  font-weight: 700;
  font-size: 0.95rem;
  text-align: left;
}

.testimonials__role {
  display: block;
  font-size: 0.8rem;
  color: var(--color-text-gray);
  text-align: left;
}

.testimonials__dots {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-top: 24px;
}

.testimonials__dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  border: none;
  background: var(--color-border-gray);
  cursor: pointer;
  transition: var(--transition);
  padding: 0;
}

.testimonials__dot--active {
  background: var(--color-red);
  width: 28px;
  border-radius: 5px;
}

@media (max-width: 768px) {
  .testimonials__carousel {
    gap: 12px;
  }

  .testimonials__arrow {
    width: 36px;
    height: 36px;
    font-size: 0.8rem;
  }

  .testimonials__card {
    padding: 24px;
  }

  .testimonials__text {
    font-size: 0.9rem;
  }
}
</style>
