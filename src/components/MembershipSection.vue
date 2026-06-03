<script setup lang="ts"></script>

<template>
  <section id="membership" class="membership section">
    <div class="container">
      <h2 class="section-title">Paket Membership</h2>
      <p class="section-subtitle">
        Pilih paket yang sesuai dengan kebutuhan fitnessmu. Semua akses penuh ke seluruh area gym.
      </p>
      <div class="membership__grid">
        <div
          v-for="pkg in packages"
          :key="pkg.name"
          :class="[
            'membership__card',
            { 'membership__card--popular': pkg.popular, 'membership__card--premium': pkg.premium },
          ]"
        >
          <div v-if="pkg.badge" class="membership__badge">
            {{ pkg.badge }}
          </div>
          <div class="membership__card-body">
            <h3 class="membership__card-name">{{ pkg.name }}</h3>
            <div class="membership__price">
              <span class="membership__price-currency">Rp</span>
              <span class="membership__price-amount">{{ pkg.price }}</span>
              <span class="membership__price-period">/ {{ pkg.period }}</span>
            </div>
            <ul class="membership__benefits">
              <li v-for="benefit in pkg.benefits" :key="benefit" class="membership__benefit">
                <i class="fas fa-check"></i>
                {{ benefit }}
              </li>
            </ul>
            <a
              :href="waLink"
              target="_blank"
              rel="noopener noreferrer"
              :class="[
                'btn',
                pkg.popular || pkg.premium ? 'btn-primary' : 'btn-secondary',
                'membership__btn',
              ]"
            >
              Daftar Sekarang
            </a>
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
      waLink:
        'https://wa.me/6287772111391?text=Halo%20BRO%20GYM%2C%20saya%20tertarik%20dengan%20paket%20membership',
      packages: [
        {
          name: 'Harian',
          price: '12.000',
          period: 'hari',
          popular: false,
          premium: false,
          badge: null,
          benefits: [
            'Akses penuh ke gym',
            'Semua area latihan',
            'Loker & shower',
            '1x free konsultasi',
          ],
        },
        {
          name: 'Bulanan',
          price: '150.000',
          period: 'bulan',
          popular: true,
          premium: false,
          badge: 'Most Popular',
          benefits: [
            'Akses penuh ke gym',
            'Semua area latihan',
            'Loker & shower',
            '2x sesi personal training',
            'Free protein shake',
          ],
        },
        {
          name: 'Tahunan',
          price: '1.200.000',
          period: 'tahun',
          popular: false,
          premium: true,
          badge: 'Best Value',
          benefits: [
            'Akses penuh ke gym',
            'Semua area latihan',
            'Loker & shower',
            '12x sesi personal training',
            'Free protein shake setiap hari',
            'Free merchandise eksklusif',
          ],
        },
      ],
    }
  },
}
</script>

<style scoped>
.membership {
  background: var(--color-white);
}

.membership__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
  align-items: start;
}

.membership__card {
  border: 1px solid var(--color-border-gray);
  border-radius: var(--radius-lg);
  position: relative;
  background: var(--color-white);
  transition: var(--transition);
}

.membership__card:hover {
  box-shadow: var(--shadow-lg);
  transform: translateY(-4px);
}

.membership__card--popular {
  border: 2px solid var(--color-red);
  transform: scale(1.04);
}

.membership__card--popular:hover {
  transform: scale(1.04) translateY(-4px);
}

.membership__card--premium {
  border: 2px solid var(--color-black);
}

.membership__badge {
  position: absolute;
  top: -12px;
  left: 50%;
  transform: translateX(-50%);
  background: var(--color-red);
  color: var(--color-white);
  font-size: 0.78rem;
  font-weight: 700;
  padding: 6px 20px;
  border-radius: 50px;
  text-transform: uppercase;
  letter-spacing: 1px;
  white-space: nowrap;
}

.membership__card--premium .membership__badge {
  background: var(--color-black);
}

.membership__card-body {
  padding: 36px 28px;
}

.membership__card-name {
  font-size: 1.1rem;
  font-weight: 700;
  text-align: center;
  margin-bottom: 16px;
  color: var(--color-text-gray);
  text-transform: uppercase;
  letter-spacing: 2px;
}

.membership__price {
  text-align: center;
  margin-bottom: 24px;
  padding-bottom: 24px;
  border-bottom: 1px solid var(--color-border-gray);
}

.membership__price-currency {
  font-family: var(--font-heading);
  font-weight: 700;
  font-size: 1.1rem;
  vertical-align: top;
  margin-right: 2px;
}

.membership__price-amount {
  font-family: var(--font-heading);
  font-weight: 800;
  font-size: 2.8rem;
  line-height: 1;
  color: var(--color-text-dark);
}

.membership__card--popular .membership__price-amount {
  color: var(--color-red);
}

.membership__price-period {
  font-size: 0.9rem;
  color: var(--color-text-gray);
}

.membership__benefits {
  list-style: none;
  margin-bottom: 28px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.membership__benefit {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 0.9rem;
  color: var(--color-text-dark);
}

.membership__benefit i {
  color: var(--color-red);
  font-size: 0.8rem;
  width: 20px;
  text-align: center;
  flex-shrink: 0;
}

.membership__btn {
  width: 100%;
}

@media (max-width: 768px) {
  .membership__grid {
    grid-template-columns: 1fr;
    gap: 32px;
  }

  .membership__card--popular {
    transform: none;
  }

  .membership__card--popular:hover {
    transform: translateY(-4px);
  }

  .membership__price-amount {
    font-size: 2.4rem;
  }
}

@media (min-width: 769px) and (max-width: 1024px) {
  .membership__grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .membership__card--popular {
    transform: none;
  }
}
</style>
