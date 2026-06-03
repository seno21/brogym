<script setup lang="ts">
import { ref, computed } from 'vue'

const activeCategory = ref('all')

const categories = [
  { key: 'all', label: 'Semua' },
  { key: 'area', label: 'Area Gym' },
  { key: 'machine', label: 'Mesin Fitness' },
  { key: 'activity', label: 'Member Activity' },
]

const galleryImages = [
  { src: 'https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=500&q=80', category: 'area', title: 'Main Gym Area' },
  { src: 'https://images.unsplash.com/photo-1581009146145-b5ef050c2e1e?w=500&q=80', category: 'machine', title: 'Free Weight Section' },
  { src: 'https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?w=500&q=80', category: 'machine', title: 'Strength Machines' },
  { src: 'https://images.unsplash.com/photo-1534258936925-c58bed479fcb?w=500&q=80', category: 'machine', title: 'Cardio Area' },
  { src: 'https://images.unsplash.com/photo-1590490360182-c33d57733427?w=500&q=80', category: 'area', title: 'Locker Room' },
  { src: 'https://images.unsplash.com/photo-1576678927484-cc907957088c?w=500&q=80', category: 'activity', title: 'Personal Training Session' },
  { src: 'https://images.unsplash.com/photo-1540497077202-7c8a3999166f?w=500&q=80', category: 'area', title: 'Boxing Area' },
  { src: 'https://images.unsplash.com/photo-1599465224269-5c0e36ab1362?w=500&q=80', category: 'area', title: 'Shower Facilities' },
]

const filteredImages = ref(galleryImages)
const lightboxOpen = ref(false)
const activeIndex = ref(0)

const activeImage = computed(() => filteredImages.value[activeIndex.value])

function filterGallery(category: string) {
  activeCategory.value = category
  if (category === 'all') {
    filteredImages.value = galleryImages
  } else {
    filteredImages.value = galleryImages.filter((img) => img.category === category)
  }
}

function onImageError(e: Event) {
  const img = e.target as HTMLImageElement
  img.src = 'data:image/svg+xml,%3Csvg xmlns="http://www.w3.org/2000/svg" width="500" height="240" viewBox="0 0 500 240"%3E%3Crect fill="%23ddd" width="500" height="240"/%3E%3Cpath d="M230 90h40l10-15h-60l10 15z" fill="%23999"/%3E%3Ccircle cx="250" cy="125" r="25" fill="%23999"/%3E%3C/svg%3E'
}

function openLightbox(index: number) {
  activeIndex.value = index
  lightboxOpen.value = true
  document.addEventListener('keydown', onKeydown)
}

function closeLightbox() {
  lightboxOpen.value = false
  document.removeEventListener('keydown', onKeydown)
}

function prevImage() {
  if (activeIndex.value > 0) {
    activeIndex.value--
  }
}

function nextImage() {
  if (activeIndex.value < filteredImages.value.length - 1) {
    activeIndex.value++
  }
}

function onKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape') closeLightbox()
  if (e.key === 'ArrowLeft') prevImage()
  if (e.key === 'ArrowRight') nextImage()
}
</script>

<template>
  <section id="gallery" class="gallery section">
    <div class="container">
      <h2 class="section-title">Galeri BRO GYM</h2>
      <p class="section-subtitle">
        Lihat langsung suasana dan fasilitas gym kami melalui galeri berikut.
      </p>

      <div class="gallery__tabs">
        <button
          v-for="cat in categories"
          :key="cat.key"
          :class="['gallery__tab', { 'gallery__tab--active': activeCategory === cat.key }]"
          @click="filterGallery(cat.key)"
        >
          {{ cat.label }}
        </button>
      </div>

      <div class="gallery__grid">
        <div
          v-for="(img, index) in filteredImages"
          :key="index"
          class="gallery__item"
          @click="openLightbox(index)"
        >
          <img :src="img.src" :alt="img.title" loading="lazy" @error="onImageError" />
          <div class="gallery__item-overlay">
            <span class="gallery__item-title">{{ img.title }}</span>
          </div>
        </div>
      </div>
    </div>

    <Teleport to="body">
      <div v-if="lightboxOpen" class="lightbox" @click.self="closeLightbox">
        <button class="lightbox__close" @click="closeLightbox">&times;</button>

        <button v-if="activeIndex > 0" class="lightbox__nav lightbox__nav--prev" @click="prevImage">
          <i class="fas fa-chevron-left"></i>
        </button>

        <div class="lightbox__content">
          <img :src="activeImage?.src" :alt="activeImage?.title" />
          <p class="lightbox__caption">{{ activeImage?.title }}</p>
        </div>

        <button v-if="activeIndex < filteredImages.length - 1" class="lightbox__nav lightbox__nav--next" @click="nextImage">
          <i class="fas fa-chevron-right"></i>
        </button>
      </div>
    </Teleport>
  </section>
</template>

<style scoped>
.gallery {
  background: var(--color-light-gray);
}

.gallery__tabs {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-bottom: 32px;
  flex-wrap: wrap;
}

.gallery__tab {
  padding: 10px 22px;
  border-radius: 50px;
  border: 1.5px solid var(--color-border-gray);
  background: var(--color-white);
  font-family: var(--font-body);
  font-size: 0.88rem;
  font-weight: 500;
  color: var(--color-text-gray);
  cursor: pointer;
  transition: var(--transition);
}

.gallery__tab:hover {
  border-color: var(--color-red);
  color: var(--color-red);
}

.gallery__tab--active {
  background: var(--color-red);
  color: var(--color-white);
  border-color: var(--color-red);
}

.gallery__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}

.gallery__item {
  position: relative;
  border-radius: var(--radius-md);
  overflow: hidden;
  cursor: pointer;
}

.gallery__item:nth-child(3) {
  grid-row: span 2;
}

.gallery__item:nth-child(5) {
  grid-row: span 2;
}

.gallery__item img {
  width: 100%;
  height: 240px;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.gallery__item:nth-child(3) img,
.gallery__item:nth-child(5) img {
  height: 100%;
}

.gallery__item:hover img {
  transform: scale(1.08);
}

.gallery__item-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.7) 0%, transparent 50%);
  display: flex;
  align-items: flex-end;
  padding: 20px;
  opacity: 0;
  transition: var(--transition);
}

.gallery__item:hover .gallery__item-overlay {
  opacity: 1;
}

.gallery__item-title {
  color: var(--color-white);
  font-weight: 600;
  font-size: 0.95rem;
}

.lightbox {
  position: fixed;
  inset: 0;
  z-index: 9999;
  background: rgba(0, 0, 0, 0.9);
  display: flex;
  align-items: center;
  justify-content: center;
}

.lightbox__close {
  position: absolute;
  top: 20px;
  right: 24px;
  background: none;
  border: none;
  color: #fff;
  font-size: 2.5rem;
  cursor: pointer;
  z-index: 10;
  line-height: 1;
}

.lightbox__content {
  display: flex;
  flex-direction: column;
  align-items: center;
  max-width: 90vw;
  max-height: 90vh;
}

.lightbox__content img {
  max-width: 100%;
  max-height: 80vh;
  object-fit: contain;
  border-radius: 4px;
}

.lightbox__caption {
  color: #ccc;
  margin-top: 12px;
  font-size: 0.95rem;
}

.lightbox__nav {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  background: rgba(255, 255, 255, 0.1);
  border: none;
  color: #fff;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  font-size: 1.2rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s;
}

.lightbox__nav:hover {
  background: rgba(255, 255, 255, 0.25);
}

.lightbox__nav--prev {
  left: 20px;
}

.lightbox__nav--next {
  right: 20px;
}

@media (max-width: 768px) {
  .gallery__grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .gallery__item:nth-child(3),
  .gallery__item:nth-child(5) {
    grid-row: auto;
  }

  .gallery__item:nth-child(3) img,
  .gallery__item:nth-child(5) img {
    height: 200px;
  }

  .gallery__item img {
    height: 180px;
  }

  .lightbox__nav {
    width: 36px;
    height: 36px;
    font-size: 0.9rem;
  }

  .lightbox__nav--prev {
    left: 10px;
  }

  .lightbox__nav--next {
    right: 10px;
  }
}
</style>
