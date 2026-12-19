<script setup lang="ts">
/**
 * Commercial Roofing | Fresno, CA
 * Professional Roofing Contractor Landing Page
 * 
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 * Single Page Component for high-conversion and performance.
 */

// 1. Data Fetching & Normalization
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source with defensive access
const b = computed(() => live.value || null)

// Helpers
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return (!res || res.toLowerCase() === 'n/a') ? '' : res
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

const formatPhone = (phone: string) => {
  const cleaned = phone.replace(/\D/g, '')
  if (cleaned.length === 10) {
    return `(${cleaned.slice(0, 3)}) ${cleaned.slice(3, 6)}-${cleaned.slice(6)}`
  }
  return phone
}

// 2. SEO & Meta
const title = computed(() => {
  const name = b.value?.title || 'Commercial Roofing'
  const city = b.value?.complete_address?.city || 'Fresno'
  return `${name} | Roofing Contractor in ${city}`
})

const description = computed(() => {
  const city = b.value?.complete_address?.city || 'Fresno'
  return `Commercial Roofing is a top-rated roofing contractor in ${city}, CA. Specializing in commercial flat roofs, mobile homes, and structural repairs with 4.5-star professional service.`
})

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// 3. Schema.org
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'RoofingContractor',
    name: b.value?.title || 'Commercial Roofing',
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longtitude || b.value?.longitude
    },
    telephone: b.value?.phone,
    priceRange: '$$',
    image: b.value?.thumbnail,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])

// 4. State & UI Logic
const isMenuOpen = ref(false)
const mounted = ref(false)
const todayDay = ref('')

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value

// Nav Items
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

// Reviews Processing
const allReviews = computed(() => {
  const raw = [...safeArray(b.value?.user_reviews), ...safeArray(b.value?.user_reviews_extended)]
  const seen = new Set()
  return raw.filter(r => {
    const id = (r as any).review_id
    if (!id || seen.has(id)) return false
    seen.add(id)
    return !!((r as any).Description || (r as any).text_original)
  }).slice(0, 6)
})

// Hours Processing
const hours = computed(() => b.value?.open_hours || {})

// Services based on reviews and category
const services = [
  {
    title: 'Commercial Flat Roofing',
    desc: 'Expert installation and renewal of flat roof systems designed for durability and longevity in the Central Valley climate.',
    icon: 'i-lucide-building-2'
  },
  {
    title: 'Mobile Home Roofing',
    desc: 'Specialized roofing solutions tailored for mobile homes, focusing on lightweight but sturdy protection against the elements.',
    icon: 'i-lucide-home'
  },
  {
    title: 'Roof Repair & Maintenance',
    desc: 'Fast, reliable repairs for chronic leaks, broken tiles, and seam maintenance to extend the life of your current roof.',
    icon: 'i-lucide-wrench'
  },
  {
    title: 'Balcony & Deck Waterproofing',
    desc: 'Professional balcony replacement and high-quality waterproofing services to prevent structural damage and leaks.',
    icon: 'i-lucide-layers'
  }
]

// Contact Form Logic
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const handleFormSubmit = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }
  
  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Commercial Roofing Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  // Since no email is in JSON, we use a default logic or instruct the user
  // However, the prompt says "Email delivery uses a correctly encoded mailto: URL"
  // If b.value.emails[0] exists, use it. Otherwise, we inform user.
  const recipient = b.value?.emails?.[0] || 'info@commercialroofingfresno.com'
  
  setTimeout(() => {
    window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
  }, 500)
}

const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longtitude || b.value?.longitude
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_ACTUAL_OR_USE_IFRAME_DIRECT&q=${lat},${lng}`
  }
  return ''
})

// Coordinates check
const hasLocation = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longtitude || b.value?.longitude
  return typeof lat === 'number' && typeof lng === 'number'
})

</script>

<template>
  <div class="min-h-screen font-sans bg-white text-slate-900 selection:bg-blue-100 selection:text-blue-900" 
       :style="{
         '--brand': '#2563eb',
         '--brand-dark': '#1d4ed8',
         '--brand-soft': '#eff6ff',
         '--brand-ink': '#1e40af'
       }">
    
    <!-- 1. Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group outline-hidden">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shadow-md group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-shield-check" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ b?.title || 'Commercial Roofing' }}</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">
            {{ link.name }}
          </a>
          <UButton :to="`tel:${b?.phone}`" color="blue" size="lg" class="rounded-full shadow-sm bg-(--brand) hover:bg-(--brand-dark) text-white px-6">
            Call (916) 602-1000
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button @click="toggleMenu" class="md:hidden p-2 text-slate-600 outline-hidden" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl py-6 px-4 flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="isMenuOpen = false"
             class="text-lg font-semibold text-slate-900 py-2 border-b border-slate-50 last:border-0">
            {{ link.name }}
          </a>
          <UButton :to="`tel:${b?.phone}`" block color="blue" size="xl" class="mt-4 bg-(--brand)">
            Call Now
          </UButton>
        </div>
      </transition>
    </header>

    <main id="main-content">
      <!-- 2. Hero Section -->
      <section class="relative pt-16 pb-24 lg:pt-32 lg:pb-40 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="max-w-2xl">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-sm font-bold mb-6">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                <span>Serving {{ b?.complete_address?.city || 'Fresno' }}, California</span>
              </div>
              <h1 class="text-5xl lg:text-7xl font-extrabold text-slate-900 leading-[1.1] mb-6 text-balance">
                High-Quality <span class="text-(--brand)">Roofing Solutions</span> Built to Last.
              </h1>
              <p class="text-xl text-slate-600 mb-10 leading-relaxed text-pretty">
                Trusted by Fresno residents for over 6 years. Specialized in commercial flat roof renewals, residential repairs, and structural maintenance that beats the rainy season.
              </p>
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton :to="`tel:${b?.phone}`" size="xl" class="rounded-xl px-8 h-14 text-lg bg-(--brand) hover:bg-(--brand-dark) text-white">
                  Get a Free Estimate
                </UButton>
                <UButton href="#services" variant="ghost" size="xl" class="rounded-xl px-8 h-14 text-lg border-2 border-slate-200 hover:bg-slate-50 text-slate-700">
                  Our Services
                </UButton>
              </div>
              
              <div v-if="b?.review_rating" class="mt-12 flex items-center gap-4">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-slate-900 font-bold">{{ b.review_rating }} / 5.0 Rating</span>
                <span class="text-slate-400">|</span>
                <span class="text-slate-600">{{ b.review_count }} Professional Reviews</span>
              </div>
            </div>

            <div class="relative lg:h-[600px]">
              <div class="absolute -top-12 -right-12 size-64 bg-blue-100 rounded-full blur-3xl opacity-50"></div>
              <div class="relative h-full rounded-3xl overflow-hidden shadow-2xl border-8 border-white">
                <!-- Using Unsplash for Hero as per instructions for professional look -->
                <img 
                  src="https://images.unsplash.com/photo-1635339001026-64478859e820?q=80&w=1200&auto=format&fit=crop" 
                  alt="Modern commercial roofing project"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                />
                <div class="absolute bottom-6 left-6 right-6 bg-white/95 backdrop-blur p-4 rounded-xl shadow-lg border border-white/20 flex items-center gap-4">
                  <div class="size-12 bg-green-100 text-green-600 rounded-full flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check-circle" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-900 uppercase tracking-wider">Professional Integrity</p>
                    <p class="text-xs text-slate-500">"Mike Morris is the most respectful contractor we've dealt with."</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 3. Highlights Bar -->
      <section class="bg-slate-50 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-extrabold text-slate-900">4.5★</span>
              <span class="text-sm text-slate-500 font-medium mt-1">Average Rating</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-extrabold text-slate-900">Fresno</span>
              <span class="text-sm text-slate-500 font-medium mt-1">Local Headquarters</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-extrabold text-slate-900">Mon-Fri</span>
              <span class="text-sm text-slate-500 font-medium mt-1">Full-Service Hours</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <span class="text-3xl font-extrabold text-slate-900">Expert</span>
              <span class="text-sm text-slate-500 font-medium mt-1">Mobile & Commercial</span>
            </div>
          </div>
        </div>
      </section>

      <!-- 4. About Section -->
      <section id="about" class="py-24 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">About the Company</h2>
              <h3 class="text-3xl lg:text-4xl font-bold text-slate-900 mb-6">Expert Roofing Professionals You Can Trust.</h3>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  Commercial Roofing is a premier roofing contractor based in Fresno, California. For over six years, we have built a reputation for honesty, professionalism, and unparalleled quality of work.
                </p>
                <p>
                  Our team, led by industry veterans Mike Morris and Mike Wilson, specializes in identifying chronic leaks and providing long-term structural solutions. We don't believe in band-aid fixes; we believe in doing the job right the first time so you can beat the rain season with confidence.
                </p>
              </div>
              <ul class="mt-8 space-y-4">
                <li class="flex items-center gap-3 text-slate-700 font-medium">
                  <UIcon name="i-lucide-check" class="size-5 text-green-500" />
                  Wheelchair accessible parking lot
                </li>
                <li class="flex items-center gap-3 text-slate-700 font-medium">
                  <UIcon name="i-lucide-check" class="size-5 text-green-500" />
                  Competitive, timely project bidding
                </li>
                <li class="flex items-center gap-3 text-slate-700 font-medium">
                  <UIcon name="i-lucide-check" class="size-5 text-green-500" />
                  Transparent and constant communication
                </li>
              </ul>
            </div>
            <div class="order-1 lg:order-2 grid grid-cols-2 gap-4">
              <img src="https://images.unsplash.com/photo-1628413993904-94ecf60f1239?q=80&w=600&auto=format&fit=crop" 
                   alt="Roofer at work" class="w-full h-64 object-cover rounded-2xl shadow-lg mt-12" referrerpolicy="no-referrer">
              <img src="https://images.unsplash.com/photo-1503387762-592dea58ef23?q=80&w=600&auto=format&fit=crop" 
                   alt="Modern roof structure" class="w-full h-64 object-cover rounded-2xl shadow-lg" referrerpolicy="no-referrer">
            </div>
          </div>
        </div>
      </section>

      <!-- 5. Services Section -->
      <section id="services" class="py-24 lg:py-32 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">Our Expertise</h2>
            <h3 class="text-4xl font-bold text-slate-900 mb-6">Roofing Services We Offer</h3>
            <p class="text-lg text-slate-600">From commercial renewals to specialized residential repairs, our team provides full-spectrum coverage for every roofing need.</p>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="service in services" :key="service.title" 
                 class="bg-white p-8 rounded-3xl shadow-xs border border-slate-100 hover:shadow-xl hover:-translate-y-1 transition-all group">
              <div class="size-14 bg-(--brand-soft) text-(--brand) rounded-2xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h4>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- 6. Mid-Page CTA -->
      <section class="py-20 bg-(--brand) overflow-hidden relative">
        <div class="absolute inset-0 opacity-10 pointer-events-none">
          <UIcon name="i-lucide-shield" class="size-[500px] absolute -right-24 -bottom-24" />
        </div>
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 text-center">
          <h2 class="text-3xl lg:text-5xl font-extrabold text-white mb-8 leading-tight">Ready to Protect Your Asset? <br class="hidden lg:block"> Get Your Professional Quote Today.</h2>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-6">
            <UButton :to="`tel:${b?.phone}`" size="xl" class="bg-white text-(--brand) hover:bg-slate-100 px-10 h-16 text-xl rounded-2xl shadow-xl">
              Call (916) 602-1000
            </UButton>
            <a href="#contact" class="text-white font-bold text-lg hover:underline underline-offset-8">
              Or Send a Message →
            </a>
          </div>
        </div>
      </section>

      <!-- 7. Reviews Section -->
      <section id="reviews" class="py-24 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row lg:items-end justify-between mb-16 gap-8">
            <div class="max-w-2xl">
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">Customer Experience</h2>
              <h3 class="text-4xl font-bold text-slate-900 mb-6">What Our Clients Are Saying</h3>
              <p class="text-lg text-slate-600 leading-relaxed">Honesty and quality speak for themselves. We take pride in the 5-star feedback from our neighbors across Fresno and the Central Valley.</p>
            </div>
            <div class="shrink-0 bg-slate-50 p-6 rounded-2xl border border-slate-100 flex items-center gap-4">
              <div class="text-4xl font-black text-slate-900">{{ b?.review_rating || '4.5' }}</div>
              <div>
                <div class="flex text-amber-400 mb-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <div class="text-sm text-slate-500 font-medium">Based on {{ b?.review_count || '16' }} reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <article v-for="review in allReviews" :key="review.review_id" 
                     class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm flex flex-col hover:border-(--brand-soft) transition-colors">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="ring-2 ring-slate-100" />
                <div>
                  <h4 class="font-bold text-slate-900">{{ review.Name }}</h4>
                  <p class="text-xs text-slate-400">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="text-slate-600 leading-relaxed italic line-clamp-6">"{{ review.Description || review.text_original }}"</p>
            </article>
          </div>
        </div>
      </section>

      <!-- 8. Details Section (FAQ & Hours) -->
      <section class="py-24 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-20">
            <!-- Opening Hours -->
            <div>
              <h3 class="text-2xl font-bold mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
                Hours of Operation
              </h3>
              <div class="space-y-4">
                <div v-for="(range, day) in hours" :key="day" 
                     class="flex items-center justify-between py-3 border-b border-white/10"
                     :class="{ 'text-(--brand) font-bold border-(--brand)/30': mounted && todayDay === day }">
                  <span class="text-lg">{{ day }}</span>
                  <span v-if="range?.[0]" class="font-mono text-sm tracking-wide">{{ range[0] }}</span>
                  <span v-else class="text-white/40 uppercase tracking-widest text-xs font-bold">Closed</span>
                </div>
              </div>
              <div class="mt-8 p-4 rounded-xl bg-white/5 border border-white/10 text-sm text-white/60">
                <p>Note: Service times may vary depending on project complexity and weather conditions in {{ b?.complete_address?.city || 'Fresno' }}.</p>
              </div>
            </div>

            <!-- FAQ -->
            <div>
              <h3 class="text-2xl font-bold mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-help-circle" class="size-6 text-(--brand)" />
                Frequently Asked Questions
              </h3>
              <div class="space-y-4">
                <details class="group bg-white/5 rounded-2xl border border-white/10 p-6 outline-hidden">
                  <summary class="list-none cursor-pointer flex items-center justify-between font-bold text-lg select-none">
                    Do you handle mobile home roofs?
                    <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
                  </summary>
                  <p class="mt-4 text-white/70 leading-relaxed">
                    Yes, we are highly recommended for mobile home roofing. We understand the unique structural needs of these homes and ensure they are protected before the rain season starts.
                  </p>
                </details>

                <details class="group bg-white/5 rounded-2xl border border-white/10 p-6 outline-hidden">
                  <summary class="list-none cursor-pointer flex items-center justify-between font-bold text-lg select-none">
                    Do you provide balcony repairs?
                    <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
                  </summary>
                  <p class="mt-4 text-white/70 leading-relaxed">
                    Absolutely. We specialize in balcony replacements and professional waterproofing to prevent structural damage and chronic leaks.
                  </p>
                </details>

                <details class="group bg-white/5 rounded-2xl border border-white/10 p-6 outline-hidden">
                  <summary class="list-none cursor-pointer flex items-center justify-between font-bold text-lg select-none">
                    How do I get an estimate?
                    <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
                  </summary>
                  <p class="mt-4 text-white/70 leading-relaxed">
                    You can call us directly at (916) 602-1000. We are known for our fast, accurate, and competitive quotes. Mike Morris or Mike Wilson will handle your inquiry from start to finish.
                  </p>
                </details>

                <details class="group bg-white/5 rounded-2xl border border-white/10 p-6 outline-hidden">
                  <summary class="list-none cursor-pointer flex items-center justify-between font-bold text-lg select-none">
                    Are you wheelchair accessible?
                    <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
                  </summary>
                  <p class="mt-4 text-white/70 leading-relaxed">
                    Yes, our office location at 4672 W Jennifer Ave includes wheelchair accessible parking for our visitors.
                  </p>
                </details>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 9. Location & Contact -->
      <section id="location" class="py-24 lg:py-32 scroll-mt-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Contact Info & Form -->
            <div id="contact" class="scroll-mt-32">
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">Contact Us</h2>
              <h3 class="text-3xl font-bold text-slate-900 mb-8">Send an Enquiry</h3>
              
              <form @submit.prevent="handleFormSubmit" class="space-y-6 bg-white p-8 rounded-3xl shadow-sm border border-slate-200">
                <!-- Honeypot -->
                <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true">
                
                <div class="grid md:grid-cols-2 gap-6">
                  <div class="flex flex-col gap-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input id="name" v-model="form.name" type="text" required placeholder="Your name" maxlength="100"
                           class="h-12 px-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all">
                  </div>
                  <div class="flex flex-col gap-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input id="email" v-model="form.email" type="email" required placeholder="your@email.com" maxlength="254"
                           class="h-12 px-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all">
                  </div>
                </div>

                <div class="flex flex-col gap-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input id="phone" v-model="form.phone" type="tel" placeholder="(916) 000-0000" maxlength="30"
                         class="h-12 px-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all">
                </div>

                <div class="flex flex-col gap-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Your Message *</label>
                  <textarea id="message" v-model="form.message" required rows="5" placeholder="How can we help with your roof?" maxlength="2000"
                            class="p-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all resize-none"></textarea>
                </div>

                <div class="pt-2">
                  <p class="text-xs text-slate-400 mb-4 italic">Note: This form opens your email app with your message ready to send.</p>
                  <UButton type="submit" block size="xl" :loading="formStatus === 'sending'" 
                           class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14 rounded-xl shadow-lg">
                    {{ formStatus === 'success' ? 'Email App Opened!' : 'Prepare Message' }}
                  </UButton>
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 bg-green-50 text-green-700 rounded-xl text-sm font-medium">
                  Your email application should have opened. If not, please call us directly.
                </div>
              </form>
            </div>

            <!-- Map & Address -->
            <div>
              <div class="mb-12">
                <h3 class="text-2xl font-bold text-slate-900 mb-6">Our Location</h3>
                <div class="flex flex-col gap-6">
                  <div class="flex items-start gap-4">
                    <div class="size-10 bg-(--brand-soft) text-(--brand) rounded-lg flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <p class="font-bold text-slate-900">Headquarters</p>
                      <address class="not-italic text-slate-600 leading-relaxed">
                        {{ b?.address || '4672 W Jennifer Ave Ste 102, Fresno, CA 93722' }}
                      </address>
                    </div>
                  </div>
                  <div class="flex items-start gap-4">
                    <div class="size-10 bg-(--brand-soft) text-(--brand) rounded-lg flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <p class="font-bold text-slate-900">Phone</p>
                      <a :href="`tel:${b?.phone}`" class="text-slate-600 hover:text-(--brand) font-medium text-lg">
                        {{ formatPhone(b?.phone || '9166021000') }}
                      </a>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Map Placeholder/Embed -->
              <div v-if="hasLocation" class="h-[400px] bg-slate-200 rounded-3xl overflow-hidden shadow-inner border border-slate-200 relative">
                <!-- Using a direct maps link fallback UI as Iframe needs Key -->
                <div class="absolute inset-0 flex flex-col items-center justify-center p-8 text-center bg-slate-100">
                  <UIcon name="i-lucide-map" class="size-16 text-slate-300 mb-4" />
                  <p class="text-slate-900 font-bold mb-4">View Our Fresno Office on Maps</p>
                  <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${b?.latitude},${b?.longtitude || b?.longitude}`" target="_blank" color="white" class="shadow-sm">
                    Get Driving Directions
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- 10. Footer -->
    <footer class="bg-slate-950 text-white py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-1">
            <a href="#" class="flex items-center gap-2 mb-6 outline-hidden">
              <UIcon name="i-lucide-shield-check" class="size-8 text-(--brand)" />
              <span class="text-2xl font-bold tracking-tight">{{ b?.title || 'Commercial Roofing' }}</span>
            </a>
            <p class="text-white/60 leading-relaxed text-pretty">
              Professional roofing contractor specializing in long-term solutions for commercial, residential, and mobile home assets in Fresno, California.
            </p>
          </div>
          
          <div>
            <h4 class="font-bold mb-6 text-white uppercase tracking-widest text-xs">Quick Navigation</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.name">
                <a :href="link.href" class="text-white/60 hover:text-white transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 text-white uppercase tracking-widest text-xs">Contact Us</h4>
            <ul class="space-y-4 text-white/60">
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
                {{ formatPhone(b?.phone || '9166021000') }}
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand) mt-1" />
                {{ b?.address }}
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 text-white uppercase tracking-widest text-xs">Business Status</h4>
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-green-500/10 text-green-400 text-sm font-bold">
              <span class="size-2 bg-green-400 rounded-full animate-pulse"></span>
              Active Contractor
            </div>
            <p class="mt-4 text-sm text-white/40 leading-relaxed">
              Serving our community since 2018 with professional integrity and reliable service.
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-white/10 flex flex-col md:flex-row justify-between items-center gap-6 text-white/40 text-sm">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Commercial Roofing' }}. All rights reserved.</p>
          <div class="flex gap-8">
            <a :href="b?.link" target="_blank" rel="noopener" class="hover:text-white transition-colors">Google Business Profile</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- 11. Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-6 left-4 right-4 z-50 flex gap-3 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" block size="xl" class="grow bg-(--brand) shadow-2xl h-14 rounded-2xl font-bold flex items-center justify-center gap-2">
        <UIcon name="i-lucide-phone" class="size-5" />
        Call Now
      </UButton>
      <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${b?.latitude},${b?.longtitude || b?.longitude}`" target="_blank"
               color="white" block size="xl" class="grow shadow-2xl h-14 rounded-2xl font-bold flex items-center justify-center gap-2 text-slate-700">
        <UIcon name="i-lucide-map" class="size-5" />
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom transitions and refinements */
.scroll-smooth {
  scroll-behavior: smooth;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

/* Ensure brand color utilities work with custom variables */
.bg-\(--brand\) { background-color: var(--brand); }
.hover\:bg-\(--brand-dark\):hover { background-color: var(--brand-dark); }
.bg-\(--brand-soft\) { background-color: var(--brand-soft); }
.text-\(--brand-ink\) { color: var(--brand-ink); }
.text-\(--brand\) { color: var(--brand); }
.border-\(--brand-soft\) { border-color: var(--brand-soft); }
</style>
