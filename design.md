# Design.md - BRO GYM Website (Vue.js)

## Project Overview

Website profil dan promosi untuk BRO GYM yang berlokasi di Cirebon.

Tujuan website:

- Menampilkan informasi gym secara profesional.
- Menampilkan fasilitas dan keunggulan gym.
- Menampilkan harga membership.
- Menampilkan galeri tempat dan alat gym.
- Menampilkan testimoni member.
- Memudahkan calon member menghubungi gym melalui WhatsApp.
- Menampilkan lokasi gym melalui Google Maps.

Website menggunakan desain modern, clean, sporty, dan premium dengan dominasi warna putih. Warna merah hanya digunakan sebagai aksen sesuai logo BRO GYM.

---

# Brand Identity

## Logo Style

Logo BRO GYM memiliki karakter:

- Background hitam
- Typography putih/silver
- Aksen merah

Karena itu website akan menggunakan:

- White Theme (clean & modern)
- Black Navbar & Footer
- Red Accent

---

# Color Palette

## Primary Colors

| Color       | Hex     | Usage                             |
| ----------- | ------- | --------------------------------- |
| Black       | #000000 | Navbar, Footer                    |
| White       | #FFFFFF | Background utama                  |
| Red Accent  | #D90429 | Primary Button, Active Menu, Icon |
| Dark Red    | #B10320 | Hover Button                      |
| Light Gray  | #F8F9FA | Section Background                |
| Border Gray | #E5E7EB | Border Card                       |
| Text Dark   | #111827 | Main Text                         |
| Text Gray   | #6B7280 | Secondary Text                    |

---

# Design Philosophy

## Keywords

- Modern
- Clean
- Sporty
- Strong
- Masculine
- Premium
- Fast Loading
- Mobile First

---

# Typography

## Heading

Font:

- Poppins
- Montserrat

Weight:

- 600
- 700
- 800

## Body

Font:

- Inter

Weight:

- 400
- 500

---

# Layout Structure

## Navbar

Background:

- Black (#000000)

Features:

- Logo BRO GYM
- Home
- Tentang Kami
- Fasilitas
- Membership
- Galeri
- Testimoni
- Kontak

Right Side:

- Button Daftar Sekarang

Button Style:

Background:

- Red Accent

Text:

- White

Hover:

- Dark Red

Navbar Sticky:

- Yes

---

# Hero Section

## Layout

2 Column Desktop

Left:

- Heading besar

Right:

- Foto gym atau member workout

### Content

Headline:

"Transformasikan Tubuhmu Bersama BRO GYM"

Subheadline:

Tempat fitness modern dengan fasilitas lengkap dan suasana nyaman untuk membantu mencapai target kebugaranmu.

CTA Buttons:

Primary:

- Daftar Sekarang

Secondary:

- Lihat Membership

---

# About Section

## Tentang BRO GYM

Menampilkan:

- Profil gym
- Visi
- Misi
- Pengalaman
- Komitmen terhadap member

Layout:

Image + Content

---

# Why Choose Us

## Keunggulan

Card Grid

### Item

- Alat Lengkap
- Pelatih Berpengalaman
- Lingkungan Nyaman
- Harga Terjangkau
- Area Luas
- Parkir Mudah

Card Style:

Background:

- White

Border:

- Gray

Hover:

- Border Red
- Shadow

Icon:

- Red Accent

---

# Facilities Section

## Fasilitas Gym

Grid Card

Contoh:

- Free Weight Area
- Cardio Area
- Strength Machine
- Locker Room
- Shower
- Personal Training

Card Hover:

- Lift Effect
- Border Red

---

# Membership Section

## Paket Membership

### Paket Harian

Card:

Harga:
Rp XX.XXX

Benefit:

- Akses Gym
- Semua Area

Button:
Daftar Sekarang

---

### Paket Bulanan

Card Highlight

Badge:
Most Popular

Background:
White

Border:
2px Red Accent

---

### Paket Tahunan

Card Premium

Badge:
Best Value

---

# Gallery Section

## Galeri BRO GYM

Masonry Layout

Kategori:

- Area Gym
- Mesin Fitness
- Member Activity
- Event

Feature:

- Lightbox Preview
- Lazy Loading

---

# Testimonials

## Apa Kata Member

Slider Carousel

Card:

- Foto Member
- Nama
- Rating
- Review

Rating Icon:
Red Accent

---

# CTA Banner

Background:
Black

Text:
White

Button:
Red Accent

Headline:

Siap Memulai Perjalanan Fitness Anda?

---

# Location Section

## Lokasi Kami

Address:

Jl. Fatahillah, RT.09/RW.04,
Setu Kulon, Kec. Weru,
Kabupaten Cirebon,
Jawa Barat 45154

Feature:

- Embedded Google Maps
- Tombol Buka Maps

Button:
Outline Red

---

# Contact Section

## Hubungi Kami

Phone:
0877-7211-1391

WhatsApp Button:

Background:
Red Accent

Text:
White

Icon:
WhatsApp

Action:
Direct WhatsApp

---

# Footer

Background:
Black

Text:
White

Content:

### BRO GYM

Alamat lengkap

Phone:
0877-7211-1391

Social Media:

- Instagram
- TikTok
- Facebook

Icon:
Red Accent

---

# Button System

## Primary Button

Background:
#D90429

Text:
White

Hover:
#B10320

Border:
None

Radius:
12px

---

## Secondary Button

Background:
Transparent

Border:
1px solid #D90429

Text:
#D90429

Hover:

Background:
#D90429

Text:
White

---

# Card System

Background:
White

Border:
1px solid #E5E7EB

Radius:
16px

Hover:

- Shadow Large
- Border Red Accent

Transition:
300ms

---

# Icon System

Color:
#D90429

Digunakan untuk:

- Search Icon
- Menu Active
- Contact Icon
- Social Media Icon
- Feature Icon

---

# Responsive Breakpoints

Mobile:
0 - 767px

Tablet:
768 - 1023px

Desktop:
1024px+

Wide:
1280px+

---

# Vue.js Structure

src/

├── assets/
│ ├── images/
│ └── icons/
│
├── components/
│ ├── Navbar.vue
│ ├── HeroSection.vue
│ ├── AboutSection.vue
│ ├── FacilitiesSection.vue
│ ├── MembershipSection.vue
│ ├── GallerySection.vue
│ ├── TestimonialSection.vue
│ ├── CTASection.vue
│ ├── LocationSection.vue
│ ├── ContactSection.vue
│ └── Footer.vue
│
├── views/
│ └── HomeView.vue
│
├── router/
│ └── index.js
│
└── App.vue

---

# UI Rules

- Background tetap putih
- Navbar hitam
- Footer hitam
- Merah hanya untuk aksen
- Tombol utama merah
- Border aktif merah
- Icon merah
- Hover state merah
- Tidak menggunakan gradient berlebihan
- Fokus pada clean modern gym branding
- Mobile-first design
- Fast loading
- SEO friendly
- Google Maps integration
- WhatsApp integration
- data gambar dummy dari unsplash
