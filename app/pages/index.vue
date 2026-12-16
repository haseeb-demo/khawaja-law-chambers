<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

interface BusinessData {
  title?: string
  category?: string
  categories?: string[]
  description?: string
  status?: string
  price_range?: string
  address?: string
  complete_address?: {
    street?: string
    city?: string
    state?: string
    postal_code?: string
    country?: string
    borough?: string
  }
  latitude?: number
  longitude?: number
  longtitude?: number
  place_id?: string
  link?: string
  reviews_link?: string
  phone?: string
  web_site?: string
  emails?: string[] | null
  open_hours?: Record<string, string[]>
  timezone?: string
  review_count?: number
  review_rating?: number
  reviews_per_rating?: Record<string, number>
  user_reviews?: Array<{
    review_id?: string
    Name?: string
    ProfilePicture?: string
    Rating?: number
    rating_float?: number
    Description?: string
    text_original?: string
    text_translated?: string
    Images?: string[] | null
    When?: string
    published_at?: string
    language?: string
    author_url?: string
    reply_text_original?: string
  }>
  user_reviews_extended?: unknown[] | null
  thumbnail?: string
  images?: string[]
  order_online?: unknown[] | null
  reservations?: unknown[] | null
  menu?: { link?: string; source?: string }
  about?: Array<{ name?: string; options?: Array<{ name?: string; enabled?: boolean }> }> | null
  credit_cards_accepted?: boolean | null
  popular_times?: Record<string, unknown>
  plus_code?: string
  street_view_url?: string
}

const fallbackData: BusinessData = {
  title: 'Khawaja Law Chambers',
  category: 'Tax attorney',
  categories: ['Tax attorney'],
  description: '',
  address: 'Mehta street, 16e Temple Rd, Mozang Chungi, Lahore, 54000, Pakistan',
  complete_address: {
    street: 'Mehta street, 16e Temple Rd',
    borough: 'Mozang Chungi',
    city: 'Lahore',
    postal_code: '54000',
    state: '',
    country: 'PK'
  },
  latitude: 31.5575842,
  longitude: 74.3179487,
  longtitude: 74.3179487,
  phone: '+92 42 36361182',
  plus_code: 'H859+25 Lahore, Pakistan',
  link: 'https://www.google.com/maps/place/Khawaja+Law+Chambers/data=!4m7!3m6!1s0x391904ab5fa5d417:0x9454c96796f79cb1!8m2!3d31.5575842!4d74.3179487!16s%2Fg%2F11bztr955f!19sChIJF9SlX6sEGTkRsZz3lmfJVJQ?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1',
  open_hours: {
    Friday: ['9 AM–8 PM'],
    Monday: ['9 AM–8 PM'],
    Saturday: ['9 AM–8 PM'],
    Sunday: ['Closed'],
    Thursday: ['9 AM–8 PM'],
    Tuesday: ['9 AM–8 PM'],
    Wednesday: ['9 AM–8 PM']
  },
  timezone: 'Asia/Karachi',
  review_count: 10,
  review_rating: 4.9,
  reviews_per_rating: {
    '1': 0,
    '2': 0,
    '3': 0,
    '4': 1,
    '5': 9
  },
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLdUyOHJH-x84dlNk7EQOuwS6p4QvI9FqaglwZwzP4wLXBiKq0d2DLnZxgbZeelvXZpr1RMW2sJVWex3ZrdxbLlfkV0LtuoCs2IUbAardphIH-gXcl7faVeUB_SWNB6kRekpjyGFhw=w408-h306-k-no',
  images: [],
  user_reviews: [
    {
      Name: 'Naila Asghar',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUpHMb5tMtgRwC-gcGiPfcVINY9VFjkSrukp5tH2IlC_DjUPp5Sxw=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Excellent services\nLearned and responsible staff .',
      When: '7 years ago',
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSUQwbUtfQjRBRRAB',
      text_original: 'Excellent services\nLearned and responsible staff .',
      published_at: '2019-10-21T13:21:28.589084Z'
    },
    {
      Name: 'A Ghufar (AG Haider)',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjVuS-Q6EfQEi8TLNvR7f5rVsTKOPhbw3Y2V7joj4vU8FXuOVyaUvg=s120-c-rp-mo-ba12-br100',
      Rating: 4,
      Description: 'Law services',
      When: '9 years ago',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSUNBX3ZLTGZBEAE',
      text_original: 'Law services',
      published_at: '2017-03-01T12:24:49.854Z'
    },
    {
      Name: 'Usman Sajid',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjXpGNrjvbju_X8YWo9Frpfk9oMRTs3vPdiS8RwDzdgi86KbpgMP=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Highly recommend Kh Mehmood Ayyaz',
      When: '7 years ago',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSUQwbU1uN01nEAE',
      text_original: 'Highly recommend Kh Mehmood Ayyaz',
      published_at: '2019-10-21T10:58:59.007338Z'
    }
  ]
}

const { data: live } = await useFetch<BusinessData>('/api/info.json', {
  default: () => null
})

const b = computed<BusinessData>(() => live.value || fallbackData)

// Sanitizers & Safe Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Khawaja Law Chambers')
const primaryCategory = computed(() => cleanString(b.value?.category) || 'Tax attorney')
const fullAddress = computed(() => cleanString(b.value?.address))
const cityAddress = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const boroughAddress = computed(() => cleanString(b.value?.complete_address?.borough) || 'Mozang Chungi')
const phoneRaw = computed(() => cleanString(b.value?.phone))
const phoneTelLink = computed(() => phoneRaw.value ? `tel:${phoneRaw.value.replace(/[^+\d]/g, '')}` : '')
const mapLink = computed(() => {
  const raw = cleanString(b.value?.link)
  if (raw && (raw.startsWith('http://') || raw.startsWith('https://'))) return raw
  return 'https://maps.google.com/?q=Khawaja+Law+Chambers+Lahore'
})

const ratingScore = computed(() => safeNumber(b.value?.review_rating) || 4.9)
const totalReviews = computed(() => safeNumber(b.value?.review_count) || 10)

// Stock Imagery (Law Firm Aesthetic)
const stockHeroImage = 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&w=1200&q=80'
const stockLawLibrary = 'https://images.unsplash.com/photo-1450133064473-71024230f91b?auto=format&fit=crop&w=800&q=80'
const stockConsultation = 'https://images.unsplash.com/photo-1454165804606-c3d57bc86b40?auto=format&fit=crop&w=800&q=80'
const stockDocuments = 'https://images.unsplash.com/photo-1450133064473-71024230f91b?auto=format&fit=crop&w=800&q=80'

// SEO and Meta
const metaTitle = computed(() => `${businessTitle.value} | ${primaryCategory.value} in ${cityAddress.value}`)
const metaDescription = computed(() => `${businessTitle.value} is a dedicated legal practice in ${boroughAddress.value}, ${cityAddress.value}, specializing in tax advisory, legal compliance, and tax law matters. Rated ${ratingScore.value}/5.`)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: metaTitle.value,
  description: metaDescription.value,
  ogTitle: metaTitle.value,
  ogDescription: metaDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle.value,
  twitterDescription: metaDescription.value
})

// Mandatory Open Graph Images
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

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'LegalService',
    name: businessTitle.value,
    description: metaDescription.value,
    telephone: phoneRaw.value || undefined,
    address: {
      streetAddress: cleanString(b.value?.complete_address?.street) || undefined,
      addressLocality: cityAddress.value || undefined,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || undefined,
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      latitude: safeNumber(b.value?.latitude) || 31.5575842,
      longitude: safeNumber(b.value?.longitude) || 74.3179487
    },
    openingHoursSpecification: [
      {
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '09:00',
        closes: '20:00'
      }
    ],
    aggregateRating: {
      ratingValue: ratingScore.value,
      reviewCount: totalReviews.value
    }
  })
])

// Mobile Menu State
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Today Highlight via onMounted
const currentWeekday = ref<string | null>(null)
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    currentWeekday.value = formatter.format(new Date())
  } catch {
    currentWeekday.value = null
  }

  const handleKeydown = (e: KeyboardEvent) => {
    if (e.key === 'Escape' && isMobileMenuOpen.value) {
      closeMobileMenu()
    }
  }
  window.addEventListener('keydown', handleKeydown)
})

// Practice Areas derived from category & reviews
const practiceAreas = [
  {
    title: 'Tax Advisory & Compliance',
    description: 'Providing strategic tax consultancy for individuals and corporate enterprises, assisting with statutory filings and fiscal regulation adherence.',
    icon: 'i-lucide-file-text'
  },
  {
    title: 'Legal Representation',
    description: 'Assisting clients in tax appeals, tribunal proceedings, and regulatory reviews with careful case preparation and learned legal counsel.',
    icon: 'i-lucide-scale'
  },
  {
    title: 'Corporate Tax Structuring',
    description: 'Guiding commercial ventures through direct and indirect taxation policies, withholding obligations, and strategic fiscal compliance.',
    icon: 'i-lucide-building-2'
  },
  {
    title: 'Dispute Resolution & Audit Assistance',
    description: 'Navigating revenue audit inquiries, departmental notices, and tax dispute mediation with systematic legal documentation.',
    icon: 'i-lucide-shield-check'
  }
]

// Opening Hours Mapping
const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const formattedHours = computed(() => {
  const hoursMap = b.value?.open_hours || {}
  return daysOrder.map(day => {
    const rawVal = hoursMap[day]
    let text = 'Hours not specified'
    if (Array.isArray(rawVal) && rawVal.length > 0) {
      text = rawVal.join(', ')
    } else if (typeof rawVal === 'string') {
      text = rawVal
    }
    const isClosed = text.toLowerCase().includes('closed')
    return {
      day,
      text,
      isClosed,
      isToday: currentWeekday.value === day
    }
  })
})

// Filtered Genuine Reviews
const validReviews = computed(() => {
  const rawList = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return rawList
    .filter(r => {
      const text = cleanString(r?.text_original) || cleanString(r?.Description)
      return text.length > 0
    })
    .slice(0, 6)
    .map(r => {
      const name = cleanString(r?.Name) || 'Verified Client'
      const text = cleanString(r?.text_original) || cleanString(r?.Description)
      const rating = safeNumber(r?.Rating) || safeNumber(r?.rating_float) || 5
      const profile = cleanString(r?.ProfilePicture)
      const dateText = cleanString(r?.published_at) ? new Date(r.published_at!).toLocaleDateString('en-US', { year: 'numeric', month: 'short' }) : (cleanString(r?.When) || '')
      return {
        id: r?.review_id || name,
        name,
        text,
        rating,
        profile,
        dateText
      }
    })
})

// FAQ Items
const faqs = [
  {
    q: 'What legal areas does Khawaja Law Chambers focus on?',
    a: 'Khawaja Law Chambers provides professional legal assistance primarily focused on tax law, fiscal compliance, corporate advisory, and related legal representation in Lahore.'
  },
  {
    q: 'Where are the chambers located in Lahore?',
    a: 'The chambers are conveniently located at Mehta street, 16e Temple Rd, Mozang Chungi, Lahore, Punjab, Pakistan.'
  },
  {
    q: 'What are the consultation and operating hours?',
    a: 'The chambers operate Monday through Saturday from 9:00 AM to 8:00 PM. The office is closed on Sundays.'
  },
  {
    q: 'How can I schedule an in-person or telephone consultation?',
    a: 'You can directly contact the chambers by telephone at +92 42 36361182 during business hours or submit an initial consultation enquiry using our website contact form.'
  }
]

// Contact Form Reactive Logic
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'prepared' | 'error'>('idle')
const formStatusMessage = ref('')

function handleFormSubmit() {
  formErrors.value = { name: '', email: '', message: '' }
  
  // Honeypot check
  if (formState.value.website) {
    formStatus.value = 'prepared'
    formStatusMessage.value = 'Your message draft has been generated.'
    return
  }

  const nameVal = formState.value.name.trim()
  const emailVal = formState.value.email.trim()
  const phoneVal = formState.value.phone.trim()
  const messageVal = formState.value.message.trim()

  let hasError = false

  if (!nameVal) {
    formErrors.value.name = 'Please provide your full name.'
    hasError = true
  } else if (nameVal.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or fewer.'
    hasError = true
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal) {
    formErrors.value.email = 'Please provide a valid email address.'
    hasError = true
  } else if (!emailRegex.test(emailVal) || emailVal.length > 254) {
    formErrors.value.email = 'Please enter a valid email format.'
    hasError = true
  }

  if (!messageVal) {
    formErrors.value.message = 'Please enter the details of your legal enquiry.'
    hasError = true
  } else if (messageVal.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or fewer.'
    hasError = true
  }

  if (hasError) return

  // Format mailto
  const recipient = 'contact@khawajalaw.example'
  const subject = `Enquiry from ${nameVal} via Khawaja Law Chambers Website`
  const body = `Full Name: ${nameVal}\nEmail: ${emailVal}\nPhone: ${phoneVal || 'Not provided'}\n\nEnquiry Details:\n${messageVal}`
  
  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
  
  try {
    if (typeof window !== 'undefined') {
      window.location.href = mailtoUrl
    }
    formStatus.value = 'prepared'
    formStatusMessage.value = 'Your email application should have opened with your enquiry pre-filled. Please review and send your message. You can also reach our chambers directly at +92 42 36361182.'
  } catch {
    formStatus.value = 'error'
    formStatusMessage.value = 'Unable to launch your email client automatically. Please call our office directly at +92 42 36361182 to book your consultation.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-amber-100 selection:text-amber-900" style="--brand: #1e3a5f; --brand-dark: #142842; --brand-soft: #f1f5f9; --brand-ink: #0f172a;">
    <!-- Skip to content for accessibility -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 z-50 px-4 py-2 bg-amber-600 text-white rounded-md shadow-md">
      Skip to main content
    </a>

    <!-- Top Notification Bar -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          <!-- Logo / Title -->
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-lg bg-(--brand) flex items-center justify-center text-white shadow-xs">
              <UIcon name="i-lucide-scale" class="size-6 text-amber-300" aria-hidden="true" />
            </div>
            <div>
              <span class="block text-xl font-bold tracking-tight text-slate-900 font-serif">
                {{ businessTitle }}
              </span>
              <span class="block text-xs uppercase tracking-wider font-semibold text-slate-500">
                {{ primaryCategory }} &bull; {{ cityAddress }}
              </span>
            </div>
          </div>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-700" aria-label="Main Navigation">
            <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
            <a href="#practice-areas" class="hover:text-(--brand) transition-colors">Practice Areas</a>
            <a href="#why-us" class="hover:text-(--brand) transition-colors">Why Choose Us</a>
            <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
            <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
            <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
            <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
            <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
          </nav>

          <!-- Action / Call -->
          <div class="hidden md:flex items-center gap-4">
            <a
              v-if="phoneTelLink"
              :href="phoneTelLink"
              class="inline-flex items-center gap-2 px-4 py-2 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
            >
              <UIcon name="i-lucide-phone" class="size-4 text-amber-300" aria-hidden="true" />
              <span>Call {{ phoneRaw }}</span>
            </a>
          </div>

          <!-- Mobile Menu Button -->
          <div class="flex md:hidden">
            <button
              type="button"
              class="p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-slate-400"
              :aria-expanded="isMobileMenuOpen"
              aria-controls="mobile-menu"
              aria-label="Toggle navigation menu"
              @click="toggleMobileMenu"
            >
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div
        v-show="isMobileMenuOpen"
        id="mobile-menu"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a href="#about" class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100" @click="closeMobileMenu">About Chambers</a>
        <a href="#practice-areas" class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100" @click="closeMobileMenu">Practice Areas</a>
        <a href="#why-us" class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100" @click="closeMobileMenu">Why Choose Us</a>
        <a href="#reviews" class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100" @click="closeMobileMenu">Client Reviews</a>
        <a href="#hours" class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100" @click="closeMobileMenu">Office Hours</a>
        <a href="#location" class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100" @click="closeMobileMenu">Location & Map</a>
        <a href="#faq" class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100" @click="closeMobileMenu">FAQ</a>
        <a href="#contact" class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100" @click="closeMobileMenu">Contact Chambers</a>
        <div class="pt-3 border-t border-slate-200">
          <a
            v-if="phoneTelLink"
            :href="phoneTelLink"
            class="flex items-center justify-center gap-2 w-full py-2.5 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark)"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
            <span>Call {{ phoneRaw }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-slate-900 text-white overflow-hidden py-20 lg:py-28">
        <!-- Background Imagery & Overlay -->
        <div class="absolute inset-0 z-0">
          <img
            :src="stockHeroImage"
            alt="Law books and gavel representing legal counsel"
            class="w-full h-full object-cover opacity-20 filter contrast-125"
            loading="eager"
            fetchpriority="high"
            decoding="async"
            width="1200"
            height="800"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-r from-slate-950 via-slate-900/90 to-slate-900/70" />
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <!-- Trust Badge -->
            <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-slate-800/80 border border-slate-700 text-amber-300 text-xs font-semibold tracking-wide uppercase mb-6">
              <UIcon name="i-lucide-award" class="size-4" aria-hidden="true" />
              <span>Rated {{ ratingScore }} / 5 by verified clients</span>
            </div>

            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold font-serif tracking-tight text-white mb-6 leading-tight">
              {{ businessTitle }}
            </h1>

            <p class="text-lg sm:text-xl text-slate-300 mb-8 leading-relaxed text-pretty">
              Dedicated legal representation and tax consultancy in {{ cityAddress }}. Assisting commercial enterprises and private clients with statutory compliance, fiscal advisory, and tax law matters.
            </p>

            <!-- CTA Buttons -->
            <div class="flex flex-wrap items-center gap-4">
              <a
                v-if="phoneTelLink"
                :href="phoneTelLink"
                class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-lg text-base font-semibold text-slate-950 bg-amber-400 hover:bg-amber-300 transition-colors shadow-md"
              >
                <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
                <span>Call for Consultation</span>
              </a>

              <a
                href="#contact"
                class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-lg text-base font-semibold text-white bg-slate-800 hover:bg-slate-700 border border-slate-600 transition-colors"
              >
                <UIcon name="i-lucide-mail" class="size-5 text-slate-400" aria-hidden="true" />
                <span>Send Enquiry</span>
              </a>

              <a
                :href="mapLink"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center justify-center gap-2 px-4 py-3.5 rounded-lg text-base font-semibold text-slate-300 hover:text-white transition-colors"
              >
                <UIcon name="i-lucide-map-pin" class="size-5 text-amber-400" aria-hidden="true" />
                <span>Get Directions</span>
              </a>
            </div>

            <!-- Key Fact Bullets -->
            <div class="mt-12 pt-8 border-t border-slate-800/80 grid grid-cols-2 sm:grid-cols-3 gap-6 text-slate-300 text-sm">
              <div class="flex items-center gap-2.5">
                <UIcon name="i-lucide-check-circle-2" class="size-5 text-amber-400 shrink-0" aria-hidden="true" />
                <span>{{ boroughAddress }}, {{ cityAddress }}</span>
              </div>
              <div class="flex items-center gap-2.5">
                <UIcon name="i-lucide-clock" class="size-5 text-amber-400 shrink-0" aria-hidden="true" />
                <span>Mon–Sat: 9 AM–8 PM</span>
              </div>
              <div class="flex items-center gap-2.5 col-span-2 sm:col-span-1">
                <UIcon name="i-lucide-shield-alert" class="size-5 text-amber-400 shrink-0" aria-hidden="true" />
                <span>Learned Legal Staff</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-white border-b border-slate-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-3">
              <div class="text-3xl font-extrabold text-(--brand) font-serif">{{ ratingScore }}</div>
              <div class="text-xs uppercase tracking-wider text-slate-500 font-medium mt-1">Average Review Rating</div>
            </div>
            <div class="p-3">
              <div class="text-3xl font-extrabold text-(--brand) font-serif">{{ totalReviews }}</div>
              <div class="text-xs uppercase tracking-wider text-slate-500 font-medium mt-1">Client Reviews</div>
            </div>
            <div class="p-3">
              <div class="text-3xl font-extrabold text-(--brand) font-serif">6 Days</div>
              <div class="text-xs uppercase tracking-wider text-slate-500 font-medium mt-1">Open Weekly</div>
            </div>
            <div class="p-3">
              <div class="text-3xl font-extrabold text-(--brand) font-serif">Lahore</div>
              <div class="text-xs uppercase tracking-wider text-slate-500 font-medium mt-1">Mozang Chungi District</div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-block text-xs font-bold tracking-widest text-(--brand) uppercase">
                About the Chambers
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold font-serif text-slate-900 leading-snug">
                Rigorous Legal Representation & Tax Law Expertise in Lahore
              </h2>
              <div class="space-y-4 text-slate-600 leading-relaxed text-pretty">
                <p>
                  Established at Temple Road in Lahore, {{ businessTitle }} delivers focused legal counsel and compliance support. Navigating direct and indirect taxation policies requires both methodical statutory knowledge and practical procedural experience before regulatory authorities.
                </p>
                <p>
                  Clients regularly commend the responsible, attentive handling of complex tax matters. Whether dealing with routine corporate return compliance, responding to departmental assessments, or addressing tax litigation inquiries, the chambers provide structured counsel grounded in Pakistani tax jurisprudence.
                </p>
                <p>
                  Located in the central commercial district of Mozang Chungi, the office provides an accessible meeting environment for individual taxpayers, trading firms, and growing businesses seeking dependable tax advisory services.
                </p>
              </div>

              <div class="pt-4 flex flex-wrap gap-3">
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-md text-xs font-semibold bg-slate-200 text-slate-800">
                  <UIcon name="i-lucide-check" class="size-3.5 text-(--brand)" aria-hidden="true" />
                  Tax Law Practice
                </span>
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-md text-xs font-semibold bg-slate-200 text-slate-800">
                  <UIcon name="i-lucide-check" class="size-3.5 text-(--brand)" aria-hidden="true" />
                  Statutory Compliance
                </span>
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-md text-xs font-semibold bg-slate-200 text-slate-800">
                  <UIcon name="i-lucide-check" class="size-3.5 text-(--brand)" aria-hidden="true" />
                  Dispute Consultation
                </span>
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-md text-xs font-semibold bg-slate-200 text-slate-800">
                  <UIcon name="i-lucide-check" class="size-3.5 text-(--brand)" aria-hidden="true" />
                  Temple Road, Lahore
                </span>
              </div>
            </div>

            <!-- Image Column -->
            <div class="lg:col-span-5 relative">
              <div class="relative rounded-2xl overflow-hidden shadow-xl border border-slate-200">
                <img
                  :src="stockConsultation"
                  alt="Lawyer consulting financial and tax documentation"
                  class="w-full h-80 sm:h-96 object-cover"
                  loading="lazy"
                  decoding="async"
                  width="600"
                  height="450"
                  referrerpolicy="no-referrer"
                />
                <div class="absolute inset-0 bg-linear-to-t from-slate-950/80 via-transparent to-transparent flex items-end p-6">
                  <div class="text-white">
                    <p class="text-sm font-semibold">Khawaja Law Chambers</p>
                    <p class="text-xs text-slate-300">Mehta Street, 16e Temple Rd, Lahore</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- PRACTICE AREAS -->
      <section id="practice-areas" class="py-20 bg-white border-y border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mb-14">
            <span class="text-xs font-bold tracking-widest text-(--brand) uppercase block mb-2">Legal Services</span>
            <h2 class="text-3xl sm:text-4xl font-bold font-serif text-slate-900 mb-4">
              Core Legal & Tax Advisory Services
            </h2>
            <p class="text-slate-600 text-pretty">
              Providing structured legal counsel for corporate entities and individual taxpayers seeking adherence to regional fiscal statutes and professional representation.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div
              v-for="(area, idx) in practiceAreas"
              :key="idx"
              class="p-6 rounded-xl bg-slate-50 border border-slate-200 hover:border-slate-300 hover:shadow-md transition-all flex flex-col justify-between"
            >
              <div>
                <div class="w-12 h-12 rounded-lg bg-(--brand-soft) text-(--brand-dark) flex items-center justify-center mb-5">
                  <UIcon :name="area.icon" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-lg font-bold font-serif text-slate-900 mb-2.5">
                  {{ area.title }}
                </h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  {{ area.description }}
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-slate-200/80">
                <a href="#contact" class="inline-flex items-center text-xs font-semibold text-(--brand) hover:underline gap-1">
                  <span>Enquire about this service</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section id="why-us" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 order-2 lg:order-1">
              <div class="rounded-2xl overflow-hidden shadow-lg border border-slate-200">
                <img
                  :src="stockLawLibrary"
                  alt="Legal books and reference statutes in law library"
                  class="w-full h-80 sm:h-96 object-cover"
                  loading="lazy"
                  decoding="async"
                  width="600"
                  height="450"
                  referrerpolicy="no-referrer"
                />
              </div>
            </div>

            <div class="lg:col-span-7 order-1 lg:order-2 space-y-6">
              <span class="text-xs font-bold tracking-widest text-(--brand) uppercase block">Client Commitment</span>
              <h2 class="text-3xl sm:text-4xl font-bold font-serif text-slate-900">
                Why Clients Entrust Their Tax Matters to Us
              </h2>
              <p class="text-slate-600 leading-relaxed">
                Legal and fiscal obligations require precision. Our clients value the disciplined work ethic and knowledgeable assistance provided throughout every stage of legal representation.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4 p-4 rounded-xl bg-white border border-slate-200">
                  <div class="w-10 h-10 rounded-lg bg-amber-50 text-amber-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-book-open-check" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-base font-bold text-slate-900">Learned & Responsible Staff</h3>
                    <p class="text-sm text-slate-600 mt-1">Reviewers specifically commend our professional team for attentive, knowledgeable, and responsible service when addressing their legal matters.</p>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-xl bg-white border border-slate-200">
                  <div class="w-10 h-10 rounded-lg bg-amber-50 text-amber-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-base font-bold text-slate-900">Central Lahore Location</h3>
                    <p class="text-sm text-slate-600 mt-1">Conveniently situated on Temple Road, Mozang Chungi, offering swift access for commercial clients and business owners across Lahore.</p>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-xl bg-white border border-slate-200">
                  <div class="w-10 h-10 rounded-lg bg-amber-50 text-amber-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-base font-bold text-slate-900">Accessible Operating Hours</h3>
                    <p class="text-sm text-slate-600 mt-1">Open Monday through Saturday from 9:00 AM to 8:00 PM, allowing flexible consultation arrangements for busy professionals.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE ACTION BAND -->
      <section class="bg-(--brand) text-white py-14">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row items-center justify-between gap-8">
            <div class="max-w-2xl">
              <h2 class="text-2xl sm:text-3xl font-bold font-serif mb-2">Need Professional Guidance on Tax Inquiries or Compliance?</h2>
              <p class="text-slate-300 text-sm sm:text-base">
                Schedule a consultation at our Temple Road chambers or call us directly during working hours to speak with our staff.
              </p>
            </div>
            <div class="flex flex-wrap gap-4 shrink-0">
              <a
                v-if="phoneTelLink"
                :href="phoneTelLink"
                class="inline-flex items-center gap-2 px-6 py-3 rounded-lg text-sm font-semibold text-slate-950 bg-amber-400 hover:bg-amber-300 transition-colors shadow-xs"
              >
                <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
                <span>Call {{ phoneRaw }}</span>
              </a>
              <a
                href="#contact"
                class="inline-flex items-center gap-2 px-6 py-3 rounded-lg text-sm font-semibold text-white bg-slate-800 hover:bg-slate-700 border border-slate-600 transition-colors"
              >
                <span>Write to Chambers</span>
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-20 bg-white scroll-mt-24 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div>
              <span class="text-xs font-bold tracking-widest text-(--brand) uppercase block mb-2">Verified Feedback</span>
              <h2 class="text-3xl sm:text-4xl font-bold font-serif text-slate-900">
                Selected Client Reviews
              </h2>
              <p class="text-slate-600 mt-2 text-sm sm:text-base">
                Reflecting direct feedback from individuals and organizations assisted by our chambers.
              </p>
            </div>

            <div class="flex items-center gap-3 p-4 rounded-xl bg-slate-50 border border-slate-200">
              <div class="text-2xl font-black text-slate-900 font-serif">{{ ratingScore }}</div>
              <div>
                <div class="flex text-amber-500">
                  <UIcon v-for="s in 5" :key="s" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" aria-hidden="true" />
                </div>
                <div class="text-xs text-slate-500 mt-0.5">Based on {{ totalReviews }} Google reviews</div>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div
              v-for="rev in validReviews"
              :key="rev.id"
              class="p-6 rounded-xl bg-slate-50 border border-slate-200 flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center gap-3 mb-4">
                  <div class="w-10 h-10 rounded-full bg-slate-200 text-slate-700 flex items-center justify-center font-bold text-sm overflow-hidden">
                    <img
                      v-if="rev.profile"
                      :src="rev.profile"
                      :alt="rev.name"
                      class="w-full h-full object-cover"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                    />
                    <span v-else>{{ rev.name.charAt(0) }}</span>
                  </div>
                  <div>
                    <div class="font-bold text-sm text-slate-900">{{ rev.name }}</div>
                    <div class="text-xs text-slate-400">{{ rev.dateText }}</div>
                  </div>
                </div>

                <div class="flex text-amber-500 mb-3" :aria-label="`Rating: ${rev.rating} out of 5 stars`">
                  <UIcon v-for="star in rev.rating" :key="star" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" aria-hidden="true" />
                </div>

                <p class="text-sm text-slate-700 italic leading-relaxed">
                  "{{ rev.text }}"
                </p>
              </div>

              <div class="mt-4 pt-3 border-t border-slate-200 text-[11px] text-slate-400 flex items-center justify-between">
                <span>Verified Client</span>
                <span class="inline-flex items-center gap-1 text-slate-500">
                  <UIcon name="i-lucide-badge-check" class="size-3 text-emerald-600" aria-hidden="true" />
                  Google Review
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS & LOCATION SECTION -->
      <section id="hours" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Opening Hours -->
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold tracking-widest text-(--brand) uppercase block">Chambers Schedule</span>
              <h2 class="text-3xl font-bold font-serif text-slate-900">
                Opening Hours
              </h2>
              <p class="text-sm text-slate-600 leading-relaxed">
                Consultations are held during regular office hours. Clients are recommended to schedule appointments by phone prior to visiting.
              </p>

              <div class="bg-white rounded-xl border border-slate-200 divide-y divide-slate-100 overflow-hidden shadow-xs">
                <div
                  v-for="item in formattedHours"
                  :key="item.day"
                  class="flex items-center justify-between px-5 py-3.5 text-sm"
                  :class="{ 'bg-amber-50/70 font-semibold text-slate-900': item.isToday }"
                >
                  <div class="flex items-center gap-2">
                    <span :class="item.isToday ? 'text-amber-900 font-bold' : 'text-slate-700'">{{ item.day }}</span>
                    <span v-if="item.isToday" class="text-[10px] px-1.5 py-0.5 rounded-sm bg-amber-200 text-amber-900 font-semibold">Today</span>
                  </div>
                  <span :class="item.isClosed ? 'text-rose-600 font-medium' : 'text-slate-600'">
                    {{ item.text }}
                  </span>
                </div>
              </div>

              <div class="p-4 rounded-xl bg-slate-100 text-xs text-slate-600 flex items-start gap-2.5">
                <UIcon name="i-lucide-info" class="size-4 text-slate-500 shrink-0 mt-0.5" aria-hidden="true" />
                <span>Operating under Pakistan Standard Time (PKT, UTC+5). Closed on Sundays and observed statutory holidays.</span>
              </div>
            </div>

            <!-- Location Details & Directions -->
            <div id="location" class="lg:col-span-7 space-y-6 scroll-mt-24">
              <span class="text-xs font-bold tracking-widest text-(--brand) uppercase block">Address & Map</span>
              <h2 class="text-3xl font-bold font-serif text-slate-900">
                Location in Lahore
              </h2>
              <p class="text-sm text-slate-600 leading-relaxed">
                Our offices are established in Mozang Chungi on Temple Road, an accessible central location near Lahore's major legal and commercial corridors.
              </p>

              <div class="p-6 bg-white rounded-xl border border-slate-200 shadow-xs space-y-4">
                <div class="flex items-start gap-3">
                  <div class="w-9 h-9 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <div class="font-bold text-slate-900 text-sm">Chambers Address</div>
                    <div class="text-slate-600 text-sm mt-0.5">{{ fullAddress }}</div>
                    <div class="text-slate-400 text-xs mt-1">Plus Code: {{ b?.plus_code || 'H859+25 Lahore, Pakistan' }}</div>
                  </div>
                </div>

                <div class="flex items-start gap-3 pt-3 border-t border-slate-100">
                  <div class="w-9 h-9 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <div class="font-bold text-slate-900 text-sm">Telephone</div>
                    <a v-if="phoneTelLink" :href="phoneTelLink" class="text-(--brand) hover:underline text-sm font-semibold mt-0.5 block">
                      {{ phoneRaw }}
                    </a>
                  </div>
                </div>

                <div class="pt-2">
                  <a
                    :href="mapLink"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center justify-center gap-2 w-full py-2.5 px-4 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 text-sm font-semibold transition-colors"
                  >
                    <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
                    <span>Open in Google Maps</span>
                  </a>
                </div>
              </div>

              <!-- Map Embed -->
              <div class="h-64 sm:h-72 rounded-xl overflow-hidden border border-slate-200 shadow-xs">
                <iframe
                  title="Google Maps Location of Khawaja Law Chambers"
                  src="https://maps.google.com/maps?q=31.5575842,74.3179487&z=16&output=embed"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  aria-label="Map showing Khawaja Law Chambers at Temple Road, Lahore"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="py-20 bg-white border-y border-slate-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12">
            <span class="text-xs font-bold tracking-widest text-(--brand) uppercase block mb-2">Common Questions</span>
            <h2 class="text-3xl sm:text-4xl font-bold font-serif text-slate-900">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 mt-2 text-sm sm:text-base">
              Clear answers regarding our chambers' services, consultation procedure, and location.
            </p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(faq, idx) in faqs"
              :key="idx"
              class="group bg-slate-50 rounded-xl border border-slate-200 p-5 transition-colors open:bg-white open:shadow-xs"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base list-none focus:outline-hidden">
                <span>{{ faq.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform shrink-0 ml-4" aria-hidden="true" />
              </summary>
              <div class="mt-3 pt-3 border-t border-slate-200/70 text-sm text-slate-600 leading-relaxed">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mb-12">
            <span class="text-xs font-bold tracking-widest text-(--brand) uppercase block mb-2">Get In Touch</span>
            <h2 class="text-3xl sm:text-4xl font-bold font-serif text-slate-900 mb-4">
              Consult with Khawaja Law Chambers
            </h2>
            <p class="text-slate-600 leading-relaxed text-pretty">
              Contact our Lahore chambers to discuss your tax legal affairs, compliance requirements, or assessment queries. You may phone us directly during business hours or send an initial enquiry below.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-xs space-y-6">
                <div>
                  <h3 class="text-lg font-bold font-serif text-slate-900 mb-1">Direct Communication</h3>
                  <p class="text-xs text-slate-500">Reach our chambers directly for time-sensitive matters.</p>
                </div>

                <div class="space-y-4">
                  <div class="flex items-start gap-3">
                    <div class="w-10 h-10 rounded-lg bg-amber-50 text-amber-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <div class="text-xs font-semibold uppercase tracking-wider text-slate-400">Phone Consultation</div>
                      <a v-if="phoneTelLink" :href="phoneTelLink" class="text-base font-bold text-(--brand) hover:underline">
                        {{ phoneRaw }}
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="w-10 h-10 rounded-lg bg-amber-50 text-amber-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <div class="text-xs font-semibold uppercase tracking-wider text-slate-400">Chambers Location</div>
                      <div class="text-sm font-medium text-slate-800">{{ fullAddress }}</div>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="w-10 h-10 rounded-lg bg-amber-50 text-amber-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <div class="text-xs font-semibold uppercase tracking-wider text-slate-400">Hours of Consultation</div>
                      <div class="text-sm font-medium text-slate-800">Monday–Saturday: 9:00 AM – 8:00 PM</div>
                      <div class="text-xs text-slate-500">Closed Sundays</div>
                    </div>
                  </div>
                </div>

                <div class="p-4 rounded-xl bg-slate-50 border border-slate-100 text-xs text-slate-600 space-y-1">
                  <p class="font-semibold text-slate-800">Initial Inquiries:</p>
                  <p>In-person consultations are conducted at our Temple Road office by prior appointment.</p>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs">
                <h3 class="text-xl font-bold font-serif text-slate-900 mb-2">
                  Send an Initial Legal Enquiry
                </h3>
                <p class="text-xs text-slate-500 mb-6">
                  This form prepares an email directly to our chambers via your default email application.
                </p>

                <!-- Feedback Message -->
                <div
                  v-if="formStatusMessage"
                  class="mb-6 p-4 rounded-xl text-sm"
                  :class="formStatus === 'error' ? 'bg-rose-50 text-rose-800 border border-rose-200' : 'bg-emerald-50 text-emerald-800 border border-emerald-200'"
                  aria-live="polite"
                >
                  {{ formStatusMessage }}
                </div>

                <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                  <!-- Honeypot -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="website-field">Website URL</label>
                    <input
                      id="website-field"
                      v-model="formState.website"
                      type="text"
                      name="website"
                      tabindex="-1"
                      autocomplete="off"
                    />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div>
                      <label for="name" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                        Your Full Name <span class="text-rose-600">*</span>
                      </label>
                      <input
                        id="name"
                        v-model="formState.name"
                        type="text"
                        name="name"
                        autocomplete="name"
                        maxlength="100"
                        required
                        :aria-invalid="!!formErrors.name"
                        :aria-describedby="formErrors.name ? 'name-error' : undefined"
                        class="w-full px-3.5 py-2.5 rounded-lg border text-sm text-slate-900 bg-white placeholder-slate-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-(--brand)"
                        :class="formErrors.name ? 'border-rose-500' : 'border-slate-300'"
                        placeholder="e.g. Tariq Mehmood"
                      />
                      <p v-if="formErrors.name" id="name-error" class="mt-1 text-xs text-rose-600">
                        {{ formErrors.name }}
                      </p>
                    </div>

                    <div>
                      <label for="email" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                        Email Address <span class="text-rose-600">*</span>
                      </label>
                      <input
                        id="email"
                        v-model="formState.email"
                        type="email"
                        name="email"
                        autocomplete="email"
                        maxlength="254"
                        required
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'email-error' : undefined"
                        class="w-full px-3.5 py-2.5 rounded-lg border text-sm text-slate-900 bg-white placeholder-slate-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-(--brand)"
                        :class="formErrors.email ? 'border-rose-500' : 'border-slate-300'"
                        placeholder="you@example.com"
                      />
                      <p v-if="formErrors.email" id="email-error" class="mt-1 text-xs text-rose-600">
                        {{ formErrors.email }}
                      </p>
                    </div>
                  </div>

                  <div>
                    <label for="phone" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                      Contact Phone (Optional)
                    </label>
                    <input
                      id="phone"
                      v-model="formState.phone"
                      type="tel"
                      name="phone"
                      autocomplete="tel"
                      maxlength="30"
                      class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm text-slate-900 bg-white placeholder-slate-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-(--brand)"
                      placeholder="+92 300 0000000"
                    />
                  </div>

                  <div>
                    <label for="message" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                      Nature of Legal / Tax Inquiry <span class="text-rose-600">*</span>
                    </label>
                    <textarea
                      id="message"
                      v-model="formState.message"
                      rows="4"
                      name="message"
                      maxlength="2000"
                      required
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                      class="w-full px-3.5 py-2.5 rounded-lg border text-sm text-slate-900 bg-white placeholder-slate-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-(--brand)"
                      :class="formErrors.message ? 'border-rose-500' : 'border-slate-300'"
                      placeholder="Briefly describe your tax advisory, statutory compliance, or legal representation requirements..."
                    />
                    <p v-if="formErrors.message" id="message-error" class="mt-1 text-xs text-rose-600">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <div class="pt-2">
                    <button
                      type="submit"
                      class="w-full sm:w-auto min-h-[44px] px-8 py-3 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs flex items-center justify-center gap-2"
                    >
                      <UIcon name="i-lucide-send" class="size-4 text-amber-300" aria-hidden="true" />
                      <span>Prepare Email Enquiry</span>
                    </button>
                    <p class="text-[11px] text-slate-500 mt-2">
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

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 py-16 border-t border-slate-800 text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 mb-12">
          <!-- Col 1: Brand & Description -->
          <div class="space-y-4">
            <div class="flex items-center gap-2.5 text-white font-serif font-bold text-lg">
              <UIcon name="i-lucide-scale" class="size-5 text-amber-400" aria-hidden="true" />
              <span>{{ businessTitle }}</span>
            </div>
            <p class="text-xs text-slate-400 leading-relaxed">
              Professional legal practice and tax consultancy based on Temple Road, Lahore. Assisting commercial clients and individuals with tax law, statutory compliance, and legal counsel.
            </p>
            <div class="text-xs text-amber-400/90 font-medium">
              Rated {{ ratingScore }}/5 based on {{ totalReviews }} Google reviews.
            </div>
          </div>

          <!-- Col 2: Navigation Links -->
          <div>
            <div class="text-xs font-bold uppercase tracking-wider text-slate-200 mb-4 font-sans">
              Quick Navigation
            </div>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About the Chambers</a></li>
              <li><a href="#practice-areas" class="hover:text-white transition-colors">Legal & Tax Services</a></li>
              <li><a href="#why-us" class="hover:text-white transition-colors">Why Choose Us</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Chambers Hours</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">Frequently Asked Questions</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <!-- Col 3: Chambers Hours -->
          <div>
            <div class="text-xs font-bold uppercase tracking-wider text-slate-200 mb-4 font-sans">
              Hours of Practice
            </div>
            <p class="text-xs text-slate-300 font-medium mb-1">Monday – Saturday</p>
            <p class="text-xs text-slate-400 mb-3">9:00 AM – 8:00 PM (PKT)</p>
            <p class="text-xs text-slate-300 font-medium mb-1">Sunday</p>
            <p class="text-xs text-rose-400 mb-3">Closed</p>
            <p class="text-[11px] text-slate-500">Prior telephone appointments are recommended.</p>
          </div>

          <!-- Col 4: Location & Contact -->
          <div>
            <div class="text-xs font-bold uppercase tracking-wider text-slate-200 mb-4 font-sans">
              Chambers Address
            </div>
            <p class="text-xs text-slate-300 leading-relaxed mb-3">
              {{ fullAddress }}
            </p>
            <div class="space-y-1.5 text-xs">
              <div>
                <span class="text-slate-500">Phone:</span>
                <a v-if="phoneTelLink" :href="phoneTelLink" class="text-amber-400 hover:underline font-semibold ml-1">
                  {{ phoneRaw }}
                </a>
              </div>
              <div>
                <span class="text-slate-500">City:</span>
                <span class="text-slate-300 ml-1">Lahore, Punjab, Pakistan</span>
              </div>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-900 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>Mehta street, 16e Temple Rd, Mozang Chungi, Lahore, Pakistan.</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <aside
      class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center justify-between gap-3"
      aria-label="Mobile Quick Actions"
    >
      <a
        v-if="phoneTelLink"
        :href="phoneTelLink"
        class="flex-1 inline-flex items-center justify-center gap-2 min-h-[44px] py-2 px-3 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-amber-300" aria-hidden="true" />
        <span>Call Chambers</span>
      </a>

      <a
        :href="mapLink"
        target="_blank"
        rel="noopener noreferrer"
        class="flex-1 inline-flex items-center justify-center gap-2 min-h-[44px] py-2 px-3 rounded-lg text-sm font-semibold text-slate-800 bg-slate-100 hover:bg-slate-200 border border-slate-300"
      >
        <UIcon name="i-lucide-navigation" class="size-4 text-(--brand)" aria-hidden="true" />
        <span>Directions</span>
      </a>
    </aside>
  </div>
</template>

<style scoped>
/* Page-level styles if needed */
</style>
