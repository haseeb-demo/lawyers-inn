<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: infoData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => infoData.value || {})

// --- Helpers & Normalization ---
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return (!res || res.toLowerCase() === 'n/a') ? '' : res
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

const businessName = computed(() => cleanString(b.value?.title) || 'Lawyers Inn')
const category = computed(() => cleanString(b.value?.category) || 'Law Firm')
const phone = computed(() => cleanString(b.value?.phone))
const address = computed(() => cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const rating = computed(() => b.value?.review_rating || 0)
const reviewCount = computed(() => b.value?.review_count || 0)

// --- Business Logic ---
// We extract "16 years" from Ali Musa's review to use as a trust signal
const establishmentYears = 16 

const services = [
  { title: 'Corporate Law', description: 'Comprehensive legal strategies for industrial organizations and corporate entities to ensure smooth operations.' },
  { title: 'Civil Litigation', description: 'Expert representation in civil disputes, providing professional counsel and effective resolution strategies.' },
  { title: 'Legal Counselling', description: 'Knowledgeable barristers offering clear guidance and honest assessments for complex legal needs.' },
  { title: 'Industrial Compliance', description: 'Assisting industrialists in navigating departmental hurdles and regulatory requirements in Pakistan.' }
]

const reviews = computed(() => {
  const list = safeArray<any>(b.value?.user_reviews)
  return list
    .filter(r => cleanString(r.Description || r.text_original))
    .slice(0, 6)
    .map(r => ({
      id: r.review_id,
      name: cleanString(r.Name) || 'Verified Client',
      rating: r.Rating || 5,
      text: cleanString(r.text_original || r.Description),
      date: r.When || 'Recently',
      avatar: r.ProfilePicture || ''
    }))
})

// --- State & UI ---
const isMenuOpen = ref(false)
const today = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// --- SEO & Schema ---
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${businessName.value} | Expert Legal Services in ${city.value}`,
  description: `Lawyers Inn provides professional legal counsel and corporate assistance in Lahore. With over ${establishmentYears} years of experience, our barristers support industrial and private clients.`,
  ogTitle: `${businessName.value} - Professional Law Firm`,
  ogDescription: `Specializing in corporate law, industrial compliance, and civil litigation in ${city.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: city.value,
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: 'PK'
    },
    telephone: phone.value,
    aggregateRating: rating.value ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    } : undefined,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, hours]) => ({
      dayOfWeek: day,
      opens: Array.isArray(hours) && hours[0] !== 'Closed' ? hours[0].split('–')[0] : '00:00',
      closes: Array.isArray(hours) && hours[0] !== 'Closed' ? hours[0].split('–')[1] : '00:00'
    }))
  })
])

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// --- Contact Form ---
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) return // Honeypot
  if (!form.value.name || !form.value.email || !form.value.message) return
  
  formStatus.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'N/A'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:lawyersinn.pk@gmail.com?subject=${subject}&body=${body}`
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-blue-100 font-sans" :style="{
    '--brand': '#1e3a8a',
    '--brand-dark': '#172554',
    '--brand-soft': '#eff6ff',
    '--brand-ink': '#1e3a8a'
  }">
    
    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white font-serif text-xl font-bold">L</div>
          <span class="text-xl font-serif font-bold tracking-tight text-slate-900 group-hover:text-(--brand-ink) transition-colors">{{ businessName }}</span>
        </a>

        <div class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton 
            :to="`tel:${phone}`"
            color="blue" 
            variant="solid" 
            class="bg-(--brand) hover:bg-(--brand-dark) shadow-sm"
          >
            Call Now
          </UButton>
        </div>

        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 p-6 flex flex-col gap-4 shadow-xl">
          <a href="#about" @click="isMenuOpen = false" class="text-lg font-medium py-2">About Us</a>
          <a href="#services" @click="isMenuOpen = false" class="text-lg font-medium py-2">Services</a>
          <a href="#reviews" @click="isMenuOpen = false" class="text-lg font-medium py-2">Testimonials</a>
          <a href="#contact" @click="isMenuOpen = false" class="text-lg font-medium py-2">Contact</a>
          <UButton :to="`tel:${phone}`" block size="lg" color="blue" class="bg-(--brand)">
            {{ phone }}
          </UButton>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative min-h-[80vh] flex items-center pt-20 pb-32 overflow-hidden">
        <div class="absolute inset-0 z-0">
          <!-- Fallback stock image of a professional legal setting -->
          <img 
            src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=2070&auto=format&fit=crop" 
            alt="Professional Law Office"
            class="w-full h-full object-cover opacity-10"
            loading="eager"
            fetchpriority="high"
          />
          <div class="absolute inset-0 bg-linear-to-b from-white via-white/80 to-white"></div>
        </div>

        <div class="max-w-7xl mx-auto px-4 relative z-10 w-full">
          <div class="max-w-3xl">
            <UBadge variant="soft" color="blue" class="mb-6 px-3 py-1 text-sm font-semibold uppercase tracking-wider">
              EST. 2010 • {{ establishmentYears }}+ Years of Excellence
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-serif font-bold text-slate-900 leading-tight mb-6">
              Expert Legal Counsel for <span class="text-(--brand-ink)">Corporate & Private</span> Clients
            </h1>
            <p class="text-xl text-slate-600 mb-10 leading-relaxed max-w-2xl text-pretty">
              Lawyers Inn is a premier legal firm in Lahore providing sophisticated advocacy and professional guidance. Our barristers specialize in corporate litigation, industrial compliance, and comprehensive legal counselling.
            </p>
            <div class="flex flex-col sm:flex-row items-center gap-4">
              <UButton size="xl" color="blue" class="bg-(--brand) hover:bg-(--brand-dark) px-8 h-14 text-lg font-bold" to="#contact">
                Consult a Barrister
              </UButton>
              <UButton size="xl" variant="ghost" color="gray" class="px-8 h-14 text-lg font-bold" to="#services">
                Our Practice Areas
              </UButton>
            </div>

            <div v-if="rating" class="mt-12 flex items-center gap-6">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" :class="i <= Math.floor(rating) ? 'fill-amber-500' : 'opacity-30'" />
              </div>
              <p class="text-sm text-slate-500">
                <span class="font-bold text-slate-900">{{ rating }} / 5.0</span> based on {{ reviewCount }} client reviews
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-(--brand-soft) border-y border-blue-100">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <div class="text-3xl font-serif font-bold text-(--brand-ink)">{{ establishmentYears }}+</div>
              <div class="text-sm text-slate-600 uppercase tracking-wide mt-1">Years Experience</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-serif font-bold text-(--brand-ink)">{{ reviewCount }}+</div>
              <div class="text-sm text-slate-600 uppercase tracking-wide mt-1">Satisfied Clients</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-serif font-bold text-(--brand-ink)">Lahore</div>
              <div class="text-sm text-slate-600 uppercase tracking-wide mt-1">Local Presence</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-serif font-bold text-(--brand-ink)">Experts</div>
              <div class="text-sm text-slate-600 uppercase tracking-wide mt-1">In-house Barristers</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-4/5 rounded-2xl overflow-hidden shadow-2xl">
                <img 
                  src="https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=2070&auto=format&fit=crop" 
                  alt="Legal professionals working"
                  class="w-full h-full object-cover"
                />
              </div>
              <div class="absolute -bottom-8 -right-8 bg-white p-8 rounded-xl shadow-lg border border-slate-100 hidden md:block">
                <div class="flex flex-col gap-2">
                  <div class="flex gap-1 text-amber-500">
                    <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="fill-current" />
                  </div>
                  <p class="text-sm font-medium italic">"Professional, cooperative, and honest."</p>
                  <p class="text-xs text-slate-500 text-right">— Rao Mubariz</p>
                </div>
              </div>
            </div>
            
            <div>
              <h2 class="text-4xl font-serif font-bold text-slate-900 mb-8">A Legacy of Legal Excellence</h2>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  For over sixteen years, Lawyers Inn has stood as a beacon of reliability for corporate and industrial organizations in Pakistan. We understand that navigating the complex legal landscape can be challenging, which is why we provide professional legal solutions tailored to remove hurdles and facilitate growth.
                </p>
                <p>
                  Our firm is built on the pillars of quality and customer satisfaction. Many organizations rely on our expert suggestions to run their businesses smoothly, trusting our barristers for their deep knowledge and professional approach.
                </p>
                <div class="grid sm:grid-cols-2 gap-4 mt-8">
                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="text-(--brand-ink) size-6" />
                    <span class="font-medium text-slate-900">Corporate Counselling</span>
                  </div>
                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="text-(--brand-ink) size-6" />
                    <span class="font-medium text-slate-900">Industrial Assistance</span>
                  </div>
                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="text-(--brand-ink) size-6" />
                    <span class="font-medium text-slate-900">Legal Representation</span>
                  </div>
                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="text-(--brand-ink) size-6" />
                    <span class="font-medium text-slate-900">Litigation Strategy</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Practice Areas -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-4xl font-serif font-bold text-slate-900 mb-4">Practice Areas</h2>
            <p class="text-lg text-slate-600">Our firm provides a diverse range of legal services designed to protect your interests and support your professional goals.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div 
              v-for="service in services" 
              :key="service.title"
              class="bg-white p-8 rounded-xl shadow-sm hover:shadow-md transition-shadow border border-slate-100 group"
            >
              <div class="size-12 bg-(--brand-soft) rounded-lg flex items-center justify-center text-(--brand-ink) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-scale" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 text-sm leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col lg:flex-row gap-16">
            <div class="lg:w-1/3">
              <h2 class="text-4xl font-serif font-bold text-slate-900 mb-6">Why Clients Trust Lawyers Inn</h2>
              <p class="text-slate-600 text-lg mb-8">
                With a 4.8-star rating, our commitment to honesty and professionalism is reflected in the feedback of those we represent.
              </p>
              <UButton size="xl" color="blue" variant="outline" class="border-(--brand) text-(--brand-ink) hover:bg-(--brand-soft)" to="#contact">
                Book a Consultation
              </UButton>
            </div>
            
            <div class="lg:w-2/3 grid sm:grid-cols-2 gap-8">
              <div class="flex gap-4">
                <div class="shrink-0 size-10 bg-(--brand-soft) rounded-full flex items-center justify-center text-(--brand-ink)">
                  <UIcon name="i-lucide-award" class="size-5" />
                </div>
                <div>
                  <h4 class="font-bold text-slate-900 mb-2">Knowledgeable Barristers</h4>
                  <p class="text-sm text-slate-600">Our team is frequently recommended for their deep understanding of Pakistani law and professional conduct.</p>
                </div>
              </div>
              <div class="flex gap-4">
                <div class="shrink-0 size-10 bg-(--brand-soft) rounded-full flex items-center justify-center text-(--brand-ink)">
                  <UIcon name="i-lucide-shield-check" class="size-5" />
                </div>
                <div>
                  <h4 class="font-bold text-slate-900 mb-2">Honest Guidance</h4>
                  <p class="text-sm text-slate-600">Integrity is at our core. We guide clients clearly at every step, ensuring transparent and realistic expectations.</p>
                </div>
              </div>
              <div class="flex gap-4">
                <div class="shrink-0 size-10 bg-(--brand-soft) rounded-full flex items-center justify-center text-(--brand-ink)">
                  <UIcon name="i-lucide-handshake" class="size-5" />
                </div>
                <div>
                  <h4 class="font-bold text-slate-900 mb-2">Corporate Specialization</h4>
                  <p class="text-sm text-slate-600">Expertise in smoothing departmental hurdles for industrial and commercial organizations.</p>
                </div>
              </div>
              <div class="flex gap-4">
                <div class="shrink-0 size-10 bg-(--brand-soft) rounded-full flex items-center justify-center text-(--brand-ink)">
                  <UIcon name="i-lucide-trending-up" class="size-5" />
                </div>
                <div>
                  <h4 class="font-bold text-slate-900 mb-2">Proven Results</h4>
                  <p class="text-sm text-slate-600">Sixteen years of delivering satisfying legal outcomes for complex cases in Lahore.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Testimonials -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex items-center justify-between mb-12">
            <div>
              <h2 class="text-4xl font-serif font-bold text-slate-900 mb-2">Selected Reviews</h2>
              <p class="text-slate-600">What our clients say about their experience with us.</p>
            </div>
            <UButton 
              v-if="b?.link" 
              :to="b.link" 
              target="_blank" 
              variant="link" 
              color="gray"
              class="hidden sm:flex"
            >
              View all Google Reviews <UIcon name="i-lucide-external-link" />
            </UButton>
          </div>

          <div class="grid md:grid-cols-3 gap-6">
            <div 
              v-for="rev in reviews" 
              :key="rev.id"
              class="bg-white p-6 rounded-xl border border-slate-100 shadow-sm flex flex-col"
            >
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="rev.avatar" :alt="rev.name" size="sm" />
                <div>
                  <div class="font-bold text-sm text-slate-900">{{ rev.name }}</div>
                  <div class="flex gap-0.5 text-amber-500">
                    <UIcon v-for="s in 5" :key="s" name="i-lucide-star" :class="s <= rev.rating ? 'fill-current' : 'opacity-20'" class="size-3" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 text-sm leading-relaxed mb-4 italic grow line-clamp-4">"{{ rev.text }}"</p>
              <div class="text-[10px] text-slate-400 uppercase tracking-widest">{{ rev.date }}</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Business Details & Opening Hours -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Opening Hours -->
            <div class="bg-slate-50 p-8 rounded-2xl border border-slate-100">
              <h3 class="text-2xl font-serif font-bold text-slate-900 mb-6 flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="text-(--brand-ink)" />
                Operating Hours
              </h3>
              <div class="space-y-4">
                <div 
                  v-for="(hours, day) in (b?.open_hours || {})" 
                  :key="day"
                  class="flex items-center justify-between py-2 border-b border-slate-200 last:border-0"
                  :class="{ 'font-bold text-(--brand-ink)': today === day }"
                >
                  <span class="text-sm">{{ day }}</span>
                  <span class="text-sm">
                    <template v-if="Array.isArray(hours)">
                      {{ hours[0] }}
                    </template>
                    <template v-else>Closed</template>
                  </span>
                </div>
              </div>
            </div>

            <!-- FAQ -->
            <div>
              <h3 class="text-2xl font-serif font-bold text-slate-900 mb-8">Frequently Asked Questions</h3>
              <div class="space-y-2">
                <UAccordion 
                  color="blue"
                  variant="ghost"
                  :items="[
                    { label: 'Where is your firm located?', content: `We are situated at ${address}. Visit us in Rewaz Garden for a personal consultation.` },
                    { label: 'What types of law do you handle?', content: 'Our barristers are experts in corporate law, industrial compliance, civil litigation, and general legal counselling.' },
                    { label: 'How can I schedule a consultation?', content: 'You can reach us directly via phone at ' + phone + ' or use our contact form to send an enquiry.' },
                    { label: 'Do you work with corporate organizations?', content: 'Yes, we specialize in helping corporate and industrial organizations smooth over legal hurdles and departmental compliance.' }
                  ]"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-4xl font-serif font-bold mb-6">Contact Us Today</h2>
              <p class="text-slate-400 text-lg mb-10">
                Discuss your legal requirements with our professional team. We provide honest guidance and clear communication throughout your case.
              </p>
              
              <div class="space-y-6">
                <a :href="`tel:${phone}`" class="flex items-center gap-4 group">
                  <div class="size-12 bg-white/10 rounded-lg flex items-center justify-center group-hover:bg-(--brand) transition-colors">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-400 uppercase tracking-widest">Call Directly</div>
                    <div class="text-lg font-bold">{{ phone }}</div>
                  </div>
                </a>
                <div class="flex items-center gap-4">
                  <div class="size-12 bg-white/10 rounded-lg flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-400 uppercase tracking-widest">Office Address</div>
                    <div class="text-lg font-bold">{{ address }}</div>
                  </div>
                </div>
              </div>

              <!-- Map Fallback / Directions -->
              <div class="mt-12">
                <UButton 
                  v-if="b?.link" 
                  :to="b.link" 
                  target="_blank" 
                  color="white" 
                  variant="solid" 
                  class="h-12 px-6"
                >
                  Get Directions on Google Maps
                </UButton>
              </div>
            </div>

            <div class="bg-white rounded-2xl p-8 text-slate-900 shadow-2xl">
              <h3 class="text-2xl font-bold mb-6">Send an Enquiry</h3>
              <form @submit.prevent="submitForm" class="space-y-4">
                <input type="text" name="website" v-model="form.website" class="hidden" tabindex="-1" aria-hidden="true" />
                
                <div>
                  <label class="block text-sm font-bold text-slate-700 mb-1">Your Full Name *</label>
                  <input 
                    type="text" 
                    required 
                    v-model="form.name"
                    maxlength="100"
                    placeholder="John Doe"
                    class="w-full h-12 px-4 rounded-lg border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-blue-100 outline-hidden transition-all"
                  />
                </div>
                
                <div class="grid sm:grid-cols-2 gap-4">
                  <div>
                    <label class="block text-sm font-bold text-slate-700 mb-1">Email Address *</label>
                    <input 
                      type="email" 
                      required 
                      v-model="form.email"
                      maxlength="254"
                      placeholder="john@example.com"
                      class="w-full h-12 px-4 rounded-lg border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-blue-100 outline-hidden transition-all"
                    />
                  </div>
                  <div>
                    <label class="block text-sm font-bold text-slate-700 mb-1">Phone Number</label>
                    <input 
                      type="tel" 
                      v-model="form.phone"
                      maxlength="30"
                      placeholder="+92..."
                      class="w-full h-12 px-4 rounded-lg border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-blue-100 outline-hidden transition-all"
                    />
                  </div>
                </div>
                
                <div>
                  <label class="block text-sm font-bold text-slate-700 mb-1">How can we help? *</label>
                  <textarea 
                    required 
                    v-model="form.message"
                    maxlength="2000"
                    rows="4"
                    placeholder="Briefly describe your legal needs..."
                    class="w-full p-4 rounded-lg border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-blue-100 outline-hidden transition-all"
                  ></textarea>
                </div>

                <div class="pt-2">
                  <p class="text-xs text-slate-500 mb-4">
                    This form opens your email app with your message ready to send.
                  </p>
                  
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block 
                    color="blue" 
                    class="bg-(--brand) h-14 font-bold"
                    :loading="formStatus === 'sending'"
                    :disabled="formStatus === 'success'"
                  >
                    {{ formStatus === 'success' ? 'Email App Opened' : 'Submit Enquiry' }}
                  </UButton>
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="bg-green-50 text-green-700 p-4 rounded-lg text-sm border border-green-100">
                  Your email application should have opened. If it did not, contact us directly at lawyersinn.pk@gmail.com.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="bg-slate-50 border-t border-slate-200 py-16 text-slate-600">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="md:col-span-1">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-(--brand) rounded flex items-center justify-center text-white font-serif font-bold text-sm">L</div>
              <span class="font-serif font-bold text-lg text-slate-900">{{ businessName }}</span>
            </div>
            <p class="text-sm leading-relaxed mb-6">
              A premier law firm in Lahore with 16 years of professional experience in corporate and civil litigation.
            </p>
          </div>
          
          <div>
            <h5 class="font-bold text-slate-900 mb-6">Explore</h5>
            <ul class="space-y-3 text-sm">
              <li><a href="#about" class="hover:text-(--brand-ink)">About Our Firm</a></li>
              <li><a href="#services" class="hover:text-(--brand-ink)">Practice Areas</a></li>
              <li><a href="#reviews" class="hover:text-(--brand-ink)">Client Reviews</a></li>
              <li><a href="#contact" class="hover:text-(--brand-ink)">Contact Us</a></li>
            </ul>
          </div>
          
          <div>
            <h5 class="font-bold text-slate-900 mb-6">Contact</h5>
            <ul class="space-y-3 text-sm">
              <li class="flex gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-slate-400" />
                <span>{{ address }}</span>
              </li>
              <li class="flex gap-2">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 text-slate-400" />
                <span>{{ phone }}</span>
              </li>
            </ul>
          </div>
          
          <div>
            <h5 class="font-bold text-slate-900 mb-6">Business Hours</h5>
            <p class="text-sm">Monday – Friday: 8 AM – 6 PM</p>
            <p class="text-sm">Saturday: 8 AM – 5 PM</p>
            <p class="text-sm">Sunday: Closed</p>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-4 text-xs">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
             <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:underline">Visit us on Google Maps</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white border-t border-slate-200 p-3 pb-[env(safe-area-inset-bottom)] flex gap-3 shadow-[0_-4px_12px_rgba(0,0,0,0.05)]">
      <UButton 
        v-if="phone" 
        :to="`tel:${phone}`"
        size="lg" 
        class="grow bg-(--brand) h-12 font-bold"
        icon="i-lucide-phone"
      >
        Call Us
      </UButton>
      <UButton 
        v-if="b?.link" 
        :to="b.link" 
        size="lg" 
        variant="outline" 
        class="grow border-(--brand) text-(--brand-ink) h-12 font-bold"
        icon="i-lucide-map-pin"
      >
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Nuxt UI primary color customization */
:root {
  --brand-primary: #1e3a8a;
}

.font-serif {
  font-family: 'Playfair Display', Georgia, serif;
}

/* Hide scrollbar for cleaner look during sticky bar usage */
html {
  scrollbar-gutter: stable;
}
</style>
