<script setup lang="ts">
import { ref, computed, onMounted } from '#imports'
import { defineLocalBusiness, defineWebPage, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

/**
 * TECHNICAL UTILITIES & DEFENSIVE PROGRAMMING
 */
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

/**
 * DATA FETCHING
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single business data source
const b = computed(() => live.value)

/**
 * SEO & SCHEMA
 */
const businessName = computed(() => cleanString(b.value?.title) || 'Lawyers Inn')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Law Firm')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const pageTitle = computed(() => `${businessName.value} | Expert ${businessCategory.value} in ${city.value}`)
const pageDescription = computed(() => {
  const desc = cleanString(b.value?.description)
  if (desc) return desc.slice(0, 155)
  return `Professional ${businessCategory.value} in ${city.value} providing expert legal assistance, corporate counselling, and industrial law solutions for over 16 years.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDescription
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
  defineWebPage(),
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude || undefined,
      longitude: b.value?.longitude || b.value?.longtitude || undefined
    },
    telephone: b.value?.phone || '',
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, hours]) => ({
      dayOfWeek: day,
      opens: Array.isArray(hours) && hours[0]?.includes('–') ? hours[0].split('–')[0] : '',
      closes: Array.isArray(hours) && hours[0]?.includes('–') ? hours[0].split('–')[1] : ''
    }))
  })
])

/**
 * PAGE STATE & UI
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
}

const handleContactSubmit = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'lawyersinn.pk@gmail.com'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone}\n\n` +
    `Message:\n${form.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

/**
 * ASSETS & CONTENT
 */
const accentColor = '#1e3a8a' // Deep Navy

const galleryImages = computed(() => {
  const imgs = safeArray(b.value?.images).map(i => i)
  if (b.value?.thumbnail) imgs.unshift(b.value.thumbnail)
  
  // Add customer review images
  safeArray(b.value?.user_reviews).forEach(rev => {
    if (rev.Images) safeArray(rev.Images).forEach(img => imgs.push(img))
  })
  
  return [...new Set(imgs)].slice(0, 8)
})

const stockHero = "https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=1600"
const stockAbout = "https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&q=80&w=800"

const services = [
  {
    title: 'Corporate & Industrial Law',
    desc: 'Specialized legal guidance for corporate entities and industrial organizations to navigate regulatory hurdles and ensure smooth operations.',
    icon: 'i-lucide-building-2'
  },
  {
    title: 'General Legal Counselling',
    desc: 'Expert legal advice and representation across various legal domains, tailored to individual and organizational needs.',
    icon: 'i-lucide-scale'
  },
  {
    title: 'Dispute Resolution',
    desc: 'Professional mediation and representation in all kinds of law cases, focusing on achieving satisfying and honest results.',
    icon: 'i-lucide-gavel'
  }
]

const reviews = computed(() => {
  const all = [...safeArray(b.value?.user_reviews), ...safeArray(b.value?.user_reviews_extended)]
  const seen = new Set()
  return all.filter(r => {
    if (!r?.review_id || seen.has(r.review_id) || !r?.Description) return false
    seen.add(r.review_id)
    return true
  }).slice(0, 6)
})

const faq = computed(() => [
  {
    q: `Where is ${businessName.value} located?`,
    a: `We are located at ${b.value?.address || '236, Rewaz Garden, Lahore, Pakistan'}. Our office is central to the Lahore legal district.`
  },
  {
    q: "What are your professional hours?",
    a: "We are open Monday through Friday from 8:00 AM to 6:00 PM, and Saturdays from 8:00 AM to 5:00 PM. We are closed on Sundays."
  },
  {
    q: "What types of cases do you handle?",
    a: "We provide comprehensive legal services, including corporate law, industrial disputes, and general legal counselling for both individuals and organizations."
  },
  {
    q: "How can I book a consultation?",
    a: "You can reach us directly via phone at +92 333 4211056 or use the contact form on our website to send an enquiry."
  }
])
</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900 selection:bg-blue-100 font-sans"
    :style="{ '--brand': accentColor, '--brand-dark': '#172554', '--brand-soft': '#eff6ff', '--brand-ink': '#1e40af' }"
  >
    <!-- Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink)">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 h-18 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <div class="bg-(--brand) p-1.5 rounded-md text-white">
            <UIcon name="i-lucide-scale" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-900">{{ businessName }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link" 
             :href="`#${link.toLowerCase()}`" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link }}
          </a>
          <UButton :to="`tel:${b?.phone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-6">
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Toggle -->
        <button 
          @click="toggleMenu" 
          class="md:hidden p-2 text-slate-600"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 p-6 flex flex-col gap-6 shadow-xl">
          <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link" 
             :href="`#${link.toLowerCase()}`" 
             @click="closeMenu"
             class="text-lg font-semibold text-slate-900 border-b border-slate-50 pb-2">
            {{ link }}
          </a>
          <UButton :to="`tel:${b?.phone}`" size="xl" block class="bg-(--brand) hover:bg-(--brand-dark) text-white">
            Call +92 333 4211056
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative min-h-[85vh] flex items-center overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img 
            :src="stockHero"
            class="w-full h-full object-cover brightness-[0.4]" 
            alt="Law Library and Legal Scales"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
          />
        </div>
        <div class="relative z-10 max-w-7xl mx-auto px-4 py-20 text-white">
          <div class="max-w-2xl space-y-8">
            <UBadge variant="subtle" class="bg-white/10 text-white backdrop-blur-md border-white/20 px-4 py-1">
              Established 16+ Years in Lahore
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-bold text-balance leading-tight">
              Professional Integrity. <br/>
              Expert Legal Counsel.
            </h1>
            <p class="text-xl md:text-2xl text-slate-200 text-pretty font-light leading-relaxed">
              Based in Rewaz Garden, {{ businessName }} provides comprehensive corporate, industrial, and civil legal assistance with a legacy of client satisfaction and quality results.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 pt-4">
              <UButton size="xl" :href="'#contact'" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 h-14 text-lg">
                Get Legal Assistance
              </UButton>
              <UButton size="xl" variant="outline" :href="'#services'" class="border-white/40 text-white hover:bg-white/10 px-8 h-14 text-lg backdrop-blur-sm">
                Our Services
              </UButton>
            </div>
            
            <div v-if="b?.review_rating" class="flex items-center gap-4 pt-6">
              <div class="flex items-center text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="text-white/90 text-sm font-medium">
                {{ b.review_rating }} Rating from {{ b.review_count }} Satisfied Clients
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Trusted Numbers -->
      <section class="bg-slate-50 py-12 border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center space-y-1">
              <div class="text-3xl font-bold text-slate-900">16+</div>
              <div class="text-sm text-slate-500 uppercase tracking-widest">Years Experience</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-bold text-slate-900">4.8/5</div>
              <div class="text-sm text-slate-500 uppercase tracking-widest">Client Rating</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-bold text-slate-900">100%</div>
              <div class="text-sm text-slate-500 uppercase tracking-widest">Client Satisfaction</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-bold text-slate-900">Expert</div>
              <div class="text-sm text-slate-500 uppercase tracking-widest">Barristers Team</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-2xl">
                <img 
                  :src="stockAbout" 
                  class="w-full h-full object-cover" 
                  alt="Legal professionals in consultation"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
              </div>
              <div class="absolute -bottom-8 -right-8 bg-(--brand) p-8 rounded-2xl text-white shadow-xl hidden lg:block max-w-xs">
                <p class="text-lg font-medium italic">"A name of quality and satisfaction for corporate and industrial organizations."</p>
              </div>
            </div>
            <div class="space-y-8">
              <div class="space-y-4">
                <h2 class="text-sm font-bold tracking-[0.2em] text-(--brand-ink) uppercase">About the Firm</h2>
                <h3 class="text-4xl font-bold text-slate-900 tracking-tight">Dedicated Legal Excellence Since 2008</h3>
              </div>
              <div class="text-lg text-slate-600 leading-relaxed space-y-6">
                <p>
                  {{ businessName }} is a well-established legal firm in Lahore with over 16 years of dedicated service. Our team of professional and highly knowledgeable barristers specializes in providing clear guidance and satisfying results for complex legal challenges.
                </p>
                <p>
                  We have built a strong reputation working with corporate and industrial organizations across Pakistan. We understand the unique hurdles industrialists face and work professionally to remove these obstacles, ensuring the "wheels of industry" keep turning smoothly.
                </p>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                  <div class="flex items-center gap-3 text-slate-800 font-medium">
                    <div class="bg-blue-50 p-2 rounded-full text-(--brand-ink)">
                      <UIcon name="i-lucide-check-circle" class="size-5" />
                    </div>
                    Honest Counselling
                  </div>
                  <div class="flex items-center gap-3 text-slate-800 font-medium">
                    <div class="bg-blue-50 p-2 rounded-full text-(--brand-ink)">
                      <UIcon name="i-lucide-check-circle" class="size-5" />
                    </div>
                    Corporate Experts
                  </div>
                  <div class="flex items-center gap-3 text-slate-800 font-medium">
                    <div class="bg-blue-50 p-2 rounded-full text-(--brand-ink)">
                      <UIcon name="i-lucide-check-circle" class="size-5" />
                    </div>
                    Results-Oriented
                  </div>
                  <div class="flex items-center gap-3 text-slate-800 font-medium">
                    <div class="bg-blue-50 p-2 rounded-full text-(--brand-ink)">
                      <UIcon name="i-lucide-check-circle" class="size-5" />
                    </div>
                    Clear Guidance
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-20 space-y-4">
            <h2 class="text-sm font-bold tracking-[0.2em] text-blue-400 uppercase">Areas of Practice</h2>
            <h3 class="text-4xl font-bold">Comprehensive Legal Solutions</h3>
            <p class="text-slate-400 text-lg">We provide expert legal assistance across multiple domains, ensuring our clients receive professional representation and strategic advice.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="service in services" :key="service.title" class="bg-slate-800/50 p-10 rounded-2xl border border-slate-700 hover:border-blue-500/50 transition-all group">
              <div class="bg-blue-500/10 p-4 rounded-xl w-fit text-blue-400 mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-8" />
              </div>
              <h4 class="text-2xl font-bold mb-4">{{ service.title }}</h4>
              <p class="text-slate-400 leading-relaxed mb-8">
                {{ service.desc }}
              </p>
              <a href="#contact" class="inline-flex items-center gap-2 text-blue-400 font-semibold hover:gap-3 transition-all">
                Learn More <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 mb-12">
          <h2 class="text-3xl font-bold text-slate-900 tracking-tight">Gallery & Environment</h2>
        </div>
        <div class="flex gap-4 px-4 overflow-x-auto pb-8 snap-x no-scrollbar">
          <div v-for="(img, i) in galleryImages" :key="i" class="min-w-[300px] md:min-w-[450px] aspect-video rounded-xl overflow-hidden snap-center shadow-md">
            <img 
              :src="img" 
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-500" 
              alt="Office environment" 
              loading="lazy"
              referrerpolicy="no-referrer"
            />
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-8">
            <div class="space-y-4">
              <h2 class="text-sm font-bold tracking-[0.2em] text-(--brand-ink) uppercase">Selected Reviews</h2>
              <h3 class="text-4xl font-bold text-slate-900 tracking-tight">Client Satisfaction & Satisfaction</h3>
            </div>
            <div class="flex items-center gap-6 bg-white p-6 rounded-2xl shadow-sm border border-slate-100">
              <div class="text-center">
                <div class="text-4xl font-bold text-slate-900">{{ b?.review_rating }}</div>
                <div class="text-xs text-slate-400 uppercase font-bold tracking-tighter">Avg Rating</div>
              </div>
              <div class="h-12 w-px bg-slate-100"></div>
              <div class="space-y-1">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <div class="text-sm font-medium text-slate-600">Based on {{ b?.review_count }} Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-2xl shadow-xs border border-slate-100 flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="text-xs text-slate-400">{{ review.When || 'Recently' }}</div>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-3.5 fill-current" />
              </div>
              <p class="text-slate-600 italic line-clamp-5 grow leading-relaxed">
                "{{ review.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Hours Section -->
      <section id="location" class="py-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-12 gap-16">
            <div class="lg:col-span-5 space-y-12">
              <div class="space-y-4">
                <h2 class="text-sm font-bold tracking-[0.2em] text-(--brand-ink) uppercase">Visit Us</h2>
                <h3 class="text-4xl font-bold text-slate-900 tracking-tight">Consultation & Planning</h3>
                <p class="text-slate-600 text-lg">Our office is situated in the vibrant Rewaz Garden district of Lahore, providing professional surroundings for sensitive legal matters.</p>
              </div>

              <div class="space-y-6">
                <div class="flex gap-4">
                  <div class="bg-blue-50 p-3 rounded-lg text-(--brand-ink) shrink-0 h-fit">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Our Address</h4>
                    <p class="text-slate-600 leading-relaxed">
                      {{ b?.address || '236, Rewaz Garden, Lahore, 54000, Pakistan' }}
                    </p>
                    <a :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address || 'Lawyers Inn Lahore')}`" 
                       target="_blank" rel="noopener noreferrer" 
                       class="text-(--brand-ink) text-sm font-bold hover:underline inline-block mt-2">
                      Get Directions
                    </a>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="bg-blue-50 p-3 rounded-lg text-(--brand-ink) shrink-0 h-fit">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div class="w-full">
                    <h4 class="font-bold text-slate-900 mb-4">Opening Hours</h4>
                    <div class="space-y-3">
                      <div 
                        v-for="(hours, day) in b?.open_hours" :key="day"
                        class="flex justify-between text-sm py-2 border-b border-slate-50 last:border-0"
                        :class="day === todayDay ? 'font-bold text-slate-900' : 'text-slate-600'"
                      >
                        <span>{{ day }}</span>
                        <span v-if="Array.isArray(hours)">{{ hours[0] }}</span>
                        <span v-else>{{ hours || 'Closed' }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="h-full min-h-[400px] rounded-3xl overflow-hidden shadow-inner border border-slate-100 relative bg-slate-50">
                <iframe
                  v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                  width="100%"
                  height="100%"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME&q=${b.latitude},${b.longitude || b.longtitude}`"
                ></iframe>
                <!-- Generic embed when no API Key is expected to be provided in prompt, but we can use a standard embed based on title and address -->
                <iframe
                  v-else
                  width="100%"
                  height="100%"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=AIzaSyA-REPLACE_ME&q=${encodeURIComponent(businessName + ' ' + (b?.address || 'Lahore'))}`"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section v-if="faq.length > 0" class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4">
          <div class="text-center mb-16 space-y-4">
            <h2 class="text-sm font-bold tracking-[0.2em] text-(--brand-ink) uppercase">FAQ</h2>
            <h3 class="text-4xl font-bold text-slate-900">Common Questions</h3>
          </div>
          <div class="space-y-4">
            <UAccordion :items="faq.map(f => ({ label: f.q, content: f.a }))" color="neutral" variant="soft" class="bg-white border border-slate-100 rounded-xl" />
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="bg-(--brand) rounded-[2.5rem] p-8 md:p-16 text-white grid lg:grid-cols-2 gap-16 overflow-hidden relative shadow-2xl">
            <!-- Decorative circle -->
            <div class="absolute -top-24 -right-24 size-96 bg-white/5 rounded-full blur-3xl"></div>
            
            <div class="space-y-12 relative z-10">
              <div class="space-y-6">
                <h3 class="text-4xl md:text-5xl font-bold leading-tight">Start Your Legal Journey Today</h3>
                <p class="text-blue-100 text-lg leading-relaxed max-w-md">
                  Whether you are a business owner requiring corporate counsel or an individual seeking legal guidance, our barristers are ready to help.
                </p>
              </div>

              <div class="space-y-8">
                <div class="flex items-center gap-6">
                  <div class="bg-white/10 p-4 rounded-2xl backdrop-blur-md">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-blue-200 text-sm font-medium uppercase tracking-widest">Call Our Office</p>
                    <p class="text-2xl font-bold">+92 333 4211056</p>
                  </div>
                </div>

                <div class="flex items-center gap-6">
                  <div class="bg-white/10 p-4 rounded-2xl backdrop-blur-md">
                    <UIcon name="i-lucide-mail" class="size-6" />
                  </div>
                  <div>
                    <p class="text-blue-200 text-sm font-medium uppercase tracking-widest">Email Enquiries</p>
                    <p class="text-2xl font-bold">lawyersinn.pk@gmail.com</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white rounded-3xl p-8 md:p-10 text-slate-900 shadow-xl relative z-10">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                    <input 
                      id="name" v-model="form.name" type="text" required maxlength="100"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) outline-hidden transition-all"
                      placeholder="Enter your name"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input 
                      id="email" v-model="form.email" type="email" required maxlength="254"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) outline-hidden transition-all"
                      placeholder="name@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    id="phone" v-model="form.phone" type="tel" maxlength="30"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) outline-hidden transition-all"
                    placeholder="+92 XXX XXXXXXX"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">How can we help?</label>
                  <textarea 
                    id="message" v-model="form.message" required rows="4" maxlength="2000"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) outline-hidden transition-all resize-none"
                    placeholder="Describe your legal needs..."
                  ></textarea>
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-4">
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block 
                    :disabled="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white h-14 text-lg"
                  >
                    {{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Legal Enquiry' }}
                  </UButton>
                  
                  <p class="text-xs text-slate-400 text-center">
                    This form opens your email app with your message ready to send.
                  </p>

                  <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 bg-green-50 text-green-700 rounded-xl text-sm font-medium text-center">
                    Your email app should have opened. If it did not, contact us directly at lawyersinn.pk@gmail.com
                  </div>
                  <div v-if="formStatus === 'error'" aria-live="polite" class="p-4 bg-red-50 text-red-700 rounded-xl text-sm font-medium text-center">
                    Please fill in all required fields.
                  </div>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-20">
          <div class="col-span-2 space-y-8">
            <a href="#" class="flex items-center gap-2">
              <div class="bg-blue-600 p-1.5 rounded-md text-white">
                <UIcon name="i-lucide-scale" class="size-6" />
              </div>
              <span class="font-bold text-2xl tracking-tight">{{ businessName }}</span>
            </a>
            <p class="text-slate-400 text-lg leading-relaxed max-w-sm">
              Providing professional legal counselling and corporate solutions in Lahore for over 16 years. Committed to satisfaction and honest results.
            </p>
          </div>
          
          <div>
            <h5 class="font-bold text-lg mb-6">Quick Links</h5>
            <ul class="space-y-4">
              <li v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link">
                <a :href="`#${link.toLowerCase()}`" class="text-slate-400 hover:text-white transition-colors">
                  {{ link }}
                </a>
              </li>
            </ul>
          </div>

          <div>
            <h5 class="font-bold text-lg mb-6">Contact Us</h5>
            <ul class="space-y-4 text-slate-400">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-blue-500 mt-1" />
                <span>{{ b?.address || 'Rewaz Garden, Lahore, PK' }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-blue-500" />
                <span>+92 333 4211056</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-mail" class="size-5 text-blue-500" />
                <span>lawyersinn.pk@gmail.com</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-900 flex flex-col md:flex-row justify-between items-center gap-6 text-slate-500 text-sm">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-8">
            <a href="#" class="hover:text-white transition-colors">Privacy Policy</a>
            <a href="#" class="hover:text-white transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white/95 backdrop-blur-md border-t border-slate-100 p-4 z-50 flex gap-3 pb-[env(safe-area-inset-bottom)] shadow-2xl">
      <UButton :to="`tel:${b?.phone}`" size="lg" class="grow bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-12">
        <UIcon name="i-lucide-phone" class="size-5 mr-2" /> Call Now
      </UButton>
      <UButton :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address || 'Lawyers Inn Lahore')}`" 
               size="lg" variant="outline" class="grow border-slate-200 text-slate-900 font-bold h-12">
        <UIcon name="i-lucide-map" class="size-5 mr-2" /> Directions
      </UButton>
    </div>
  </div>
</template>

<style>
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}

html {
  scroll-behavior: smooth;
}

:root {
  scroll-padding-top: 5rem;
}
</style>
