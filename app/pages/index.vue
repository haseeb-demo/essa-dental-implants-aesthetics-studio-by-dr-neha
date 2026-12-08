<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback static data matching the provided JSON structure defensively
const staticFallback = {
  longitude: 67.0720226,
  title: "ESSA Dental, Implants & Aesthetics Studio by Dr. Neha",
  categories: ["Dental clinic", "Dentist"],
  category: "Dental clinic",
  address: "Plot # 57-C, Jami Commercial Area, street 6, phase VII Phase 2 Commercial Area Defence, Karachi, 75500, Pakistan",
  open_hours: {
    Friday: ["11 AM–9 PM"],
    Monday: ["11 AM–9 PM"],
    Saturday: ["11 AM–9 PM"],
    Sunday: ["3–9 PM"],
    Thursday: ["11 AM–9 PM"],
    Tuesday: ["11 AM–9 PM"],
    Wednesday: ["11 AM–9 PM"]
  },
  phone: "+92 332 8013093",
  review_count: 52,
  review_rating: 4.9,
  latitude: 24.8298392,
  longtitude: 67.0720226,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeVYTLRDqNKr08u5YjQIypH4OGOfruBybgX29fNGJVvj6ivhv5F_9rYZSddVfp5v7rYgVw6KKldvkFCjImvrP2VwC6m3QcvxcSMOVUARzs59iPNfbEwkMjXJgObrpEubns7K1C08t0u9eE=w408-h544-k-no",
  images: [],
  complete_address: {
    borough: "phase VII Phase 2 Commercial Area Defence",
    street: "Plot # 57-C, Jami Commercial Area, street 6",
    city: "Karachi",
    postal_code: "75500",
    state: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Naveed Qamar",
      Rating: 5,
      Description: "I had a wonderful experience with my dental implant treatment by Dr. Neha Joel. She was extremely professional, knowledgeable, and attentive throughout the entire process. She explained the procedure clearly, addressed all my concerns, and made sure I felt comfortable at every stage.",
      published_at: "2026-09-19T09:32:43.915256Z"
    },
    {
      Name: "Yameen Ghouri",
      Rating: 5,
      Description: "Very satisfied with our experience at Dr. Neha Joel clinic. We have experienced both implant treatment and aligner treatment, and in both cases the care and professionalism were excellent.",
      published_at: "2026-09-19T12:41:24.286183Z"
    },
    {
      Name: "Wajeeha Khan",
      Rating: 5,
      Description: "I recently got scaling and polishing done from Dr. Neha at Essa Dental, Implants and Aesthetic Studio, and I’m genuinely satisfied with the experience. The procedure was done very professionally, and all my stubborn tea stains were completely removed.",
      published_at: "2026-01-31T14:22:41.04441Z"
    }
  ]
}

const b = computed(() => {
  return liveData.value || staticFallback
})

const title = computed(() => b.value?.title || 'ESSA Dental Studio')
const category = computed(() => b.value?.category || 'Dental Clinic')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const addressStr = computed(() => b.value?.address || 'Defence, Karachi')
const phone = computed(() => b.value?.phone || '+92 332 8013093')
const rating = computed(() => b.value?.review_rating || 4.9)
const reviewCount = computed(() => b.value?.review_count || 52)
const thumbnail = computed(() => b.value?.thumbnail || '')

const seoTitle = computed(() => `${title.value} | ${category.value} in ${city.value}`)
const seoDescription = computed(() => `Professional dental implants, aligners, scaling, and aesthetic treatments at ${title.value} in ${city.value}. Rated ${rating.value} out of 5 by ${reviewCount.value}+ patients.`)

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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

// Mobile Menu State
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

// Current Day highlighting for hours
const todayName = ref('')
onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    todayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = days[new Date().getDay()]
  }
})

// Contact Form State
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

function submitContactForm() {
  formError.value = ''
  
  if (contactForm.value.website) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const phoneVal = contactForm.value.phone.trim()
  const message = contactForm.value.message.trim()

  if (!name || name.length > 100) {
    formError.value = 'Please provide a valid name (max 100 characters).'
    formStatus.value = 'error'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formError.value = 'Please provide a valid email address.'
    formStatus.value = 'error'
    return
  }

  if (phoneVal && phoneVal.length > 30) {
    formError.value = 'Phone number is too long.'
    formStatus.value = 'error'
    return
  }

  if (!message || message.length > 2000) {
    formError.value = 'Please provide a message (max 2000 characters).'
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'info@essadental.example' // Safe default fallback if no email in b
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phoneVal || 'Not provided'}\n\nMessage:\n${message}`)

  try {
    window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formError.value = 'Unable to open email application automatically. Please contact us directly.'
  }
}

const servicesList = [
  {
    title: 'Dental Implants',
    desc: 'Advanced, high-precision implant treatments handled with expert care to restore natural function and appearance.',
    icon: 'i-lucide-shield-plus'
  },
  {
    title: 'Aligners & Orthodontics',
    desc: 'Custom clear aligner therapy designed to straighten teeth with careful attention to detail and patient comfort.',
    icon: 'i-lucide-smile'
  },
  {
    title: 'Scaling & Polishing',
    desc: 'Professional cleaning to remove stubborn stains, plaque, and tartar, leaving your smile clean, fresh, and healthy.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Restorative & General Care',
    desc: 'Comprehensive diagnostics, gentle extractions, and restorative procedures delivered in a welcoming environment.',
    icon: 'i-lucide-heart-pulse'
  }
]

const whyChooseUsPoints = [
  {
    title: 'Highly Rated Care',
    desc: `Over 50 patients rate our clinic 4.9 out of 5 stars for exceptional clinical precision and attentive care.`
  },
  {
    title: 'Patient-First Approach',
    desc: 'Clear explanations, transparent discussion of procedures, and thorough answers to every concern.'
  },
  {
    title: 'Comfortable Environment',
    desc: 'A welcoming, supportive, and well-coordinated clinic atmosphere designed to put patients completely at ease.'
  }
]

const faqs = [
  {
    q: 'What types of dental treatments are available?',
    a: 'We offer specialized dental treatments including dental implants, clear aligner therapy, professional scaling and polishing, tooth extractions, and comprehensive aesthetic dentistry.'
  },
  {
    q: 'Where is the clinic located?',
    a: `Our studio is conveniently located at ${addressStr.value}.`
  },
  {
    q: 'What are the clinic opening hours?',
    a: 'We are open Monday through Saturday from 11 AM to 9 PM, and on Sunday from 3 PM to 9 PM.'
  },
  {
    q: 'How can I schedule an appointment?',
    a: `You can easily book a consultation or appointment by calling us directly at ${phone.value} or by sending an enquiry through our contact form.`
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdf4; --brand-ink: #115e59;">
    
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-neutral-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        
        <!-- Brand / Logo -->
        <a href="#" class="flex items-center gap-3 text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 rounded-lg">
          <div class="size-10 rounded-xl bg-teal-50 border border-teal-100 flex items-center justify-center text-teal-700 font-bold">
            <UIcon name="i-lucide-crossplus" class="size-6 text-teal-600" />
          </div>
          <div>
            <span class="font-semibold text-base sm:text-lg tracking-tight block leading-tight text-balance">
              {{ title }}
            </span>
            <span class="text-xs text-neutral-500 font-medium tracking-wide uppercase">
              {{ category }}
            </span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-teal-700 transition-colors">About</a>
          <a href="#services" class="hover:text-teal-700 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-teal-700 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-teal-700 transition-colors">Hours & Location</a>
          <a href="#contact" class="hover:text-teal-700 transition-colors">Contact</a>
        </nav>

        <!-- Desktop Action -->
        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-neutral-900 hover:text-teal-700 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-teal-600" />
            <span>{{ phone }}</span>
          </a>
          <UButton as="a" href="#contact" size="md" color="neutral" variant="solid" class="bg-teal-700 hover:bg-teal-800 text-white font-medium rounded-xl shadow-xs">
            Book Consultation
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMobileMenu" 
          class="md:hidden p-2 rounded-xl text-neutral-700 hover:bg-neutral-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle Navigation Menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>

      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-navigation"
        class="md:hidden absolute top-full left-0 w-full bg-white border-b border-neutral-200 shadow-lg px-6 py-6 flex flex-col gap-4 animate-in fade-in slide-in-from-top-2 duration-200"
      >
        <a href="#about" @click="closeMobileMenu" class="text-base font-medium text-neutral-800 hover:text-teal-700 py-1">About</a>
        <a href="#services" @click="closeMobileMenu" class="text-base font-medium text-neutral-800 hover:text-teal-700 py-1">Services</a>
        <a href="#reviews" @click="closeMobileMenu" class="text-base font-medium text-neutral-800 hover:text-teal-700 py-1">Reviews</a>
        <a href="#hours" @click="closeMobileMenu" class="text-base font-medium text-neutral-800 hover:text-teal-700 py-1">Hours & Location</a>
        <a href="#contact" @click="closeMobileMenu" class="text-base font-medium text-neutral-800 hover:text-teal-700 py-1">Contact</a>
        <div class="pt-4 border-t border-neutral-100 flex flex-col gap-3">
          <a :href="`tel:${phone}`" class="flex items-center gap-2 text-sm font-semibold text-neutral-900 py-1">
            <UIcon name="i-lucide-phone" class="size-4 text-teal-600" />
            <span>{{ phone }}</span>
          </a>
          <UButton as="a" href="#contact" @click="closeMobileMenu" block size="lg" class="bg-teal-700 text-white rounded-xl font-medium">
            Book Consultation
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative py-20 lg:py-28 overflow-hidden bg-gradient-to-b from-teal-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 flex flex-col items-start text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-teal-100/80 text-teal-900 text-xs font-semibold mb-6">
                <UIcon name="i-lucide-award" class="size-4 text-teal-700" />
                <span>{{ category }} in {{ city }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 leading-[1.1] mb-6 text-balance">
                {{ title }}
              </h1>

              <p class="text-lg sm:text-xl text-neutral-600 font-normal leading-relaxed mb-8 max-w-2xl text-pretty">
                Delivering exceptional dental implant treatments, clear aligners, and aesthetic studio care with precision, comfort, and professional dedication.
              </p>

              <div class="flex flex-wrap items-center gap-4 mb-8">
                <UButton as="a" href="#contact" size="xl" class="bg-teal-700 hover:bg-teal-800 text-white font-semibold px-8 py-4 rounded-xl shadow-sm">
                  Book Consultation
                </UButton>
                <UButton as="a" href="#services" size="xl" variant="outline" color="neutral" class="border-neutral-300 text-neutral-700 hover:bg-neutral-50 px-8 py-4 rounded-xl font-medium">
                  Explore Services
                </UButton>
              </div>

              <!-- Rating Badge -->
              <div class="flex items-center gap-3 pt-6 border-t border-neutral-200/80 w-full max-w-md">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <div class="text-sm">
                  <strong class="font-bold text-neutral-900">{{ rating }}</strong>
                  <span class="text-neutral-500 font-medium"> rating from <strong>{{ reviewCount }}+</strong> verified Google reviews</span>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-teal-200/50 rounded-3xl blur-2xl -z-10"></div>
                <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-xl border border-neutral-200 bg-neutral-100">
                  <img 
                    v-if="thumbnail" 
                    :src="thumbnail" 
                    alt="Dental Studio Interior and Care" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-teal-900 text-teal-100 text-center">
                    <UIcon name="i-lucide-activity" class="size-16 mb-4 text-teal-300" />
                    <span class="text-lg font-semibold">{{ title }}</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-white border-y border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-2xl bg-neutral-50 border border-neutral-100">
              <div class="text-2xl sm:text-3xl font-bold text-teal-800 mb-1">4.9 / 5.0</div>
              <div class="text-xs sm:text-sm font-medium text-neutral-500">Patient Satisfaction</div>
            </div>

            <div class="p-4 rounded-2xl bg-neutral-50 border border-neutral-100">
              <div class="text-2xl sm:text-3xl font-bold text-teal-800 mb-1">50+</div>
              <div class="text-xs sm:text-sm font-medium text-neutral-500">Verified Reviews</div>
            </div>

            <div class="p-4 rounded-2xl bg-neutral-50 border border-neutral-100">
              <div class="text-2xl sm:text-3xl font-bold text-teal-800 mb-1">6 Days</div>
              <div class="text-xs sm:text-sm font-medium text-neutral-500">Weekly Availability</div>
            </div>

            <div class="p-4 rounded-2xl bg-neutral-50 border border-neutral-100">
              <div class="text-2xl sm:text-3xl font-bold text-teal-800 mb-1">Expert</div>
              <div class="text-xs sm:text-sm font-medium text-neutral-500">Specialized Care</div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-100 text-teal-900 text-xs font-semibold mb-4">
                <span>About Our Studio</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight mb-6">
                Professionalism, precision, and patient comfort at every stage.
              </h2>
              <p class="text-base sm:text-lg text-neutral-600 leading-relaxed mb-6">
                At {{ title }}, we pride ourselves on providing high-quality dental care with meticulous attention to detail. Whether you are seeking advanced dental implant treatments, aligner therapy, or routine scaling and polishing, our dedicated team ensures you feel completely comfortable throughout your visit.
              </p>
              <p class="text-base text-neutral-600 leading-relaxed mb-8">
                Patients consistently highlight our thorough explanations, supportive team coordination, and welcoming environment located conveniently in {{ city }}.
              </p>
              <div class="flex items-center gap-6">
                <div class="flex items-center gap-3">
                  <div class="size-12 rounded-xl bg-teal-700 text-white flex items-center justify-center">
                    <UIcon name="i-lucide-check-circle-2" class="size-6" />
                  </div>
                  <div>
                    <strong class="block text-neutral-900 font-semibold">Expert Guidance</strong>
                    <span class="text-xs text-neutral-500">Detailed treatment explanations</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-white rounded-3xl p-8 shadow-sm border border-neutral-200">
                <h3 class="text-xl font-bold text-neutral-900 mb-6">Clinic Highlights & Attributes</h3>
                <ul class="space-y-4">
                  <li class="flex items-start gap-4">
                    <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <div>
                      <strong class="block text-sm font-semibold text-neutral-900">Advanced Dental Implants</strong>
                      <span class="text-sm text-neutral-600">Handled with great care and precision for natural look and feel.</span>
                    </div>
                  </li>
                  <li class="flex items-start gap-4">
                    <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <div>
                      <strong class="block text-sm font-semibold text-neutral-900">Aligner & Orthodontic Care</strong>
                      <span class="text-sm text-neutral-600">Comprehensive patient support throughout straightening treatments.</span>
                    </div>
                  </li>
                  <li class="flex items-start gap-4">
                    <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <div>
                      <strong class="block text-sm font-semibold text-neutral-900">Budget-Friendly & Quality Care</strong>
                      <span class="text-sm text-neutral-600">High-grade dental care designed to be accessible and transparent.</span>
                    </div>
                  </li>
                </ul>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-full">Our Services</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 mt-4 mb-4">
              Comprehensive Dental Treatments
            </h2>
            <p class="text-neutral-600 text-base sm:text-lg">
              Explore our core dental services designed to keep your smile healthy, natural, and confident.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div 
              v-for="(service, index) in servicesList" 
              :key="index"
              class="p-8 rounded-3xl bg-neutral-50 border border-neutral-200/80 hover:border-teal-300 transition-all flex flex-col justify-between"
            >
              <div>
                <div class="size-12 rounded-2xl bg-teal-100 text-teal-800 flex items-center justify-center mb-6">
                  <UIcon :name="service.icon" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900 mb-3">{{ service.title }}</h3>
                <p class="text-neutral-600 leading-relaxed mb-6">{{ service.desc }}</p>
              </div>
              <div class="pt-4 border-t border-neutral-200/60 flex items-center justify-between">
                <span class="text-xs font-semibold text-teal-700 uppercase tracking-wide">Professional Care</span>
                <a href="#contact" class="text-sm font-semibold text-neutral-900 hover:text-teal-700 inline-flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-neutral-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-400 bg-teal-950 px-3 py-1 rounded-full">Why Patients Choose Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-white mt-4 mb-4">
              Dedicated to Excellence & Patient Comfort
            </h2>
            <p class="text-neutral-400 text-base sm:text-lg">
              Here is what our patients frequently highlight about their experience with Dr. Neha and the team.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div 
              v-for="(point, index) in whyChooseUsPoints" 
              :key="index"
              class="p-8 rounded-3xl bg-neutral-800/80 border border-neutral-700"
            >
              <div class="size-10 rounded-xl bg-teal-900 text-teal-300 flex items-center justify-center mb-6 font-bold">
                0{{ index + 1 }}
              </div>
              <h3 class="text-xl font-bold text-white mb-3">{{ point.title }}</h3>
              <p class="text-neutral-400 leading-relaxed">{{ point.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div>
              <span class="text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-full">Patient Testimonials</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 mt-4 mb-2">
                Selected Reviews
              </h2>
              <p class="text-neutral-600 text-base">
                Read authentic feedback from patients who trust us with their dental health.
              </p>
            </div>
            <div class="flex items-center gap-3 bg-neutral-50 px-5 py-3 rounded-2xl border border-neutral-200">
              <div class="flex text-amber-500">
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <div>
                <div class="text-sm font-bold text-neutral-900">{{ rating }} out of 5.0</div>
                <div class="text-xs text-neutral-500">Based on {{ reviewCount }} reviews</div>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div 
              v-for="(rev, index) in (b?.user_reviews || [])" 
              :key="index"
              class="p-8 rounded-3xl bg-neutral-50 border border-neutral-200/80 flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center gap-1 text-amber-500 mb-4">
                  <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="text-neutral-700 italic mb-6 leading-relaxed">
                  "{{ rev.Description }}"
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-200/60 flex items-center justify-between">
                <span class="font-semibold text-neutral-900 text-sm">{{ rev.Name }}</span>
                <span class="text-xs text-neutral-400">{{ rev.When || 'Verified Patient' }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location Section -->
      <section id="hours" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Opening Hours -->
            <div class="lg:col-span-6 bg-white p-8 rounded-3xl border border-neutral-200 shadow-sm">
              <div class="flex items-center gap-3 mb-6">
                <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center">
                  <UIcon name="i-lucide-clock" class="size-5" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900">Opening Hours</h3>
              </div>

              <div class="space-y-3">
                <div 
                  v-for="(times, day) in (b?.open_hours || {})" 
                  :key="day"
                  class="flex items-center justify-between py-2.5 border-b border-neutral-100 text-sm"
                  :class="{'font-bold text-teal-800': todayName === day}"
                >
                  <span class="text-neutral-700 flex items-center gap-2">
                    {{ day }}
                    <span v-if="todayName === day" class="text-xs px-2 py-0.5 rounded-full bg-teal-100 text-teal-800">Today</span>
                  </span>
                  <span class="text-neutral-600 font-medium">
                    {{ Array.isArray(times) ? times.join(', ') : times }}
                  </span>
                </div>
              </div>
            </div>

            <!-- Location & Contact info -->
            <div class="lg:col-span-6 flex flex-col justify-between bg-white p-8 rounded-3xl border border-neutral-200 shadow-sm">
              <div>
                <div class="flex items-center gap-3 mb-6">
                  <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <h3 class="text-xl font-bold text-neutral-900">Location & Contact</h3>
                </div>

                <div class="space-y-4 mb-8">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-navigation" class="size-5 text-teal-700 shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-sm font-semibold text-neutral-900">Address</strong>
                      <span class="text-sm text-neutral-600">{{ addressStr }}</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-teal-700 shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-sm font-semibold text-neutral-900">Phone</strong>
                      <a :href="`tel:${phone}`" class="text-sm text-teal-700 hover:underline font-medium">{{ phone }}</a>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Google Maps Embed or External Fallback -->
              <div class="rounded-2xl overflow-hidden border border-neutral-200 h-56 bg-neutral-100 relative">
                <iframe 
                  v-if="b?.latitude && b?.longitude"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Map Location"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center p-4 text-center text-neutral-500 text-sm">
                  <span>Location map available via external link</span>
                </div>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-full">Frequently Asked Questions</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 mt-4 mb-4">
              Common Questions About Our Services
            </h2>
            <p class="text-neutral-600 text-base">
              Find reliable answers regarding our treatments, location, and scheduling.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, index) in faqs" 
              :key="index"
              class="group p-6 rounded-2xl bg-neutral-50 border border-neutral-200/80 open:bg-teal-50/30 transition-colors"
            >
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-lg">
                <span>{{ faq.q }}</span>
                <span class="transition-transform group-open:rotate-180 text-teal-700">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 leading-relaxed">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 lg:py-28 bg-neutral-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <div class="lg:col-span-5 flex flex-col justify-between">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-teal-400 bg-teal-950 px-3 py-1 rounded-full">Get in Touch</span>
                <h2 class="text-3xl sm:text-4xl font-bold text-white mt-4 mb-6">
                  Ready for a healthier, brighter smile?
                </h2>
                <p class="text-neutral-400 text-base leading-relaxed mb-8">
                  Contact our studio today to schedule your consultation or ask any questions regarding our dental implant, aligner, and aesthetic treatments.
                </p>

                <div class="space-y-6">
                  <div class="flex items-center gap-4">
                    <div class="size-12 rounded-xl bg-neutral-800 text-teal-400 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <span class="block text-xs text-neutral-400 uppercase font-medium">Call Us</span>
                      <a :href="`tel:${phone}`" class="text-lg font-bold text-white hover:text-teal-400">{{ phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-center gap-4">
                    <div class="size-12 rounded-xl bg-neutral-800 text-teal-400 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <span class="block text-xs text-neutral-400 uppercase font-medium">Visit Us</span>
                      <span class="text-sm font-semibold text-white">{{ addressStr }}</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Card -->
            <div class="lg:col-span-7 bg-white rounded-3xl p-8 sm:p-10 text-neutral-900 shadow-xl">
              <h3 class="text-2xl font-bold text-neutral-900 mb-2">Send an Enquiry</h3>
              <p class="text-neutral-600 text-sm mb-6">
                Fill out the form below to prepare your message.
              </p>

              <form @submit.prevent="submitContactForm" class="space-y-5" novalidate>
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="name" class="block text-xs font-bold uppercase tracking-wider text-neutral-700 mb-2">Your Name *</label>
                  <input 
                    type="text" 
                    id="name" 
                    v-model="contactForm.name" 
                    required 
                    maxlength="100" 
                    autocomplete="name"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-teal-600 focus:ring-1 focus:ring-teal-600 outline-hidden text-sm"
                    placeholder="Enter your full name"
                  />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                  <div>
                    <label for="email" class="block text-xs font-bold uppercase tracking-wider text-neutral-700 mb-2">Email Address *</label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="contactForm.email" 
                      required 
                      maxlength="254" 
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-teal-600 focus:ring-1 focus:ring-teal-600 outline-hidden text-sm"
                      placeholder="name@example.com"
                    />
                  </div>
                  <div>
                    <label for="phone" class="block text-xs font-bold uppercase tracking-wider text-neutral-700 mb-2">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="contactForm.phone" 
                      maxlength="30" 
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-teal-600 focus:ring-1 focus:ring-teal-600 outline-hidden text-sm"
                      placeholder="+92 ..."
                    />
                  </div>
                </div>

                <div>
                  <label for="message" class="block text-xs font-bold uppercase tracking-wider text-neutral-700 mb-2">Your Message *</label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-teal-600 focus:ring-1 focus:ring-teal-600 outline-hidden text-sm"
                    placeholder="How can we help you with your dental care?"
                  ></textarea>
                </div>

                <div v-if="formError" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm font-medium" aria-live="polite">
                  {{ formError }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-800 text-sm font-medium" aria-live="polite">
                  Your email app should have opened with your message ready. If it did not, please contact us directly at {{ phone }}.
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full py-4 px-6 rounded-xl bg-teal-700 hover:bg-teal-800 text-white font-semibold text-base shadow-sm transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-600 min-h-12 flex items-center justify-center"
                    :disabled="formStatus === 'sending'"
                  >
                    Send Enquiry via Email App
                  </button>
                  <p class="text-xs text-neutral-500 text-center mt-3">
                    This form opens your email application with your message ready to send.
                  </p>
                </div>

              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-neutral-950 text-neutral-400 py-16 border-t border-neutral-900">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          
          <div class="md:col-span-2">
            <div class="flex items-center gap-3 text-white font-bold text-lg mb-4">
              <div class="size-8 rounded-lg bg-teal-700 text-white flex items-center justify-center">
                <UIcon name="i-lucide-crossplus" class="size-5" />
              </div>
              <span>{{ title }}</span>
            </div>
            <p class="text-sm text-neutral-400 max-w-sm leading-relaxed">
              Professional dental studio delivering high-quality implants, aligners, and patient-focused aesthetic care in {{ city }}.
            </p>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider mb-4">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours & Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider mb-4">Contact Info</h4>
            <ul class="space-y-2 text-sm">
              <li class="text-neutral-300">{{ addressStr }}</li>
              <li><a :href="`tel:${phone}`" class="text-teal-400 hover:underline">{{ phone }}</a></li>
            </ul>
          </div>

        </div>

        <div class="pt-8 border-t border-neutral-900 text-xs text-neutral-500 flex flex-col sm:flex-row items-center justify-between gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#main-content" class="hover:text-neutral-300">Back to top</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white/95 backdrop-blur-md border-t border-neutral-200 px-4 py-3 flex items-center gap-3 z-30 pb-[env(safe-area-inset-bottom)] shadow-lg">
      <a 
        :href="`tel:${phone}`" 
        class="flex-1 py-3 px-4 rounded-xl bg-neutral-100 hover:bg-neutral-200 text-neutral-900 font-semibold text-sm text-center flex items-center justify-center gap-2"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-teal-700" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 py-3 px-4 rounded-xl bg-teal-700 hover:bg-teal-800 text-white font-semibold text-sm text-center flex items-center justify-center gap-2 shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Consult</span>
      </a>
    </div>

  </div>
</template>
