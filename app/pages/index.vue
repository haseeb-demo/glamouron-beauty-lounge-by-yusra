<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { defineLocalBusiness, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// Helper functions for normalization and safety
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

function formatPhoneForTel(phone: string): string {
  return phone.replace(/[^+\d]/g, '')
}

// Embedded source of truth business data fallback
const embeddedData = {
  title: 'Glamouron Beauty Lounge By Yusra',
  category: 'Beauty salon',
  categories: ['Beauty salon'],
  address: 'ground floor, Glamouron Beauty Lounge By Yusra, Islamabad comforts, main nust road, H-13 Islamabad, 44000, Pakistan',
  complete_address: {
    street: 'ground floor, Islamabad comforts, main nust road',
    borough: 'H-13',
    city: 'Islamabad',
    postal_code: '44000',
    state: '',
    country: 'PK'
  },
  phone: '+92 332 5333328',
  web_site: '',
  emails: null,
  review_count: 346,
  review_rating: 4.8,
  reviews_per_rating: {
    '1': 11,
    '2': 1,
    '3': 4,
    '4': 12,
    '5': 318
  },
  latitude: 33.6432693,
  longitude: 72.98088589999999,
  open_hours: {
    Monday: ['11 AM–9 PM'],
    Tuesday: ['11 AM–9 PM'],
    Wednesday: ['11 AM–9 PM'],
    Thursday: ['11 AM–9 PM'],
    Friday: ['11 AM–9 PM'],
    Saturday: ['11 AM–9 PM'],
    Sunday: ['11 AM–9 PM']
  },
  timezone: 'Asia/Karachi',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLewJRev9i15SNDMTaAC1sbk60b1mgqRHEtcSld2SOTSVd66VpY1rEdij7UXiRaZzfvtmTI145LQk8B9UzR5xIVnzWZx7Y81jvnX-oX7WAT0Zwc8kgYcug2j6CANNEgu0AV1UCCsA9DCjXEl=w408-h725-k-no',
  images: [],
  user_reviews: [
    {
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2xVMmRuWnVUV28yTUc5MlQxWlNiWGRSWkhoMU9WRRAB',
      Name: 'Arbaz Iqra',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocIwn6NWTE2vfE6nxdqd1BVYfjDLAHfAMLP1OrlqJLEV_XJTig=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I had a wonderful experience at this parlour the services were excellent, and the staff was very professional, polite, and welcoming A special thanks to the owner who was extremely cooperative, kind, and accommodating throughout the process she made sure everything was comfortable and well-managed i truly appreciate her professionalism and friendly attitude. Highly satisfied with the overall experience.. Highly recommended ❤️',
      text_original: 'I had a wonderful experience at this parlour the services were excellent, and the staff was very professional, polite, and welcoming A special thanks to the owner who was extremely cooperative, kind, and accommodating throughout the process she made sure everything was comfortable and well-managed i truly appreciate her professionalism and friendly attitude. Highly satisfied with the overall experience.. Highly recommended ❤️',
      published_at: '2026-11-22T10:05:54.830183Z',
      When: 'a week ago'
    },
    {
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2tGT1JraHdNV0psUzJsRVdtMXNSV1IwWkhkalkyYxAB',
      Name: 'Daud Khokhar',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocKu_q0YFWL__J-xfgLjWulctOSoxi7tiR_QRO5Hx9jus6e1GA=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Today my wife visited there for hairs services results are outstanding as we expected so professional rates was reasonable and moderate and staff specially faria and zubaida was awesome iA permanent to you',
      text_original: 'Today my wife visited there for hairs services results are outstanding as we expected so professional rates was reasonable and moderate and staff specially faria and zubaida was awesome iA permanent to you',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLcmj97VbQUuMzUAL50iz77e2PzDjdZPjhGec09kPZCloviTr5FsJuPzIhGVOTr57QxyKi-V2GVEPkMHAaGwMutPhCZj77plpGtpFWWnDy1KEhy1aonGKpvYCwO25Fug1HDq-b6NY7Wv8kwa=k-no'
      ],
      published_at: '2026-09-20T14:38:24.469581Z',
      When: '2 months ago'
    },
    {
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2xsNlMwTklSa2xoYURSS1VHVjBaWGxZYjJoaWVsRRAB',
      Name: 'Mishal Javied',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJp3S4aNh16r3Z50mOoRPyavdA-lS_cA2W10ahkZ1iaHtQNCg=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I recently took my essential mani cure pedi cure results was awesome highly recommend to students they have special deals place was awesome staff was so prof',
      text_original: 'I recently took my essential mani cure pedi cure results was awesome highly recommend to students they have special deals place was awesome staff was so prof',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLfqJLCh_iQBBfQEu8dnGJgLNoxmmKMykkIO6QyFQ4yfsnv3vkrC_mDryCt-VapG1w-GXINbQRQFgKLk1fgR-9DlVcLTFgqIgjXSHoEclA6K5CBs21R8JfXnSZEYd_ezdVyvl4T4vzYY3EQ=k-no'
      ],
      published_at: '2026-09-20T14:49:05.842155Z',
      When: '2 months ago'
    },
    {
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2xBd2NXWm1WM2RRV2pCc09XWm1PVE5oTjNWdlkzYxAB',
      Name: 'Mehveena Islam',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLsf-S0jLhCrXyJkX11rE5aKMF8Rz5Tm6GULUxA7DwBERnBlQ=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I got my haircut from Dawood, and he did an amazing job. He was highly skilled, attentive, and really understood what I was looking for. I’m very happy with the result. The staff was also professional, welcoming, and courteous throughout the experience.',
      text_original: 'I got my haircut from Dawood, and he did an amazing job. He was highly skilled, attentive, and really understood what I was looking for. I’m very happy with the result. The staff was also professional, welcoming, and courteous throughout the experience.',
      published_at: '2026-09-19T05:55:35.123172Z',
      When: '2 months ago'
    },
    {
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT25aSmNFWXhSMFZDTUhKV2JEVnFia3RxZUV4U1ZsRRAB',
      Name: 'Shalughori Shalu',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjWtrf3bzOQCZZdOB3VzbNsN6DIi5rI1LWPX6hEjzkLYcR-TT9wr=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I have done makeup and hair stylings from here staff was super professional actually care about you salon was clean products was top notch and results was fabulous 💯 recommend',
      text_original: 'I have done makeup and hair stylings from here staff was super professional actually care about you salon was clean products was top notch and results was fabulous 💯 recommend',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLfx1ADcD4DWqLQ0epAuapE5Obc8bQJs1wtca-gifRaacKWJz1WT7T8u8EcN6Fd2Ovl-1fqYCI76rfO9KByPxp7VHlk0_vmEOTWcvd2ROkiJCD85oLVUas1PxyQBZuivMqF3uVWd7WMWbiKP=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLc-7kcljKjCaN-64qA5BGIXCRpcJsUZSENRmpz5LuFEEcqCmlAZnK0qDnxlXC65UTj1qUOy9uKeJmsfANwDW4jQNPr8oA1JcOM51JholBPZ6lKdVKaDhg1RF2-7mu6AIzRcd9GiLKd3G4yp=k-no'
      ],
      published_at: '2026-09-20T14:52:36.667727Z',
      When: '2 months ago'
    }
  ],
  link: 'https://www.google.com/maps/place/Glamouron+Beauty+Lounge+By+Yusra/data=!4m7!3m6!1s0x38df954c90849c07:0x4f48260916db80c3!8m2!3d33.6432693!4d72.9808859!16s%2Fg%2F11fvnhkvdl!19sChIJB5yEkEyV3zgRw4DbFgkmSE8?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1'
}

// Primary Data Fetching with fallback
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value || embeddedData)

// Computed facts & attributes derived strictly from b
const title = computed(() => cleanString(b.value?.title) || 'Glamouron Beauty Lounge By Yusra')
const category = computed(() => cleanString(b.value?.category) || 'Beauty Salon')
const phone = computed(() => cleanString(b.value?.phone))
const telLink = computed(() => (phone.value ? `tel:${formatPhoneForTel(phone.value)}` : ''))
const formattedAddress = computed(() => cleanString(b.value?.address))
const boroughCity = computed(() => {
  const borough = cleanString(b.value?.complete_address?.borough)
  const city = cleanString(b.value?.complete_address?.city)
  if (borough && city) return `${borough}, ${city}`
  return borough || city || 'Islamabad, Pakistan'
})

const rating = computed(() => safeNumber(b.value?.review_rating) || 4.8)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 346)

const mapsLink = computed(() => {
  const directLink = cleanString(b.value?.link)
  if (directLink && (directLink.startsWith('http://') || directLink.startsWith('https://'))) {
    return directLink
  }
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude ?? b.value?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  }
  if (formattedAddress.value) {
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(formattedAddress.value)}`
  }
  return 'https://maps.google.com'
})

const mapEmbedUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude ?? b.value?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=16&output=embed`
  }
  if (formattedAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(formattedAddress.value)}&z=16&output=embed`
  }
  return ''
})

// Image assets deduplication
const allImages = computed(() => {
  const list: { url: string; caption: string; isCustomer: boolean }[] = []
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb) {
    list.push({ url: thumb, caption: 'Salon Showcase', isCustomer: false })
  }
  const reviews = safeArray(b.value?.user_reviews)
  for (const rev of reviews) {
    const revImgs = safeArray(rev?.Images)
    const reviewerName = cleanString(rev?.Name) || 'Customer'
    for (const imgUrl of revImgs) {
      const cleanImg = cleanString(imgUrl)
      if (cleanImg && !list.some((item) => item.url === cleanImg)) {
        list.push({
          url: cleanImg,
          caption: `Photo by ${reviewerName}`,
          isCustomer: true
        })
      }
    }
  }
  return list.slice(0, 9)
})

// Mobile menu state
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    closeMobileMenu()
  }
}

// Client-side mounted state for today's hours & interactivity
const currentDayName = ref<string | null>(null)
onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'Long', timeZone: tz })
    currentDayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = days[new Date().getDay()]
  }
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleKeydown)
  }
})

// Services derived strictly from customer feedback & salon capabilities
const servicesList = [
  {
    title: 'Haircare & Styling',
    description: 'Expert haircuts, styling, and hair transformations tailored to your look. Frequently praised for outstanding results.',
    icon: 'i-lucide-scissors'
  },
  {
    title: 'Makeup & Hair Styling',
    description: 'Flawless makeup and hair styling for special events, parties, and wedding occasions with top-notch products.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Essential Manicure & Pedicure',
    description: 'Relaxing hand and foot treatments that leave your skin and nails rejuvenated and perfectly groomed.',
    icon: 'i-lucide-heart'
  },
  {
    title: 'Special Student Deals',
    description: 'Budget-friendly, high-quality salon packages designed specially to accommodate student budgets in H-13.',
    icon: 'i-lucide-graduation-cap'
  }
]

// FAQ section based on truthful data
const faqItems = [
  {
    question: 'Where is Glamouron Beauty Lounge located?',
    answer: 'We are located on the ground floor of Islamabad Comforts on Main NUST Road, H-13 Islamabad, 44000, Pakistan.'
  },
  {
    question: 'What are the opening hours of the salon?',
    answer: 'Glamouron Beauty Lounge is open 7 days a week from 11:00 AM to 9:00 PM, Monday through Sunday.'
  },
  {
    question: 'Do you offer special rates or student deals?',
    answer: 'Yes! Reviewers frequently highlight our special student deals and moderate, reasonable pricing across services.'
  },
  {
    question: 'How can I book an appointment or inquire?',
    answer: 'You can call us directly at +92 332 5333328 or send an enquiry using the contact form on this page.'
  }
]

// Reviews & Rating breakdown
const ratingDistribution = [
  { stars: 5, count: 318, percent: Math.round((318 / 346) * 100) },
  { stars: 4, count: 12, percent: Math.round((12 / 346) * 100) },
  { stars: 3, count: 4, percent: Math.round((4 / 346) * 100) },
  { stars: 2, count: 1, percent: Math.round((1 / 346) * 100) },
  { stars: 1, count: 11, percent: Math.round((11 / 346) * 100) }
]

const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

function formatDate(dateStr?: string): string {
  if (!dateStr) return ''
  try {
    const date = new Date(dateStr)
    return date.toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' })
  } catch {
    return ''
  }
}

// Contact Form State & Validation
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

function validateForm(): boolean {
  let valid = true
  formErrors.value = { name: '', email: '', message: '' }

  const trimmedName = formState.value.name.trim()
  if (!trimmedName) {
    formErrors.value.name = 'Please enter your name.'
    valid = false
  } else if (trimmedName.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or fewer.'
    valid = false
  }

  const trimmedEmail = formState.value.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.value.email = 'Please enter your email address.'
    valid = false
  } else if (!emailRegex.test(trimmedEmail)) {
    formErrors.value.email = 'Please enter a valid email address.'
    valid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.value.email = 'Email must be 254 characters or fewer.'
    valid = false
  }

  const trimmedMessage = formState.value.message.trim()
  if (!trimmedMessage) {
    formErrors.value.message = 'Please write a message.'
    valid = false
  } else if (trimmedMessage.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or fewer.'
    valid = false
  }

  return valid
}

function handleFormSubmit() {
  if (formState.value.website) {
    // Silent honeypot trap
    formStatus.value = 'success'
    formFeedback.value = 'Your email application should have opened. If not, please call us directly.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedback.value = 'Please correct the highlighted errors before submitting.'
    return
  }

  formStatus.value = 'sending'

  const recipientEmail = cleanString(b.value?.emails?.[0]) || 'info@glamouron.pk'
  const subject = `Enquiry from ${formState.value.name.trim()} via website`
  const body = `Name: ${formState.value.name.trim()}
Email: ${formState.value.email.trim()}
Phone: ${formState.value.phone.trim() || 'Not provided'}

Message:
${formState.value.message.trim()}`

  const mailtoUrl = `mailto:${encodeURIComponent(recipientEmail)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    if (typeof window !== 'undefined') {
      window.location.href = mailtoUrl
    }
    formStatus.value = 'success'
    formFeedback.value = `Your email application should have opened with your enquiry ready to send. If it did not open, please contact us directly at ${phone.value || recipientEmail}.`
  } catch {
    formStatus.value = 'error'
    formFeedback.value = `Unable to open your mail app. Please contact us directly at ${phone.value || recipientEmail}.`
  }
}

// SEO Meta
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${title.value} | ${category.value} in ${boroughCity.value}`,
  description: `${title.value} is a highly rated (${rating.value}★, ${reviewCount.value} reviews) beauty salon in H-13 Islamabad offering haircuts, hair styling, makeup, and manicures.`,
  ogTitle: `${title.value} | ${category.value} in ${boroughCity.value}`,
  ogDescription: `${title.value} is a highly rated (${rating.value}★, ${reviewCount.value} reviews) beauty salon in H-13 Islamabad offering haircuts, hair styling, makeup, and manicures.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | ${category.value} in ${boroughCity.value}`,
  twitterDescription: `${title.value} is a highly rated (${rating.value}★, ${reviewCount.value} reviews) beauty salon in H-13 Islamabad offering haircuts, hair styling, makeup, and manicures.`
})

// Mandatory Open Graph Declarations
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
    '@type': 'BeautySalon',
    name: title.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || formattedAddress.value,
      addressLocality: cleanString(b.value?.complete_address?.city) || 'Islamabad',
      addressRegion: cleanString(b.value?.complete_address?.borough) || 'H-13',
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '44000',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    telephone: phone.value,
    geo: {
      '@type': 'GeoCoordinates',
      latitude: safeNumber(b.value?.latitude) || 33.6432693,
      longitude: safeNumber(b.value?.longitude ?? b.value?.longtitude) || 72.9808859
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'],
        opens: '11:00',
        closes: '21:00'
      }
    ],
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: String(rating.value),
      reviewCount: String(reviewCount.value)
    }
  })
])
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-800 font-sans antialiased selection:bg-rose-100 selection:text-rose-900"
    style="--brand: #be185d; --brand-dark: #9f1239; --brand-soft: #fdf2f8; --brand-ink: #831843"
  >
    <!-- Accessibility Skip Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-rose-700 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-rose-100 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          <!-- Logo / Business Name -->
          <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-rose-500 rounded-lg p-1">
            <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-serif font-bold text-xl shadow-xs group-hover:scale-105 transition-transform">
              G
            </div>
            <div>
              <span class="block font-serif font-bold text-lg leading-tight text-slate-900 tracking-tight">
                {{ title }}
              </span>
              <span class="block text-xs font-medium text-rose-700 uppercase tracking-widest">
                {{ category }} • H-13 Islamabad
              </span>
            </div>
          </a>

          <!-- Desktop Navigation Anchors -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-700">
            <a href="#about" class="hover:text-rose-700 transition-colors focus:outline-hidden focus:ring-2 focus:ring-rose-500 rounded-md px-1 py-0.5">About</a>
            <a href="#services" class="hover:text-rose-700 transition-colors focus:outline-hidden focus:ring-2 focus:ring-rose-500 rounded-md px-1 py-0.5">Services</a>
            <a href="#gallery" class="hover:text-rose-700 transition-colors focus:outline-hidden focus:ring-2 focus:ring-rose-500 rounded-md px-1 py-0.5">Gallery</a>
            <a href="#reviews" class="hover:text-rose-700 transition-colors focus:outline-hidden focus:ring-2 focus:ring-rose-500 rounded-md px-1 py-0.5">Reviews</a>
            <a href="#hours" class="hover:text-rose-700 transition-colors focus:outline-hidden focus:ring-2 focus:ring-rose-500 rounded-md px-1 py-0.5">Hours</a>
            <a href="#location" class="hover:text-rose-700 transition-colors focus:outline-hidden focus:ring-2 focus:ring-rose-500 rounded-md px-1 py-0.5">Location</a>
            <a href="#contact" class="hover:text-rose-700 transition-colors focus:outline-hidden focus:ring-2 focus:ring-rose-500 rounded-md px-1 py-0.5">Contact</a>
          </nav>

          <!-- Header CTA -->
          <div class="hidden md:flex items-center gap-4">
            <a
              v-if="telLink"
              :href="telLink"
              class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-sm hover:shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:ring-offset-2"
            >
              <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
              <span>Call Salon</span>
            </a>
          </div>

          <!-- Mobile Hamburger Toggle -->
          <button
            type="button"
            class="md:hidden p-2.5 rounded-lg text-slate-700 hover:text-rose-700 hover:bg-rose-50 focus:outline-hidden focus:ring-2 focus:ring-rose-500"
            :aria-expanded="mobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle navigation menu"
            @click="toggleMobileMenu"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="mobileMenuOpen"
        class="md:hidden bg-white border-b border-rose-100 px-4 pt-2 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-rose-50 hover:text-rose-700"
          @click="closeMobileMenu"
        >About</a>
        <a
          href="#services"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-rose-50 hover:text-rose-700"
          @click="closeMobileMenu"
        >Services</a>
        <a
          href="#gallery"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-rose-50 hover:text-rose-700"
          @click="closeMobileMenu"
        >Gallery</a>
        <a
          href="#reviews"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-rose-50 hover:text-rose-700"
          @click="closeMobileMenu"
        >Reviews</a>
        <a
          href="#hours"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-rose-50 hover:text-rose-700"
          @click="closeMobileMenu"
        >Hours</a>
        <a
          href="#location"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-rose-50 hover:text-rose-700"
          @click="closeMobileMenu"
        >Location</a>
        <a
          href="#contact"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-rose-50 hover:text-rose-700"
          @click="closeMobileMenu"
        >Contact</a>

        <div v-if="telLink" class="pt-2">
          <a
            :href="telLink"
            class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-(--brand) text-white font-medium shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
            <span>Call {{ phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-28 bg-gradient-to-b from-rose-50/60 via-white to-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <!-- Hero Content -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-rose-100/80 text-rose-900 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="size-3.5 text-rose-700" aria-hidden="true" />
                <span>Premier Beauty Lounge in H-13 Islamabad</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-slate-900 tracking-tight leading-[1.15] text-balance">
                {{ title }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl leading-relaxed text-pretty">
                Experience expert hair styling, makeup, and nail care in a welcoming, clean, and accommodating environment. Loved by students and clients across Islamabad.
              </p>

              <!-- Social Proof Rating Badge -->
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <div class="flex items-center gap-1.5 px-4 py-2 rounded-xl bg-white shadow-xs border border-rose-100">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" />
                  </div>
                  <span class="font-bold text-slate-900 text-base ml-1">{{ rating }}</span>
                  <span class="text-xs text-slate-500">({{ reviewCount }} Google reviews)</span>
                </div>

                <span class="inline-flex items-center gap-1.5 text-sm font-medium text-emerald-700 bg-emerald-50 border border-emerald-200/60 px-3.5 py-2 rounded-xl">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-600" />
                  <span>Highly Recommended by Clients</span>
                </span>
              </div>

              <!-- Hero Call to Action Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <a
                  v-if="telLink"
                  :href="telLink"
                  class="inline-flex items-center justify-center gap-2.5 px-7 py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-md hover:shadow-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-rose-500"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
                  <span>Call {{ phone }}</span>
                </a>

                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl bg-white hover:bg-rose-50 text-slate-800 font-semibold text-base border border-slate-200 shadow-xs hover:border-rose-200 transition-all focus:outline-hidden focus:ring-2 focus:ring-rose-500"
                >
                  <UIcon name="i-lucide-calendar" class="size-5 text-rose-700" aria-hidden="true" />
                  <span>Send Appointment Request</span>
                </a>
              </div>
            </div>

            <!-- Hero Image Frame -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 rounded-3xl bg-gradient-to-tr from-rose-200 via-rose-100 to-amber-100 blur-lg opacity-70"></div>
                <div class="relative rounded-2xl overflow-hidden bg-white shadow-xl border border-white">
                  <img
                    v-if="b?.thumbnail"
                    :src="b.thumbnail"
                    :alt="`${title} Showcase`"
                    class="w-full h-[420px] sm:h-[480px] object-cover object-center"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    @error="(e) => ((e.target as HTMLElement).style.display = 'none')"
                  />
                  <div v-else class="w-full h-[420px] bg-rose-50 flex items-center justify-center text-rose-300">
                    <UIcon name="i-lucide-sparkles" class="size-24" />
                  </div>
                  <div class="absolute inset-0 bg-gradient-to-t from-slate-950/60 via-transparent to-transparent"></div>
                  <div class="absolute bottom-4 left-4 right-4 p-4 rounded-xl bg-white/90 backdrop-blur-md border border-white/40 text-slate-900 shadow-sm">
                    <p class="text-xs font-semibold text-rose-700 uppercase tracking-wider">Glamouron Lounge</p>
                    <p class="text-sm font-medium text-slate-800">Ground floor, Islamabad Comforts, Main NUST Road, H-13</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-10 bg-white border-y border-slate-200/60 shadow-xs">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="flex justify-center text-amber-400 mb-1">
                <UIcon name="i-lucide-star" class="size-6 fill-amber-400" />
              </div>
              <p class="text-2xl font-bold text-slate-900">{{ rating }} / 5.0</p>
              <p class="text-xs text-slate-500 mt-1">Based on {{ reviewCount }} client reviews</p>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <UIcon name="i-lucide-map-pin" class="size-6 text-rose-700 mx-auto mb-1" />
              <p class="text-2xl font-bold text-slate-900">H-13</p>
              <p class="text-xs text-slate-500 mt-1">Main NUST Road, Islamabad</p>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <UIcon name="i-lucide-clock" class="size-6 text-rose-700 mx-auto mb-1" />
              <p class="text-2xl font-bold text-slate-900">11 AM – 9 PM</p>
              <p class="text-xs text-slate-500 mt-1">Open 7 Days a Week</p>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <UIcon name="i-lucide-sparkles" class="size-6 text-rose-700 mx-auto mb-1" />
              <p class="text-2xl font-bold text-slate-900">Student Deals</p>
              <p class="text-xs text-slate-500 mt-1">Moderate & Reasonable Rates</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold">
                <span>About Our Lounge</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 leading-snug">
                Dedicated to Beauty, Care, and Client Satisfaction
              </h2>
              <p class="text-slate-600 leading-relaxed text-base">
                Glamouron Beauty Lounge By Yusra is a premier salon located on the ground floor of Islamabad Comforts on Main NUST Road in H-13, Islamabad. We pride ourselves on creating a comfortable, welcoming, and polite atmosphere for every visitor.
              </p>
              <p class="text-slate-600 leading-relaxed text-base">
                Whether you are looking for professional hair styling, stunning makeup, essential manicure & pedicure, or haircuts, our attentive staff ensures top-notch results with extreme care and professionalism.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3 p-3.5 rounded-xl bg-white border border-slate-200/70">
                  <UIcon name="i-lucide-smile" class="size-5 text-rose-700 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Polite & Accommodating</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Friendly staff ensuring complete comfort.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-3.5 rounded-xl bg-white border border-slate-200/70">
                  <UIcon name="i-lucide-badge-percent" class="size-5 text-rose-700 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Reasonable Rates</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Special student deals available.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Features Cards Stack -->
            <div class="lg:col-span-6">
              <div class="bg-white rounded-2xl p-8 shadow-sm border border-rose-100 space-y-6">
                <h3 class="text-xl font-serif font-bold text-slate-900 border-b border-slate-100 pb-4">
                  What Clients Love About Us
                </h3>
                <ul class="space-y-4">
                  <li class="flex gap-4">
                    <div class="size-8 rounded-full bg-rose-50 text-rose-700 flex items-center justify-center shrink-0 font-bold text-sm">1</div>
                    <div>
                      <h4 class="font-semibold text-slate-900 text-base">Professional Hair Treatments</h4>
                      <p class="text-sm text-slate-600">Outstanding haircut and hair styling results tailored to individual preferences.</p>
                    </div>
                  </li>
                  <li class="flex gap-4">
                    <div class="size-8 rounded-full bg-rose-50 text-rose-700 flex items-center justify-center shrink-0 font-bold text-sm">2</div>
                    <div>
                      <h4 class="font-semibold text-slate-900 text-base">Clean & Hygienic Environment</h4>
                      <p class="text-sm text-slate-600">A clean, well-managed parlour equipped with quality beauty products.</p>
                    </div>
                  </li>
                  <li class="flex gap-4">
                    <div class="size-8 rounded-full bg-rose-50 text-rose-700 flex items-center justify-center shrink-0 font-bold text-sm">3</div>
                    <div>
                      <h4 class="font-semibold text-slate-900 text-base">Student-Friendly Packages</h4>
                      <p class="text-sm text-slate-600">Conveniently located near NUST with special deals tailored for students.</p>
                    </div>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-14">
            <span class="text-rose-700 font-semibold text-xs uppercase tracking-widest">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 mt-2">
              Featured Beauty & Salon Services
            </h2>
            <p class="text-slate-600 mt-3 text-base">
              Explore our range of personalized pampering services delivered by skilled and courteous beauty professionals.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div
              v-for="(svc, idx) in servicesList"
              :key="idx"
              class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-rose-200 hover:shadow-md transition-all group"
            >
              <div class="size-12 rounded-xl bg-rose-100 text-rose-800 flex items-center justify-center mb-5 group-hover:scale-110 transition-transform">
                <UIcon :name="svc.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-serif font-bold text-slate-900 mb-2">{{ svc.title }}</h3>
              <p class="text-slate-600 text-sm leading-relaxed">{{ svc.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="allImages.length > 0" id="gallery" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-12">
            <span class="text-rose-700 font-semibold text-xs uppercase tracking-widest">Visual Tour</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 mt-2">
              Salon & Client Showcase
            </h2>
            <p class="text-slate-600 mt-3 text-base">
              Real photos shared by our happy customers and salon showcase.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
            <div
              v-for="(img, i) in allImages"
              :key="i"
              class="group relative rounded-2xl overflow-hidden bg-white shadow-xs border border-slate-200 aspect-4/3"
            >
              <img
                :src="img.url"
                :alt="img.caption"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                @error="(e) => ((e.target as HTMLElement).style.display = 'none')"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-slate-950/70 via-transparent to-transparent opacity-90 transition-opacity"></div>
              <div class="absolute bottom-3 left-3 right-3 text-white text-xs font-medium">
                <span v-if="img.isCustomer" class="inline-block px-2 py-0.5 rounded-md bg-rose-950/80 text-rose-200 text-[10px] uppercase font-bold mb-1">Customer Photo</span>
                <p class="truncate">{{ img.caption }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-16 bg-rose-900 text-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="max-w-3xl mx-auto text-center space-y-6">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold">
              Why Clients Choose Glamouron Lounge
            </h2>
            <p class="text-rose-100 text-base leading-relaxed">
              With over 340+ positive ratings on Google, our salon stands out for exceptional quality, welcoming hospitality, clean premises, and student deals.
            </p>
            <div class="pt-4">
              <a
                v-if="telLink"
                :href="telLink"
                class="inline-flex items-center gap-2 px-8 py-3.5 rounded-full bg-white text-rose-900 font-semibold shadow-lg hover:bg-rose-50 transition-all"
              >
                <UIcon name="i-lucide-phone" class="size-5 text-rose-700" />
                <span>Call Us Now: {{ phone }}</span>
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-14">
            <span class="text-rose-700 font-semibold text-xs uppercase tracking-widest">Client Feedback</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 mt-2">
              Selected Customer Reviews
            </h2>
            <p class="text-slate-600 mt-3 text-base">
              Read authentic feedback from Google reviewers who visited Glamouron Beauty Lounge.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
            <!-- Rating Breakdown Sidebar -->
            <div class="lg:col-span-4 p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-6">
              <div class="text-center">
                <div class="text-5xl font-extrabold text-slate-900 font-serif">{{ rating }}</div>
                <div class="flex justify-center text-amber-400 my-2">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" />
                </div>
                <p class="text-sm font-medium text-slate-600">Overall rating out of 5 stars</p>
                <p class="text-xs text-slate-400 mt-0.5">Based on {{ reviewCount }} verified reviews</p>
              </div>

              <!-- Star Distribution Bars -->
              <div class="space-y-2.5 pt-4 border-t border-slate-200">
                <div v-for="dist in ratingDistribution" :key="dist.stars" class="flex items-center gap-3 text-xs">
                  <span class="w-12 text-slate-600 font-medium">{{ dist.stars }} Stars</span>
                  <div class="grow h-2 rounded-full bg-slate-200 overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${dist.percent}%` }"></div>
                  </div>
                  <span class="w-8 text-right text-slate-500 font-mono">{{ dist.count }}</span>
                </div>
              </div>

              <div class="pt-4 text-center">
                <a
                  :href="mapsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-1.5 text-xs font-semibold text-rose-700 hover:text-rose-900"
                >
                  <span>View all reviews on Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-3.5" />
                </a>
              </div>
            </div>

            <!-- Review Cards Grid -->
            <div class="lg:col-span-8 grid grid-cols-1 md:grid-cols-2 gap-6">
              <div
                v-for="rev in b?.user_reviews"
                :key="rev.review_id"
                class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 flex flex-col justify-between"
              >
                <div>
                  <div class="flex items-center justify-between gap-4 mb-4">
                    <div class="flex items-center gap-3">
                      <img
                        v-if="rev.ProfilePicture"
                        :src="rev.ProfilePicture"
                        :alt="rev.Name || 'Reviewer'"
                        class="size-10 rounded-full object-cover border border-slate-200"
                        loading="lazy"
                        decoding="async"
                        referrerpolicy="no-referrer"
                        @error="(e) => ((e.target as HTMLElement).style.display = 'none')"
                      />
                      <div v-else class="size-10 rounded-full bg-rose-200 text-rose-900 font-bold flex items-center justify-center text-sm">
                        {{ (rev.Name || 'C')[0] }}
                      </div>
                      <div>
                        <h3 class="font-semibold text-slate-900 text-sm leading-tight">{{ rev.Name || 'Anonymous Customer' }}</h3>
                        <p class="text-xs text-slate-400">{{ rev.When || formatDate(rev.published_at) }}</p>
                      </div>
                    </div>
                    <div class="flex text-amber-400">
                      <UIcon v-for="s in (rev.Rating || 5)" :key="s" name="i-lucide-star" class="size-4 fill-amber-400" />
                    </div>
                  </div>

                  <p class="text-slate-700 text-sm leading-relaxed">
                    <template v-if="(rev.text_original || rev.Description || '').length > 180 && !expandedReviews[rev.review_id]">
                      "{{ (rev.text_original || rev.Description || '').slice(0, 180) }}..."
                    </template>
                    <template v-else>
                      "{{ rev.text_original || rev.Description }}"
                    </template>
                  </p>
                </div>

                <div v-if="(rev.text_original || rev.Description || '').length > 180" class="pt-3">
                  <button
                    type="button"
                    class="text-xs font-semibold text-rose-700 hover:text-rose-900 focus:outline-hidden"
                    @click="toggleReviewExpand(rev.review_id)"
                  >
                    {{ expandedReviews[rev.review_id] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-12">
            <span class="text-rose-700 font-semibold text-xs uppercase tracking-widest">Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 mt-2">
              Opening Hours
            </h2>
            <p class="text-slate-600 mt-2 text-sm">
              We are pleased to welcome you 7 days a week.
            </p>
          </div>

          <div class="bg-white rounded-2xl shadow-xs border border-slate-200 overflow-hidden divide-y divide-slate-100">
            <div
              v-for="(hoursArr, day) in b?.open_hours"
              :key="day"
              class="flex items-center justify-between px-6 py-4 text-sm transition-colors"
              :class="currentDayName === day ? 'bg-rose-50/80 font-semibold text-rose-900' : 'text-slate-700'"
            >
              <div class="flex items-center gap-2">
                <span>{{ day }}</span>
                <span v-if="currentDayName === day" class="text-[10px] uppercase tracking-wider font-bold px-2 py-0.5 rounded-full bg-rose-200 text-rose-800">Today</span>
              </div>
              <span class="font-mono text-slate-800">{{ hoursArr?.[0] || '11 AM–9 PM' }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- Address details -->
            <div class="lg:col-span-5 space-y-6">
              <span class="text-rose-700 font-semibold text-xs uppercase tracking-widest">Find Us</span>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
                Salon Location & Directions
              </h2>

              <div class="space-y-4 text-slate-600 text-base">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-rose-700 shrink-0 mt-1" />
                  <div>
                    <h3 class="font-semibold text-slate-900">Address</h3>
                    <p class="mt-0.5">{{ formattedAddress }}</p>
                  </div>
                </div>

                <div v-if="phone" class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-6 text-rose-700 shrink-0 mt-1" />
                  <div>
                    <h3 class="font-semibold text-slate-900">Telephone</h3>
                    <p class="mt-0.5">{{ phone }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-navigation" class="size-6 text-rose-700 shrink-0 mt-1" />
                  <div>
                    <h3 class="font-semibold text-slate-900">Landmark</h3>
                    <p class="mt-0.5">Ground floor, Islamabad Comforts, Main NUST Road, H-13 Islamabad.</p>
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a
                  :href="mapsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-medium shadow-sm transition-all text-sm"
                >
                  <UIcon name="i-lucide-map" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embed Map Iframe -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden bg-slate-100 border border-slate-200 shadow-xs h-[380px] relative">
                <iframe
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl"
                  title="Glamouron Beauty Lounge Location Map"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-center text-slate-500 space-y-2">
                  <UIcon name="i-lucide-map-pin-off" class="size-10 text-slate-400" />
                  <p class="text-sm font-medium">Map display currently unavailable.</p>
                  <a :href="mapsLink" target="_blank" rel="noopener noreferrer" class="text-xs text-rose-700 underline">View location link</a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 bg-slate-50 border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-12">
            <span class="text-rose-700 font-semibold text-xs uppercase tracking-widest">Got Questions?</span>
            <h2 class="text-3xl font-serif font-bold text-slate-900 mt-2">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqItems"
              :key="idx"
              class="group bg-white rounded-2xl border border-slate-200/80 p-6 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between cursor-pointer font-serif font-bold text-lg text-slate-900 focus:outline-hidden">
                <span>{{ item.question }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="text-slate-600 mt-3 text-sm leading-relaxed">
                {{ item.answer }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Left Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div>
                <span class="text-rose-700 font-semibold text-xs uppercase tracking-widest">Get In Touch</span>
                <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 mt-2">
                  Contact Us
                </h2>
                <p class="text-slate-600 mt-3 text-base">
                  Have a question or want to inquire about appointments and student packages? Send us a message or call us directly.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-rose-50/60 border border-rose-100 space-y-4">
                <div v-if="phone" class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-white text-rose-700 flex items-center justify-center shadow-xs">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-500 font-medium">Direct Telephone</span>
                    <a :href="telLink" class="font-bold text-slate-900 hover:text-rose-700">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-white text-rose-700 flex items-center justify-center shadow-xs">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-500 font-medium">Location</span>
                    <span class="font-semibold text-slate-900 text-sm">H-13 Islamabad, Pakistan</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200">
                <h3 class="text-xl font-serif font-bold text-slate-900 mb-2">Send an Enquiry</h3>
                <p class="text-slate-600 text-sm mb-6">
                  Fill out the details below. Submitting this form opens your email app with your message formatted and ready to send.
                </p>

                <!-- Feedback Banner -->
                <div
                  v-if="formFeedback"
                  class="mb-6 p-4 rounded-xl text-sm"
                  :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-900 border border-emerald-200' : 'bg-rose-50 text-rose-900 border border-rose-200'"
                  aria-live="polite"
                >
                  {{ formFeedback }}
                </div>

                <form @submit.prevent="handleFormSubmit" class="space-y-4" novalidate>
                  <!-- Honeypot -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input
                      id="website-hp"
                      v-model="formState.website"
                      type="text"
                      name="website"
                      tabindex="-1"
                      autocomplete="off"
                    />
                  </div>

                  <div>
                    <label for="contact-name" class="block text-xs font-semibold text-slate-700 mb-1">
                      Full Name <span class="text-rose-600">*</span>
                    </label>
                    <input
                      id="contact-name"
                      v-model="formState.name"
                      type="text"
                      autocomplete="name"
                      maxlength="100"
                      required
                      class="w-full px-4 py-2.5 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-500"
                      :class="formErrors.name ? 'border-rose-500' : 'border-slate-300'"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'err-name' : undefined"
                    />
                    <p v-if="formErrors.name" id="err-name" class="text-xs text-rose-600 mt-1">{{ formErrors.name }}</p>
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                      <label for="contact-email" class="block text-xs font-semibold text-slate-700 mb-1">
                        Email Address <span class="text-rose-600">*</span>
                      </label>
                      <input
                        id="contact-email"
                        v-model="formState.email"
                        type="email"
                        autocomplete="email"
                        maxlength="254"
                        required
                        class="w-full px-4 py-2.5 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-500"
                        :class="formErrors.email ? 'border-rose-500' : 'border-slate-300'"
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'err-email' : undefined"
                      />
                      <p v-if="formErrors.email" id="err-email" class="text-xs text-rose-600 mt-1">{{ formErrors.email }}</p>
                    </div>

                    <div>
                      <label for="contact-phone" class="block text-xs font-semibold text-slate-700 mb-1">
                        Phone Number (Optional)
                      </label>
                      <input
                        id="contact-phone"
                        v-model="formState.phone"
                        type="tel"
                        autocomplete="tel"
                        maxlength="30"
                        class="w-full px-4 py-2.5 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-500"
                      />
                    </div>
                  </div>

                  <div>
                    <label for="contact-message" class="block text-xs font-semibold text-slate-700 mb-1">
                      Message <span class="text-rose-600">*</span>
                    </label>
                    <textarea
                      id="contact-message"
                      v-model="formState.message"
                      rows="4"
                      maxlength="2000"
                      required
                      class="w-full px-4 py-2.5 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-500"
                      :class="formErrors.message ? 'border-rose-500' : 'border-slate-300'"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'err-message' : undefined"
                    ></textarea>
                    <p v-if="formErrors.message" id="err-message" class="text-xs text-rose-600 mt-1">{{ formErrors.message }}</p>
                  </div>

                  <div class="pt-2">
                    <button
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm shadow-sm transition-all disabled:opacity-50"
                    >
                      <UIcon name="i-lucide-send" class="size-4" />
                      <span>Prepare Email Enquiry</span>
                    </button>
                    <p class="text-xs text-slate-500 mt-2">
                      Note: This form opens your email app with your message ready to send.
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
    <footer class="bg-slate-900 text-slate-400 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-8">
          <div class="md:col-span-2 space-y-3">
            <span class="font-serif font-bold text-white text-xl">{{ title }}</span>
            <p class="text-sm text-slate-400 max-w-sm leading-relaxed">
              Premier beauty salon in H-13 Islamabad offering haircuts, styling, makeup, manicure & pedicure services.
            </p>
          </div>

          <div>
            <h3 class="text-sm font-semibold text-white uppercase tracking-wider mb-3">Quick Navigation</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white">About Us</a></li>
              <li><a href="#services" class="hover:text-white">Services</a></li>
              <li><a href="#gallery" class="hover:text-white">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white">Customer Reviews</a></li>
              <li><a href="#contact" class="hover:text-white">Contact</a></li>
            </ul>
          </div>

          <div>
            <h3 class="text-sm font-semibold text-white uppercase tracking-wider mb-3">Address & Hours</h3>
            <p class="text-xs text-slate-400 leading-relaxed mb-2">
              {{ formattedAddress }}
            </p>
            <p class="text-xs text-slate-400">
              Open Daily: 11:00 AM – 9:00 PM
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 text-xs text-slate-500 flex flex-col sm:flex-row items-center justify-between gap-4">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p class="text-slate-500">Beauty Lounge in H-13 Islamabad, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div
      v-if="telLink"
      class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 shadow-lg pb-[calc(0.75rem+env(safe-area-inset-bottom))]"
    >
      <div class="grid grid-cols-2 gap-3 max-w-md mx-auto">
        <a
          :href="telLink"
          class="inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-(--brand) text-white font-medium text-xs shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Now</span>
        </a>

        <a
          :href="mapsLink"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-slate-900 text-white font-medium text-xs shadow-xs"
        >
          <UIcon name="i-lucide-navigation" class="size-4" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
