<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

// Single source of truth for business data
const business = {
  title: "SAMS Event Management",
  category: "Event management company",
  categories: ["Event management company"],
  address: "Kfc, Services Society SCHS E 11/3 E-11, Islamabad, 46000, Pakistan",
  complete_address: {
    street: "Kfc",
    borough: "Services Society SCHS E 11/3 E-11",
    city: "Islamabad",
    postal_code: "46000",
    state: "",
    country: "PK"
  },
  phone: "+92 333 5076249",
  latitude: 33.6996148,
  longitude: 72.973387,
  review_count: 19,
  review_rating: 4.8,
  reviews_per_rating: {
    "1": 1,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 18
  },
  open_hours: {
    Monday: ["11 AM–9 PM"],
    Tuesday: ["11 AM–9 PM"],
    Wednesday: ["11 AM–9 PM"],
    Thursday: ["11 AM–9 PM"],
    Friday: ["2–9 PM"],
    Saturday: ["11 AM–9 PM"],
    Sunday: ["11 AM–9 PM"]
  },
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfa4TztBRVRmUWHFTzfFY-waazM40pZWqk_Kp7VtTTTrUPwA5o6arIklvpMZDUE-y9sHBdqF_Czw0ZqoKnMGMrmOPTk7SYCryml-0kuivHTbqytmYCgPggpiGLLuLQKjAH0LGhb=w1200-k-no",
  link: "https://www.google.com/maps/place/SAMS+Event+Management/data=!4m7!3m6!1s0x38dfed62cde230e7:0x661a8b72bf5f7aea!8m2!3d33.6996148!4d72.973387!16s%2Fg%2F11h64fxrrn!19sChIJ5zDizWLt3zgR6npfv3KLGmY?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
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
        "https://lh3.googleusercontent.com/grass-cs/AABkmLd6yRjlxTemHi4mm7m9Ezs19mSDjPAF9CnHoMX5CDy5U_PJe4unL1cIAXrtPflE2epwO_M2OoaNVJ8g8tD8nSfyx4fZO7de5yQV2U5wUOpnC_rkUpJMJ32eDUd-OCqHAheq_dJeGg=w1200-k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcqSHwE0ETLyPkLt65q44RbwW0jr11CDgm9juNM-pc47eIDhIv60kM3XJLTcCJ9Deu6SHTzIIGWnTahMwKIt9llxB_MUO5n89PZKN9HAaS-0IzZJogspKvJ2nVjCfZEAXkfwW5W=w1200-k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLeNnkRCEl1nS1kr5EUK5FWAdZ58Zi-gi6x3y9jT0XqLgd48V9sj0klJuOadFaLfCHR4ngrQ-scEhWxBhnHIFpgMtFeY5LgqlZRUyB-NFA9QL_5S1Uu7Wi-OL3WpIA6S9_qJjecOhw=w1200-k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLf0_aulnJnYOMv1cLJ2Cz1nj-9QDGgZgueg9Q1VmDlo5VPoHlJC1B6TAVT_nGC9-nlKEjcQkicuDRh8Pd-JOewCxPSDmgRwKMKczyNrYjO7yjCMj3jSg-I_f2FuFNZc0OYjB96Kvw=w1200-k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLduoXkrOqKOT5jd3KqCU9S9CfOt12la2aPgKfFmpv3MRXCCXIOUpF4NilJ9RpJnysfc5iRBpCo4Loq10DyuahTGxaHUV73VOmuQL-zBDtTxw38ud8lh1eAkN5poU-3kwYlGBKs8=w1200-k-no"
      ],
      text_original: "I had a best experience with Sams on my wedding. They made everything perfect and amazing the way i always wanted ! Thankyou SAMS  :)",
      published_at: "2019-04-23T11:07:17.030407Z"
    },
    {
      Name: "Ramsha Malik",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXQLN85F-aGbIjTP9kv5ztMK1hFt7h6WCQv9gmag4eh1KHIHcQ=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "It was my sister's wedding and we had chosen SAMS Event Management for decor and catering which definitely was one of the best decisions we had taken. the decor was flawless, beautiful flower arrangement and every detail was taken care of in very professional manner. The food was yummilicious, we still get compliments from guests for that.\n\nTheir team was very courteous, listens to your specifications very attentively and then deliver what they promise.\n\nI would totally recommend them for your wedding, they take care of everything like a family member does.",
      Images: null,
      text_original: "It was my sister's wedding and we had chosen SAMS Event Management for decor and catering which definitely was one of the best decisions we had taken. the decor was flawless, beautiful flower arrangement and every detail was taken care of in very professional manner. The food was yummilicious, we still get compliments from guests for that.\n\nTheir team was very courteous, listens to your specifications very attentively and then deliver what they promise.\n\nI would totally recommend them for your wedding, they take care of everything like a family member does.",
      published_at: "2019-04-23T11:01:17.941139Z"
    },
    {
      Name: "Turfa Mahmood",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVGJlM_t6S3cClWfTHc4cgGUnbwvMyvfz0V-E-LU5jo1lNz02BH=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a specific decor in my mind and Sams Event Management created the exact same thing. Even better.\nFrom My Engagement till the Wedding, they took care of every event like their own. Making everything special for me\nHighly Recommend",
      Images: null,
      text_original: "I had a specific decor in my mind and Sams Event Management created the exact same thing. Even better.\nFrom My Engagement till the Wedding, they took care of every event like their own. Making everything special for me\nHighly Recommend",
      published_at: "2023-09-09T22:07:09.860058Z"
    },
    {
      Name: "Sajjad Hussain",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjW0VbebGEzcYPPMGaNjmvcoXTInIdiWX09dbgEs38lsbDKnVf69=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Perfectly Arranged on my wedding event. Full 100% was given. Thank you Sam's event management",
      Images: null,
      text_original: "Perfectly Arranged on my wedding event. Full 100% was given. Thank you Sam's event management",
      published_at: "2022-08-28T14:24:18.380882Z"
    },
    {
      Name: "Rak Raoimranzafar",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKoA-cmafVAaLxTw299GMHqUXZu0NIPDUEbG33fBD0zlChEKg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Brilliant experience on my brother's wedding..must book them for your events.",
      Images: null,
      text_original: "Brilliant experience on my brother's wedding..must book them for your events.",
      published_at: "2019-04-23T14:10:42.79534Z"
    }
  ]
}

// SEO metadata setup
useSeoMeta({
  title: `${business.title} | Event Management Company in Islamabad`,
  description: `${business.title} is a 4.8-star rated event management company in Islamabad (E-11). Specializing in wedding decor, flower arrangements, and catering services.`,
  ogTitle: `${business.title} | Event Management Company in Islamabad`,
  ogDescription: `${business.title} is a 4.8-star rated event management company in Islamabad (E-11). Specializing in wedding decor, flower arrangements, and catering services.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | Event Management Company in Islamabad`,
  twitterDescription: `${business.title} is a 4.8-star rated event management company in Islamabad (E-11). Specializing in wedding decor, flower arrangements, and catering services.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image Declarations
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
    name: business.title,
    category: business.category,
    address: {
      streetAddress: business.complete_address.borough,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

// Brand dynamic color configuration (Rose/Emerald luxury event palette)
const brandStyles = {
  '--brand': '#9f1239',       // rose-800 for high contrast white text
  '--brand-dark': '#881337',  // rose-900 hover
  '--brand-soft': '#fff1f2',  // rose-50 light background
  '--brand-ink': '#881337'    // rose-900 text
}

// State & Hydration Safe logic
const isMobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const expandedReviews = ref<Record<number, boolean>>({})
const imageErrors = ref<Record<string, boolean>>({})

onMounted(() => {
  try {
    const day = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone
    }).format(new Date())
    todayDay.value = day
  } catch {
    todayDay.value = null
  }

  const handleKeyDown = (e: KeyboardEvent) => {
    if (e.key === 'Escape' && isMobileMenuOpen.value) {
      isMobileMenuOpen.value = false
    }
  }
  window.addEventListener('keydown', handleKeyDown)
})

const handleImageError = (url: string) => {
  imageErrors.value[url] = true
}

const formattedPhone = computed(() => {
  return business.phone.replace(/[^\d+]/g, '')
})

const formattedAddress = computed(() => {
  const parts = [
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code,
    'Pakistan'
  ].filter(Boolean)
  return parts.join(', ')
})

const mapsDirectionsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
})

const mapsEmbedUrl = computed(() => {
  return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
})

// Gallery collection from reviews + thumbnail
const galleryItems = computed(() => {
  const items: Array<{ url: string; alt: string; source: string }> = []

  if (business.thumbnail && !imageErrors.value[business.thumbnail]) {
    items.push({
      url: business.thumbnail,
      alt: `${business.title} - ${business.category}`,
      source: 'Business Overview'
    })
  }

  for (const review of business.user_reviews) {
    if (review.Images && Array.isArray(review.Images)) {
      for (const imgUrl of review.Images) {
        if (imgUrl && !imageErrors.value[imgUrl]) {
          items.push({
            url: imgUrl,
            alt: `Photo shared by ${review.Name} on Google Review`,
            source: `Photo shared by ${review.Name}`
          })
        }
      }
    }
  }
  return items.slice(0, 6)
})

// Enabled features/about options
const enabledAttributes = computed(() => {
  const list: string[] = []
  for (const group of business.about) {
    for (const opt of group.options) {
      if (opt.enabled) {
        list.push(opt.name)
      }
    }
  }
  return list
})

// Offerings based on reviewer evidence (Tier 2 facts)
const offerings = [
  {
    title: "Wedding & Engagement Decor",
    description: "Tailored flower arrangements, theme setups, and stage decorations crafted carefully for weddings and engagements."
  },
  {
    title: "Event Catering",
    description: "Quality catering services offering a variety of menus praised by event guests and family members."
  },
  {
    title: "Complete Event Management",
    description: "End-to-end coordination and execution handling decor, logistics, and hospitality with high attention to detail."
  }
]

// Date formatter for reviews
const formatReviewDate = (isoString: string) => {
  if (!isoString) return ''
  try {
    const date = new Date(isoString)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(date)
  } catch {
    return ''
  }
}

const toggleReviewExpand = (index: number) => {
  expandedReviews.value[index] = !expandedReviews.value[index]
}
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-stone-50 text-stone-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip to main content -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand) focus:rounded-sm shadow-md"
    >
      Skip to main content
    </a>

    <!-- Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-stone-200">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#hero" class="text-xl font-semibold tracking-tight text-stone-950 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">
          {{ business.title }}
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-700">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Services</a>
          <a v-if="galleryItems.length > 0" href="#gallery" class="hover:text-(--brand-ink) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Hours</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Location</a>
        </nav>

        <!-- Header Call CTA -->
        <div class="hidden sm:flex items-center gap-3">
          <a
            :href="`tel:${formattedPhone}`"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-sm font-medium text-sm text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand) shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2.5 rounded-sm text-stone-700 hover:text-stone-950 hover:bg-stone-100 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="isMobileMenuOpen = !isMobileMenuOpen"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-stone-200 bg-white px-4 pt-3 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block py-2 text-base font-medium text-stone-800 hover:text-(--brand-ink)"
          @click="isMobileMenuOpen = false"
        >
          About
        </a>
        <a
          href="#services"
          class="block py-2 text-base font-medium text-stone-800 hover:text-(--brand-ink)"
          @click="isMobileMenuOpen = false"
        >
          Services
        </a>
        <a
          v-if="galleryItems.length > 0"
          href="#gallery"
          class="block py-2 text-base font-medium text-stone-800 hover:text-(--brand-ink)"
          @click="isMobileMenuOpen = false"
        >
          Gallery
        </a>
        <a
          href="#reviews"
          class="block py-2 text-base font-medium text-stone-800 hover:text-(--brand-ink)"
          @click="isMobileMenuOpen = false"
        >
          Reviews
        </a>
        <a
          href="#hours"
          class="block py-2 text-base font-medium text-stone-800 hover:text-(--brand-ink)"
          @click="isMobileMenuOpen = false"
        >
          Hours
        </a>
        <a
          href="#location"
          class="block py-2 text-base font-medium text-stone-800 hover:text-(--brand-ink)"
          @click="isMobileMenuOpen = false"
        >
          Location
        </a>
        <div class="pt-2">
          <a
            :href="`tel:${formattedPhone}`"
            class="flex items-center justify-center gap-2 w-full py-3 rounded-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors text-center"
            @click="isMobileMenuOpen = false"
          >
            <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="hero" class="scroll-mt-24 bg-white border-b border-stone-200 py-12 sm:py-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="size-3.5" aria-hidden="true" />
                <span>{{ business.category }} · Islamabad</span>
              </div>

              <h1 class="text-4xl sm:text-5xl font-serif font-bold text-stone-950 tracking-tight text-balance leading-tight">
                {{ business.title }}
              </h1>

              <p class="text-lg text-stone-600 leading-relaxed max-w-2xl text-pretty">
                Professional event management, customized wedding decor, flower arrangements, and catering services located in Sector E-11/3, Islamabad.
              </p>

              <!-- Rating Badge -->
              <div class="flex items-center gap-3 pt-1">
                <div class="flex items-center text-amber-500" aria-label="Rating: 4.8 out of 5 stars">
                  <UIcon name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
                </div>
                <span class="font-bold text-stone-900 text-base">{{ business.review_rating }}</span>
                <span class="text-stone-400">·</span>
                <a href="#reviews" class="text-stone-600 underline hover:text-(--brand-ink) text-sm font-medium">
                  {{ business.review_count }} Google Reviews
                </a>
              </div>

              <!-- Action Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-3">
                <a
                  :href="`tel:${formattedPhone}`"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-sm font-medium text-base text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand) shadow-xs"
                >
                  <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  <span>Call {{ business.phone }}</span>
                </a>
                <a
                  :href="mapsDirectionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-sm font-medium text-base text-stone-800 bg-stone-100 hover:bg-stone-200 transition-colors border border-stone-200 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-stone-400"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-stone-600" aria-hidden="true" />
                  <span>Get Directions</span>
                </a>
              </div>
            </div>

            <!-- Hero Image Preview -->
            <div class="lg:col-span-5">
              <div v-if="business.thumbnail && !imageErrors[business.thumbnail]" class="relative rounded-lg overflow-hidden border border-stone-200 shadow-md bg-stone-100 aspect-4/3">
                <img
                  :src="business.thumbnail"
                  :alt="`${business.title} - Event Decor Preview`"
                  width="600"
                  height="450"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  class="w-full h-full object-cover"
                  @error="handleImageError(business.thumbnail)"
                />
              </div>
              <div v-else class="rounded-lg border border-stone-200 bg-(--brand-soft) p-8 text-center space-y-3">
                <UIcon name="i-lucide-sparkles" class="size-12 text-(--brand-ink) mx-auto" aria-hidden="true" />
                <h3 class="font-serif font-semibold text-lg text-stone-900">SAMS Event Management</h3>
                <p class="text-sm text-stone-600">Services Society SCHS E 11/3 E-11, Islamabad</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-stone-900 text-stone-100 py-6">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left divide-y md:divide-y-0 md:divide-x divide-stone-800">
            <div class="pt-4 md:pt-0 md:px-4 first:pt-0">
              <div class="text-xs text-stone-400 font-medium uppercase tracking-wider">Rating</div>
              <div class="text-xl font-bold text-white mt-1 flex items-center justify-center md:justify-start gap-1">
                <span>{{ business.review_rating }} / 5.0</span>
                <UIcon name="i-lucide-star" class="size-4 text-amber-400 fill-current" aria-hidden="true" />
              </div>
            </div>
            <div class="pt-4 md:pt-0 md:px-4">
              <div class="text-xs text-stone-400 font-medium uppercase tracking-wider">Location</div>
              <div class="text-base font-semibold text-white mt-1 truncate">E-11/3, Islamabad</div>
            </div>
            <div class="pt-4 md:pt-0 md:px-4">
              <div class="text-xs text-stone-400 font-medium uppercase tracking-wider">Today's Schedule</div>
              <div class="text-base font-semibold text-white mt-1">
                <span v-if="todayDay && business.open_hours[todayDay as keyof typeof business.open_hours]">
                  {{ business.open_hours[todayDay as keyof typeof business.open_hours][0] }}
                </span>
                <span v-else>11 AM – 9 PM</span>
              </div>
            </div>
            <div class="pt-4 md:pt-0 md:px-4">
              <div class="text-xs text-stone-400 font-medium uppercase tracking-wider">Parking</div>
              <div class="text-base font-semibold text-white mt-1">Wheelchair Accessible</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-stone-50 border-b border-stone-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) uppercase tracking-wider">
                <UIcon name="i-lucide-info" class="size-4" aria-hidden="true" />
                <span>About Our Services</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-950 tracking-tight">
                Dedicated Event Planning & Decor in Islamabad
              </h2>
              <p class="text-stone-600 leading-relaxed text-pretty">
                SAMS Event Management provides specialized planning, decor design, and catering services for weddings, engagements, and special occasions. Located in Services Society SCHS E 11/3, our team handles event details attentively to deliver seamless celebrations.
              </p>

              <!-- Attributes & Features List -->
              <div class="pt-2 space-y-3">
                <div v-for="(attr, idx) in enabledAttributes" :key="idx" class="flex items-center gap-3 text-stone-800 font-medium">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" aria-hidden="true" />
                  </div>
                  <span>{{ attr }}</span>
                </div>
                <div class="flex items-center gap-3 text-stone-800 font-medium">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" aria-hidden="true" />
                  </div>
                  <span>Weddings, Engagements & Family Celebrations</span>
                </div>
              </div>
            </div>

            <!-- Verified Review Highlight Box -->
            <div class="lg:col-span-6">
              <div class="bg-white p-8 rounded-lg border border-stone-200 shadow-xs space-y-6">
                <div class="flex items-center justify-between border-b border-stone-100 pb-4">
                  <div class="flex items-center gap-2">
                    <UIcon name="i-lucide-quote" class="size-6 text-(--brand-ink)" aria-hidden="true" />
                    <span class="font-semibold text-stone-900 text-sm">Guest Feedback</span>
                  </div>
                  <div class="flex items-center text-amber-500">
                    <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                    <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                    <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                    <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                    <UIcon name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                  </div>
                </div>
                <blockquote class="text-stone-700 italic leading-relaxed">
                  "I had a specific decor in my mind and Sams Event Management created the exact same thing. Even better. From My Engagement till the Wedding, they took care of every event like their own."
                </blockquote>
                <div class="text-xs text-stone-500 font-medium uppercase tracking-wider">
                  — Turfa Mahmood (Google Reviewer)
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-white border-b border-stone-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-950 tracking-tight">
              Event Management Offerings
            </h2>
            <p class="text-stone-600 text-base">
              Services tailored to guest specifications, verified through client feedback.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div v-for="(item, index) in offerings" :key="index" class="p-8 rounded-lg bg-stone-50 border border-stone-200 space-y-4 hover:border-stone-300 transition-colors">
              <div class="size-12 rounded-sm bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon :name="index === 0 ? 'i-lucide-flower-2' : index === 1 ? 'i-lucide-utensils' : 'i-lucide-calendar-check'" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-serif font-semibold text-stone-900">{{ item.title }}</h3>
              <p class="text-stone-600 text-sm leading-relaxed">{{ item.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section (Photos from Guest Reviews) -->
      <section v-if="galleryItems.length > 0" id="gallery" class="scroll-mt-24 py-16 sm:py-24 bg-stone-50 border-b border-stone-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-4">
            <div>
              <div class="text-sm font-semibold text-(--brand-ink) uppercase tracking-wider mb-2">Event Showcase</div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-950 tracking-tight">
                Photos Shared by Guests on Google
              </h2>
            </div>
            <p class="text-sm text-stone-500 max-w-xs">
              Real event setups and decor snapshots submitted by Google reviewers.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(img, idx) in galleryItems"
              :key="idx"
              class="group relative rounded-lg overflow-hidden border border-stone-200 bg-stone-200 aspect-4/3 shadow-xs"
            >
              <img
                :src="img.url"
                :alt="img.alt"
                width="400"
                height="300"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-103"
                @error="handleImageError(img.url)"
              />
              <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/80 via-black/40 to-transparent p-4 text-white text-xs font-medium opacity-95">
                {{ img.source }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section class="py-16 sm:py-24 bg-white border-b border-stone-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-950 tracking-tight">
              Why Clients Recommend SAMS
            </h2>
            <p class="text-stone-600 text-base">Key themes highlighted across customer reviews on Google.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-6 rounded-lg border border-stone-200 bg-stone-50 space-y-3">
              <div class="flex items-center gap-2 text-(--brand-ink) font-semibold text-base">
                <UIcon name="i-lucide-check-circle-2" class="size-5" aria-hidden="true" />
                <span>Attentive Decor Execution</span>
              </div>
              <blockquote class="text-sm text-stone-600 italic">
                "The decor was flawless, beautiful flower arrangement and every detail was taken care of in very professional manner."
              </blockquote>
              <div class="text-xs text-stone-500 font-medium">— Ramsha Malik</div>
            </div>

            <div class="p-6 rounded-lg border border-stone-200 bg-stone-50 space-y-3">
              <div class="flex items-center gap-2 text-(--brand-ink) font-semibold text-base">
                <UIcon name="i-lucide-check-circle-2" class="size-5" aria-hidden="true" />
                <span>Courteous Staff</span>
              </div>
              <blockquote class="text-sm text-stone-600 italic">
                "Their team was very courteous, listens to your specifications very attentively and then deliver what they promise."
              </blockquote>
              <div class="text-xs text-stone-500 font-medium">— Ramsha Malik</div>
            </div>

            <div class="p-6 rounded-lg border border-stone-200 bg-stone-50 space-y-3">
              <div class="flex items-center gap-2 text-(--brand-ink) font-semibold text-base">
                <UIcon name="i-lucide-check-circle-2" class="size-5" aria-hidden="true" />
                <span>Guest Satisfaction</span>
              </div>
              <blockquote class="text-sm text-stone-600 italic">
                "They made everything perfect and amazing the way i always wanted !"
              </blockquote>
              <div class="text-xs text-stone-500 font-medium">— Tashifa Muneeb</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-stone-50 border-b border-stone-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Rating Breakdown Column -->
            <div class="lg:col-span-4 bg-white p-8 rounded-lg border border-stone-200 space-y-6">
              <h2 class="text-2xl font-serif font-bold text-stone-950">Customer Rating</h2>
              
              <div class="flex items-baseline gap-3">
                <span class="text-5xl font-bold text-stone-950 tracking-tight">{{ business.review_rating }}</span>
                <span class="text-stone-500 text-sm">out of 5</span>
              </div>

              <div class="flex items-center text-amber-500" aria-label="4.8 out of 5 stars">
                <UIcon name="i-lucide-star" class="size-6 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-6 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-6 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-6 fill-current" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-6 fill-current" aria-hidden="true" />
              </div>

              <p class="text-sm text-stone-600">
                Based on {{ business.review_count }} verified reviews on Google Maps.
              </p>

              <!-- Rating Distribution Bar Chart -->
              <div class="space-y-2 pt-4 border-t border-stone-100">
                <div v-for="star in [5, 4, 3, 2, 1]" :key="star" class="flex items-center text-xs gap-3">
                  <span class="w-12 font-medium text-stone-600">{{ star }} stars</span>
                  <div class="flex-1 h-2 rounded-full bg-stone-100 overflow-hidden">
                    <div
                      class="h-full bg-amber-400"
                      :style="{ width: `${((business.reviews_per_rating[star.toString() as keyof typeof business.reviews_per_rating] || 0) / business.review_count) * 100}%` }"
                    ></div>
                  </div>
                  <span class="w-6 text-right text-stone-500">
                    {{ business.reviews_per_rating[star.toString() as keyof typeof business.reviews_per_rating] || 0 }}
                  </span>
                </div>
              </div>

              <div class="pt-4">
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) hover:underline"
                >
                  <span>View all reviews on Google</span>
                  <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
                </a>
              </div>
            </div>

            <!-- Review Cards List -->
            <div class="lg:col-span-8 space-y-6">
              <h3 class="text-xl font-serif font-bold text-stone-900 mb-6">Selected Guest Reviews</h3>

              <div v-for="(review, index) in business.user_reviews" :key="index" class="bg-white p-6 rounded-lg border border-stone-200 shadow-xs space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="review.ProfilePicture && !imageErrors[review.ProfilePicture]"
                      :src="review.ProfilePicture"
                      :alt="review.Name"
                      width="40"
                      height="40"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      class="size-10 rounded-full object-cover bg-stone-100 border border-stone-200"
                      @error="handleImageError(review.ProfilePicture)"
                    />
                    <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center text-sm border border-stone-200">
                      {{ review.Name.charAt(0) }}
                    </div>

                    <div>
                      <h4 class="font-semibold text-stone-950 text-base leading-tight">{{ review.Name }}</h4>
                      <p class="text-xs text-stone-500">{{ formatReviewDate(review.published_at) }}</p>
                    </div>
                  </div>

                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="s in review.Rating" :key="s" name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                  </div>
                </div>

                <p
                  class="text-stone-700 text-sm leading-relaxed whitespace-pre-line"
                  :class="{ 'line-clamp-3': !expandedReviews[index] && review.text_original.length > 200 }"
                >
                  {{ review.text_original }}
                </p>

                <button
                  v-if="review.text_original.length > 200"
                  type="button"
                  class="text-xs font-semibold text-(--brand-ink) hover:underline focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
                  @click="toggleReviewExpand(index)"
                >
                  {{ expandedReviews[index] ? 'Show less' : 'Read full review' }}
                </button>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="scroll-mt-24 py-16 sm:py-24 bg-white border-b border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-xl mx-auto mb-12 space-y-3">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-950 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-stone-600 text-sm">
              Current operating schedule for office appointments and consultations.
            </p>
          </div>

          <div class="bg-stone-50 rounded-lg border border-stone-200 overflow-hidden max-w-2xl mx-auto">
            <div class="divide-y divide-stone-200">
              <div
                v-for="(times, dayName) in business.open_hours"
                :key="dayName"
                class="flex items-center justify-between px-6 py-4 text-sm transition-colors"
                :class="{ 'bg-(--brand-soft) font-semibold text-(--brand-ink)': todayDay === dayName }"
              >
                <div class="flex items-center gap-2">
                  <span class="text-stone-900 font-medium" :class="{ 'text-(--brand-ink) font-bold': todayDay === dayName }">
                    {{ dayName }}
                  </span>
                  <UBadge v-if="todayDay === dayName" size="xs" color="neutral" variant="subtle">Today</UBadge>
                </div>
                <div class="text-stone-700">
                  {{ times.join(', ') }}
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us & Location Section -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-24 bg-stone-50 border-b border-stone-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) uppercase tracking-wider">
                <UIcon name="i-lucide-map-pin" class="size-4" aria-hidden="true" />
                <span>Visit Our Office</span>
              </div>
              <h2 class="text-3xl font-serif font-bold text-stone-950 tracking-tight">
                Our Location in Islamabad
              </h2>

              <div class="space-y-4 text-stone-700 text-sm leading-relaxed">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <strong class="block text-stone-950 font-semibold mb-0.5">Address</strong>
                    <span>{{ formattedAddress }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <strong class="block text-stone-950 font-semibold mb-0.5">Phone</strong>
                    <a :href="`tel:${formattedPhone}`" class="hover:text-(--brand-ink) underline font-medium">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a
                  :href="mapsDirectionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-5 py-3 rounded-sm font-medium text-sm text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
                  <span>Get Driving Directions</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7">
              <div class="rounded-lg border border-stone-200 overflow-hidden shadow-xs bg-stone-200 aspect-16/10">
                <iframe
                  :src="mapsEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing location of ${business.title}`"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Contact CTA Block -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-stone-900 text-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-8">
          <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight">
            Plan Your Next Event With SAMS
          </h2>
          <p class="text-stone-300 max-w-xl mx-auto text-base">
            Contact our team directly to discuss your wedding, decor preferences, or catering requirements.
          </p>

          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-4">
            <a
              :href="`tel:${formattedPhone}`"
              class="inline-flex items-center justify-center gap-2 w-full sm:w-auto px-8 py-4 rounded-sm font-medium text-base text-stone-950 bg-white hover:bg-stone-100 transition-colors shadow-sm"
            >
              <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" aria-hidden="true" />
              <span>Call {{ business.phone }}</span>
            </a>
            <a
              :href="business.link"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center justify-center gap-2 w-full sm:w-auto px-8 py-4 rounded-sm font-medium text-base text-white border border-stone-700 hover:bg-stone-800 transition-colors"
            >
              <UIcon name="i-lucide-map-pin" class="size-5 text-stone-400" aria-hidden="true" />
              <span>View on Google Maps</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-950 text-stone-400 py-12 border-t border-stone-800 text-sm">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="flex flex-col md:flex-row items-start md:items-center justify-between gap-6 border-b border-stone-800 pb-8">
          <div>
            <span class="text-lg font-serif font-bold text-white block">{{ business.title }}</span>
            <span class="text-xs text-stone-400 mt-1 block">{{ business.category }} · {{ formattedAddress }}</span>
          </div>

          <div class="flex flex-wrap items-center gap-6 text-stone-300 font-medium">
            <a href="#about" class="hover:text-white transition-colors">About</a>
            <a href="#services" class="hover:text-white transition-colors">Services</a>
            <a href="#reviews" class="hover:text-white transition-colors">Reviews</a>
            <a href="#hours" class="hover:text-white transition-colors">Hours</a>
            <a href="#location" class="hover:text-white transition-colors">Location</a>
          </div>
        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-stone-400">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Services Society SCHS E 11/3 E-11, Islamabad, Pakistan</p>
        </div>
      </div>
    </footer>
  </div>
</template>
