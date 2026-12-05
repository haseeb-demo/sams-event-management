<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawInfo } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawInfo.value || {
  title: "SAMS Event Management",
  category: "Event management company",
  categories: ["Event management company"],
  address: "Kfc, Services Society SCHS E 11/3 E-11, Islamabad, 46000, Pakistan",
  phone: "+92 333 5076249",
  review_count: 19,
  review_rating: 4.8,
  reviews_per_rating: { "1": 1, "5": 18 },
  latitude: 33.6996148,
  longitude: 72.973387,
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfa4TztBRVRmUWHFTzfFY-waazM40pZWqk_Kp7VtTTTrUPwA5o6arIklvpMZDUE-y9sHBdqF_Czw0ZqoKnMGMrmOPTk7SYCryml-0kuivHTbqytmYCgPggpiGLLuLQKjAH0LGhb=w408-h306-k-no",
  complete_address: {
    borough: "Services Society SCHS E 11/3 E-11",
    street: "Kfc",
    city: "Islamabad",
    postal_code: "46000",
    country: "PK"
  },
  open_hours: {
    Friday: ["2–9 PM"],
    Monday: ["11 AM–9 PM"],
    Saturday: ["11 AM–9 PM"],
    Sunday: ["11 AM–9 PM"],
    Thursday: ["11 AM–9 PM"],
    Tuesday: ["11 AM–9 PM"],
    Wednesday: ["11 AM–9 PM"]
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible parking lot", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Tashifa Muneeb",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVqC8yJnVxWpWDp9fM93rSZemy3cSKLOIFVJ1EWIYzVxnxgG1Gwsw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a best experience with Sams on my wedding. They made everything perfect and amazing the way i always wanted ! Thankyou SAMS  :)",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLd6yRjlxTemHi4mm7m9Ezs19mSDjPAF9CnHoMX5CDy5U_PJe4unL1cIAXrtPflE2epwO_M2OoaNVJ8g8tD8nSfyx4fZO7de5yQV2U5wUOpnC_rkUpJMJ32eDUd-OCqHAheq_dJeGg=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcqSHwE0ETLyPkLt65q44RbwW0jr11CDgm9juNM-pc47eIDhIv60kM3XJLTcCJ9Deu6SHTzIIGWnTahMwKIt9llxB_MUO5n89PZKN9HAaS-0IzZJogspKvJ2nVjCfZEAXkfwW5W=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLeNnkRCEl1nS1kr5EUK5FWAdZ58Zi-gi6x3y9jT0XqLgd48V9sj0klJuOadFaLfCHR4ngrQ-scEhWxBhnHIFpgMtFeY5LgqlZRUyB-NFA9QL_5S1Uu7Wi-OL3WpIA6S9_qJjecOhw=k-no"
      ],
      published_at: "2019-04-23T11:07:17.030407Z"
    },
    {
      Name: "Ramsha Malik",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXQLN85F-aGbIjTP9kv5ztMK1hFt7h6WCQv9gmag4eh1KHIHcQ=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "It was my sister's wedding and we had chosen SAMS Event Management for decor and catering which definitely was one of the best decisions we had taken. the decor was flawless, beautiful flower arrangement and every detail was taken care of in very professional manner. The food was yummilicious, we still get compliments from guests for that.",
      published_at: "2019-04-23T11:01:17.941139Z"
    },
    {
      Name: "Turfa Mahmood",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVGJlM_t6S3cClWfTHc4cgGUnbwvMyvfz0V-E-LU5jo1lNz02BH=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a specific decor in my mind and Sams Event Management created the exact same thing. Even better. From My Engagement till the Wedding, they took care of every event like their own. Making everything special for me.",
      published_at: "2023-09-09T22:07:09.860058Z"
    }
  ]
})

useSeoMeta({
  title: `${b.value.title || 'SAMS Event Management'} | Event management company in Islamabad`,
  description: `Professional event planning and management services in Islamabad, Pakistan. Highly rated decor, catering, and full-service wedding coordination.`,
  ogTitle: `${b.value.title || 'SAMS Event Management'} | Event management company in Islamabad`,
  ogDescription: `Professional event planning and management services in Islamabad, Pakistan. Highly rated decor, catering, and full-service wedding coordination.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value.title || 'SAMS Event Management'} | Event management company in Islamabad`,
  twitterDescription: `Professional event planning and management services in Islamabad, Pakistan. Highly rated decor, catering, and full-service wedding coordination.`
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    image: b.value.thumbnail,
    telephone: b.value.phone,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.complete_address?.street || b.value.address,
      addressLocality: b.value.complete_address?.city || 'Islamabad',
      postalCode: b.value.complete_address?.postal_code || '46000',
      addressCountry: b.value.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    }
  }),
  defineWebPage({
    name: b.value.title
  }),
  defineWebSite({
    name: b.value.title
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const todayName = ref('')

onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const d = new Date()
    todayName.value = days[d.getDay()]
  } catch {
    todayName.value = ''
  }
})

// Contact form state
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const honeypot = ref('')
const formStatus = ref<'idle' | 'success'>('idle')

function handleFormSubmit() {
  if (honeypot.value) {
    formStatus.value = 'success'
    return
  }

  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const phone = formPhone.value.trim()
  const message = formMessage.value.trim()

  if (!name || !email || !message) {
    return
  }

  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const bodyText = `Name: ${name}\nEmail: ${email}\nPhone: ${phone}\n\nMessage:\n${message}`
  const mailtoUrl = `mailto:${encodeURIComponent('info@sams-events.example')}?subject=${subject}&body=${encodeURIComponent(bodyText)}`

  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// Collect gallery images
const galleryImages = computed(() => {
  const imgs: string[] = []
  if (b.value.thumbnail) imgs.push(b.value.thumbnail)
  if (Array.isArray(b.value.images)) {
    b.value.images.forEach((img: string) => {
      if (img && !imgs.includes(img)) imgs.push(img)
    })
  }
  if (Array.isArray(b.value.user_reviews)) {
    b.value.user_reviews.forEach((rev: any) => {
      if (Array.isArray(rev?.Images)) {
        rev.Images.forEach((img: string) => {
          if (img && !imgs.includes(img)) imgs.push(img)
        })
      }
    })
  }
  return imgs.slice(0, 9)
})
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900 font-sans antialiased selection:bg-amber-100 selection:text-amber-900 [--brand:#b45309] [--brand-dark:#92400e] [--brand-soft:#fef3c7] [--brand-ink:#78350f]">
    
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-stone-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-xl sm:text-2xl font-bold tracking-tight text-stone-900 hover:text-(--brand) transition-colors">
          {{ b?.title || 'SAMS Event Management' }}
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-medium text-stone-900 hover:text-(--brand)">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton to="#contact" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl px-5 py-2.5 shadow-xs transition-all">
            Get in Touch
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-show="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Services</a>
        <a href="#gallery" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Gallery</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Reviews</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Hours</a>
        <a href="#location" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Location</a>
        <a href="#faq" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">FAQ</a>
        <div class="pt-4 border-t border-stone-100 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center gap-2 text-sm font-medium text-stone-900">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton to="#contact" @click="mobileMenuOpen = false" class="w-full justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl py-3">
            Get in Touch
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-stone-900 text-white py-24 lg:py-32">
        <div class="absolute inset-0 z-0 opacity-40">
          <img 
            v-if="b?.thumbnail" 
            :src="b.thumbnail" 
            alt="SAMS Event Management decor" 
            class="w-full h-full object-cover"
            loading="eager"
            fetchpriority="high"
          />
          <div class="absolute inset-0 bg-linear-to-r from-stone-950 via-stone-900/80 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/10 backdrop-blur-md text-amber-300 text-xs sm:text-sm font-medium mb-6 border border-white/10">
              <UIcon name="i-lucide-award" class="size-4" />
              <span>Top-Rated Event Management in Islamabad</span>
            </div>

            <h1 class="font-serif text-4xl sm:text-6xl lg:text-7xl font-bold tracking-tight text-white mb-6 leading-[1.1]">
              {{ b?.title || 'SAMS Event Management' }}
            </h1>

            <p class="text-lg sm:text-xl text-stone-300 mb-8 font-light leading-relaxed">
              Crafting flawless weddings, elegant decor, and exquisite catering with meticulous attention to detail and professional dedication.
            </p>

            <div class="flex flex-wrap items-center gap-4">
              <UButton to="#contact" class="bg-(--brand) hover:bg-amber-600 text-white font-medium rounded-xl px-8 py-4 text-base shadow-lg transition-all">
                Plan Your Event
              </UButton>
              <UButton to="#gallery" variant="outline" class="border-white/30 text-white hover:bg-white/10 font-medium rounded-xl px-8 py-4 text-base transition-all">
                View Gallery
              </UButton>
            </div>

            <!-- Quick Stats Bar -->
            <div v-if="b?.review_rating" class="mt-12 pt-8 border-t border-white/10 flex items-center gap-6">
              <div class="flex items-center gap-2">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" />
                </div>
                <span class="text-white font-bold text-lg">{{ b.review_rating }}</span>
              </div>
              <div class="h-4 w-px bg-white/20"></div>
              <div class="text-stone-300 text-sm">
                Trusted by <strong class="text-white font-semibold">{{ b.review_count || 19 }}</strong> clients with 5-star Google reviews
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Trust Bar -->
      <section class="bg-stone-50 border-y border-stone-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-4 gap-6 text-center md:text-left">
          <div class="flex items-center justify-center md:justify-start gap-4">
            <div class="p-3 rounded-2xl bg-amber-100 text-(--brand)">
              <UIcon name="i-lucide-map-pin" class="size-6" />
            </div>
            <div>
              <div class="text-xs uppercase tracking-wider text-stone-500 font-semibold">Location</div>
              <div class="text-sm font-medium text-stone-900">{{ b?.complete_address?.city || 'Islamabad' }}</div>
            </div>
          </div>

          <div class="flex items-center justify-center md:justify-start gap-4">
            <div class="p-3 rounded-2xl bg-amber-100 text-(--brand)">
              <UIcon name="i-lucide-sparkles" class="size-6" />
            </div>
            <div>
              <div class="text-xs uppercase tracking-wider text-stone-500 font-semibold">Specialty</div>
              <div class="text-sm font-medium text-stone-900">Weddings & Decor</div>
            </div>
          </div>

          <div class="flex items-center justify-center md:justify-start gap-4">
            <div class="p-3 rounded-2xl bg-amber-100 text-(--brand)">
              <UIcon name="i-lucide-accessibility" class="size-6" />
            </div>
            <div>
              <div class="text-xs uppercase tracking-wider text-stone-500 font-semibold">Accessibility</div>
              <div class="text-sm font-medium text-stone-900">Wheelchair Accessible Parking</div>
            </div>
          </div>

          <div class="flex items-center justify-center md:justify-start gap-4">
            <div class="p-3 rounded-2xl bg-amber-100 text-(--brand)">
              <UIcon name="i-lucide-phone-call" class="size-6" />
            </div>
            <div>
              <div class="text-xs uppercase tracking-wider text-stone-500 font-semibold">Direct Contact</div>
              <div class="text-sm font-medium text-stone-900">{{ b?.phone || 'Available on request' }}</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
            <div>
              <UBadge color="amber" variant="subtle" class="mb-4">About SAMS</UBadge>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 mb-6">
                Creating memorable celebrations with personalized attention to detail
              </h2>
              <p class="text-stone-600 text-base sm:text-lg leading-relaxed mb-6">
                Based in Islamabad, SAMS Event Management specializes in bringing your dream events to life. From breathtaking floral arrangements and bespoke event decor to exquisite catering, our experienced team manages every detail with professional care.
              </p>
              <p class="text-stone-600 text-base sm:text-lg leading-relaxed mb-8">
                Clients consistently praise our courteous team, attentive listening, and flawless execution across weddings, engagements, and special family celebrations. We treat your special day like family.
              </p>
              
              <div class="grid grid-cols-2 gap-6 pt-4 border-t border-stone-200">
                <div>
                  <div class="font-serif text-3xl font-bold text-(--brand) mb-1">100%</div>
                  <div class="text-sm text-stone-600">Client Dedication</div>
                </div>
                <div>
                  <div class="font-serif text-3xl font-bold text-(--brand) mb-1">4.8★</div>
                  <div class="text-sm text-stone-600">Google Rating</div>
                </div>
              </div>
            </div>

            <div class="relative">
              <div class="aspect-4/3 rounded-3xl overflow-hidden shadow-2xl bg-stone-100 border border-stone-200">
                <img 
                  v-if="galleryImages[0]" 
                  :src="galleryImages[0]" 
                  alt="SAMS Event Management setup" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                />
              </div>
              <div v-if="galleryImages[1]" class="absolute -bottom-8 -left-8 w-1/2 aspect-square rounded-2xl overflow-hidden shadow-xl hidden sm:block border-4 border-white bg-stone-100">
                <img 
                  :src="galleryImages[1]" 
                  alt="Floral arrangement by SAMS" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <UBadge color="amber" variant="subtle" class="mb-4">Our Expertise</UBadge>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 mb-4">
              Comprehensive Event Solutions
            </h2>
            <p class="text-stone-600 text-lg">
              Tailored services designed to make your celebrations seamless, stunning, and stress-free.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl shadow-xs border border-stone-200 hover:shadow-md transition-shadow">
              <div class="w-12 h-12 rounded-2xl bg-amber-100 text-(--brand) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-party-popper" class="size-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-stone-900 mb-3">Wedding Planning & Coordination</h3>
              <p class="text-stone-600 leading-relaxed">
                Full-service wedding planning from engagement to reception. We handle timeline coordination, vendor management, and seamless day-of execution.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl shadow-xs border border-stone-200 hover:shadow-md transition-shadow">
              <div class="w-12 h-12 rounded-2xl bg-amber-100 text-(--brand) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-flower-2" class="size-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-stone-900 mb-3">Bespoke Decor & Floral Design</h3>
              <p class="text-stone-600 leading-relaxed">
                Stunning flower arrangements, thematic stage setups, lighting, and ambient styling customized precisely to your vision.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl shadow-xs border border-stone-200 hover:shadow-md transition-shadow">
              <div class="w-12 h-12 rounded-2xl bg-amber-100 text-(--brand) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-utensils" class="size-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-stone-900 mb-3">Catering & Hospitality</h3>
              <p class="text-stone-600 leading-relaxed">
                Yummilicious catering services praised by guests, paired with a courteous, professional hospitality team that treats your guests like family.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length > 0" id="gallery" class="py-24 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <UBadge color="amber" variant="subtle" class="mb-4">Portfolio</UBadge>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 mb-4">
              Moments We've Created
            </h2>
            <p class="text-stone-600 text-lg">
              A glimpse into our recent event setups, decor, and client celebrations.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx" 
              class="aspect-4/3 rounded-2xl overflow-hidden shadow-xs border border-stone-200 bg-stone-100 group"
            >
              <img 
                :src="img" 
                referrerpolicy="no-referrer"
                alt="Event management showcase photo" 
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-stone-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
            <div>
              <UBadge color="amber" variant="subtle" class="mb-4">Why SAMS</UBadge>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-white mb-6">
                Why families in Islamabad trust us with their milestone events
              </h2>
              <p class="text-stone-300 text-lg leading-relaxed mb-8">
                Reviewers repeatedly highlight our flawless decor, delicious catering, and professional team that listens attentively to every specification.
              </p>

              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="p-2 rounded-xl bg-amber-500/10 text-amber-400 border border-amber-500/20 mt-1">
                    <UIcon name="i-lucide-check" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-white text-lg">Attentive Specification Listening</h3>
                    <p class="text-stone-400 text-sm mt-1">Our team listens carefully to your specific vision and delivers precisely what we promise.</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="p-2 rounded-xl bg-amber-500/10 text-amber-400 border border-amber-500/20 mt-1">
                    <UIcon name="i-lucide-check" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-white text-lg">Family-Like Care</h3>
                    <p class="text-stone-400 text-sm mt-1">We take care of every single event detail just like a family member would.</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="p-2 rounded-xl bg-amber-500/10 text-amber-400 border border-amber-500/20 mt-1">
                    <UIcon name="i-lucide-check" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-white text-lg">Unforgettable Catering & Decor</h3>
                    <p class="text-stone-400 text-sm mt-1">Guests continue to give compliments long after the event concludes.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-stone-800 p-8 sm:p-12 rounded-3xl border border-stone-700">
              <div class="font-serif text-2xl font-bold text-white mb-6">Ready to plan your celebration?</div>
              <p class="text-stone-300 mb-8 leading-relaxed">
                Contact our team today to discuss your upcoming wedding, engagement, or special event in Islamabad.
              </p>
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton to="#contact" class="bg-(--brand) hover:bg-amber-600 text-white font-medium rounded-xl py-3.5 px-6 justify-center">
                  Send an Enquiry
                </UButton>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl border border-stone-600 text-white hover:bg-stone-700 font-medium transition-colors">
                  <UIcon name="i-lucide-phone" class="size-4 text-amber-400" />
                  <span>{{ b.phone }}</span>
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-24 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <UBadge color="amber" variant="subtle" class="mb-4">Client Feedback</UBadge>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 mb-4">
              Selected Reviews
            </h2>
            <div class="flex items-center justify-center gap-2 text-stone-700">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-500" />
              </div>
              <span class="font-bold text-stone-900">{{ b?.review_rating || '4.8' }}</span>
              <span class="text-stone-500">({{ b?.review_count || 19 }} Google reviews)</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div 
              v-for="(rev, idx) in (b?.user_reviews || [])" 
              :key="idx" 
              class="bg-white p-8 rounded-3xl shadow-xs border border-stone-200 flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center gap-4 mb-6">
                  <img 
                    v-if="rev?.ProfilePicture" 
                    :src="rev.ProfilePicture" 
                    referrerpolicy="no-referrer"
                    :alt="rev?.Name || 'Reviewer'" 
                    class="size-12 rounded-full object-cover border border-stone-200"
                    loading="lazy"
                  />
                  <div v-else class="size-12 rounded-full bg-amber-100 text-(--brand) font-bold flex items-center justify-center">
                    {{ (rev?.Name || 'G').charAt(0) }}
                  </div>
                  <div>
                    <div class="font-semibold text-stone-900">{{ rev?.Name || 'Verified Client' }}</div>
                    <div class="text-xs text-stone-500">{{ rev?.published_at ? new Date(rev.published_at).toLocaleDateString() : 'Recent review' }}</div>
                  </div>
                </div>
                
                <div class="flex text-amber-500 mb-4">
                  <UIcon v-for="i in (rev?.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                </div>

                <p class="text-stone-600 text-sm sm:text-base leading-relaxed italic mb-6">
                  "{{ rev?.Description || rev?.text_original }}"
                </p>
              </div>

              <div class="pt-4 border-t border-stone-100 text-xs text-stone-500 flex items-center justify-between">
                <span>Source: Google Reviews</span>
                <a v-if="rev?.author_url" :href="rev.author_url" target="_blank" rel="noopener noreferrer" class="text-(--brand) hover:underline">
                  View original
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-24 bg-white border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <UBadge color="amber" variant="subtle" class="mb-4">Schedule</UBadge>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 mb-4">
              Opening Hours
            </h2>
            <p class="text-stone-600 text-lg">
              Visit our office or get in touch during our operating hours.
            </p>
          </div>

          <div class="bg-stone-50 border border-stone-200 rounded-3xl p-6 sm:p-10 shadow-xs">
            <div class="divide-y divide-stone-200">
              <div 
                v-for="(times, day) in (b?.open_hours || {})" 
                :key="day" 
                class="py-4 flex items-center justify-between text-base"
                :class="{ 'font-semibold text-(--brand)': day === todayName }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-stone-900">{{ day }}</span>
                  <span v-if="day === todayName" class="px-2 py-0.5 text-xs rounded-full bg-amber-100 text-(--brand)">Today</span>
                </div>
                <div class="text-stone-600">
                  <span v-if="Array.isArray(times) && times.length > 0">{{ times.join(', ') }}</span>
                  <span v-else class="text-stone-400">Closed</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <UBadge color="amber" variant="subtle" class="mb-4">Find Us</UBadge>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 mb-4">
              Our Location
            </h2>
            <p class="text-stone-600 text-lg">
              {{ b?.address || 'Islamabad, Pakistan' }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-3 gap-8 items-stretch">
            <div class="bg-white p-8 rounded-3xl border border-stone-200 shadow-xs flex flex-col justify-between">
              <div>
                <h3 class="font-serif text-xl font-bold text-stone-900 mb-6">Contact & Visit</h3>
                
                <div class="space-y-6 text-stone-600">
                  <div class="flex items-start gap-4">
                    <div class="p-2.5 rounded-xl bg-amber-100 text-(--brand) shrink-0 mt-1">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <div class="font-semibold text-stone-900">Address</div>
                      <div class="text-sm mt-0.5">{{ b?.address || 'Islamabad, Pakistan' }}</div>
                    </div>
                  </div>

                  <div v-if="b?.phone" class="flex items-start gap-4">
                    <div class="p-2.5 rounded-xl bg-amber-100 text-(--brand) shrink-0 mt-1">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <div class="font-semibold text-stone-900">Phone</div>
                      <a :href="`tel:${b.phone}`" class="text-sm mt-0.5 text-(--brand) hover:underline block">{{ b.phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="p-2.5 rounded-xl bg-amber-100 text-(--brand) shrink-0 mt-1">
                      <UIcon name="i-lucide-globe" class="size-5" />
                    </div>
                    <div>
                      <div class="font-semibold text-stone-900">Plus Code</div>
                      <div class="text-sm mt-0.5">{{ b?.plus_code || 'MXXF+R9 Islamabad' }}</div>
                    </div>
                  </div>
                </div>
              </div>

              <div class="pt-8 mt-8 border-t border-stone-100">
                <a 
                  v-if="b?.link" 
                  :href="b.link" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="w-full inline-flex items-center justify-center gap-2 bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl py-3 px-4 transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-2 rounded-3xl overflow-hidden border border-stone-200 shadow-xs h-[450px] bg-stone-100">
              <iframe 
                v-if="b?.latitude && b?.longitude"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                title="Google Maps location"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center text-stone-400">
                Map location available via Google Maps link.
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-white border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <UBadge color="amber" variant="subtle" class="mb-4">FAQ</UBadge>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 mb-4">
              Frequently Asked Questions
            </h2>
            <p class="text-stone-600 text-lg">
              Answers to common questions about our event management and planning services.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-stone-50 border border-stone-200 rounded-2xl p-6 open:bg-white open:shadow-md transition-all">
              <summary class="flex items-center justify-between font-semibold text-stone-900 cursor-pointer list-none">
                <span>How can I book SAMS Event Management for my wedding or event?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-stone-500" />
              </summary>
              <p class="mt-4 text-stone-600 leading-relaxed">
                You can easily get in touch with us by filling out our contact form below, calling us directly at {{ b?.phone || '+92 333 5076249' }}, or visiting our office in E-11, Islamabad.
              </p>
            </details>

            <details class="group bg-stone-50 border border-stone-200 rounded-2xl p-6 open:bg-white open:shadow-md transition-all">
              <summary class="flex items-center justify-between font-semibold text-stone-900 cursor-pointer list-none">
                <span>Do you provide both decor and catering services?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-stone-500" />
              </summary>
              <p class="mt-4 text-stone-600 leading-relaxed">
                Yes! As noted by many of our clients, we specialize in flawless flower arrangements, event decor, and delicious catering that guests remember long after the event.
              </p>
            </details>

            <details class="group bg-stone-50 border border-stone-200 rounded-2xl p-6 open:bg-white open:shadow-md transition-all">
              <summary class="flex items-center justify-between font-semibold text-stone-900 cursor-pointer list-none">
                <span>What are your operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-stone-500" />
              </summary>
              <p class="mt-4 text-stone-600 leading-relaxed">
                We are open Monday through Sunday from 11 AM to 9 PM (and Fridays from 2 PM to 9 PM). Feel free to reach out during these hours for consultations.
              </p>
            </details>

            <details class="group bg-stone-50 border border-stone-200 rounded-2xl p-6 open:bg-white open:shadow-md transition-all">
              <summary class="flex items-center justify-between font-semibold text-stone-900 cursor-pointer list-none">
                <span>Is parking available at your location?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-stone-500" />
              </summary>
              <p class="mt-4 text-stone-600 leading-relaxed">
                Yes, our location features wheelchair accessible parking facilities for visitors.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-start">
            <div>
              <UBadge color="amber" variant="subtle" class="mb-4">Get in Touch</UBadge>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 mb-6">
                Start planning your special event today
              </h2>
              <p class="text-stone-600 text-lg leading-relaxed mb-8">
                Have questions or ready to book? Reach out to our professional team via phone or send us an enquiry using the form.
              </p>

              <div class="space-y-6">
                <div class="flex items-center gap-4">
                  <div class="p-3 rounded-2xl bg-amber-100 text-(--brand)">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs uppercase tracking-wider text-stone-500 font-semibold">Phone</div>
                    <a v-if="b?.phone" :href="`tel:${b.phone}`" class="text-lg font-medium text-stone-900 hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="p-3 rounded-2xl bg-amber-100 text-(--brand)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs uppercase tracking-wider text-stone-500 font-semibold">Address</div>
                    <div class="text-base font-medium text-stone-900">{{ b?.address || 'Islamabad, Pakistan' }}</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 sm:p-10 rounded-3xl border border-stone-200 shadow-xs">
              <h3 class="font-serif text-2xl font-bold text-stone-900 mb-2">Send an Enquiry</h3>
              <p class="text-stone-600 text-sm mb-6">Fill out the form below to open your email client with your message ready to send.</p>

              <form @submit.prevent="handleFormSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="honeypot" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="form-name" class="block text-sm font-medium text-stone-700 mb-2">Your Name *</label>
                  <input 
                    id="form-name"
                    type="text" 
                    required 
                    maxlength="100"
                    v-model="formName"
                    placeholder="Enter your name" 
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900"
                    autocomplete="name"
                  />
                </div>

                <div>
                  <label for="form-email" class="block text-sm font-medium text-stone-700 mb-2">Email Address *</label>
                  <input 
                    id="form-email"
                    type="email" 
                    required 
                    maxlength="254"
                    v-model="formEmail"
                    placeholder="you@example.com" 
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900"
                    autocomplete="email"
                  />
                </div>

                <div>
                  <label for="form-phone" class="block text-sm font-medium text-stone-700 mb-2">Phone Number (Optional)</label>
                  <input 
                    id="form-phone"
                    type="tel" 
                    maxlength="30"
                    v-model="formPhone"
                    placeholder="+92 300 0000000" 
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900"
                    autocomplete="tel"
                  />
                </div>

                <div>
                  <label for="form-message" class="block text-sm font-medium text-stone-700 mb-2">Message *</label>
                  <textarea 
                    id="form-message"
                    required 
                    rows="4" 
                    maxlength="2000"
                    v-model="formMessage"
                    placeholder="Tell us about your event, date, and requirements..." 
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900"
                  ></textarea>
                </div>

                <button 
                  type="submit" 
                  class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl py-4 shadow-xs transition-colors cursor-pointer min-h-[44px]"
                >
                  Send Enquiry via Email
                </button>

                <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 rounded-xl bg-amber-50 text-amber-900 text-sm border border-amber-200">
                  Your email app should have opened. If it did not, contact us directly at <span class="font-semibold">info@sams-events.example</span> or call <span class="font-semibold">{{ b?.phone }}</span>.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
          <div class="md:col-span-2">
            <div class="font-serif text-2xl font-bold text-white mb-4">{{ b?.title || 'SAMS Event Management' }}</div>
            <p class="text-stone-400 text-sm leading-relaxed max-w-md mb-6">
              Professional event planning, stunning decor, and exquisite catering in Islamabad. Creating perfect celebrations just the way you want.
            </p>
            <div class="flex items-center gap-4">
              <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="text-stone-300 hover:text-white text-sm">
                Google Maps Profile
              </a>
            </div>
          </div>

          <div>
            <div class="font-semibold text-white text-sm uppercase tracking-wider mb-4">Quick Links</div>
            <ul class="space-y-3 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
            </ul>
          </div>

          <div>
            <div class="font-semibold text-white text-sm uppercase tracking-wider mb-4">Contact Info</div>
            <ul class="space-y-3 text-sm">
              <li v-if="b?.phone">
                <a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">{{ b.phone }}</a>
              </li>
              <li>{{ b?.address || 'Islamabad, Pakistan' }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 text-xs text-stone-500 flex flex-col sm:flex-row items-center justify-between gap-4">
          <div>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'SAMS Event Management' }}. All rights reserved.</div>
          <div>Professional Event Planning in Islamabad</div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 p-4 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-lg">
      <a 
        v-if="b?.phone" 
        :href="`tel:${b.phone}`" 
        class="flex-1 inline-flex items-center justify-center gap-2 bg-stone-100 hover:bg-stone-200 text-stone-900 font-medium rounded-xl py-3 text-sm min-h-[44px]"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <UButton to="#contact" class="flex-1 justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl py-3 text-sm min-h-[44px]">
        Enquire
      </UButton>
    </div>

  </div>
</template>
