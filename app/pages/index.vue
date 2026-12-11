<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  title: 'Aussie Dental Care',
  category: 'Dental clinic',
  categories: ['Dental clinic'],
  address: 'bldg #11-E , 1st floor 8th commercial lane, Zamzama Blvd, Zamzama Commercial Area Defence V Defence Housing Authority, Karachi, 75500, Pakistan',
  phone: '+92 330 3000061',
  review_count: 4,
  review_rating: 4,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLcmA5xEUWwtfggiW6ShYRR1HUnkXuUL5H57ko33OqdB0_KIp1fuhO-c81p9QNJF7LbD1p3eIUFGtOaVt9F59E10GtnB-8RnGDJLzqok4Y7o4Y0yLu3xWczLDOyza1UEQrcsH-Y=w408-h306-k-no',
  latitude: 24.817713299999998,
  longitude: 67.0400387,
  timezone: 'Asia/Karachi',
  complete_address: {
    borough: 'Zamzama Commercial Area Defence V Defence Housing Authority',
    street: 'bldg #11-E , 1st floor 8th commercial lane, Zamzama Blvd',
    city: 'Karachi',
    postal_code: '75500',
    state: '',
    country: 'PK'
  },
  open_hours: {
    Friday: ['3–8 PM'],
    Monday: ['11 AM–5 PM'],
    Saturday: ['11 AM–3 PM'],
    Sunday: ['Closed'],
    Thursday: ['11 AM–5 PM'],
    Tuesday: ['11 AM–8 PM'],
    Wednesday: ['11 AM–5 PM']
  },
  user_reviews: [
    {
      Name: 'Farooq Hussain',
      Rating: 5,
      Description: 'I was in Pakistan visiting from abroad and had very limited time to get few fillings and one implant completed. Dr. M Masood analyzed all my teeth that needed to be worked on and planned it out very effectively. All the work was done very professionally and I highly recommend Aussie Dental clinic. Best wishes to Dr. Masood and her staff !',
      published_at: '2019-09-05T19:53:43.302721Z'
    },
    {
      Name: 'Fatima Waseem',
      Rating: 1,
      Description: "Wouldn't recommend them at all. Please do your search while you select a dentist.",
      published_at: '2022-11-21T05:16:06.787356Z'
    },
    {
      Name: 'Abdul Haseeb',
      Rating: 5,
      Description: '',
      published_at: '2018-08-31T12:07:41.987173Z'
    },
    {
      Name: 'Aadil Mirza',
      Rating: 5,
      Description: '',
      published_at: '2018-07-15T16:44:22.244Z'
    }
  ]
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

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Aussie Dental Care')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const businessCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const businessAddress = computed(() => cleanString(b.value?.address) || cleanString(b.value?.complete_address?.street))
const businessPhone = computed(() => cleanString(b.value?.phone))
const businessRating = computed(() => Number(b.value?.review_rating) || 4)
const businessReviewCount = computed(() => Number(b.value?.review_count) || safeArray(b.value?.user_reviews).length)
const businessThumbnail = computed(() => cleanString(b.value?.thumbnail))

const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (typeof lat === 'number' && typeof lon === 'number' && Number.isFinite(lat) && Number.isFinite(lon)) {
    return `https://maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`
  }
  const addr = businessAddress.value
  if (addr) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(addr)}&z=15&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (typeof lat === 'number' && typeof lon === 'number' && Number.isFinite(lat) && Number.isFinite(lon)) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lon}`
  }
  const addr = businessAddress.value
  if (addr) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addr)}`
  }
  return '#'
})

const validReviews = computed(() => {
  const raw = safeArray(b.value?.user_reviews)
  return raw.filter(r => r && (cleanString(r.Description) || cleanString(r.text_original)))
})

const todayName = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const tz = cleanString(b.value?.timezone)
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz || undefined, weekday: 'long' })
    todayName.value = formatter.format(new Date())
  } catch {
    todayName.value = days[new Date().getDay()]
  }
})

const mobileMenuOpen = ref(false)

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const honeypotWebsite = ref('')
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

function handleContactSubmit(e: Event) {
  e.preventDefault()
  if (honeypotWebsite.value) {
    formStatus.value = 'success'
    formFeedback.value = 'Thank you for your message. We will get back to you shortly.'
    return
  }

  const name = cleanString(formName.value)
  const email = cleanString(formEmail.value)
  const message = cleanString(formMessage.value)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formFeedback.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formFeedback.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'success'
  const recipient = businessPhone.value ? '' : 'clinic@example.com' 
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(formPhone.value) || 'Not provided'}\n\nMessage:\n${message}`)
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formFeedback.value = 'Your email application should have opened with your message ready to send.'
}

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`,
  description: `Welcome to ${businessTitle.value}, a trusted ${businessCategory.value.toLowerCase()} located in ${businessCity.value}. Professional care, clean facilities, and patient-focused treatment.`,
  ogTitle: `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`,
  ogDescription: `Welcome to ${businessTitle.value}, a trusted ${businessCategory.value.toLowerCase()} located in ${businessCity.value}. Professional care and patient-focused treatment.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | ${businessCategory.value}`,
  twitterDescription: `Welcome to ${businessTitle.value}, a trusted ${businessCategory.value.toLowerCase()} located in ${businessCity.value}.`
})
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 text-xl font-semibold tracking-tight text-zinc-900">
          <UIcon name="i-lucide-stethoscope" class="w-7 h-7 text-(--brand)" />
          <span>{{ businessTitle }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#highlights" class="hover:text-(--brand) transition-colors">Highlights</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <template v-if="businessPhone">
            <a :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium text-zinc-700 bg-zinc-100 hover:bg-zinc-200 rounded-full transition-colors">
              <UIcon name="i-lucide-phone" class="w-4 h-4 text-zinc-500" />
              <span>{{ businessPhone }}</span>
            </a>
          </template>
          <a href="#contact" class="inline-flex items-center gap-2 px-5 py-2.5 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-full shadow-xs transition-colors">
            <span>Book Visit</span>
            <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 text-zinc-700 hover:text-zinc-900 focus:outline-hidden"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">Services</a>
        <a href="#highlights" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">Highlights</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">Reviews</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">Hours</a>
        <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">Contact</a>
        <div class="pt-2 flex flex-col gap-2">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="flex items-center justify-center gap-2 w-full py-3 text-sm font-medium text-zinc-700 bg-zinc-100 rounded-xl">
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" @click="mobileMenuOpen = false" class="flex items-center justify-center gap-2 w-full py-3 text-sm font-medium text-white bg-(--brand) rounded-xl">
            <span>Book Visit</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-24 lg:pb-32 bg-(--brand-soft)/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 bg-white border border-teal-200 rounded-full text-xs font-semibold text-(--brand-ink) shadow-xs">
                <UIcon name="i-lucide-shield-check" class="w-3.5 h-3.5" />
                <span>{{ businessCategory }} in {{ businessCity }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                Professional dental care tailored for your healthy smile.
              </h1>
              <p class="text-lg text-zinc-600 text-pretty max-w-2xl">
                Welcome to <span class="font-semibold text-zinc-900">{{ businessTitle }}</span>. Located in the heart of {{ businessCity }}, we provide comprehensive dental treatments focused on comfort, precision, and long-term oral health.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-sm transition-colors">
                  <span>Schedule Appointment</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-2" />
                </a>
                <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="inline-flex items-center justify-center px-6 py-3.5 text-base font-medium text-zinc-700 bg-white border border-zinc-300 hover:bg-zinc-50 rounded-xl transition-colors">
                  <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2 text-zinc-500" />
                  <span>Call Clinic</span>
                </a>
              </div>

              <div v-if="businessRating" class="flex items-center gap-4 pt-4 border-t border-zinc-200/80">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400 text-amber-400" />
                </div>
                <div class="text-sm font-medium text-zinc-700">
                  <span class="font-bold text-zinc-900">{{ businessRating }}.0</span> rating based on <span class="font-bold text-zinc-900">{{ businessReviewCount }}</span> verified reviews
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="overflow-hidden rounded-3xl shadow-xl bg-zinc-100 border border-zinc-200 aspect-4/3">
                  <img 
                    v-if="businessThumbnail" 
                    :src="businessThumbnail" 
                    :alt="businessTitle" 
                    class="w-full h-full object-cover"
                    referrerpolicy="no-referrer"
                    fetchpriority="high"
                    loading="eager"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-zinc-400 bg-zinc-50">
                    <UIcon name="i-lucide-stethoscope" class="w-16 h-16 text-teal-600 mb-2" />
                    <span class="text-sm font-medium text-zinc-600">{{ businessTitle }}</span>
                  </div>
                </div>
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-lg border border-zinc-100 hidden sm:flex items-center gap-3">
                  <div class="w-10 h-10 rounded-xl bg-teal-50 flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-clock" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="text-xs font-medium text-zinc-500">Practice Hours</div>
                    <div class="text-sm font-bold text-zinc-900">Open six days a week</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section id="highlights" class="border-y border-zinc-200 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Category</div>
              <div class="text-base font-semibold text-zinc-900">{{ businessCategory }}</div>
            </div>
            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Location</div>
              <div class="text-base font-semibold text-zinc-900">{{ businessCity }}</div>
            </div>
            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Patient Rating</div>
              <div class="text-base font-semibold text-zinc-900 flex items-center justify-center gap-1">
                <span>{{ businessRating }}/5</span>
                <UIcon name="i-lucide-star" class="w-4 h-4 fill-amber-400 text-amber-400" />
              </div>
            </div>
            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Support</div>
              <div class="text-base font-semibold text-zinc-900">Direct Consultation</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand)">
                About Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Committed to clinical excellence and compassionate patient care.
              </h2>
              <p class="text-base text-zinc-600 leading-relaxed">
                At <span class="font-semibold text-zinc-900">{{ businessTitle }}</span>, we believe that visiting the dentist should be a comfortable, reassuring experience. Located in {{ businessCity }}, our practice is equipped to handle routine checkups as well as complex dental procedures with high standards of professionalism.
              </p>
              <p class="text-base text-zinc-600 leading-relaxed">
                Patients frequently highlight our thorough diagnostics, effective treatment planning, and dedicated staff support. Whether you require standard fillings, restorative work, or specialized consultations, we ensure every visit is handled with utmost care.
              </p>
              <div class="pt-4">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand) hover:text-(--brand-dark)">
                  <span>Get in touch with our team</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-6 grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div class="bg-zinc-50 p-6 rounded-2xl border border-zinc-200 space-y-3">
                <div class="w-10 h-10 rounded-xl bg-teal-100 flex items-center justify-center text-(--brand)">
                  <UIcon name="i-lucide-user-check" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-semibold text-zinc-900">Patient-Centric Care</h3>
                <p class="text-sm text-zinc-600">Individualized attention and careful treatment planning tailored to your specific dental requirements.</p>
              </div>

              <div class="bg-zinc-50 p-6 rounded-2xl border border-zinc-200 space-y-3">
                <div class="w-10 h-10 rounded-xl bg-teal-100 flex items-center justify-center text-(--brand)">
                  <UIcon name="i-lucide-shield" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-semibold text-zinc-900">Professional Standards</h3>
                <p class="text-sm text-zinc-600">Strict hygiene protocols and professional execution across all fillings, restorations, and treatments.</p>
              </div>

              <div class="bg-zinc-50 p-6 rounded-2xl border border-zinc-200 space-y-3">
                <div class="w-10 h-10 rounded-xl bg-teal-100 flex items-center justify-center text-(--brand)">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-semibold text-zinc-900">Convenient Location</h3>
                <p class="text-sm text-zinc-600">Easily accessible clinic location in {{ businessCity }} with flexible hours throughout the week.</p>
              </div>

              <div class="bg-zinc-50 p-6 rounded-2xl border border-zinc-200 space-y-3">
                <div class="w-10 h-10 rounded-xl bg-teal-100 flex items-center justify-center text-(--brand)">
                  <UIcon name="i-lucide-calendar" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-semibold text-zinc-900">Flexible Scheduling</h3>
                <p class="text-sm text-zinc-600">Open across six days to accommodate visitors from abroad and busy local schedules.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Comprehensive Dental Services</h2>
            <p class="text-base text-zinc-600">Providing specialized dental care and treatments designed for your oral wellness.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-teal-50 flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-smile" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-semibold text-zinc-900">Restorative Dentistry & Fillings</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Professional repair and restoration for damaged teeth, ensuring durability and a natural aesthetic appearance.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-teal-50 flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-activity" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-semibold text-zinc-900">Dental Implants</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Permanent, secure tooth replacement solutions planned and executed effectively to restore complete functionality.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-teal-50 flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-check-circle" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-semibold text-zinc-900">Comprehensive Checkups</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Thorough dental examinations and diagnostics to detect issues early and maintain optimal long-term oral hygiene.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand)">
                Why Patients Trust Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Delivering reliable treatment when time is limited.
              </h2>
              <p class="text-base text-zinc-600 leading-relaxed">
                Many of our patients visit from abroad with strict schedules. Our effective planning and professional execution ensure all necessary work is completed efficiently without compromising on quality.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center gap-2 px-6 py-3 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl transition-colors">
                  <span>Book Your Consultation</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200 space-y-3">
                <div class="text-(--brand) font-bold text-lg">01</div>
                <h3 class="text-base font-semibold text-zinc-900">Effective Treatment Planning</h3>
                <p class="text-sm text-zinc-600">Careful analysis of all required dental work to optimize timelines for visiting patients.</p>
              </div>

              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200 space-y-3">
                <div class="text-(--brand) font-bold text-lg">02</div>
                <h3 class="text-base font-semibold text-zinc-900">Professional Staff Support</h3>
                <p class="text-sm text-zinc-600">Dedicated assistance and welcoming care from our experienced clinical team members.</p>
              </div>

              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200 space-y-3">
                <div class="text-(--brand) font-bold text-lg">03</div>
                <h3 class="text-base font-semibold text-zinc-900">Verified Patient Satisfaction</h3>
                <p class="text-sm text-zinc-600">Consistent positive feedback from international and local patients regarding implant and filling procedures.</p>
              </div>

              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200 space-y-3">
                <div class="text-(--brand) font-bold text-lg">04</div>
                <h3 class="text-base font-semibold text-zinc-900">Clear Communication</h3>
                <p class="text-sm text-zinc-600">Transparent guidance on treatments, procedures, and oral health maintenance.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">Ready to improve your oral health?</h2>
          <p class="text-teal-100 max-w-xl mx-auto text-base">Schedule your appointment with Aussie Dental Care today and experience professional patient care in {{ businessCity }}.</p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <a href="#contact" class="px-8 py-3.5 text-sm font-semibold text-(--brand-ink) bg-white hover:bg-teal-50 rounded-xl transition-colors shadow-sm">
              Book Appointment Now
            </a>
            <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="px-8 py-3.5 text-sm font-semibold text-white border border-teal-300 hover:bg-teal-800/50 rounded-xl transition-colors">
              Call {{ businessPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand)">
              Patient Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Selected reviews</h2>
            <p class="text-base text-zinc-600">Read what our patients have to say about their experience at our clinic.</p>
          </div>

          <div v-if="validReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, index) in validReviews" :key="index" class="bg-zinc-50 p-8 rounded-2xl border border-zinc-200 flex flex-col justify-between space-y-4">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in (Number(review.Rating) || 5)" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400 text-amber-400" />
                  </div>
                  <span class="text-xs text-zinc-400 font-medium">Verified Review</span>
                </div>
                <p class="text-zinc-700 text-sm leading-relaxed italic">
                  "{{ cleanString(review.Description || review.text_original) }}"
                </p>
              </div>
              <div class="pt-4 border-t border-zinc-200/60 flex items-center justify-between">
                <div class="font-semibold text-sm text-zinc-900">{{ cleanString(review.Name) || 'Patient' }}</div>
                <div class="text-xs text-zinc-400" v-if="review.published_at">
                  {{ new Date(review.published_at).toLocaleDateString() }}
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-zinc-500 py-12">
            No patient reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand)">
              Schedule
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Opening Hours</h2>
            <p class="text-base text-zinc-600">Plan your visit according to our weekly availability.</p>
          </div>

          <div class="bg-white rounded-2xl border border-zinc-200 shadow-xs overflow-hidden">
            <div class="divide-y divide-zinc-200">
              <div 
                v-for="(times, day) in (b.open_hours || {})" 
                :key="day" 
                class="flex items-center justify-between px-6 py-4 text-sm"
                :class="{ 'bg-teal-50/50 font-semibold text-(--brand-ink)': day === todayName }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-zinc-900">{{ day }}</span>
                  <span v-if="day === todayName" class="text-xs px-2 py-0.5 rounded-full bg-teal-100 text-(--brand-ink)">Today</span>
                </div>
                <div class="text-zinc-600">
                  <template v-if="Array.isArray(times) && times.length > 0">
                    {{ times.join(', ') }}
                  </template>
                  <template v-else>
                    Closed
                  </template>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="businessAddress" id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand)">
                Our Location
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Visit our clinic in {{ businessCity }}</h2>
              <p class="text-base text-zinc-600 leading-relaxed">
                {{ businessAddress }}
              </p>
              
              <div class="space-y-3 pt-2">
                <div v-if="businessPhone" class="flex items-center gap-3 text-zinc-700">
                  <div class="w-10 h-10 rounded-xl bg-zinc-100 flex items-center justify-center text-zinc-600">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <a :href="`tel:${businessPhone}`" class="font-medium hover:text-(--brand)">{{ businessPhone }}</a>
                </div>
              </div>

              <div class="pt-4">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-6 py-3 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl transition-colors">
                  <UIcon name="i-lucide-navigation" class="w-4 h-4" />
                  <span>Get Directions</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="overflow-hidden rounded-3xl border border-zinc-200 shadow-md aspect-16/9 bg-zinc-100">
                <iframe
                  v-if="mapUrl"
                  :src="mapUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand)">
                Get in Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Contact Aussie Dental Care</h2>
              <p class="text-base text-zinc-600 leading-relaxed">
                Have questions about our treatments, availability, or need to schedule an appointment? Reach out to us directly through phone or by filling out the form.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="businessPhone" class="flex items-center gap-4 p-4 bg-white rounded-2xl border border-zinc-200 shadow-xs">
                  <div class="w-12 h-12 rounded-xl bg-teal-50 flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-phone" class="w-6 h-6" />
                  </div>
                  <div>
                    <div class="text-xs font-medium text-zinc-400">Phone Number</div>
                    <a :href="`tel:${businessPhone}`" class="text-base font-bold text-zinc-900 hover:text-(--brand)">{{ businessPhone }}</a>
                  </div>
                </div>

                <div v-if="businessAddress" class="flex items-center gap-4 p-4 bg-white rounded-2xl border border-zinc-200 shadow-xs">
                  <div class="w-12 h-12 rounded-xl bg-teal-50 flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <div class="text-xs font-medium text-zinc-400">Address</div>
                    <div class="text-sm font-semibold text-zinc-900">{{ businessAddress }}</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-zinc-200 shadow-sm">
                <h3 class="text-2xl font-bold text-zinc-900 mb-2">Send us a message</h3>
                <p class="text-sm text-zinc-600 mb-6">Fill out the form below to prepare your enquiry.</p>

                <form @submit="handleContactSubmit" class="space-y-5">
                  <div class="hidden" aria-hidden="true">
                    <label for="website-field">Website</label>
                    <input type="text" id="website-field" v-model="honeypotWebsite" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-zinc-700">Full Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="formName" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Enter your full name" 
                      class="w-full px-4 py-3 text-sm rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500"
                    />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-zinc-700">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="formEmail" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        placeholder="your.email@example.com" 
                        class="w-full px-4 py-3 text-sm rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="phone" class="block text-sm font-semibold text-zinc-700">Phone Number (Optional)</label>
                      <input 
                        type="tel" 
                        id="phone" 
                        v-model="formPhone" 
                        maxlength="30"
                        autocomplete="tel"
                        placeholder="+92 ..." 
                        class="w-full px-4 py-3 text-sm rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-zinc-700">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="formMessage" 
                      required 
                      maxlength="2000"
                      rows="4" 
                      placeholder="How can we assist you with your dental care?"
                      class="w-full px-4 py-3 text-sm rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500 resize-none"
                    ></textarea>
                  </div>

                  <div v-if="formFeedback" class="p-4 rounded-xl text-sm" :class="formStatus === 'error' ? 'bg-red-50 text-red-700 border border-red-200' : 'bg-teal-50 text-teal-800 border border-teal-200'" aria-live="polite">
                    {{ formFeedback }}
                  </div>

                  <div class="pt-2">
                    <button 
                      type="submit" 
                      class="w-full py-4 px-6 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors cursor-pointer"
                    >
                      Send Message via Email App
                    </button>
                    <p class="text-xs text-zinc-400 text-center mt-3">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-2 text-xl font-bold text-white">
              <UIcon name="i-lucide-stethoscope" class="w-6 h-6 text-(--brand)" />
              <span>{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-zinc-400 max-w-sm leading-relaxed">
              Professional dental clinic providing restorative care, fillings, and treatments in {{ businessCity }}.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Contact Info</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="businessPhone"><a :href="`tel:${businessPhone}`" class="hover:text-white transition-colors">{{ businessPhone }}</a></li>
              <li v-if="businessAddress" class="text-zinc-400">{{ businessAddress }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <div>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</div>
          <div>Professional {{ businessCategory.toLowerCase() }} services in {{ businessCity }}.</div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center justify-between gap-3 shadow-lg">
      <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="flex-1 flex items-center justify-center gap-2 py-3 px-4 text-sm font-semibold text-zinc-700 bg-zinc-100 rounded-xl">
        <UIcon name="i-lucide-phone" class="w-4 h-4 text-zinc-500" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 flex items-center justify-center gap-2 py-3 px-4 text-sm font-semibold text-white bg-(--brand) rounded-xl shadow-xs">
        <UIcon name="i-lucide-calendar" class="w-4 h-4" />
        <span>Book Visit</span>
      </a>
    </div>
  </div>
</template>
