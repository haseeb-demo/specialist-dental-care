<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {})

// Helper functions for safe data normalization
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// Business data computed properties
const title = computed(() => cleanString(b.value?.title) || 'Specialist Dental Care')
const category = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const description = computed(() => cleanString(b.value?.description) || 'Professional and compassionate dental care tailored to your comfort and health in a modern clinical environment.')
const phone = computed(() => cleanString(b.value?.phone) || '+92 333 2011688')
const rawEmail = computed(() => safeArray<string>(b.value?.emails)?.[0] || '')
const email = computed(() => cleanString(rawEmail.value) || 'info@specialistdental.example')
const website = computed(() => cleanString(b.value?.web_site) || '#')
const rating = computed(() => safeNumber(b.value?.review_rating) || 4.9)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 55)

const addr = computed(() => b.value?.complete_address || {})
const fullAddress = computed(() => {
  const parts = [
    cleanString(addr.value?.street),
    cleanString(addr.value?.borough),
    cleanString(addr.value?.city),
    cleanString(addr.value?.postal_code),
    cleanString(addr.value?.country)
  ].filter(Boolean)
  return parts.length ? parts.join(', ') : cleanString(b.value?.address) || 'Karachi, Pakistan'
})

const lat = computed(() => safeNumber(b.value?.latitude) || 24.8074517)
const lng = computed(() => safeNumber(b.value?.longtitude ?? b.value?.longitude) || 67.038364)
const mapsEmbedUrl = computed(() => `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=15&output=embed`)
const mapsExternalUrl = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${lat.value},${lng.value}`)

const imagesList = computed(() => {
  const imgs = safeArray<string>(b.value?.images)
  const thumb = cleanString(b.value?.thumbnail)
  const combined = [...imgs, ...(thumb ? [thumb] : [])]
  return Array.from(new Set(combined.map(i => cleanString(i)))).filter(Boolean)
})

const reviewsList = computed(() => {
  const reviews = safeArray<Record<string, unknown>>(b.value?.user_reviews)
  return reviews.filter(r => {
    const text = cleanString(r?.text_original || r?.text_translated || r?.Description)
    return text.length > 0
  })
})

const openHoursMap = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return null
  return oh as Record<string, string[]>
})

const todayName = ref('')
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    todayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = days[new Date().getDay()] || ''
  }
})

// Navigation & Mobile Menu state
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

// Contact Form State & Logic
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // Honeypot
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function handleContactSubmit() {
  formErrorMsg.value = ''
  
  if (formWebsite.value.trim() !== '') {
    // Honeypot triggered, fail silently with success message
    formStatus.value = 'success'
    return
  }

  const name = formName.value.trim()
  const mail = formEmail.value.trim()
  const msg = formMessage.value.trim()
  const ph = formPhone.value.trim()

  if (!name) {
    formErrorMsg.value = 'Please enter your name.'
    formStatus.value = 'error'
    return
  }
  if (name.length > 100) {
    formErrorMsg.value = 'Name must be under 100 characters.'
    formStatus.value = 'error'
    return
  }
  if (!mail || !mail.includes('@') || mail.length > 254) {
    formErrorMsg.value = 'Please enter a valid email address.'
    formStatus.value = 'error'
    return
  }
  if (!msg) {
    formErrorMsg.value = 'Please enter a message.'
    formStatus.value = 'error'
    return
  }
  if (msg.length > 2000) {
    formErrorMsg.value = 'Message must be under 2000 characters.'
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const bodyText = encodeURIComponent(`Name: ${name}\nEmail: ${mail}\nPhone: ${ph || 'Not provided'}\n\nMessage:\n${msg}`)
  const mailtoLink = `mailto:${email.value}?subject=${subject}&body=${bodyText}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMsg.value = 'Unable to open email client automatically. Please contact us directly.'
  }
}

// SEO & Metadata setup
const currentLang = 'en'
useHead({
  htmlAttrs: {
    lang: currentLang,
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${title.value} | ${category.value} in ${addr.value?.city || 'Karachi'}`,
  description: description.value,
  ogTitle: `${title.value} | ${category.value}`,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | ${category.value}`,
  twitterDescription: description.value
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
  defineWebPage({
    name: title.value
  }),
  defineWebSite({
    name: title.value
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: title.value,
    image: imagesList.value[0] || undefined,
    telephone: phone.value,
    email: email.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: addr.value?.street || '',
      addressLocality: addr.value?.city || 'Karachi',
      postalCode: addr.value?.postal_code || '',
      addressCountry: addr.value?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lng.value
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  })
])
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    
    <!-- Skip to content link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-cyan-800">
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2.5 font-bold text-xl tracking-tight text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-cyan-600 rounded-lg p-1">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-semibold text-lg shadow-xs">
            <UIcon name="i-lucide-activity" class="size-5" />
          </div>
          <span>{{ title }}</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600" aria-label="Main Navigation">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-zinc-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-zinc-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-zinc-900 transition-colors">FAQ</a>
        </nav>

        <!-- Desktop Action -->
        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-zinc-700 hover:text-cyan-700 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
            <span>{{ phone }}</span>
          </a>
          <UButton to="#contact" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl px-5 py-2.5 shadow-xs transition-all">
            Book Consultation
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMobileMenu" 
          type="button" 
          class="md:hidden p-2 rounded-xl text-zinc-700 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu" 
        class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <nav class="flex flex-col space-y-3 pt-2 text-base font-medium text-zinc-700" aria-label="Mobile Navigation">
          <a href="#about" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-zinc-50">About</a>
          <a href="#services" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-zinc-50">Services</a>
          <a href="#reviews" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-zinc-50">Reviews</a>
          <a href="#hours" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-zinc-50">Hours</a>
          <a href="#location" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-zinc-50">Location</a>
          <a href="#faq" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-zinc-50">FAQ</a>
        </nav>
        <div class="pt-4 border-t border-zinc-100 flex flex-col gap-3">
          <a :href="`tel:${phone}`" class="flex items-center gap-2.5 px-3 py-2 text-sm font-semibold text-zinc-900 bg-zinc-50 rounded-xl">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
            <span>{{ phone }}</span>
          </a>
          <UButton to="#contact" @click="closeMobileMenu" block class="bg-(--brand) text-white font-medium rounded-xl py-3 justify-center">
            Book Consultation
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 md:pt-20 md:pb-28 overflow-hidden bg-gradient-to-b from-cyan-50/60 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="size-3.5" />
                <span>{{ category }} in {{ addr?.city || 'Karachi' }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance leading-tight">
                {{ title }}
              </h1>
              
              <p class="text-lg sm:text-xl text-zinc-600 text-pretty max-w-2xl font-normal leading-relaxed">
                {{ description }}
              </p>

              <!-- Ratings Badge -->
              <div v-if="rating" class="flex flex-wrap items-center gap-3 pt-2">
                <div class="flex items-center gap-1 bg-amber-50 text-amber-900 px-3 py-1.5 rounded-xl border border-amber-200/60 font-semibold text-sm">
                  <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
                  <span>{{ rating.toFixed(1) }}</span>
                </div>
                <span class="text-sm text-zinc-500 font-medium">
                  Based on <strong class="text-zinc-900">{{ reviewCount }}</strong> verified patient reviews
                </span>
              </div>

              <!-- CTAs -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <UButton to="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl px-8 py-4 shadow-sm justify-center">
                  Book an Appointment
                </UButton>
                <UButton to="#services" variant="outline" size="xl" color="neutral" class="rounded-xl px-8 py-4 justify-center border-zinc-200 text-zinc-700 hover:bg-zinc-50 font-semibold">
                  Explore Services
                </UButton>
              </div>

              <!-- Key assurance points -->
              <div class="grid grid-cols-2 sm:grid-cols-3 gap-4 pt-6 border-t border-zinc-200/60 text-xs sm:text-sm text-zinc-600 font-medium">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-600 shrink-0" />
                  <span>Experienced Practitioners</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-600 shrink-0" />
                  <span>Hygienic Environment</span>
                </div>
                <div class="flex items-center gap-2 col-span-2 sm:col-span-1">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-600 shrink-0" />
                  <span>Patient-Centered Care</span>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 bg-gradient-to-r from-cyan-600 to-sky-400 rounded-3xl opacity-10 blur-xl"></div>
                <div class="relative rounded-3xl overflow-hidden shadow-2xl border border-zinc-100 bg-zinc-100 aspect-4/3 sm:aspect-square">
                  <img 
                    v-if="imagesList[0]" 
                    :src="imagesList[0]" 
                    :alt="title" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center bg-zinc-50 text-zinc-400 p-8 text-center">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-cyan-600 mb-3" />
                    <span class="font-medium text-zinc-700 text-base">{{ title }}</span>
                    <span class="text-xs text-zinc-500 mt-1">{{ category }}</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-zinc-200 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1 p-4 rounded-2xl bg-zinc-50/50">
              <div class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Rating</div>
              <div class="text-2xl font-bold text-zinc-900 flex items-center justify-center gap-1.5">
                <UIcon name="i-lucide-star" class="size-5 text-amber-500 fill-amber-500" />
                <span>{{ rating }} / 5.0</span>
              </div>
            </div>
            <div class="space-y-1 p-4 rounded-2xl bg-zinc-50/50">
              <div class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Total Reviews</div>
              <div class="text-2xl font-bold text-zinc-900">{{ reviewCount }} Verified</div>
            </div>
            <div class="space-y-1 p-4 rounded-2xl bg-zinc-50/50">
              <div class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Specialty</div>
              <div class="text-xl font-bold text-zinc-900 truncate px-2">{{ category }}</div>
            </div>
            <div class="space-y-1 p-4 rounded-2xl bg-zinc-50/50">
              <div class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Location</div>
              <div class="text-xl font-bold text-zinc-900 truncate px-2">{{ addr?.city || 'Karachi' }}</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                About Our Practice
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Dedicated to your oral health and comfortable smile
              </h2>

              <p class="text-base sm:text-lg text-zinc-600 leading-relaxed font-normal">
                {{ description || `${title} provides professional dental services in ${addr?.city || 'Karachi'}. Our practice focuses on delivering patient-centered dental solutions with meticulous attention to comfort, hygiene, and clinical excellence.` }}
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-cyan-100 text-cyan-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Patient-Centered Approach</h3>
                    <p class="text-sm text-zinc-600">Patients consistently highlight our patient-first attitude, clear explanations, and gentle treatment approach.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-cyan-100 text-cyan-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Clean & Professional Environment</h3>
                    <p class="text-sm text-zinc-600">Our clinic maintains strict hygiene standards to ensure a safe, calm, and reassuring experience.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-cyan-100 text-cyan-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Convenient Location</h3>
                    <p class="text-sm text-zinc-600">Located at {{ fullAddress }}. Easily accessible for regular checkups and emergency treatments.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Secondary Image Grid -->
            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="rounded-3xl overflow-hidden shadow-lg bg-zinc-100 aspect-4/3">
                  <img 
                    v-if="imagesList[1]" 
                    :src="imagesList[1]" 
                    alt="Clinic interior" 
                    class="w-full h-full object-cover"
                    loading="lazy"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex items-center justify-center bg-cyan-50 text-cyan-700">
                    <UIcon name="i-lucide-shield-plus" class="size-12" />
                  </div>
                </div>
                <div class="rounded-3xl bg-(--brand-soft) p-8 flex flex-col justify-center text-(--brand-ink) space-y-2">
                  <div class="text-3xl font-bold">{{ reviewCount }}+</div>
                  <div class="text-sm font-medium">Satisfied Patients & Reviews</div>
                </div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="rounded-3xl bg-zinc-900 text-white p-8 flex flex-col justify-center space-y-2">
                  <div class="text-3xl font-bold text-cyan-400">{{ rating }}★</div>
                  <div class="text-sm font-medium text-zinc-300">Overall Patient Rating</div>
                </div>
                <div class="rounded-3xl overflow-hidden shadow-lg bg-zinc-100 aspect-4/3">
                  <img 
                    v-if="imagesList[2]" 
                    :src="imagesList[2]" 
                    alt="Dental care environment" 
                    class="w-full h-full object-cover"
                    loading="lazy"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex items-center justify-center bg-zinc-100 text-zinc-400">
                    <UIcon name="i-lucide-heart-pulse" class="size-12" />
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-24 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Our Expertise
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Comprehensive Dental Care Services
            </h2>
            <p class="text-base sm:text-lg text-zinc-600">
              We provide professional diagnostic, preventative, and restorative dental care tailored to your unique oral health needs.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white rounded-3xl p-8 shadow-xs border border-zinc-200/80 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="size-14 rounded-2xl bg-cyan-50 text-cyan-700 flex items-center justify-center">
                  <UIcon name="i-lucide-sparkle" class="size-7" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900">Preventative & Cleaning</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Gentle professional scaling and teeth cleaning designed to prevent gum disease and maintain long-term oral hygiene without discomfort.
                </p>
              </div>
              <div class="pt-4 border-t border-zinc-100">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-cyan-700 hover:text-cyan-800">
                  <span>Enquire about cleaning</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white rounded-3xl p-8 shadow-xs border border-zinc-200/80 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="size-14 rounded-2xl bg-cyan-50 text-cyan-700 flex items-center justify-center">
                  <UIcon name="i-lucide-activity" class="size-7" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900">Restorative & Consultations</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Thorough diagnostic evaluations and structured treatment plans. We explain every procedure clearly so you feel informed and relaxed.
                </p>
              </div>
              <div class="pt-4 border-t border-zinc-100">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-cyan-700 hover:text-cyan-800">
                  <span>Book a consultation</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white rounded-3xl p-8 shadow-xs border border-zinc-200/80 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="size-14 rounded-2xl bg-cyan-50 text-cyan-700 flex items-center justify-center">
                  <UIcon name="i-lucide-shield-check" class="size-7" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900">Specialist Dental Care</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Advanced dental procedures performed with meticulous care, prioritizing patient comfort, pain management, and lasting results.
                </p>
              </div>
              <div class="pt-4 border-t border-zinc-100">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-cyan-700 hover:text-cyan-800">
                  <span>Schedule appointment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Gallery Section (if images exist) -->
      <section v-if="imagesList.length > 0" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Clinic & Environment
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Glimpse into Our Practice
            </h2>
            <p class="text-base sm:text-lg text-zinc-600">
              A clean, welcoming environment equipped to provide professional dental care.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in imagesList.slice(0, 6)" 
              :key="idx" 
              class="rounded-3xl overflow-hidden shadow-sm border border-zinc-200 bg-zinc-100 aspect-4/3"
            >
              <img 
                :src="img" 
                :alt="`${title} photo ${idx + 1}`" 
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Highlights based on reviews -->
      <section class="py-24 bg-zinc-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-cyan-950 text-cyan-300 text-xs font-semibold tracking-wide uppercase border border-cyan-800">
                Why Patients Trust Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">
                Consistently recommended by patients in Karachi
              </h2>
              <p class="text-zinc-400 text-base leading-relaxed">
                Our patients frequently mention our caring approach, painless scaling experiences, clean environment, and clear professional explanations.
              </p>
              <div>
                <UButton to="#contact" class="bg-cyan-500 hover:bg-cyan-600 text-zinc-950 font-semibold rounded-xl px-6 py-3.5 shadow-sm">
                  Book Your Visit Today
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              
              <div class="bg-zinc-800/80 border border-zinc-700/60 p-6 rounded-3xl space-y-3">
                <div class="size-12 rounded-2xl bg-cyan-500/10 text-cyan-400 flex items-center justify-center">
                  <UIcon name="i-lucide-smile" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-white">Painless & Gentle Care</h3>
                <p class="text-zinc-400 text-sm">
                  Reviewers highlight pain-free teeth scaling and cleanings that put anxious patients completely at ease.
                </p>
              </div>

              <div class="bg-zinc-800/80 border border-zinc-700/60 p-6 rounded-3xl space-y-3">
                <div class="size-12 rounded-2xl bg-cyan-500/10 text-cyan-400 flex items-center justify-center">
                  <UIcon name="i-lucide-user-check" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-white">Patient Listening & Clarity</h3>
                <p class="text-zinc-400 text-sm">
                  Practitioners listen patiently, answer all queries thoroughly, and offer practical, honest dental solutions.
                </p>
              </div>

              <div class="bg-zinc-800/80 border border-zinc-700/60 p-6 rounded-3xl space-y-3">
                <div class="size-12 rounded-2xl bg-cyan-500/10 text-cyan-400 flex items-center justify-center">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-white">Immaculate Cleanliness</h3>
                <p class="text-zinc-400 text-sm">
                  A spotless, professional clinic environment designed to calm any nerves prior to dental procedures.
                </p>
              </div>

              <div class="bg-zinc-800/80 border border-zinc-700/60 p-6 rounded-3xl space-y-3">
                <div class="size-12 rounded-2xl bg-cyan-500/10 text-cyan-400 flex items-center justify-center">
                  <UIcon name="i-lucide-award" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-white">Years of Trust</h3>
                <p class="text-zinc-400 text-sm">
                  Many patients and families have trusted our practice for years for all their regular and specialized dental problems.
                </p>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Patient Testimonials
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Selected Reviews
            </h2>
            <p class="text-base sm:text-lg text-zinc-600">
              Read genuine feedback from patients who have experienced our care firsthand.
            </p>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(rev, idx) in reviewsList.slice(0, 6)" 
              :key="rev.review_id || idx"
              class="bg-zinc-50 border border-zinc-200/80 rounded-3xl p-8 flex flex-col justify-between space-y-6 shadow-xs"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="s in Number(rev.Rating || 5)" :key="s" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span class="text-xs text-zinc-400 font-medium">{{ cleanString(rev.When) }}</span>
                </div>
                
                <p class="text-zinc-700 text-sm leading-relaxed italic">
                  "{{ cleanString(rev.text_original || rev.text_translated || rev.Description) }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-zinc-200/60">
                <div class="size-10 rounded-full bg-cyan-100 text-cyan-800 font-bold flex items-center justify-center overflow-hidden shrink-0">
                  <img 
                    v-if="cleanString(rev.ProfilePicture)" 
                    :src="cleanString(rev.ProfilePicture)" 
                    :alt="cleanString(rev.Name) || 'Patient'"
                    class="w-full h-full object-cover"
                    loading="lazy"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <span v-else>{{ (cleanString(rev.Name) || 'P').charAt(0) }}</span>
                </div>
                <div>
                  <div class="font-semibold text-zinc-900 text-sm">{{ cleanString(rev.Name) || 'Verified Patient' }}</div>
                  <div class="text-xs text-zinc-500">Google Review</div>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 text-zinc-500">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-24 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Schedule & Availability
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Opening Hours
            </h2>
            <p class="text-base sm:text-lg text-zinc-600">
              Plan your visit according to our standard weekly consultation hours.
            </p>
          </div>

          <div v-if="openHoursMap" class="bg-white rounded-3xl border border-zinc-200 shadow-xs overflow-hidden">
            <div class="divide-y divide-zinc-100">
              <div 
                v-for="(times, day) in openHoursMap" 
                :key="day"
                class="px-6 py-4 flex items-center justify-between transition-colors"
                :class="{ 'bg-cyan-50/50 font-semibold': todayName === day }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-zinc-900">{{ day }}</span>
                  <span v-if="todayName === day" class="text-xs bg-cyan-100 text-cyan-800 px-2 py-0.5 rounded-full font-medium">Today</span>
                </div>
                <div class="text-zinc-600 text-sm font-medium">
                  <span v-if="Array.isArray(times) && times.length">
                    {{ times.join(', ') }}
                  </span>
                  <span v-else class="text-zinc-400">Closed</span>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="bg-white rounded-3xl border border-zinc-200 p-8 text-center text-zinc-600">
            Please contact us directly for current opening hours and appointment availability.
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Visit Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Our Location & Directions
            </h2>
            <p class="text-base sm:text-lg text-zinc-600">
              Conveniently located in {{ addr?.city || 'Karachi' }}. Drop by or contact us for directions.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            
            <div class="lg:col-span-5 bg-zinc-50 border border-zinc-200 rounded-3xl p-8 flex flex-col justify-between space-y-6">
              <div class="space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Contact Information</h3>
                
                <div class="space-y-4">
                  <div class="flex items-start gap-3.5">
                    <div class="size-10 rounded-xl bg-cyan-100 text-cyan-800 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs font-semibold text-zinc-400 uppercase">Address</div>
                      <div class="text-sm font-medium text-zinc-900 mt-0.5 leading-relaxed">{{ fullAddress }}</div>
                    </div>
                  </div>

                  <div class="flex items-start gap-3.5">
                    <div class="size-10 rounded-xl bg-cyan-100 text-cyan-800 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs font-semibold text-zinc-400 uppercase">Phone</div>
                      <a :href="`tel:${phone}`" class="text-sm font-medium text-cyan-700 hover:underline mt-0.5 block">{{ phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-3.5">
                    <div class="size-10 rounded-xl bg-cyan-100 text-cyan-800 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-mail" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs font-semibold text-zinc-400 uppercase">Email</div>
                      <a :href="`mailto:${email}`" class="text-sm font-medium text-cyan-700 hover:underline mt-0.5 block">{{ email }}</a>
                    </div>
                  </div>
                </div>
              </div>

              <div>
                <a 
                  :href="mapsExternalUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 w-full bg-zinc-900 hover:bg-zinc-800 text-white font-medium rounded-xl py-3 px-4 transition-colors text-sm shadow-xs"
                >
                  <span>Open in Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-4" />
                </a>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="lg:col-span-7 rounded-3xl overflow-hidden border border-zinc-200 shadow-sm min-h-[380px] bg-zinc-100">
              <iframe 
                :src="mapsEmbedUrl" 
                width="100%" 
                height="100%" 
                style="border:0; min-height: 380px;" 
                allowfullscreen="" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Clinic Location Map"
              ></iframe>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Common Questions
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently Asked Questions
            </h2>
            <p class="text-base sm:text-lg text-zinc-600">
              Find quick answers about our appointments, location, and dental services.
            </p>
          </div>

          <div class="space-y-4">
            
            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-lg">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                You can easily book an appointment by calling us directly at {{ phone }} or by filling out the consultation form at the bottom of this page.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-lg">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                Our clinic is located at {{ fullAddress }}. You can view our exact location on the map above or open Google Maps for directions.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-lg">
                <span>What are your operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We are open Monday through Saturday from 4:00 PM to 9:00 PM. We are closed on Sundays. Please feel free to call ahead to confirm availability.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-lg">
                <span>Is teeth cleaning painful?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                According to our patient reviews, our teeth scaling and cleaning procedures are performed with great gentleness and care, ensuring a comfortable and pain-free experience.
              </p>
            </details>

          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Get In Touch
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Book a consultation or send an enquiry
              </h2>

              <p class="text-base text-zinc-600 leading-relaxed">
                Have questions about our dental services or want to schedule your next checkup? Reach out via phone or use the contact form.
              </p>

              <div class="space-y-4 pt-4 border-t border-zinc-200">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-cyan-50 text-cyan-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-400 font-semibold uppercase">Call Us</div>
                    <a :href="`tel:${phone}`" class="text-sm font-semibold text-zinc-900 hover:text-cyan-700">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-cyan-50 text-cyan-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-400 font-semibold uppercase">Email Us</div>
                    <a :href="`mailto:${email}`" class="text-sm font-semibold text-zinc-900 hover:text-cyan-700">{{ email }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-cyan-50 text-cyan-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-400 font-semibold uppercase">Location</div>
                    <div class="text-sm font-medium text-zinc-900">{{ fullAddress }}</div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Box -->
            <div class="lg:col-span-7 bg-zinc-50 border border-zinc-200 rounded-3xl p-8 sm:p-10 shadow-sm">
              <h3 class="text-2xl font-bold text-zinc-900 mb-2">Send us a message</h3>
              <p class="text-sm text-zinc-600 mb-8">Fill out the form below and your email application will open with your pre-filled message ready to send.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-5" novalidate>
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-field">Website</label>
                  <input type="text" id="website-field" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                  <div class="space-y-1.5">
                    <label for="name" class="block text-xs font-semibold text-zinc-700 uppercase">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="formName" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="John Doe"
                      class="w-full rounded-xl border border-zinc-300 bg-white px-4 py-3 text-sm text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:border-cyan-600"
                    />
                  </div>

                  <div class="space-y-1.5">
                    <label for="email" class="block text-xs font-semibold text-zinc-700 uppercase">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="formEmail" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="john@example.com"
                      class="w-full rounded-xl border border-zinc-300 bg-white px-4 py-3 text-sm text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:border-cyan-600"
                    />
                  </div>
                </div>

                <div class="space-y-1.5">
                  <label for="phone" class="block text-xs font-semibold text-zinc-700 uppercase">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="formPhone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 ..."
                    class="w-full rounded-xl border border-zinc-300 bg-white px-4 py-3 text-sm text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:border-cyan-600"
                  />
                </div>

                <div class="space-y-1.5">
                  <label for="message" class="block text-xs font-semibold text-zinc-700 uppercase">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="formMessage" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="Please let us know how we can help you..."
                    class="w-full rounded-xl border border-zinc-300 bg-white px-4 py-3 text-sm text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:border-cyan-600"
                  ></textarea>
                </div>

                <!-- Feedback / Error message -->
                <div v-if="formErrorMsg" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm font-medium" aria-live="polite">
                  {{ formErrorMsg }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 text-emerald-800 text-sm font-medium space-y-1" aria-live="polite">
                  <div>Your email app should have opened with your message ready to send.</div>
                  <div class="text-xs text-emerald-700">If it did not open, please contact us directly at <a :href="`mailto:${email}`" class="underline font-semibold">{{ email }}</a> or call <a :href="`tel:${phone}`" class="underline font-semibold">{{ phone }}</a>.</div>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full flex items-center justify-center gap-2 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl py-3.5 px-6 shadow-sm transition-colors cursor-pointer disabled:opacity-50 min-h-[44px]"
                  >
                    <UIcon name="i-lucide-send" class="size-4" />
                    <span>Send Message via Email App</span>
                  </button>
                  <p class="text-xs text-zinc-500 text-center mt-3">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12 pb-12 border-b border-zinc-800">
          
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-2.5 font-bold text-xl text-white">
              <div class="size-9 rounded-xl bg-cyan-600 text-white flex items-center justify-center font-semibold text-base shadow-xs">
                <UIcon name="i-lucide-activity" class="size-5" />
              </div>
              <span>{{ title }}</span>
            </div>
            <p class="text-sm text-zinc-400 max-w-sm leading-relaxed">
              {{ description }}
            </p>
            <div class="text-sm text-zinc-400 font-medium">
              {{ fullAddress }}
            </div>
          </div>

          <div class="md:col-span-3 space-y-4">
            <h3 class="text-white font-semibold text-sm uppercase tracking-wider">Quick Links</h3>
            <ul class="space-y-2.5 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-4">
            <h3 class="text-white font-semibold text-sm uppercase tracking-wider">Contact & Hours</h3>
            <div class="space-y-2 text-sm">
              <p><strong class="text-white">Phone:</strong> <a :href="`tel:${phone}`" class="hover:text-white">{{ phone }}</a></p>
              <p><strong class="text-white">Email:</strong> <a :href="`mailto:${email}`" class="hover:text-white">{{ email }}</a></p>
              <p class="pt-2"><strong class="text-white">Hours:</strong> Mon - Sat: 4:00 PM – 9:00 PM</p>
            </div>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <div>
            &copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.
          </div>
          <div class="flex items-center gap-6">
            <a href="#main-content" class="hover:text-zinc-400">Back to top</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-3 px-4 flex items-center justify-between gap-3 pb-[env(safe-area-inset-bottom)] shadow-lg">
      <a 
        :href="`tel:${phone}`" 
        class="flex-1 flex items-center justify-center gap-2 bg-zinc-100 hover:bg-zinc-200 text-zinc-900 font-semibold py-3 px-4 rounded-xl text-sm transition-colors min-h-[44px]"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
        <span>Call Now</span>
      </a>
      <UButton 
        to="#contact" 
        class="flex-1 flex items-center justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold py-3 px-4 rounded-xl text-sm shadow-xs min-h-[44px] justify-center"
      >
        Book Visit
      </UButton>
    </div>

  </div>
</template>
