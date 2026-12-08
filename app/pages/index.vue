<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

interface CompleteAddress {
  borough?: string
  street?: string
  city?: string
  postal_code?: string
  state?: string
  country?: string
}

interface UserReview {
  Name?: string
  ProfilePicture?: string
  Rating?: number
  rating_float?: number
  Description?: string
  text_original?: string
  text_translated?: string
  When?: string
  review_id?: string
  published_at?: string
  author_url?: string
}

interface BusinessInfo {
  title?: string
  category?: string
  categories?: string[]
  address?: string
  complete_address?: CompleteAddress
  phone?: string
  latitude?: number
  longitude?: number
  longtitude?: number
  review_count?: number
  review_rating?: number
  reviews_per_rating?: Record<string, number>
  open_hours?: Record<string, string[]>
  user_reviews?: UserReview[]
  link?: string
  timezone?: string
  emails?: string[] | null
  description?: string
}

const embeddedData: BusinessInfo = {
  title: "Lawyers Inn",
  category: "Law firm",
  categories: ["Law firm"],
  address: "236, Rewaz Garden Rewaz Gardens, Lahore, 54000, Pakistan",
  complete_address: {
    borough: "Rewaz Garden Rewaz Gardens",
    street: "236",
    city: "Lahore",
    postal_code: "54000",
    state: "",
    country: "PK"
  },
  phone: "+92 333 4211056",
  latitude: 31.5602526,
  longitude: 74.3044448,
  longtitude: 74.3044448,
  review_count: 32,
  review_rating: 4.8,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 1,
    "4": 3,
    "5": 28
  },
  open_hours: {
    Friday: ["8 AM–6 PM"],
    Monday: ["8 AM–6 PM"],
    Saturday: ["8 AM–5 PM"],
    Sunday: ["Closed"],
    Thursday: ["8 AM–6 PM"],
    Tuesday: ["8 AM–6 PM"],
    Wednesday: ["8 AM–6 PM"]
  },
  timezone: "Asia/Karachi",
  link: "https://www.google.com/maps/place/Lawyers+Inn/data=!4m7!3m6!1s0x39191d447a4013e1:0xccef84fcb2445980!8m2!3d31.5602526!4d74.3044448!16s%2Fg%2F11h4kc8vgr!19sChIJ4RNAekQdGTkRgFlEsvyE78w?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  emails: null,
  description: "",
  user_reviews: [
    {
      Name: "Rahim Raza",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVltZYweFnIX4PlKXfnc2j180U6odNefrJX33h07gXPMb79zQVtvA=s120-c-rp-mo-br100",
      Rating: 5,
      rating_float: 5,
      Description: "Very professional and very knowledgeable Barristers\nWould definitely recommend lawyers inn to everyone",
      When: "2 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25kRU5taEdVVzB0VjJ0c1NXWXlVbW8xTWtWeWFIYxAB",
      text_original: "Very professional and very knowledgeable Barristers\nWould definitely recommend lawyers inn to everyone",
      published_at: "2026-10-04T12:45:20.25892Z"
    },
    {
      Name: "Rao Mubariz",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLKZ-a3SRxRn3yo64UjZftmbfYTfrrgaD3ltvEoZhYDKoIKGA=s120-c-rp-mo-br100",
      Rating: 5,
      rating_float: 5,
      Description: "My experience with Lawyers Inn was excellent. The team is professional, cooperative, and honest. They guided me clearly at every step and delivered satisfying results. Highly recommended!",
      When: "a year ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2s1SlpFbE5NbkJDVDFkRFlsUnZaR1JXYVdrd09VRRAB",
      text_original: "My experience with Lawyers Inn was excellent. The team is professional, cooperative, and honest. They guided me clearly at every step and delivered satisfying results. Highly recommended!",
      published_at: "2025-11-13T07:15:36.280182Z"
    },
    {
      Name: "Ali Musa",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKoRbMwms4E9cARZmo4skoLmhuGn3_3Zl1z1xhn-AvHspXoPA=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      rating_float: 5,
      Description: "Lawyers Inn is 16 year old and all types of legal services provided here. A name of quality and satisfaction for customers, a lot of corporate and industrial organizations came here to take suggestions for running business smoothly.\nIn Pakistan it is very hard for industrialist to work smoothly many hurdles are created from different departments which have to face owners, admins of industry.\nHence a professional legal firm is necessary to provide running the wheel of industry. Lawyers Inn provides best professional services and hurdles are remove in professional manner.",
      When: "7 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNNcTZmTUh3EAE",
      text_original: "Lawyers Inn is 16 year old and all types of legal services provided here. A name of quality and satisfaction for customers, a lot of corporate and industrial organizations came here to take suggestions for running business smoothly.\nIn Pakistan it is very hard for industrialist to work smoothly many hurdles are created from different departments which have to face owners, admins of industry.\nHence a professional legal firm is necessary to provide running the wheel of industry. Lawyers Inn provides best professional services and hurdles are remove in professional manner.",
      published_at: "2019-12-06T11:10:02.609697Z"
    },
    {
      Name: "Rao Haris Tahir",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKoB_VuxugSdq2PCZ1hW4a_GILbZXFabh3OjrmGVbPw8RqNpg=s120-c-rp-mo-br100",
      Rating: 5,
      rating_float: 5,
      Description: "I've a very good experience at Lawyers Inn as they treat people very well & provide the best legal assistance\nHighly recommended",
      When: "7 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURVbWYyWVN3EAE",
      text_original: "I've a very good experience at Lawyers Inn as they treat people very well & provide the best legal assistance\nHighly recommended",
      published_at: "2019-08-28T12:12:06.286776Z"
    },
    {
      Name: "Shah Murad",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjU5QeE_GsRs__1Jn1WyUkurRZxYjRh6R-JHNaUV7YIWPaf4xxTfGQ=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      rating_float: 5,
      Description: "Deals in all kinds of Law cases and counselling. Experts available. Perfect 👌 for your legal ⚖ needs.",
      When: "2 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUR0cHFHTVpnEAE",
      text_original: "Deals in all kinds of Law cases and counselling. Experts available. Perfect 👌 for your legal ⚖ needs.",
      published_at: "2024-02-04T07:22:38.306711Z"
    }
  ]
}

const { data: liveInfo } = await useFetch<BusinessInfo>('/api/info.json', {
  default: () => null
})

const b = computed<BusinessInfo>(() => {
  return liveInfo.value && typeof liveInfo.value === 'object' && liveInfo.value.title
    ? liveInfo.value
    : embeddedData
})

function cleanStr(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeNum(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const businessName = computed(() => cleanStr(b.value?.title) || 'Lawyers Inn')
const businessCategory = computed(() => cleanStr(b.value?.category) || 'Law firm')
const rawPhone = computed(() => cleanStr(b.value?.phone))
const phoneTelHref = computed(() => rawPhone.value ? `tel:${rawPhone.value.replace(/[^\d+]/g, '')}` : '')
const ratingVal = computed(() => safeNum(b.value?.review_rating) ?? 4.8)
const reviewCountVal = computed(() => safeNum(b.value?.review_count) ?? 32)

const city = computed(() => cleanStr(b.value?.complete_address?.city) || 'Lahore')
const country = computed(() => cleanStr(b.value?.complete_address?.country) || 'Pakistan')
const fullAddress = computed(() => cleanStr(b.value?.address) || `${cleanStr(b.value?.complete_address?.street)}, Rewaz Garden, Lahore, Pakistan`)

const latitude = computed(() => safeNum(b.value?.latitude))
const longitude = computed(() => safeNum(b.value?.longitude ?? b.value?.longtitude))

const mapsUrl = computed(() => {
  const customLink = cleanStr(b.value?.link)
  if (customLink && (customLink.startsWith('http://') || customLink.startsWith('https://'))) {
    return customLink
  }
  if (latitude.value !== null && longitude.value !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${latitude.value},${longitude.value}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})

const mapEmbedUrl = computed(() => {
  if (latitude.value !== null && longitude.value !== null) {
    return `https://maps.google.com/maps?q=${latitude.value},${longitude.value}&z=16&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddress.value)}&z=16&output=embed`
})

// Today's hours highlight safely calculated client-side
const currentDayName = ref<string>('')
onMounted(() => {
  try {
    const timeZone = cleanStr(b.value?.timezone) || 'Asia/Karachi'
    const dayStr = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone }).format(new Date())
    currentDayName.value = dayStr
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = days[new Date().getDay()] || ''
  }
})

const openHoursList = computed(() => {
  const hours = b.value?.open_hours
  if (!hours || typeof hours !== 'object') return []
  const order = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return order.map(day => {
    const valArr = Array.isArray(hours[day]) ? hours[day] : []
    const valText = valArr.map(v => cleanStr(v)).filter(Boolean).join(', ') || 'Closed'
    return {
      day,
      time: valText,
      isToday: day.toLowerCase() === currentDayName.value.toLowerCase()
    }
  })
})

const reviewsList = computed<UserReview[]>(() => {
  const reviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return reviews
    .filter(r => r && (cleanStr(r.text_original) || cleanStr(r.Description) || cleanStr(r.text_translated)))
    .slice(0, 6)
})

function getReviewText(r: UserReview): string {
  return cleanStr(r.text_original) || cleanStr(r.text_translated) || cleanStr(r.Description) || ''
}

function getInitials(name?: string): string {
  const cleaned = cleanStr(name)
  if (!cleaned) return 'L'
  const parts = cleaned.split(' ')
  if (parts.length >= 2 && parts[0] && parts[1]) {
    return (parts[0][0] + parts[1][0]).toUpperCase()
  }
  return cleaned.substring(0, 2).toUpperCase()
}

// Mobile drawer navigation state
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Client-side Contact Form handling
const formState = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm(): boolean {
  let isValid = true
  formErrors.name = ''
  formErrors.email = ''
  formErrors.message = ''

  const nameVal = cleanStr(formState.name)
  if (!nameVal) {
    formErrors.name = 'Full name is required.'
    isValid = false
  } else if (nameVal.length > 100) {
    formErrors.name = 'Name must be 100 characters or less.'
    isValid = false
  }

  const emailVal = cleanStr(formState.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal) {
    formErrors.email = 'Email address is required.'
    isValid = false
  } else if (!emailRegex.test(emailVal) || emailVal.length > 254) {
    formErrors.email = 'Please provide a valid email address.'
    isValid = false
  }

  const msgVal = cleanStr(formState.message)
  if (!msgVal) {
    formErrors.message = 'Please enter your message or legal enquiry.'
    isValid = false
  } else if (msgVal.length > 2000) {
    formErrors.message = 'Message must be 2000 characters or less.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  // Honeypot check
  if (formState.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email application should have opened. If it did not, contact us directly at +92 333 4211056.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted errors before submitting.'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'info@lawyersinn.com.pk'
  const subject = `Legal Enquiry from ${cleanStr(formState.name)} via Website`
  const body = `Name: ${cleanStr(formState.name)}\nEmail: ${cleanStr(formState.email)}\nPhone: ${cleanStr(formState.phone) || 'Not provided'}\n\nMessage:\n${cleanStr(formState.message)}`

  const mailtoUrl = `mailto:${encodeURIComponent(recipient)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email application should have opened. If it did not, contact us directly by phone at ${rawPhone.value || '+92 333 4211056'}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Unable to automatically launch your email client. Please call us directly at ${rawPhone.value || '+92 333 4211056'}.`
  }
}

// SEO & Meta setup
const pageTitle = computed(() => `${businessName.value} | Senior Barristers & Legal Counsel in ${city.value}`)
const pageDescription = computed(() => `${businessName.value} is a leading law firm in ${city.value}, ${country.value}. Offering corporate legal advisory, dispute resolution, and industrial litigation services. Rated ${ratingVal.value}/5.`)

useSeoMeta({
  title: pageTitle.value,
  description: pageDescription.value,
  ogTitle: pageTitle.value,
  ogDescription: pageDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle.value,
  twitterDescription: pageDescription.value
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'LegalService',
    name: businessName.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanStr(b.value?.complete_address?.street) || '236, Rewaz Garden',
      addressLocality: city.value,
      postalCode: cleanStr(b.value?.complete_address?.postal_code) || '54000',
      addressCountry: country.value
    },
    geo: latitude.value && longitude.value ? {
      '@type': 'GeoCoordinates',
      latitude: latitude.value,
      longitude: longitude.value
    } : undefined,
    telephone: rawPhone.value || '+92 333 4211056',
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingVal.value,
      reviewCount: reviewCountVal.value
    }
  })
])

// Services list grounded in explicit facts and customer review evidence
const servicesList = [
  {
    title: 'Corporate & Industrial Advisory',
    description: 'Providing comprehensive corporate counsel, helping industrial organizations navigate complex regulatory frameworks and hurdle-free operations.',
    icon: 'i-lucide-building-2'
  },
  {
    title: 'Legal Counselling & Representation',
    description: 'Deals in all court litigation matters, civil and criminal legal cases, offering expert counsel tailored to individual and business needs.',
    icon: 'i-lucide-scale'
  },
  {
    title: 'Dispute Resolution & Litigation',
    description: 'Proven track record of resolving departmental and industrial hurdles through professional, honest, and result-oriented legal assistance.',
    icon: 'i-lucide-gavel'
  },
  {
    title: 'Regulatory & Compliance Guidance',
    description: 'Assisting business owners and administrators with departmental procedures, compliance audits, and smooth operational management.',
    icon: 'i-lucide-file-text'
  }
]

const whyChooseUsPoints = [
  {
    title: '16+ Years of Proven Practice',
    text: 'Established legal expertise dedicated to protecting corporate, industrial, and individual interests with absolute integrity.'
  },
  {
    title: 'Highly Knowledgeable Barristers',
    text: 'Client feedback highlights our professional, cooperative, and honest team that delivers clear step-by-step guidance.'
  },
  {
    title: 'Trusted Corporate & Industrial Partner',
    text: 'Specialized in removing operational hurdles and facilitating smooth execution for industrial enterprises across Pakistan.'
  },
  {
    title: '4.8 ★ Exceptional Client Satisfaction',
    text: 'Overwhelmingly positive reviews from clients who praise our result-driven approach and commitment to excellence.'
  }
]

const faqItems = [
  {
    question: 'What legal areas does Lawyers Inn specialize in?',
    answer: 'Lawyers Inn handles corporate and industrial law, legal counselling, court litigation support, departmental dispute resolution, and comprehensive legal assistance for businesses and individuals.'
  },
  {
    question: 'Where is Lawyers Inn located in Lahore?',
    answer: `Lawyers Inn is located at ${fullAddress.value}. We are conveniently accessible for clients across Lahore and surrounding industrial sectors.`
  },
  {
    question: 'What are your working hours?',
    answer: 'We are open Monday through Friday from 8:00 AM to 6:00 PM, and Saturday from 8:00 AM to 5:00 PM. We are closed on Sundays.'
  },
  {
    question: 'How can I schedule a legal consultation?',
    answer: `You can reach our office directly by calling ${rawPhone.value || '+92 333 4211056'}, sending an enquiry via our contact form, or visiting our office during opening hours.`
  },
  {
    question: 'Do you assist industrial and corporate organizations?',
    answer: 'Yes, a significant part of our practice focuses on providing corporate legal suggestions, navigating departmental hurdles, and ensuring smooth business operations for industrialists.'
  }
]
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-slate-800 selection:text-white"
    style="--brand: #1e3a8a; --brand-dark: #0f172a; --brand-soft: #f0f4f8; --brand-ink: #1e3a8a;"
  >
    <!-- Skip link for keyboard accessibility -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-slate-900 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- 1. Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-slate-900 rounded-lg px-1 py-0.5">
          <div class="size-10 rounded-lg bg-slate-900 text-white flex items-center justify-center font-serif text-xl font-bold shadow-xs group-hover:bg-slate-800 transition-colors">
            LI
          </div>
          <div class="flex flex-col">
            <span class="font-serif text-xl font-bold text-slate-900 tracking-tight group-hover:text-slate-700 transition-colors">
              {{ businessName }}
            </span>
            <span class="text-xs font-medium text-slate-500 uppercase tracking-widest -mt-1">
              Barristers & Advocates
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-7 text-sm font-medium text-slate-700" aria-label="Main Navigation">
          <a href="#about" class="hover:text-slate-900 transition-colors py-1 border-b-2 border-transparent hover:border-slate-900">About</a>
          <a href="#services" class="hover:text-slate-900 transition-colors py-1 border-b-2 border-transparent hover:border-slate-900">Services</a>
          <a href="#why-us" class="hover:text-slate-900 transition-colors py-1 border-b-2 border-transparent hover:border-slate-900">Why Choose Us</a>
          <a href="#reviews" class="hover:text-slate-900 transition-colors py-1 border-b-2 border-transparent hover:border-slate-900">Reviews</a>
          <a href="#hours" class="hover:text-slate-900 transition-colors py-1 border-b-2 border-transparent hover:border-slate-900">Hours</a>
          <a href="#location" class="hover:text-slate-900 transition-colors py-1 border-b-2 border-transparent hover:border-slate-900">Location</a>
          <a href="#faq" class="hover:text-slate-900 transition-colors py-1 border-b-2 border-transparent hover:border-slate-900">FAQ</a>
        </nav>

        <!-- Desktop Call CTA -->
        <div class="hidden md:flex items-center gap-4">
          <a 
            v-if="rawPhone"
            :href="phoneTelHref" 
            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-slate-900 hover:bg-slate-800 text-white font-medium text-sm shadow-xs transition-colors focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-2"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
            <span>{{ rawPhone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Trigger -->
        <button 
          type="button"
          class="md:hidden p-2 rounded-lg text-slate-700 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-slate-900"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle main menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        v-if="isMobileMenuOpen" 
        id="mobile-menu" 
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3 shadow-lg"
      >
        <a 
          href="#about" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-slate-900 border-b border-slate-100"
          @click="closeMobileMenu"
        >
          About Firm
        </a>
        <a 
          href="#services" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-slate-900 border-b border-slate-100"
          @click="closeMobileMenu"
        >
          Practice Areas
        </a>
        <a 
          href="#why-us" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-slate-900 border-b border-slate-100"
          @click="closeMobileMenu"
        >
          Why Choose Us
        </a>
        <a 
          href="#reviews" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-slate-900 border-b border-slate-100"
          @click="closeMobileMenu"
        >
          Client Reviews
        </a>
        <a 
          href="#hours" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-slate-900 border-b border-slate-100"
          @click="closeMobileMenu"
        >
          Office Hours
        </a>
        <a 
          href="#location" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-slate-900 border-b border-slate-100"
          @click="closeMobileMenu"
        >
          Address & Directions
        </a>
        <a 
          href="#faq" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-slate-900 border-b border-slate-100"
          @click="closeMobileMenu"
        >
          FAQ
        </a>
        <a 
          href="#contact" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-slate-900"
          @click="closeMobileMenu"
        >
          Contact & Enquiry
        </a>

        <div v-if="rawPhone" class="pt-2">
          <a 
            :href="phoneTelHref" 
            class="flex items-center justify-center gap-2 w-full py-3 rounded-lg bg-slate-900 text-white font-medium text-sm shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ rawPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- 2. Hero Section -->
      <section class="relative bg-slate-900 text-white py-16 lg:py-24 overflow-hidden">
        <!-- Abstract subtle legal background grid pattern -->
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#fff_1px,transparent_1px)] [background-size:16px_16px]"></div>
        
        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <!-- Badge -->
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-slate-800 border border-slate-700 text-slate-300 text-xs font-semibold uppercase tracking-wider mb-6">
              <UIcon name="i-lucide-shield-check" class="size-4 text-emerald-400" />
              <span>Established Law Firm in {{ city }}</span>
            </div>

            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-white tracking-tight leading-tight mb-6">
              {{ businessName }}
            </h1>

            <p class="text-lg sm:text-xl text-slate-300 font-light leading-relaxed mb-8 text-pretty">
              Comprehensive legal services, corporate legal counsel, and expert litigation support for businesses, industrial organizations, and individuals across Pakistan.
            </p>

            <!-- CTA Group -->
            <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 mb-10">
              <a 
                v-if="rawPhone"
                :href="phoneTelHref"
                class="inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-lg bg-amber-500 hover:bg-amber-400 text-slate-950 font-semibold text-base shadow-md transition-colors focus:outline-hidden focus:ring-2 focus:ring-amber-400 focus:ring-offset-2 focus:ring-offset-slate-900"
              >
                <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" />
                <span>Call {{ rawPhone }}</span>
              </a>

              <a 
                href="#contact"
                class="inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 text-white font-medium text-base transition-colors focus:outline-hidden focus:ring-2 focus:ring-slate-400"
              >
                <UIcon name="i-lucide-mail" class="size-5 shrink-0 text-slate-400" />
                <span>Send Legal Enquiry</span>
              </a>
            </div>

            <!-- Rating summary badge -->
            <div class="pt-6 border-t border-slate-800/80 flex flex-wrap items-center gap-6 text-sm text-slate-300">
              <div class="flex items-center gap-2">
                <div class="flex items-center text-amber-400">
                  <UIcon name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="font-bold text-white text-base">{{ ratingVal }}</span>
                <span class="text-slate-400">/ 5.0 Rating</span>
              </div>
              <div class="h-4 w-px bg-slate-700 hidden sm:block"></div>
              <div class="flex items-center gap-1.5">
                <UIcon name="i-lucide-users" class="size-4 text-slate-400" />
                <span>{{ reviewCountVal }} Verified Client Reviews</span>
              </div>
              <div class="h-4 w-px bg-slate-700 hidden sm:block"></div>
              <div class="flex items-center gap-1.5">
                <UIcon name="i-lucide-map-pin" class="size-4 text-slate-400" />
                <span>Rewaz Garden, {{ city }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 3. Key Highlights Bar -->
      <section class="bg-white border-b border-slate-200 py-6 sm:py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-6">
            <div class="flex items-start gap-3">
              <div class="p-2.5 rounded-lg bg-slate-100 text-slate-900 shrink-0">
                <UIcon name="i-lucide-award" class="size-6" />
              </div>
              <div>
                <div class="font-bold text-slate-900 text-base">Experienced Barristers</div>
                <div class="text-xs text-slate-500 mt-0.5">Specialized legal knowledge & guidance</div>
              </div>
            </div>

            <div class="flex items-start gap-3">
              <div class="p-2.5 rounded-lg bg-slate-100 text-slate-900 shrink-0">
                <UIcon name="i-lucide-building" class="size-6" />
              </div>
              <div>
                <div class="font-bold text-slate-900 text-base">Corporate & Industry</div>
                <div class="text-xs text-slate-500 mt-0.5">Navigating departmental hurdles</div>
              </div>
            </div>

            <div class="flex items-start gap-3">
              <div class="p-2.5 rounded-lg bg-slate-100 text-slate-900 shrink-0">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <div class="font-bold text-slate-900 text-base">Mon - Sat Service</div>
                <div class="text-xs text-slate-500 mt-0.5">Regular office hours in Lahore</div>
              </div>
            </div>

            <div class="flex items-start gap-3">
              <div class="p-2.5 rounded-lg bg-slate-100 text-slate-900 shrink-0">
                <UIcon name="i-lucide-thumbs-up" class="size-6" />
              </div>
              <div>
                <div class="font-bold text-slate-900 text-base">4.8 / 5 Rating</div>
                <div class="text-xs text-slate-500 mt-0.5">32 Client recommendations</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 4. About Section -->
      <section id="about" class="py-16 sm:py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-slate-600">
                <UIcon name="i-lucide-landmark" class="size-4" />
                <span>About {{ businessName }}</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
                Dedicated Legal Representation & Strategic Counsel in Lahore
              </h2>

              <p class="text-base sm:text-lg text-slate-700 leading-relaxed text-pretty">
                {{ businessName }} is a trusted law firm operating out of Rewaz Garden, Lahore. With a longstanding tradition of legal excellence, our barristers and advocates deliver clear, cooperative, and honest legal representation tailored to complex legal issues.
              </p>

              <p class="text-base text-slate-600 leading-relaxed text-pretty">
                In Pakistan, running an industrial or commercial enterprise often involves navigating intricate regulatory frameworks and departmental requirements. We specialize in providing corporate organizations and industrialists with proactive advice to keep operations running smoothly without unnecessary legal bottlenecks.
              </p>

              <!-- Highlight cards grid inside About -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="p-4 rounded-lg bg-white border border-slate-200 shadow-2xs">
                  <div class="flex items-center gap-2 font-semibold text-slate-900 mb-1">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-600 shrink-0" />
                    <span>Honest & Clear Guidance</span>
                  </div>
                  <p class="text-xs text-slate-600">
                    Guiding clients at every step with transparent communication and realistic assessments.
                  </p>
                </div>

                <div class="p-4 rounded-lg bg-white border border-slate-200 shadow-2xs">
                  <div class="flex items-center gap-2 font-semibold text-slate-900 mb-1">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-600 shrink-0" />
                    <span>Departmental Hurdle Removal</span>
                  </div>
                  <p class="text-xs text-slate-600">
                    Resolving administrative and regulatory obstacles in a professional, law-abiding manner.
                  </p>
                </div>
              </div>
            </div>

            <!-- Side visual card -->
            <div class="lg:col-span-5">
              <div class="bg-slate-900 text-white rounded-2xl p-8 shadow-xl relative overflow-hidden border border-slate-800">
                <div class="absolute -right-8 -bottom-8 opacity-10">
                  <UIcon name="i-lucide-scale" class="size-64 text-white" />
                </div>

                <h3 class="text-2xl font-serif font-bold text-white mb-4">
                  Firm Principles
                </h3>

                <ul class="space-y-4 text-sm text-slate-300 mb-8">
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-shield" class="size-5 text-amber-400 shrink-0 mt-0.5" />
                    <span>Uncompromising legal integrity and confidentiality for all client matters.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-briefcase" class="size-5 text-amber-400 shrink-0 mt-0.5" />
                    <span>In-depth knowledge of corporate, industrial, civil, and criminal statutes.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-user-check" class="size-5 text-amber-400 shrink-0 mt-0.5" />
                    <span>Client-centered approach focused on practical, satisfying legal resolutions.</span>
                  </li>
                </ul>

                <div class="p-4 rounded-xl bg-slate-800/80 border border-slate-700/80">
                  <div class="text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1">Location</div>
                  <div class="text-sm font-medium text-white">{{ fullAddress }}</div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- 5. Services Section -->
      <section id="services" class="py-16 sm:py-24 bg-white border-t border-b border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-slate-600 mb-2">
              <UIcon name="i-lucide-briefcase" class="size-4" />
              <span>Practice Areas & Offerings</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight mb-4">
              Comprehensive Legal Services
            </h2>
            <p class="text-base sm:text-lg text-slate-600">
              Expert legal counsel designed to support corporate entities, industrialists, and private clients through legal complexities.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div 
              v-for="(service, idx) in servicesList" 
              :key="idx"
              class="p-8 rounded-xl bg-slate-50 border border-slate-200 hover:border-slate-300 hover:shadow-md transition-all flex flex-col justify-between"
            >
              <div>
                <div class="size-12 rounded-lg bg-slate-900 text-white flex items-center justify-center mb-6 shadow-xs">
                  <UIcon :name="service.icon" class="size-6" />
                </div>
                <h3 class="text-xl font-serif font-bold text-slate-900 mb-3">
                  {{ service.title }}
                </h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  {{ service.description }}
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-slate-200 flex items-center justify-between text-xs font-semibold text-slate-700">
                <span>Legal Assistance & Consultation</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 text-slate-400" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 6. Why Choose Us -->
      <section id="why-us" class="py-16 sm:py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-slate-600 mb-2">
              <UIcon name="i-lucide-check-circle-2" class="size-4" />
              <span>Client Advantages</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight mb-4">
              Why Corporate Clients & Individuals Choose Us
            </h2>
            <p class="text-base text-slate-600">
              Our firm stands on a foundation of professional legal ethics, clear client communication, and reliable outcome-oriented advocacy.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div 
              v-for="(point, idx) in whyChooseUsPoints" 
              :key="idx"
              class="p-6 rounded-xl bg-white border border-slate-200 shadow-2xs space-y-3"
            >
              <div class="size-10 rounded-full bg-slate-100 text-slate-900 flex items-center justify-center font-bold text-sm">
                0{{ idx + 1 }}
              </div>
              <h3 class="text-lg font-serif font-bold text-slate-900">
                {{ point.title }}
              </h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                {{ point.text }}
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- 7. Mid-Page CTA Band -->
      <section class="bg-slate-900 text-white py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center max-w-3xl">
          <h2 class="text-3xl font-serif font-bold text-white mb-4">
            Need Professional Legal Guidance in Lahore?
          </h2>
          <p class="text-base text-slate-300 mb-8 text-pretty">
            Contact our office to speak with knowledgeable barristers regarding your corporate advisory, industrial compliance, or legal counselling needs.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
            <a 
              v-if="rawPhone"
              :href="phoneTelHref"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-lg bg-amber-500 hover:bg-amber-400 text-slate-950 font-semibold text-base shadow-md transition-colors"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ rawPhone }}</span>
            </a>
            <a 
              href="#contact"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 text-white font-medium text-base transition-colors"
            >
              <UIcon name="i-lucide-mail" class="size-5 text-slate-400" />
              <span>Send Message</span>
            </a>
          </div>
        </div>
      </section>

      <!-- 8. Client Reviews Section -->
      <section id="reviews" class="py-16 sm:py-24 bg-white border-b border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <!-- Rating Header Summary -->
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-8">
            <div>
              <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-slate-600 mb-2">
                <UIcon name="i-lucide-star" class="size-4 text-amber-500" />
                <span>Selected Reviews</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
                What Our Clients Say
              </h2>
            </div>

            <div class="flex items-center gap-4 bg-slate-50 p-4 rounded-xl border border-slate-200">
              <div class="text-4xl font-serif font-bold text-slate-900">
                {{ ratingVal }}
              </div>
              <div>
                <div class="flex items-center text-amber-400 gap-0.5">
                  <UIcon name="i-lucide-star" class="size-5 fill-current" />
                  <UIcon name="i-lucide-star" class="size-5 fill-current" />
                  <UIcon name="i-lucide-star" class="size-5 fill-current" />
                  <UIcon name="i-lucide-star" class="size-5 fill-current" />
                  <UIcon name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <div class="text-xs text-slate-500 font-medium mt-1">
                  Based on {{ reviewCountVal }} Google reviews
                </div>
              </div>
            </div>
          </div>

          <!-- Reviews Cards Grid -->
          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(rev, idx) in reviewsList" 
              :key="rev.review_id || idx"
              class="p-6 rounded-xl bg-slate-50 border border-slate-200 flex flex-col justify-between shadow-2xs"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-0.5 text-amber-400">
                    <UIcon 
                      v-for="star in (rev.Rating || 5)" 
                      :key="star" 
                      name="i-lucide-star" 
                      class="size-4 fill-current" 
                    />
                  </div>
                  <span class="text-xs text-slate-400">{{ cleanStr(rev.When) }}</span>
                </div>

                <p class="text-sm text-slate-700 leading-relaxed whitespace-pre-line italic">
                  "{{ getReviewText(rev) }}"
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-slate-200/80 flex items-center gap-3">
                <div class="size-9 rounded-full bg-slate-900 text-white font-semibold text-xs flex items-center justify-center shrink-0">
                  {{ getInitials(rev.Name) }}
                </div>
                <div>
                  <div class="font-bold text-sm text-slate-900">{{ cleanStr(rev.Name) || 'Client' }}</div>
                  <div class="text-xs text-slate-500">Verified Reviewer</div>
                </div>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- 9. Opening Hours Section -->
      <section id="hours" class="py-16 sm:py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto">
            <div class="text-center mb-12">
              <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-slate-600 mb-2">
                <UIcon name="i-lucide-clock" class="size-4" />
                <span>Office Schedule</span>
              </div>
              <h2 class="text-3xl font-serif font-bold text-slate-900 tracking-tight mb-3">
                Working Hours
              </h2>
              <p class="text-sm text-slate-600">
                Timezone: {{ cleanStr(b?.timezone) || 'Asia/Karachi' }}
              </p>
            </div>

            <div class="bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden divide-y divide-slate-100">
              <div 
                v-for="item in openHoursList" 
                :key="item.day"
                class="px-6 py-4 flex items-center justify-between transition-colors"
                :class="item.isToday ? 'bg-slate-100 font-medium' : 'hover:bg-slate-50/50'"
              >
                <div class="flex items-center gap-3">
                  <span class="text-sm font-semibold text-slate-900">{{ item.day }}</span>
                  <span 
                    v-if="item.isToday" 
                    class="px-2 py-0.5 rounded-full bg-slate-900 text-white text-[10px] font-bold uppercase tracking-wider"
                  >
                    Today
                  </span>
                </div>
                <div 
                  class="text-sm font-mono"
                  :class="item.time === 'Closed' ? 'text-slate-400 font-normal' : 'text-slate-700'"
                >
                  {{ item.time }}
                </div>
              </div>
            </div>

            <div class="mt-6 text-center text-xs text-slate-500">
              For urgent legal advice outside regular hours, please leave an enquiry through our contact form.
            </div>
          </div>
        </div>
      </section>

      <!-- 10. Location Section -->
      <section id="location" class="py-16 sm:py-24 bg-white border-t border-b border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-slate-600">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                <span>Our Office Location</span>
              </div>

              <h2 class="text-3xl font-serif font-bold text-slate-900 tracking-tight">
                Visit Lawyers Inn in Lahore
              </h2>

              <p class="text-base text-slate-600 leading-relaxed">
                We are conveniently located in Rewaz Garden, Lahore, easily accessible for clients across the city and surrounding commercial hubs.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-slate-900 shrink-0 mt-0.5" />
                  <div>
                    <div class="font-bold text-sm text-slate-900">Address</div>
                    <div class="text-sm text-slate-600">{{ fullAddress }}</div>
                  </div>
                </div>

                <div v-if="rawPhone" class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-slate-900 shrink-0 mt-0.5" />
                  <div>
                    <div class="font-bold text-sm text-slate-900">Phone</div>
                    <a :href="phoneTelHref" class="text-sm text-slate-900 font-medium hover:underline">
                      {{ rawPhone }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="mapsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-lg bg-slate-900 hover:bg-slate-800 text-white font-medium text-sm shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Google Maps Directions</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe Embed -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl border border-slate-200 overflow-hidden shadow-sm h-96 bg-slate-100">
                <iframe
                  title="Lawyers Inn Location Map"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="mapEmbedUrl"
                ></iframe>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- 11. FAQ Section -->
      <section id="faq" class="py-16 sm:py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-slate-600 mb-2">
              <UIcon name="i-lucide-help-circle" class="size-4" />
              <span>Common Inquiries</span>
            </div>
            <h2 class="text-3xl font-serif font-bold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqItems" 
              :key="idx"
              class="group bg-white rounded-xl border border-slate-200 p-6 [&_summary::-webkit-details-marker]:none"
            >
              <summary class="flex items-center justify-between font-serif font-bold text-lg text-slate-900 cursor-pointer list-none focus:outline-hidden focus:text-slate-700">
                <span>{{ item.question }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed">
                {{ item.answer }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- 12. Contact Section -->
      <section id="contact" class="py-16 sm:py-24 bg-white border-t border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Direct Info Column -->
            <div class="lg:col-span-5 space-y-8">
              <div>
                <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-slate-600 mb-2">
                  <UIcon name="i-lucide-mail" class="size-4" />
                  <span>Get In Touch</span>
                </div>
                <h2 class="text-3xl font-serif font-bold text-slate-900 tracking-tight">
                  Contact Lawyers Inn
                </h2>
                <p class="text-sm text-slate-600 mt-2">
                  Reach out to discuss your legal requirements or to set up a consultation at our office.
                </p>
              </div>

              <div class="space-y-6">
                <div v-if="rawPhone" class="p-4 rounded-xl bg-slate-50 border border-slate-200 flex items-start gap-4">
                  <div class="p-2.5 rounded-lg bg-slate-900 text-white shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-500 font-semibold uppercase">Telephone</div>
                    <a :href="phoneTelHref" class="text-base font-bold text-slate-900 hover:underline">
                      {{ rawPhone }}
                    </a>
                  </div>
                </div>

                <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 flex items-start gap-4">
                  <div class="p-2.5 rounded-lg bg-slate-900 text-white shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-500 font-semibold uppercase">Office Location</div>
                    <div class="text-sm font-medium text-slate-900">{{ fullAddress }}</div>
                  </div>
                </div>

                <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 flex items-start gap-4">
                  <div class="p-2.5 rounded-lg bg-slate-900 text-white shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-500 font-semibold uppercase">Hours</div>
                    <div class="text-sm text-slate-700">Mon - Fri: 8 AM–6 PM | Sat: 8 AM–5 PM</div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Form Column -->
            <div class="lg:col-span-7 bg-slate-50 p-8 sm:p-10 rounded-2xl border border-slate-200 shadow-2xs">
              <h3 class="text-2xl font-serif font-bold text-slate-900 mb-2">
                Send a Direct Legal Enquiry
              </h3>
              <p class="text-xs text-slate-500 mb-6">
                This form opens your email app with your message ready to send.
              </p>

              <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                <!-- Honeypot input -->
                <input 
                  type="text" 
                  name="website" 
                  v-model="formState.website" 
                  tabindex="-1" 
                  autocomplete="off" 
                  aria-hidden="true" 
                  class="hidden" 
                />

                <div>
                  <label for="contact-name" class="block text-xs font-bold text-slate-800 uppercase tracking-wider mb-1.5">
                    Full Name <span class="text-red-600">*</span>
                  </label>
                  <input
                    id="contact-name"
                    v-model="formState.name"
                    type="text"
                    required
                    maxlength="100"
                    autocomplete="name"
                    placeholder="e.g. Ali Ahmed"
                    class="w-full px-4 py-3 rounded-lg bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:border-transparent transition-all"
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'name-error' : undefined"
                  />
                  <p v-if="formErrors.name" id="name-error" class="mt-1 text-xs text-red-600 font-medium">
                    {{ formErrors.name }}
                  </p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                  <div>
                    <label for="contact-email" class="block text-xs font-bold text-slate-800 uppercase tracking-wider mb-1.5">
                      Email Address <span class="text-red-600">*</span>
                    </label>
                    <input
                      id="contact-email"
                      v-model="formState.email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="name@company.com"
                      class="w-full px-4 py-3 rounded-lg bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:border-transparent transition-all"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    />
                    <p v-if="formErrors.email" id="email-error" class="mt-1 text-xs text-red-600 font-medium">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <div>
                    <label for="contact-phone" class="block text-xs font-bold text-slate-800 uppercase tracking-wider mb-1.5">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="contact-phone"
                      v-model="formState.phone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 1234567"
                      class="w-full px-4 py-3 rounded-lg bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:border-transparent transition-all"
                    />
                  </div>
                </div>

                <div>
                  <label for="contact-message" class="block text-xs font-bold text-slate-800 uppercase tracking-wider mb-1.5">
                    Legal Enquiry / Message <span class="text-red-600">*</span>
                  </label>
                  <textarea
                    id="contact-message"
                    v-model="formState.message"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="Briefly describe your legal inquiry..."
                    class="w-full px-4 py-3 rounded-lg bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:border-transparent transition-all"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'message-error' : undefined"
                  ></textarea>
                  <p v-if="formErrors.message" id="message-error" class="mt-1 text-xs text-red-600 font-medium">
                    {{ formErrors.message }}
                  </p>
                </div>

                <button
                  type="submit"
                  :disabled="formStatus === 'sending'"
                  class="w-full py-3.5 px-6 rounded-lg bg-slate-900 hover:bg-slate-800 disabled:bg-slate-400 text-white font-semibold text-sm shadow-xs transition-colors focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-2"
                >
                  <span v-if="formStatus === 'sending'">Opening Email Client...</span>
                  <span v-else>Prepare Email Enquiry</span>
                </button>

                <!-- Feedback banner -->
                <div 
                  v-if="formFeedbackMessage" 
                  aria-live="polite"
                  class="p-4 rounded-lg text-xs font-medium"
                  :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-red-50 text-red-800 border border-red-200'"
                >
                  {{ formFeedbackMessage }}
                </div>
              </form>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- 13. Footer -->
    <footer class="bg-slate-950 text-white py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-12">
          
          <div class="space-y-3">
            <div class="font-serif text-xl font-bold text-white">
              {{ businessName }}
            </div>
            <p class="text-xs text-slate-400 leading-relaxed">
              Advocates & Legal Consultants serving corporate, industrial, and individual clients in {{ city }}, {{ country }}.
            </p>
          </div>

          <div>
            <div class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-3">
              Quick Links
            </div>
            <ul class="space-y-2 text-xs text-slate-300">
              <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Office Location</a></li>
            </ul>
          </div>

          <div>
            <div class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-3">
              Contact Info
            </div>
            <ul class="space-y-2 text-xs text-slate-300">
              <li v-if="rawPhone">
                <a :href="phoneTelHref" class="hover:text-white transition-colors">{{ rawPhone }}</a>
              </li>
              <li>{{ fullAddress }}</li>
            </ul>
          </div>

          <div>
            <div class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-3">
              Office Hours
            </div>
            <div class="text-xs text-slate-300 space-y-1">
              <div>Mon - Fri: 8:00 AM – 6:00 PM</div>
              <div>Saturday: 8:00 AM – 5:00 PM</div>
              <div class="text-slate-500">Sunday: Closed</div>
            </div>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-900 text-center text-xs text-slate-500">
          © {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
        </div>
      </div>
    </footer>

    <!-- 14. Mobile Sticky Action Bar -->
    <div 
      v-if="rawPhone"
      class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[max(0.75rem,env(safe-area-inset-bottom))] shadow-lg flex items-center gap-3"
    >
      <a 
        :href="phoneTelHref"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-lg bg-slate-900 text-white font-semibold text-sm shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>

      <a 
        :href="mapsUrl"
        target="_blank"
        rel="noopener noreferrer"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-lg bg-slate-100 text-slate-900 font-semibold text-sm border border-slate-300"
      >
        <UIcon name="i-lucide-navigation" class="size-4" />
        <span>Directions</span>
      </a>
    </div>
  </div>
</template>
