<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  longitude: 72.98088589999999,
  input_id: "f56852cd-755a-4a92-a0e5-cb24dab882d4",
  link: "https://www.google.com/maps/place/Glamouron+Beauty+Lounge+By+Yusra/data=!4m7!3m6!1s0x38df954c90849c07:0x4f48260916db80c3!8m2!3d33.6432693!4d72.9808859!16s%2Fg%2F11fvnhkvdl!19sChIJB5yEkEyV3zgRw4DbFgkmSE8?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  cid: "5712857947799519427",
  title: "Glamouron Beauty Lounge By Yusra",
  categories: ["Beauty salon"],
  category: "Beauty salon",
  address: "ground floor, Glamouron Beauty Lounge By Yusra, Islamabad comforts, main nust road, H-13 Islamabad, 44000, Pakistan",
  open_hours: {
    Friday: ["11 AM–9 PM"],
    Monday: ["11 AM–9 PM"],
    Saturday: ["11 AM–9 PM"],
    Sunday: ["11 AM–9 PM"],
    Thursday: ["11 AM–9 PM"],
    Tuesday: ["11 AM–9 PM"],
    Wednesday: ["11 AM–9 PM"]
  },
  popular_times: {},
  web_site: "",
  phone: "+92 332 5333328",
  plus_code: "JXVJ+89 Islamabad, Pakistan",
  review_count: 346,
  review_rating: 4.8,
  reviews_per_rating: { "1": 11, "2": 1, "3": 4, "4": 12, "5": 318 },
  latitude: 33.6432693,
  longtitude: 72.98088589999999,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLewJRev9i15SNDMTaAC1sbk60b1mgqRHEtcSld2SOTSVd66VpY1rEdij7UXiRaZzfvtmTI145LQk8B9UzR5xIVnzWZx7Y81jvnX-oX7WAT0Zwc8kgYcug2j6CANNEgu0AV1UCCsA9DCjXEl=w408-h725-k-no",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x38df954c90849c07:0x4f48260916db80c3",
  street_view_url: "",
  place_id: "ChIJB5yEkEyV3zgRw4DbFgkmSE8",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  owner: { id: "117292218870607940958", name: "Glamouron Beauty Lounge By Yusra (Owner)", link: "https://www.google.com/maps/contrib/117292218870607940958" },
  complete_address: { borough: "H-13", street: "ground floor, Islamabad comforts, main nust road", city: "Islamabad", postal_code: "44000", state: "", country: "PK" },
  credit_cards_accepted: null,
  about: [{ id: "accessibility", name: "Accessibility", options: [{ name: "Wheelchair accessible seating", enabled: false }] }],
  user_reviews: [
    {
      Name: "Arbaz Iqra",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIwn6NWTE2vfE6nxdqd1BVYfjDLAHfAMLP1OrlqJLEV_XJTig=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a wonderful experience at this parlour the services were excellent, and the staff was very professional, polite, and welcoming A special thanks to the owner who was extremely cooperative, kind, and accommodating throughout the process she made sure everything was comfortable and well-managed i truly appreciate her professionalism and friendly attitude. Highly satisfied with the overall experience.. Highly recommended ❤️",
      Images: null,
      When: "a week ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xVMmRuWnVUV28yTUc5MlQxWlNiWGRSWkhoMU9WRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/101008858303499654544/reviews?hl=en-US",
      posted_at_unix_micros: 1795341954830183,
      updated_at_unix_micros: 1795341954830183,
      language: "en",
      translated_lang: "",
      text_original: "I had a wonderful experience at this parlour the services were excellent, and the staff was very professional, polite, and welcoming A special thanks to the owner who was extremely cooperative, kind, and accommodating throughout the process she made sure everything was comfortable and well-managed i truly appreciate her professionalism and friendly attitude. Highly satisfied with the overall experience.. Highly recommended ❤️",
      text_translated: "",
      published_at: "2026-11-22T10:05:54.830183Z"
    },
    {
      Name: "Daud Khokhar",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKu_q0YFWL__J-xfgLjWulctOSoxi7tiR_QRO5Hx9jus6e1GA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Today my wife visited there for hairs services results are outstanding as we expected so professional rates was reasonable and moderate and staff specially faria and zubaida was awesome iA permanent to you",
      Images: ["https://lh3.googleusercontent.com/grass-cs/AABkmLcmj97VbQUuMzUAL50iz77e2PzDjdZPjhGec09kPZCloviTr5FsJuPzIhGVOTr57QxyKi-V2GVEPkMHAaGwMutPhCZj77plpGtpFWWnDy1KEhy1aonGKpvYCwO25Fug1HDq-b6NY7Wv8kwa=k-no"],
      When: "2 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2tGT1JraHdNV0psUzJsRVdtMXNSV1IwWkhkalkyYxAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/114502140522307012968/reviews?hl=en-US",
      posted_at_unix_micros: 1789915104469581,
      updated_at_unix_micros: 1789915150402948,
      language: "en",
      translated_lang: "",
      text_original: "Today my wife visited there for hairs services results are outstanding as we expected so professional rates was reasonable and moderate and staff specially faria and zubaida was awesome iA permanent to you",
      text_translated: "",
      published_at: "2026-09-20T14:38:24.469581Z"
    },
    {
      Name: "Mishal Javied",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJp3S4aNh16r3Z50mOoRPyavdA-lS_cA2W10ahkZ1iaHtQNCg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I recently took my essential mani cure pedi cure results was awesome highly recommend to students they have special deals place was awesome staff was so prof",
      Images: ["https://lh3.googleusercontent.com/grass-cs/AABkmLcLNdJcylIAX_KNHE1x9rxjJr4GjDSAwHWSG2_AdUNKPjS2D372R3T4ZTel_JijBpK3oF3AaqirjljM2lcbqDGIwRIA-sHHXikoxtIWEpiQc5GJkkkftjpQq0WxQNKqTeiM7YMCLDGH-0c=k-no"],
      When: "2 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xsNlMwTklSa2xoYURSS1VHVjBaWGxZYjJoaWVsRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/111569855455004491687/reviews?hl=en-US",
      posted_at_unix_micros: 1789915745842155,
      updated_at_unix_micros: 1789915745842155,
      language: "en",
      translated_lang: "",
      text_original: "I recently took my essential mani cure pedi cure results was awesome highly recommend to students they have special deals place was awesome staff was so prof",
      text_translated: "",
      published_at: "2026-09-20T14:49:05.842155Z"
    },
    {
      Name: "Mehveena Islam",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLsf-S0jLhCrXyJkX11rE5aKMF8Rz5Tm6GULUxA7DwBERnBlQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I got my haircut from Dawood, and he did an amazing job. He was highly skilled, attentive, and really understood what I was looking for. I’m very happy with the result. The staff was also professional, welcoming, and courteous throughout the experience. Overall, it was a great experience, and I would definitely recommend their services.",
      Images: null,
      When: "2 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xBd2NXWm1WM2RRV2pCc09XWm1PVE5oTjNWdlkzYxAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/118444018188389634535/reviews?hl=en-US",
      posted_at_unix_micros: 1789797335123172,
      updated_at_unix_micros: 1789797335123172,
      language: "en",
      translated_lang: "",
      text_original: "I got my haircut from Dawood, and he did an amazing job. He was highly skilled, attentive, and really understood what I was looking for. I’m very happy with the result. The staff was also professional, welcoming, and courteous throughout the experience. Overall, it was a great experience, and I would definitely recommend their services.",
      text_translated: "",
      published_at: "2026-09-19T05:55:35.123172Z"
    },
    {
      Name: "Shalughori Shalu",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWtrf3bzOQCZZdOB3VzbNsN6DIi5rI1LWPX6hEjzkLYcR-TT9wr=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I have done makeup and hair stylings from here staff was super professional actually care about you salon was clean products was top notch and results was fabulous 💯 recommend",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfx1ADcD4DWqLQ0epAuapE5Obc8bQJs1wtca-gifRaacKWJz1WT7T8u8EcN6Fd2Ovl-1fqYCI76rfO9KByPxp7VHlk0_vmEOTWcvd2ROkiJCD85oLVUas1PxyQBZuivMqF3uVWd7WMWbiKP=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLc-7kcljKjCaN-64qA5BGIXCRpcJsUZSENRmpz5LuFEEcqCmlAZnK0qDnxlXC65UTj1qUOy9uKeJmsfANwDW4jQNPr8oA1JcOM51JholBPZ6lKdVKaDhg1RF2-7mu6AIzRcd9GiLKd3G4yp=k-no"
      ],
      When: "2 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25aSmNFWXhSMFZDTUhKV2JEVnFia3RxZUV4U1ZsRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/100644453315654888893/reviews?hl=en-US",
      posted_at_unix_micros: 1789915956667727,
      updated_at_unix_micros: 1789915957391088,
      language: "en",
      translated_lang: "",
      text_original: "I have done makeup and hair stylings from here staff was super professional actually care about you salon was clean products was top notch and results was fabulous 💯 recommend",
      text_translated: "",
      published_at: "2026-09-20T14:52:36.667727Z"
    }
  ],
  user_reviews_extended: null,
  emails: null
}

const b = computed(() => live.value || fallbackData)

const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

const safeArray = <T = unknown>(val: unknown): T[] => {
  return Array.isArray(val) ? (val as T[]) : []
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Glamouron Beauty Lounge By Yusra')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Beauty salon')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 332 5333328')
const businessAddress = computed(() => cleanString(b.value?.address) || 'Islamabad, Pakistan')
const reviewRating = computed(() => Number(b.value?.review_rating) || 4.8)
const reviewCount = computed(() => Number(b.value?.review_count) || 346)

const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'H-13')

const galleryImages = computed(() => {
  const imgs = safeArray<string>(b.value?.images)
  const thumb = cleanString(b.value?.thumbnail)
  const reviewImgs = safeArray(b.value?.user_reviews).flatMap(r => safeArray<string>(r?.Images))
  const combined = [...imgs, thumb, ...reviewImgs].filter(Boolean) as string[]
  return Array.from(new Set(combined)).slice(0, 9)
})

const allReviews = computed(() => {
  const reviews = safeArray(b.value?.user_reviews)
  return reviews.filter(r => cleanString(r?.Description || r?.text_original))
})

const mobileMenuOpen = ref(false)
const currentDay = ref('')

onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    currentDay.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDay.value = days[new Date().getDay()]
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
const contactStatus = ref<'idle' | 'success'>('idle')

const submitContactForm = () => {
  if (contactForm.value.website) {
    contactStatus.value = 'success'
    return
  }
  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)
  if (!name || !email || !message) return

  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(contactForm.value.phone)}\n\nMessage:\n${message}`)
  const recipient = 'info@glamouronbeautylounge.com' 
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  contactStatus.value = 'success'
}

useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${city.value}`,
  description: `Experience professional beauty services, hair styling, and personalized care at ${businessTitle.value} in ${borough.value}, ${city.value}. Rated ${reviewRating.value} stars by our clients.`,
  ogTitle: `${businessTitle.value} | ${businessCategory.value} in ${city.value}`,
  ogDescription: `Book your appointment at ${businessTitle.value} in ${borough.value}, ${city.value}. Exceptional salon services and professional care.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | ${businessCategory.value}`,
  twitterDescription: `Discover premier beauty and hair styling services at ${businessTitle.value}.`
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})
</script>

<template>
  <div class="min-h-dvh bg-neutral-50 text-neutral-900 antialiased selection:bg-rose-100 selection:text-rose-900 [--brand:#e11d48] [--brand-dark:#be123c] [--brand-soft:#fff1f2] [--brand-ink:#9f1239]">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-rose-600">
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#hero" class="flex items-center gap-2 text-xl font-serif font-medium tracking-tight text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-rose-600 rounded-sm">
          <span class="text-(--brand)">✦</span> {{ businessTitle }}
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-neutral-900 transition-colors">About</a>
          <a href="#services" class="hover:text-neutral-900 transition-colors">Services</a>
          <a href="#gallery" class="hover:text-neutral-900 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-neutral-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-neutral-900 transition-colors">Hours</a>
          <a href="#faq" class="hover:text-neutral-900 transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-neutral-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 text-sm font-medium text-neutral-900 bg-(--brand-soft) px-4 py-2.5 rounded-full hover:bg-rose-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-rose-600">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ businessPhone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 rounded-lg text-neutral-700 hover:bg-neutral-100 focus:outline-hidden focus:ring-2 focus:ring-rose-600"
          aria-label="Toggle Menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-neutral-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <nav class="flex flex-col space-y-2 text-base font-medium text-neutral-700">
          <a @click="mobileMenuOpen = false" href="#about" class="px-3 py-2 rounded-md hover:bg-neutral-50">About</a>
          <a @click="mobileMenuOpen = false" href="#services" class="px-3 py-2 rounded-md hover:bg-neutral-50">Services</a>
          <a @click="mobileMenuOpen = false" href="#gallery" class="px-3 py-2 rounded-md hover:bg-neutral-50">Gallery</a>
          <a @click="mobileMenuOpen = false" href="#reviews" class="px-3 py-2 rounded-md hover:bg-neutral-50">Reviews</a>
          <a @click="mobileMenuOpen = false" href="#hours" class="px-3 py-2 rounded-md hover:bg-neutral-50">Hours</a>
          <a @click="mobileMenuOpen = false" href="#faq" class="px-3 py-2 rounded-md hover:bg-neutral-50">FAQ</a>
          <a @click="mobileMenuOpen = false" href="#contact" class="px-3 py-2 rounded-md hover:bg-neutral-50">Contact</a>
        </nav>
        <div class="pt-2 border-t border-neutral-100 flex flex-col gap-2">
          <a :href="`tel:${businessPhone}`" class="flex items-center justify-center gap-2 w-full bg-(--brand-soft) text-(--brand-ink) font-medium py-3 rounded-xl">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="hero" class="relative overflow-hidden bg-neutral-900 text-white py-24 lg:py-32">
        <div class="absolute inset-0 z-0 opacity-40">
          <img 
            v-if="b?.thumbnail" 
            :src="b.thumbnail" 
            alt="Glamouron Beauty Lounge atmosphere" 
            class="w-full h-full object-cover object-center"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-gradient-to-t from-neutral-950 via-neutral-900/60 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl space-y-6">
            <div class="inline-flex items-center gap-2 bg-white/10 backdrop-blur-md px-3.5 py-1.5 rounded-full text-xs font-medium tracking-wide uppercase text-rose-200 border border-white/10">
              <span>{{ businessCategory }}</span>
              <span>•</span>
              <span>{{ borough }}, {{ city }}</span>
            </div>

            <h1 class="text-4xl sm:text-6xl lg:text-7xl font-serif font-normal tracking-tight text-white text-balance">
              {{ businessTitle }}
            </h1>

            <p class="text-lg sm:text-xl text-neutral-200 font-light text-pretty max-w-2xl">
              Professional beauty salon and hair styling lounge in {{ borough }}, {{ city }}. Exceptional service, welcoming atmosphere, and dedicated care by experienced professionals.
            </p>

            <div class="flex flex-wrap items-center gap-4 pt-2">
              <a 
                href="#contact" 
                class="inline-flex items-center justify-center gap-2 bg-(--brand) text-white font-medium px-7 py-3.5 rounded-full hover:bg-(--brand-dark) transition-all shadow-lg shadow-rose-900/20 focus:outline-hidden focus:ring-2 focus:ring-white"
              >
                <span>Book Appointment</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
              <a 
                v-if="businessPhone" 
                :href="`tel:${businessPhone}`" 
                class="inline-flex items-center justify-center gap-2 bg-white/10 backdrop-blur-md text-white font-medium px-7 py-3.5 rounded-full hover:bg-white/20 transition-all border border-white/20 focus:outline-hidden focus:ring-2 focus:ring-white"
              >
                <UIcon name="i-lucide-phone" class="size-4" />
                <span>Call Now</span>
              </a>
            </div>

            <div v-if="reviewRating && reviewCount" class="pt-6 flex items-center gap-3 text-sm text-neutral-300">
              <div class="flex items-center text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <span class="font-semibold text-white">{{ reviewRating }} / 5.0</span>
              <span class="text-neutral-400">Based on {{ reviewCount }} Google reviews</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white border-b border-neutral-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
          <div class="space-y-1 p-4 rounded-xl bg-neutral-50 border border-neutral-100">
            <div class="text-xs font-semibold tracking-wider uppercase text-neutral-500">Rating</div>
            <div class="text-2xl font-serif font-medium text-neutral-900 flex items-center justify-center gap-1.5">
              <span>{{ reviewRating }}</span>
              <UIcon name="i-lucide-star" class="size-5 text-amber-500 fill-amber-500" />
            </div>
            <div class="text-xs text-neutral-500">{{ reviewCount }} verified reviews</div>
          </div>

          <div class="space-y-1 p-4 rounded-xl bg-neutral-50 border border-neutral-100">
            <div class="text-xs font-semibold tracking-wider uppercase text-neutral-500">Specialty</div>
            <div class="text-lg font-serif font-medium text-neutral-900 truncate">Hair & Beauty Services</div>
            <div class="text-xs text-neutral-500">Professional care</div>
          </div>

          <div class="space-y-1 p-4 rounded-xl bg-neutral-50 border border-neutral-100">
            <div class="text-xs font-semibold tracking-wider uppercase text-neutral-500">Location</div>
            <div class="text-lg font-serif font-medium text-neutral-900 truncate">{{ borough }}, {{ city }}</div>
            <div class="text-xs text-neutral-500">Main Nust Road</div>
          </div>

          <div class="space-y-1 p-4 rounded-xl bg-neutral-50 border border-neutral-100">
            <div class="text-xs font-semibold tracking-wider uppercase text-neutral-500">Hours Today</div>
            <div class="text-lg font-serif font-medium text-neutral-900">11 AM – 9 PM</div>
            <div class="text-xs text-emerald-600 font-medium">Open every day</div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-16 items-center">
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wider uppercase text-(--brand)">
                <span>About The Lounge</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-normal text-neutral-900 tracking-tight">
                An exceptional beauty experience tailored for you
              </h2>
              <p class="text-neutral-600 leading-relaxed">
                Located conveniently on ground floor, Islamabad comforts, main nust road, H-13 Islamabad, <span class="font-medium text-neutral-900">{{ businessTitle }}</span> provides top-tier salon and grooming services. Reviewers frequently highlight our exceptionally professional, polite, and welcoming staff, ensuring every visitor feels comfortable, valued, and pampered.
              </p>
              <div class="grid grid-cols-2 gap-6 pt-4">
                <div class="border-l-2 border-(--brand) pl-4">
                  <div class="text-2xl font-serif font-medium text-neutral-900">346+</div>
                  <div class="text-sm text-neutral-600 mt-1">Satisfied Clients</div>
                </div>
                <div class="border-l-2 border-(--brand) pl-4">
                  <div class="text-2xl font-serif font-medium text-neutral-900">4.8 / 5</div>
                  <div class="text-sm text-neutral-600 mt-1">Overall Rating</div>
                </div>
              </div>
            </div>

            <div class="relative">
              <div class="aspect-[4/3] rounded-2xl overflow-hidden shadow-2xl bg-neutral-100 border border-neutral-200">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  alt="Interior ambiance of Glamouron Beauty Lounge" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
              </div>
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-neutral-100 max-w-xs hidden sm:block">
                <div class="flex items-center gap-3 mb-2">
                  <div class="w-10 h-10 rounded-full bg-rose-100 flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-award" class="size-5" />
                  </div>
                  <div>
                    <div class="text-sm font-semibold text-neutral-900">Highly Recommended</div>
                    <div class="text-xs text-neutral-500">By local patrons & students</div>
                  </div>
                </div>
                <p class="text-xs text-neutral-600">"Staff specially Faria and Zubaida were awesome!" — Verified Client</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-24 bg-neutral-100/70 border-y border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wider uppercase text-(--brand)">
              <span>Our Services</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-normal text-neutral-900 tracking-tight">
              Professional treatments designed for your lifestyle
            </h2>
            <p class="text-neutral-600">
              Discover our core beauty offerings backed by premium products and skilled specialists.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-neutral-200 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-rose-50 flex items-center justify-center text-(--brand)">
                  <UIcon name="i-lucide-scissors" class="size-6" />
                </div>
                <h3 class="text-xl font-serif font-medium text-neutral-900">Hair Styling & Care</h3>
                <p class="text-neutral-600 text-sm leading-relaxed">
                  Expert haircuts, professional styling, treatments, and blowouts tailored precisely to your preferences by experienced stylists like Dawood.
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-100 text-xs font-medium text-(--brand)">
                Mentioned in client reviews
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-neutral-200 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-rose-50 flex items-center justify-center text-(--brand)">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="text-xl font-serif font-medium text-neutral-900">Essential Mani & Pedi</h3>
                <p class="text-neutral-600 text-sm leading-relaxed">
                  Rejuvenating manicures and pedicures designed to refresh and care for your nails. Special student deals and packages available.
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-100 text-xs font-medium text-(--brand)">
                Special packages available
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-neutral-200 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-rose-50 flex items-center justify-center text-(--brand)">
                  <UIcon name="i-lucide-palette" class="size-6" />
                </div>
                <h3 class="text-xl font-serif font-medium text-neutral-900">Professional Makeup</h3>
                <p class="text-neutral-600 text-sm leading-relaxed">
                  Flawless event makeup and professional styling using top-notch products in a clean, welcoming environment.
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-100 text-xs font-medium text-(--brand)">
                Top-tier cosmetics
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length > 0" id="gallery" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wider uppercase text-(--brand)">
              <span>Gallery</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-normal text-neutral-900 tracking-tight">
              A glimpse inside our lounge & client results
            </h2>
            <p class="text-neutral-600">
              Browse photos shared by our salon and our valued clients.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx" 
              class="aspect-[4/3] rounded-2xl overflow-hidden shadow-md bg-neutral-100 border border-neutral-200 group relative"
            >
              <img 
                :src="img" 
                :alt="`${businessTitle} gallery photo ${idx + 1}`" 
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-neutral-900/10 opacity-0 group-hover:opacity-100 transition-opacity pointer-events-none"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-neutral-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wider uppercase text-rose-300">
                <span>Why Clients Choose Us</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-normal tracking-tight text-white">
                Committed to comfort, quality, and personalized care
              </h2>
              <p class="text-neutral-300 leading-relaxed">
                Reviewers consistently emphasize our welcoming environment, professional attitude, and top-tier product selection. Here is what you can always expect:
              </p>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-neutral-800/60 p-6 rounded-2xl border border-neutral-700/50 space-y-3">
                <div class="size-10 rounded-lg bg-rose-500/10 flex items-center justify-center text-rose-400">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="text-lg font-serif font-medium text-white">Professional Staff</h3>
                <p class="text-sm text-neutral-400">Polite, highly skilled, and attentive stylists dedicated to achieving your desired results.</p>
              </div>

              <div class="bg-neutral-800/60 p-6 rounded-2xl border border-neutral-700/50 space-y-3">
                <div class="size-10 rounded-lg bg-rose-500/10 flex items-center justify-center text-rose-400">
                  <UIcon name="i-lucide-sparkle" class="size-5" />
                </div>
                <h3 class="text-lg font-serif font-medium text-white">Clean & Pristine</h3>
                <p class="text-sm text-neutral-400">A clean, well-managed environment ensuring your absolute comfort throughout your visit.</p>
              </div>

              <div class="bg-neutral-800/60 p-6 rounded-2xl border border-neutral-700/50 space-y-3">
                <div class="size-10 rounded-lg bg-rose-500/10 flex items-center justify-center text-rose-400">
                  <UIcon name="i-lucide-badge-percent" class="size-5" />
                </div>
                <h3 class="text-lg font-serif font-medium text-white">Reasonable Rates</h3>
                <p class="text-sm text-neutral-400">Moderate pricing with special student deals designed to make premium care accessible.</p>
              </div>

              <div class="bg-neutral-800/60 p-6 rounded-2xl border border-neutral-700/50 space-y-3">
                <div class="size-10 rounded-lg bg-rose-500/10 flex items-center justify-center text-rose-400">
                  <UIcon name="i-lucide-heart-handshake" class="size-5" />
                </div>
                <h3 class="text-lg font-serif font-medium text-white">Accommodating Owner</h3>
                <p class="text-sm text-neutral-400">Extremely cooperative management ensuring every client feels welcomed and well-managed.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand-soft) border-y border-rose-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-serif font-normal text-neutral-900 tracking-tight">
            Ready for your next salon visit?
          </h2>
          <p class="text-neutral-600 max-w-xl mx-auto">
            Book an appointment or call us directly to schedule your haircut, manicure, or styling session.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a 
              href="#contact" 
              class="inline-flex items-center gap-2 bg-(--brand) text-white font-medium px-8 py-4 rounded-full hover:bg-(--brand-dark) transition-all shadow-md shadow-rose-900/10"
            >
              <span>Send An Enquiry</span>
              <UIcon name="i-lucide-arrow-right" class="size-4" />
            </a>
            <a 
              :href="`tel:${businessPhone}`" 
              class="inline-flex items-center gap-2 bg-white text-neutral-900 border border-neutral-300 font-medium px-8 py-4 rounded-full hover:bg-neutral-50 transition-all"
            >
              <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
              <span>{{ businessPhone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16">
            <div class="space-y-4">
              <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wider uppercase text-(--brand)">
                <span>Selected Reviews</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-normal text-neutral-900 tracking-tight">
                What our clients are saying
              </h2>
            </div>
            <div class="mt-4 md:mt-0 flex items-center gap-3">
              <div class="flex items-center text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="text-lg font-serif font-medium text-neutral-900">{{ reviewRating }} / 5.0</span>
              <span class="text-sm text-neutral-500">({{ reviewCount }} Google reviews)</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(rev, idx) in allReviews" 
              :key="rev.review_id || idx" 
              class="bg-neutral-50 p-8 rounded-2xl border border-neutral-200/80 flex flex-col justify-between space-y-6"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-neutral-500">{{ rev.When }}</span>
                </div>
                <p class="text-neutral-700 text-sm leading-relaxed italic">
                  "{{ rev.Description || rev.text_original }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-neutral-200/60">
                <div class="size-10 rounded-full bg-rose-100 flex items-center justify-center font-serif font-medium text-(--brand)">
                  {{ rev.Name ? rev.Name.charAt(0) : 'C' }}
                </div>
                <div>
                  <div class="font-serif font-medium text-neutral-900 text-sm">{{ rev.Name || 'Verified Client' }}</div>
                  <div class="text-xs text-neutral-500">Google Review</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-24 bg-neutral-100/70 border-y border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wider uppercase text-(--brand)">
              <span>Schedule</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-normal text-neutral-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-neutral-600">
              We are open every day of the week to serve you.
            </p>
          </div>

          <div class="bg-white rounded-2xl shadow-sm border border-neutral-200 overflow-hidden">
            <div 
              v-for="(times, day) in b.open_hours" 
              :key="day"
              class="flex items-center justify-between px-8 py-5 border-b border-neutral-100 last:border-b-0 transition-colors"
              :class="{ 'bg-(--brand-soft)': currentDay === day }"
            >
              <div class="font-serif font-medium text-neutral-900 flex items-center gap-3">
                <span>{{ day }}</span>
                <span v-if="currentDay === day" class="text-xs px-2.5 py-0.5 rounded-full bg-rose-600 text-white font-sans font-normal">Today</span>
              </div>
              <div class="text-neutral-600 font-medium">
                {{ Array.isArray(times) ? times.join(', ') : 'Closed' }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wider uppercase text-(--brand)">
                <span>Visit Us</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-normal text-neutral-900 tracking-tight">
                Conveniently located in {{ borough }}, {{ city }}
              </h2>
              <p class="text-neutral-600 leading-relaxed">
                {{ businessAddress }}
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-rose-50 flex items-center justify-center text-(--brand) shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="font-serif font-medium text-neutral-900">Address</div>
                    <div class="text-sm text-neutral-600 mt-0.5">{{ businessAddress }}</div>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-rose-50 flex items-center justify-center text-(--brand) shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="font-serif font-medium text-neutral-900">Phone</div>
                    <a :href="`tel:${businessPhone}`" class="text-sm text-(--brand) hover:underline mt-0.5 block">{{ businessPhone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  v-if="b?.link" 
                  :href="b.link" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="inline-flex items-center gap-2 bg-neutral-900 text-white font-medium px-6 py-3 rounded-full hover:bg-neutral-800 transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <div class="aspect-[4/3] rounded-2xl overflow-hidden shadow-lg border border-neutral-200 bg-neutral-100">
              <iframe 
                v-if="b?.latitude && b?.longitude"
                class="w-full h-full border-0"
                loading="lazy"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                title="Glamouron Beauty Lounge Location Map"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center text-neutral-400">
                Map location available via Google Maps
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-neutral-100/70 border-y border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wider uppercase text-(--brand)">
              <span>Questions & Answers</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-normal text-neutral-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600">
              Everything you need to know about visiting our beauty lounge.
            </p>
          </div>

          <div class="space-y-4">
            <details class="bg-white rounded-2xl p-6 shadow-sm border border-neutral-200 group">
              <summary class="font-serif font-medium text-lg text-neutral-900 cursor-pointer flex items-center justify-between">
                <span>What are your opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                We are open every day of the week from 11:00 AM to 9:00 PM, including weekends.
              </p>
            </details>

            <details class="bg-white rounded-2xl p-6 shadow-sm border border-neutral-200 group">
              <summary class="font-serif font-medium text-lg text-neutral-900 cursor-pointer flex items-center justify-between">
                <span>Where is the salon located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                We are located on the ground floor, Islamabad comforts, main nust road, H-13 Islamabad, Pakistan.
              </p>
            </details>

            <details class="bg-white rounded-2xl p-6 shadow-sm border border-neutral-200 group">
              <summary class="font-serif font-medium text-lg text-neutral-900 cursor-pointer flex items-center justify-between">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                You can easily contact us directly by phone at {{ businessPhone }} or fill out our enquiry form below to prepare a message in your email application.
              </p>
            </details>

            <details class="bg-white rounded-2xl p-6 shadow-sm border border-neutral-200 group">
              <summary class="font-serif font-medium text-lg text-neutral-900 cursor-pointer flex items-center justify-between">
                <span>Are there special deals for students?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                Yes! As highlighted by our student clients, we offer special deals on essential services like manicures and pedicures.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact & Contact Form Section -->
      <section id="contact" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">
            <div class="space-y-8">
              <div class="space-y-4">
                <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wider uppercase text-(--brand)">
                  <span>Get in touch</span>
                </div>
                <h2 class="text-3xl sm:text-4xl font-serif font-normal text-neutral-900 tracking-tight">
                  Contact Us
                </h2>
                <p class="text-neutral-600 leading-relaxed">
                  Have questions or want to book an appointment? Reach out to us directly or send us an enquiry through the form.
                </p>
              </div>

              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-rose-50 flex items-center justify-center text-(--brand) shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <div class="font-serif font-medium text-neutral-900">Phone Number</div>
                    <a :href="`tel:${businessPhone}`" class="text-neutral-600 hover:text-(--brand) transition-colors mt-0.5 block">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-rose-50 flex items-center justify-center text-(--brand) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <div class="font-serif font-medium text-neutral-900">Location</div>
                    <div class="text-neutral-600 mt-0.5">{{ businessAddress }}</div>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-rose-50 flex items-center justify-center text-(--brand) shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <div class="font-serif font-medium text-neutral-900">Working Hours</div>
                    <div class="text-neutral-600 mt-0.5">Monday – Sunday: 11:00 AM – 9:00 PM</div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200">
              <h3 class="text-2xl font-serif font-normal text-neutral-900 mb-2">Send an Enquiry</h3>
              <p class="text-sm text-neutral-600 mb-6">Fill out the form below to prepare your message in your email app.</p>

              <form @submit.prevent="submitContactForm" class="space-y-5">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-1.5">
                  <label for="name" class="block text-xs font-semibold uppercase tracking-wider text-neutral-700">Your Name *</label>
                  <input 
                    type="text" 
                    id="name" 
                    v-model="contactForm.name" 
                    required 
                    maxlength="100"
                    autocomplete="name"
                    class="w-full bg-white border border-neutral-300 rounded-xl px-4 py-3 text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-600 focus:border-transparent"
                    placeholder="Enter your name"
                  />
                </div>

                <div class="space-y-1.5">
                  <label for="email" class="block text-xs font-semibold uppercase tracking-wider text-neutral-700">Email Address *</label>
                  <input 
                    type="email" 
                    id="email" 
                    v-model="contactForm.email" 
                    required 
                    maxlength="254"
                    autocomplete="email"
                    class="w-full bg-white border border-neutral-300 rounded-xl px-4 py-3 text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-600 focus:border-transparent"
                    placeholder="you@example.com"
                  />
                </div>

                <div class="space-y-1.5">
                  <label for="phone" class="block text-xs font-semibold uppercase tracking-wider text-neutral-700">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full bg-white border border-neutral-300 rounded-xl px-4 py-3 text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-600 focus:border-transparent"
                    placeholder="+92 300 0000000"
                  />
                </div>

                <div class="space-y-1.5">
                  <label for="message" class="block text-xs font-semibold uppercase tracking-wider text-neutral-700">Message *</label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    maxlength="2000"
                    rows="4"
                    class="w-full bg-white border border-neutral-300 rounded-xl px-4 py-3 text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-600 focus:border-transparent"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <button 
                  type="submit" 
                  class="w-full h-12 bg-(--brand) text-white font-medium rounded-xl hover:bg-(--brand-dark) transition-colors flex items-center justify-center gap-2 shadow-md shadow-rose-900/10 focus:outline-hidden focus:ring-2 focus:ring-rose-600"
                >
                  <span>Prepare Email Message</span>
                  <UIcon name="i-lucide-send" class="size-4" />
                </button>

                <p class="text-xs text-neutral-500 text-center">
                  This form opens your email app with your message ready to send.
                </p>

                <div v-if="contactStatus === 'success'" aria-live="polite" class="p-4 bg-emerald-50 border border-emerald-200 rounded-xl text-emerald-800 text-xs text-center">
                  Your email app should have opened. If it did not, contact us directly at <span class="font-semibold">+92 332 5333328</span>.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-white border-t border-neutral-800 pt-16 pb-24 md:pb-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-4 gap-10 pb-12 border-b border-neutral-800">
        <div class="space-y-4 md:col-span-2">
          <div class="text-xl font-serif font-medium text-white flex items-center gap-2">
            <span class="text-rose-500">✦</span> {{ businessTitle }}
          </div>
          <p class="text-neutral-400 text-sm max-w-sm leading-relaxed">
            Professional beauty salon and hair styling lounge in {{ borough }}, {{ city }}. Dedicated to exceptional care, clean environment, and superior client satisfaction.
          </p>
        </div>

        <div class="space-y-3">
          <div class="text-xs font-semibold uppercase tracking-wider text-neutral-300">Quick Links</div>
          <ul class="space-y-2 text-sm text-neutral-400">
            <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
            <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
            <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
            <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
            <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
            <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
          </ul>
        </div>

        <div class="space-y-3">
          <div class="text-xs font-semibold uppercase tracking-wider text-neutral-300">Contact Info</div>
          <ul class="space-y-2 text-sm text-neutral-400">
            <li>{{ businessAddress }}</li>
            <li><a :href="`tel:${businessPhone}`" class="hover:text-white transition-colors">{{ businessPhone }}</a></li>
            <li>Open Daily: 11 AM – 9 PM</li>
          </ul>
        </div>
      </div>

      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500">
        <div>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</div>
        <div class="mt-4 sm:mt-0">
          <a :href="b?.link" target="_blank" rel="noopener noreferrer" class="hover:text-neutral-400 transition-colors">View on Google Maps</a>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-3 pb-[env(safe-area-inset-bottom)] md:hidden flex items-center gap-3">
      <a 
        :href="`tel:${businessPhone}`" 
        class="flex-1 inline-flex items-center justify-center gap-2 bg-neutral-100 text-neutral-900 font-medium py-3 rounded-xl text-sm"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 inline-flex items-center justify-center gap-2 bg-(--brand) text-white font-medium py-3 rounded-xl text-sm shadow-md shadow-rose-900/10"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
