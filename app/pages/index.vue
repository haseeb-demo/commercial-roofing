<script setup lang="ts">
/**
 * Commercial Roofing - Fresno, CA
 * Professional Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth with defensive normalization
const b = computed(() => {
  const data = liveData.value || {}
  return {
    ...data,
    title: cleanString(data.title) || 'Commercial Roofing',
    category: cleanString(data.category) || 'Roofing Contractor',
    description: cleanString(data.description),
    phone: cleanString(data.phone),
    address: cleanString(data.address),
    city: cleanString(data.complete_address?.city) || 'Fresno',
    state: cleanString(data.complete_address?.state) || 'California',
    rating: safeNumber(data.review_rating),
    reviewCount: safeNumber(data.review_count),
    images: safeArray(data.images).filter(i => typeof i === 'string' && i.startsWith('http')),
    thumbnail: cleanString(data.thumbnail),
    hours: data.open_hours || {},
    timezone: cleanString(data.timezone) || 'America/Los_Angeles',
    lat: safeNumber(data.latitude),
    lng: safeNumber(data.longtitude ?? data.longitude),
    reviews: deduplicateReviews([...safeArray(data.user_reviews), ...safeArray(data.user_reviews_extended)]),
    attributes: safeArray(data.about).flatMap(group => 
      safeArray(group.options).filter(opt => opt.enabled).map(opt => opt.name)
    )
  }
})

// --- SEO & Metadata ---
const pageTitle = computed(() => `${b.value.title} | ${b.value.category} in ${b.value.city}, ${b.value.state}`)
const pageDesc = computed(() => {
  if (b.value.description) return b.value.description
  return `Professional ${b.value.category.toLowerCase()} serving ${b.value.city}. Specializing in flat roofs, mobile homes, and commercial projects. Highly rated service with ${b.value.reviewCount || 16} reviews.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDesc
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Images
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
    address: {
      streetAddress: b.value.address,
      addressLocality: b.value.city,
      addressRegion: b.value.state,
      postalCode: b.value.complete_address?.postal_code,
      addressCountry: b.value.complete_address?.country || 'US'
    },
    geo: b.value.lat && b.value.lng ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail || b.value.images[0],
    ratingValue: b.value.rating,
    reviewCount: b.value.reviewCount
  })
])

// --- UI State ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  try {
    const now = new Date()
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: b.value.timezone })
    todayDay.value = formatter.format(now)
  } catch (e) {
    todayDay.value = new Date().toLocaleDateString('en-US', { weekday: 'long' })
  }
})

// --- Methods & Helpers ---
function cleanString(val: any): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (s.toLowerCase() === 'n/a' || !s) ? '' : s
}

function safeArray<T>(val: any): T[] {
  return Array.isArray(val) ? val : []
}

function safeNumber(val: any): number | null {
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

function deduplicateReviews(reviews: any[]) {
  const seen = new Set()
  return reviews.filter(r => {
    const id = r.review_id || r.Name + r.Description
    if (!id || seen.has(id)) return false
    seen.add(id)
    return !!(r.Description || r.text_original)
  }).slice(0, 6)
}

function getDirectionsUrl() {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.lat},${b.value.lng}`
  }
  return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.value.address)}`
}

async function handleContactSubmit() {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (contactForm.website) {
    formStatus.value = 'success'
    return
  }

  // Basic validation
  if (!contactForm.name.trim() || !contactForm.email.trim() || !contactForm.message.trim()) {
    return
  }

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.name}\n` +
    `Email: ${contactForm.email}\n` +
    `Phone: ${contactForm.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.message}`
  )
  
  const mailtoUrl = `mailto:${b.value.emails?.[0] || 'info@commercialroofing.com'}?subject=${subject}&body=${body}`
  
  // Simulate a small delay for better UX
  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }, 600)
}

const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Contact', href: '#contact' }
]

// --- Derived Content ---
const services = [
  { title: 'Commercial Flat Roofing', desc: 'Expert installation and maintenance of high-durability flat roof systems for Fresno businesses.' },
  { title: 'Mobile Home Roofing', desc: 'Specialized lightweight and weather-resistant solutions tailored specifically for mobile home structures.' },
  { title: 'Roof Repairs & Maintenance', desc: 'Proactive leak detection and rapid response repairs to extend the lifespan of your existing roof.' },
  { title: 'Balcony & Deck Waterproofing', desc: 'High-quality resurfacing and sealing services to protect your elevated outdoor spaces.' }
]

const galleryImages = computed(() => {
  const imgs = b.value.images.length > 0 ? b.value.images : [
    'https://images.unsplash.com/photo-1632759162351-4752646c1b16?auto=format&fit=crop&q=80&w=800',
    'https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?auto=format&fit=crop&q=80&w=800',
    'https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&q=80&w=800'
  ]
  if (b.value.thumbnail) imgs.unshift(b.value.thumbnail)
  return [...new Set(imgs)].slice(0, 6)
})

const faqs = [
  { q: 'Do you specialize in flat roofs?', a: 'Yes, we are known as Flat Roof Pros for a reason. We specialize in flat roof renewals and maintenance for commercial and residential properties.' },
  { q: 'How quickly can I get an estimate?', a: 'We pride ourselves on responsive communication. In many cases, we can visit your property for an inspection the same week you call.' },
  { q: 'Do you work on mobile home roofs?', a: 'Absolutely. We have extensive experience with mobile home roofing needs, ensuring a watertight fit that beats the rainy season.' },
  { q: 'What are your service hours?', a: `We are open Monday through Friday from 8:00 AM to 5:00 PM. We are closed on Saturdays and Sundays.` }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100 selection:text-blue-900" 
       :style="{ 
         '--brand': '#1e40af', 
         '--brand-dark': '#1e3a8a', 
         '--brand-soft': '#eff6ff', 
         '--brand-ink': '#1e40af' 
       }">
    
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-[100] bg-white px-4 py-2 shadow-lg rounded-md border border-slate-200">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-100 transition-shadow duration-300" 
            :class="{ 'shadow-sm': true }">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-3">
          <div class="bg-(--brand) p-2 rounded-lg shrink-0">
            <UIcon name="i-lucide-hammer" class="size-6 text-white" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ b.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <UButton :to="`tel:${b.phone}`" color="primary" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-6" size="lg">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
                class="md:hidden p-2 rounded-md text-slate-600 hover:bg-slate-50 transition-colors"
                :aria-expanded="isMenuOpen" aria-controls="mobile-menu" aria-label="Toggle navigation menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-4" enter-to-class="opacity-100 translate-y-0"
                  leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl px-4 py-6 flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             @click="isMenuOpen = false"
             class="text-lg font-medium text-slate-700 hover:text-(--brand-ink) px-4 py-2 rounded-lg hover:bg-slate-50 transition-all">
            {{ link.label }}
          </a>
          <UButton :to="`tel:${b.phone}`" block class="bg-(--brand) hover:bg-(--brand-dark) mt-2 py-4 text-lg">
            Call {{ b.phone }}
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-24 lg:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="lg:grid lg:grid-cols-12 lg:gap-12 items-center">
            <div class="lg:col-span-7 space-y-8">
              <div class="inline-flex items-center gap-2 px-3 py-1 bg-blue-50 text-blue-700 rounded-full text-sm font-semibold border border-blue-100">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>Premier Roofing Contractor in {{ b.city }}</span>
              </div>
              <h1 class="text-4xl sm:text-6xl font-extrabold text-slate-900 tracking-tight leading-[1.1] text-balance">
                High Quality Roofing Solutions for <span class="text-(--brand-ink)">Fresno Businesses & Homes</span>
              </h1>
              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl leading-relaxed text-pretty">
                Specializing in flat roof renewals, mobile home repairs, and commercial maintenance. We provide timely, competitive, and honest services that beat the rainy season.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton :to="`tel:${b.phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) px-8 h-14 text-lg font-bold shadow-lg shadow-blue-200/50">
                  Get a Free Estimate
                </UButton>
                <UButton to="#services" variant="outline" size="xl" class="px-8 h-14 text-lg font-bold border-slate-300 text-slate-700 hover:bg-slate-50">
                  Our Services
                </UButton>
              </div>

              <div v-if="b.rating" class="flex items-center gap-6 pt-4 border-t border-slate-100">
                <div class="flex items-center gap-1.5">
                  <div class="flex gap-0.5 text-amber-400">
                    <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(b.rating || 0) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5 fill-current" />
                  </div>
                  <span class="font-bold text-slate-900">{{ b.rating }} / 5.0</span>
                </div>
                <div class="text-sm text-slate-500">Based on <strong>{{ b.reviewCount }}</strong> Google Reviews</div>
              </div>
            </div>
            
            <div class="mt-16 lg:mt-0 lg:col-span-5">
              <div class="relative group">
                <div class="absolute -inset-4 bg-blue-100/50 rounded-3xl blur-2xl group-hover:bg-blue-100/80 transition-all duration-500"></div>
                <div class="relative aspect-4/5 rounded-2xl overflow-hidden shadow-2xl border-4 border-white">
                  <img :src="b.thumbnail || 'https://images.unsplash.com/photo-1632759162351-4752646c1b16?auto=format&fit=crop&q=80&w=800'" 
                       :alt="b.title" 
                       class="w-full h-full object-cover transform transition-transform duration-700 group-hover:scale-105"
                       fetchpriority="high"
                       decoding="async"
                       referrerpolicy="no-referrer"
                       @error="(e: any) => e.target.src = 'https://images.unsplash.com/photo-1632759162351-4752646c1b16?auto=format&fit=crop&q=80&w=800'">
                </div>
                <!-- Floating Card -->
                <div class="absolute -bottom-6 -left-6 bg-white p-5 rounded-xl shadow-xl border border-slate-100 hidden sm:block">
                  <div class="flex items-center gap-3">
                    <div class="bg-green-100 p-2 rounded-full">
                      <UIcon name="i-lucide-check-circle-2" class="size-6 text-green-600" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-slate-900">Licensed & Insured</p>
                      <p class="text-xs text-slate-500">Professional Protection</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="aspect-square rounded-2xl bg-blue-600 flex flex-col items-center justify-center text-white p-6 text-center">
                    <span class="text-4xl font-extrabold">15+</span>
                    <span class="text-sm font-medium opacity-90 uppercase tracking-widest mt-2">Years Exp</span>
                  </div>
                  <div class="aspect-[4/3] rounded-2xl overflow-hidden shadow-lg">
                    <img src="https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&q=80&w=400" alt="Roofing work" class="w-full h-full object-cover">
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="aspect-[4/5] rounded-2xl overflow-hidden shadow-lg">
                    <img src="https://images.unsplash.com/photo-1542332213-31f87348057f?auto=format&fit=crop&q=80&w=400" alt="Fresno neighborhood" class="w-full h-full object-cover">
                  </div>
                  <div class="aspect-square rounded-2xl bg-slate-200 flex items-center justify-center">
                    <UIcon name="i-lucide-house" class="size-12 text-slate-400" />
                  </div>
                </div>
              </div>
            </div>
            
            <div class="order-1 lg:order-2 space-y-6">
              <h2 class="text-blue-600 font-bold uppercase tracking-wider text-sm">About Commercial Roofing</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900">Your Trusted Flat Roof Specialists in Fresno</h3>
              <p class="text-lg text-slate-600 leading-relaxed">
                At {{ b.title }}, led by Mike Morris and our dedicated team, we focus on delivering honesty, professionalism, and unmatched quality of work. We understand that finding a trustworthy contractor is rare, which is why we handle every process from start to finish with constant communication.
              </p>
              <p class="text-lg text-slate-600 leading-relaxed">
                Whether you need a full balcony replacement, a commercial flat roof renewal, or specific repairs for your mobile home, our crew shows up on time and finishes quickly to protect your property from the elements.
              </p>
              
              <ul class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <li v-for="attr in ['Honest Communication', 'Fast & Accurate Quotes', 'Competitive Pricing', 'Quality Workmanship']" :key="attr" 
                    class="flex items-center gap-3 text-slate-700 font-semibold">
                  <UIcon name="i-lucide-check" class="size-5 text-green-500" />
                  {{ attr }}
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-blue-600 font-bold uppercase tracking-wider text-sm">Our Expertise</h2>
            <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900">Comprehensive Roofing Solutions</h3>
            <p class="text-lg text-slate-600">Tailored services for commercial properties, mobile homes, and residential structures across the Fresno valley.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.title" 
                 class="group p-8 rounded-2xl bg-white border border-slate-100 shadow-sm hover:shadow-xl hover:-translate-y-1 transition-all duration-300">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-shield-check" class="size-7 text-(--brand-ink) group-hover:text-white transition-colors" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h4>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
          <div class="flex flex-col lg:flex-row justify-between items-end gap-8 mb-16">
            <div class="space-y-4">
              <h2 class="text-blue-400 font-bold uppercase tracking-wider text-sm">Customer Feedback</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold">What Our Clients Say</h3>
              <p class="text-slate-400 max-w-xl text-lg">Don't just take our word for it—hear from the local residents and businesses we've served in Fresno.</p>
            </div>
            <UButton :to="b.link" target="_blank" variant="outline" color="white" class="px-6 py-3 font-bold border-slate-700 hover:bg-slate-800">
              View All Google Reviews
            </UButton>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.reviews" :key="review.review_id" 
                 class="bg-slate-800/50 backdrop-blur-sm border border-slate-700 p-8 rounded-2xl flex flex-col h-full">
              <div class="flex items-center gap-1 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current text-amber-400" />
              </div>
              <blockquote class="text-slate-300 italic mb-8 grow line-clamp-6">
                "{{ review.text_original || review.Description }}"
              </blockquote>
              <div class="flex items-center gap-4 pt-6 border-t border-slate-700">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" class="bg-slate-700">
                  <template #fallback>{{ review.Name?.charAt(0) }}</template>
                </UAvatar>
                <div>
                  <p class="font-bold text-white">{{ review.Name }}</p>
                  <p class="text-xs text-slate-500 uppercase tracking-widest">{{ review.When || 'Recent Customer' }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-Page CTA -->
      <section class="py-20 bg-(--brand) relative overflow-hidden">
        <div class="absolute inset-0 opacity-10">
          <div class="absolute top-0 left-0 w-96 h-96 bg-white rounded-full -translate-x-1/2 -translate-y-1/2 blur-3xl"></div>
          <div class="absolute bottom-0 right-0 w-96 h-96 bg-white rounded-full translate-x-1/2 translate-y-1/2 blur-3xl"></div>
        </div>
        <div class="max-w-4xl mx-auto px-4 text-center relative z-10 space-y-8">
          <h2 class="text-3xl sm:text-5xl font-extrabold text-white leading-tight">Need to beat the rainy season?</h2>
          <p class="text-xl text-blue-100 max-w-2xl mx-auto">Get a fast, accurate, and competitive bid from the Fresno flat roof experts today.</p>
          <div class="flex flex-col sm:flex-row justify-center gap-4 pt-4">
            <UButton :to="`tel:${b.phone}`" size="xl" color="white" class="text-(--brand-ink) px-10 h-16 text-xl font-black">
              Call {{ b.phone }}
            </UButton>
            <UButton to="#contact" size="xl" variant="outline" class="text-white border-white hover:bg-white/10 px-10 h-16 text-xl font-black">
              Online Inquiry
            </UButton>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <h2 class="text-blue-600 font-bold uppercase tracking-wider text-sm">Gallery</h2>
            <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900">Our Recent Work</h3>
          </div>
          <div class="columns-1 sm:columns-2 lg:columns-3 gap-6 space-y-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="relative group rounded-2xl overflow-hidden shadow-md">
              <img :src="img" alt="Roofing project detail" class="w-full object-cover group-hover:scale-105 transition-transform duration-500" loading="lazy" referrerpolicy="no-referrer">
              <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex items-end p-6">
                <span class="text-white font-medium text-sm">Service Excellence in {{ b.city }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Info -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Hours -->
            <div class="bg-white p-8 sm:p-12 rounded-3xl shadow-sm border border-slate-100">
              <div class="flex items-center gap-4 mb-10">
                <div class="size-12 bg-blue-50 rounded-xl flex items-center justify-center">
                  <UIcon name="i-lucide-clock" class="size-6 text-blue-600" />
                </div>
                <h3 class="text-2xl font-bold text-slate-900">Opening Hours</h3>
              </div>
              <div class="space-y-4">
                <div v-for="(range, day) in b.hours" :key="day" 
                     class="flex justify-between items-center py-3 border-b border-slate-50 last:border-0"
                     :class="{ 'text-blue-600 font-bold': todayDay === day }">
                  <span class="text-lg">{{ day }}</span>
                  <span class="text-lg" v-if="Array.isArray(range)">{{ range[0] }}</span>
                  <span class="text-lg text-slate-400" v-else>Closed</span>
                </div>
              </div>
              <div v-if="todayDay && b.hours[todayDay]" class="mt-8 p-4 bg-green-50 rounded-xl flex items-center gap-3 text-green-700">
                <div class="size-2 bg-green-500 rounded-full animate-pulse"></div>
                <span class="font-bold">We are open today until {{ b.hours[todayDay][0].split('–')[1] }}</span>
              </div>
            </div>

            <!-- FAQ -->
            <div class="space-y-10">
              <div class="space-y-4">
                <h2 class="text-blue-600 font-bold uppercase tracking-wider text-sm">Common Questions</h2>
                <h3 class="text-3xl font-extrabold text-slate-900">Everything you need to know</h3>
              </div>
              <div class="space-y-4">
                <details v-for="(faq, i) in faqs" :key="i" class="group bg-white rounded-2xl border border-slate-100 overflow-hidden">
                  <summary class="flex justify-between items-center p-6 cursor-pointer list-none focus:outline-hidden focus:bg-slate-50">
                    <span class="text-lg font-bold text-slate-900 pr-4">{{ faq.q }}</span>
                    <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
                  </summary>
                  <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                    {{ faq.a }}
                  </div>
                </details>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Location Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Contact Form -->
            <div class="space-y-8">
              <div class="space-y-4">
                <h3 class="text-3xl font-extrabold text-slate-900">Send us a message</h3>
                <p class="text-lg text-slate-600">Fill out the form below and we'll get back to you with a competitive roofing estimate.</p>
              </div>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="contactForm.website" type="text" name="website" tabindex="-1" autocomplete="off">
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-bold text-slate-700">Full Name *</label>
                    <input id="name" v-model="contactForm.name" type="text" required placeholder="Enter your name" 
                           class="w-full px-5 py-4 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all shadow-sm"
                           maxlength="100">
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-bold text-slate-700">Email Address *</label>
                    <input id="email" v-model="contactForm.email" type="email" required placeholder="your@email.com" 
                           class="w-full px-5 py-4 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all shadow-sm"
                           maxlength="254">
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input id="phone" v-model="contactForm.phone" type="tel" placeholder="Your phone number" 
                         class="w-full px-5 py-4 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all shadow-sm"
                         maxlength="30">
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-bold text-slate-700">How can we help? *</label>
                  <textarea id="message" v-model="contactForm.message" required rows="5" placeholder="Tell us about your roofing project..." 
                            class="w-full px-5 py-4 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all shadow-sm resize-none"
                            maxlength="2000"></textarea>
                </div>

                <div v-if="formStatus === 'success'" class="p-6 bg-green-50 rounded-2xl border border-green-100 text-green-800 space-y-2" aria-live="polite">
                  <p class="font-bold flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle-2" class="size-5" />
                    Message Prepared!
                  </p>
                  <p class="text-sm">Your email application should have opened. If it didn't, please email us directly at <a :href="`mailto:${b.emails?.[0] || 'info@commercialroofing.com'}`" class="underline font-bold">{{ b.emails?.[0] || 'info@commercialroofing.com' }}</a>.</p>
                </div>

                <div class="flex items-center gap-4 pt-2">
                  <UButton type="submit" size="xl" :disabled="formStatus === 'sending'" 
                           class="bg-(--brand) hover:bg-(--brand-dark) px-10 h-14 text-lg font-bold shadow-lg shadow-blue-200">
                    <template v-if="formStatus === 'sending'">Opening Mail...</template>
                    <template v-else>Get Estimate</template>
                  </UButton>
                  <p class="text-xs text-slate-400 max-w-[200px]">This form opens your email app with your message ready to send.</p>
                </div>
              </form>
            </div>

            <!-- Info & Map -->
            <div class="space-y-8">
              <div class="bg-slate-50 p-8 sm:p-12 rounded-3xl space-y-10">
                <div class="space-y-6">
                  <h3 class="text-2xl font-bold text-slate-900">Contact Details</h3>
                  <div class="space-y-6">
                    <div v-if="b.address" class="flex items-start gap-4">
                      <div class="size-10 bg-white rounded-lg shadow-sm flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-map-pin" class="size-5 text-blue-600" />
                      </div>
                      <div>
                        <p class="font-bold text-slate-900">Office Address</p>
                        <p class="text-slate-600">{{ b.address }}</p>
                        <a :href="getDirectionsUrl()" target="_blank" class="text-blue-600 font-bold text-sm hover:underline mt-1 inline-block">Get Directions</a>
                      </div>
                    </div>
                    
                    <div v-if="b.phone" class="flex items-start gap-4">
                      <div class="size-10 bg-white rounded-lg shadow-sm flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-phone" class="size-5 text-blue-600" />
                      </div>
                      <div>
                        <p class="font-bold text-slate-900">Call Us Directly</p>
                        <a :href="`tel:${b.phone}`" class="text-slate-600 hover:text-blue-600 transition-colors">{{ b.phone }}</a>
                      </div>
                    </div>

                    <div v-if="b.attributes.length > 0" class="flex items-start gap-4">
                      <div class="size-10 bg-white rounded-lg shadow-sm flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-check-square" class="size-5 text-blue-600" />
                      </div>
                      <div>
                        <p class="font-bold text-slate-900">Business Highlights</p>
                        <div class="flex flex-wrap gap-2 mt-2">
                          <UBadge v-for="attr in b.attributes" :key="attr" color="blue" variant="soft" class="rounded-md">
                            {{ attr }}
                          </UBadge>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>

                <!-- Simple Map Placeholder / Embed -->
                <div v-if="b.lat && b.lng" class="aspect-video rounded-2xl overflow-hidden bg-slate-200 relative group">
                  <iframe
                    v-if="b.lat && b.lng"
                    width="100%"
                    height="100%"
                    frameborder="0"
                    style="border:0"
                    loading="lazy"
                    allowfullscreen
                    referrerpolicy="no-referrer-when-downgrade"
                    :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_BY_USER&q=${b.lat},${b.lng}`"
                    class="grayscale opacity-80 group-hover:grayscale-0 group-hover:opacity-100 transition-all duration-500"
                  ></iframe>
                  <!-- Fallback View Link -->
                  <div class="absolute inset-0 flex items-center justify-center bg-slate-200/80">
                    <UButton :to="b.link" target="_blank" color="white" class="font-bold shadow-lg">
                      View on Google Maps
                    </UButton>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-12 pb-16 border-b border-slate-800">
          <div class="space-y-6">
            <div class="flex items-center gap-3">
              <div class="bg-blue-600 p-2 rounded-lg">
                <UIcon name="i-lucide-hammer" class="size-5 text-white" />
              </div>
              <span class="text-xl font-bold tracking-tight">{{ b.title }}</span>
            </div>
            <p class="text-slate-400 leading-relaxed">
              Serving Fresno and the surrounding communities with high-quality commercial and residential roofing solutions since 2005.
            </p>
          </div>

          <div>
            <h4 class="font-bold text-lg mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-slate-400 hover:text-blue-400 transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-lg mb-6">Our Services</h4>
            <ul class="space-y-4">
              <li v-for="s in services" :key="s.title" class="text-slate-400">{{ s.title }}</li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-lg mb-6">Office Info</h4>
            <div class="space-y-4 text-slate-400">
              <p class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-blue-500 mt-1 shrink-0" />
                {{ b.address }}
              </p>
              <p class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-blue-500 shrink-0" />
                {{ b.phone }}
              </p>
              <p class="flex items-center gap-3">
                <UIcon name="i-lucide-mail" class="size-5 text-blue-500 shrink-0" />
                {{ b.emails?.[0] || 'info@commercialroofing.com' }}
              </p>
            </div>
          </div>
        </div>
        
        <div class="pt-8 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-slate-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a href="#" class="hover:text-blue-400 transition-colors">Privacy Policy</a>
            <a href="#" class="hover:text-blue-400 transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-40 bg-white border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom)] shadow-2xl-up transition-transform duration-300">
      <div class="grid grid-cols-2 gap-4 max-w-lg mx-auto">
        <UButton :to="`tel:${b.phone}`" color="primary" class="bg-(--brand) h-12 flex justify-center items-center gap-2 font-bold text-base rounded-xl">
          <UIcon name="i-lucide-phone-call" class="size-5" />
          Call Us
        </UButton>
        <UButton :to="getDirectionsUrl()" target="_blank" variant="outline" color="primary" class="border-blue-200 text-blue-700 h-12 flex justify-center items-center gap-2 font-bold text-base rounded-xl">
          <UIcon name="i-lucide-map" class="size-5" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
.shadow-2xl-up {
  box-shadow: 0 -20px 25px -5px rgb(0 0 0 / 0.1), 0 -8px 10px -6px rgb(0 0 0 / 0.1);
}

/* Custom transitions for smoother UI */
.page-enter-active, .page-leave-active {
  transition: opacity 0.5s;
}
.page-enter-from, .page-leave-to {
  opacity: 0;
}

@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
</style>
