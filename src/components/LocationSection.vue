<script setup lang="ts"></script>

<template>
  <section id="contact" class="location section">
    <div class="container">
      <h2 class="section-title">Lokasi Kami</h2>
      <p class="section-subtitle">
        Temukan kami di lokasi strategis di pusat Kota Cirebon. Mudah
        dijangkau dari mana saja.
      </p>

      <div class="location__cards">
        <div class="location__address-card card">
          <div class="location__address-icon">
            <i class="fas fa-map-marker-alt"></i>
          </div>
          <h3>Alamat</h3>
          <p>
            Jl. Fatahillah, RT.09/RW.04, Setu Kulon,<br />
            Kec. Weru, Kabupaten Cirebon,<br />
            Jawa Barat 45154
          </p>
          <a
            href="https://maps.google.com/?q=BRO+GYM+Cirebon+Jl+Fatahillah+Setu+Kulon+Weru"
            target="_blank"
            rel="noopener noreferrer"
            class="btn btn-secondary location__map-btn"
          >
            <i class="fas fa-map"></i>
            Buka Google Maps
          </a>
        </div>

        <div class="location__hours-card card">
          <div class="location__hours-header">
            <i class="fas fa-clock"></i>
            <h3>Jam Operasional</h3>
          </div>
          <div class="location__hours-item">
            <span>Senin - Jumat</span>
            <span class="location__hours-time">06:00 - 22:00</span>
          </div>
          <div class="location__hours-item">
            <span>Sabtu</span>
            <span class="location__hours-time">07:00 - 21:00</span>
          </div>
          <div class="location__hours-item">
            <span>Minggu</span>
            <span class="location__hours-time">08:00 - 18:00</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.location {
  background: var(--color-light-gray);
}

.location__cards {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
  max-width: 800px;
  margin: 0 auto;
}

.location__address-card,
.location__hours-card {
  padding: 28px;
}

.location__address-icon {
  width: 52px;
  height: 52px;
  background: rgba(217, 4, 41, 0.1);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--color-red);
  font-size: 1.3rem;
  margin-bottom: 16px;
}

.location__address-card h3,
.location__hours-header h3 {
  font-size: 1rem;
  font-weight: 700;
  margin-bottom: 8px;
}

.location__address-card p {
  font-size: 0.9rem;
  color: var(--color-text-gray);
  line-height: 1.7;
  margin-bottom: 20px;
}

.location__map-btn {
  width: 100%;
}

.location__hours-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 16px;
}

.location__hours-header i {
  color: var(--color-red);
  font-size: 1.2rem;
}

.location__hours-header h3 {
  margin-bottom: 0;
}

.location__hours-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 0;
  font-size: 0.9rem;
  border-bottom: 1px solid var(--color-border-gray);
}

.location__hours-item:last-child {
  border-bottom: none;
}

.location__hours-time {
  font-weight: 600;
  color: var(--color-text-dark);
}

@media (max-width: 768px) {
  .location__cards {
    grid-template-columns: 1fr;
  }
}
</style>
