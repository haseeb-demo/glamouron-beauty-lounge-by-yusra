<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

const businessData = {
  longitude: 72.98088589999999,
  input_id: "737f5e7b-5f04-456c-b76d-62a94f1809de",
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
  reviews_per_rating: {
    "1": 11,
    "2": 1,
    "3": 4,
    "4": 12,
    "5": 318
  },
  latitude: 33.6432693,
  longtitude: 72.98088589999999,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLewJRev9i15SNDMTaAC1sbk60b1mgqRHEtcSld2SOTSVd66VpY1rEdij7UXiRaZzfvtmTI145LQk8B9UzR5xIVnzWZx7Y81jvnX-oX7WAT0Zwc8kgYcug2j6CANNEgu0AV1UCCsA9DCjXEl=w408-h725-k-no",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x38df954c90849c07:0x4f48260916db80c3",
  street_view_url": "",
  place_id: "ChIJB5yEkEyV3zgRw4DbFgkmSE8",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  owner: {
    id: "117292218870607940958",
    name: "Glamouron Beauty Lounge By Yusra (Owner)",
    link: "https://www.google.com/maps/contrib/117292218870607940958"
  },
  complete_address: {
    borough: "H-13",
    street: "ground floor, Islamabad comforts, main nust road",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  credit_cards_accepted": null,
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [{ name: "Wheelchair accessible seating", enabled: false }]
    }
  ],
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
      updated_at_unix_micros": 1795341954830183,
      language: "en",
      translated_lang": "",
      text_original: "I had a wonderful experience at this parlour the services were excellent, and the staff was very professional, polite, and welcoming A special thanks to the owner who was extremely cooperative, kind, and accommodating throughout the process she made sure everything was comfortable and well-managed i truly appreciate her professionalism and friendly attitude. Highly satisfied with the overall experience.. Highly recommended ❤️",
      text_translated": "",
      published_at: "2026-11-22T10:05:54.830183Z"
    },
    {
      Name: "Daud Khokhar",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKu_q0YFWL__J-xfgLjWulctOSoxi7tiR_QRO5Hx9jus6e1GA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Today my wife visited there for hairs services results are outstanding as we expected so professional rates was reasonable and moderate and staff specially faria and zubaida was awesome iA permanent to you",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcmj97VbQUuMzUAL50iz77e2PzDjdZPjhGec09kPZCloviTr5FsJuPzIhGVOTr57QxyKi-V2GVEPkMHAaGwMutPhCZj77plpGtpFWWnDy1KEhy1aonGKpvYCwO25Fug1HDq-b6NY7Wv8kwa=k-no"
      ],
      When: "2 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2tGT1JraHdNV0psUzJsRVdtMXNSV1IwWkhkalkyYxAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/114502140522307012968/reviews?hl=en-US",
      posted_at_unix_micros: 1789915104469581,
      updated_at_unix_micros": 1789915150402948,
      language: "en",
      translated_lang": "",
      text_original: "Today my wife visited there for hairs services results are outstanding as we expected so professional rates was reasonable and moderate and staff specially faria and zubaida was awesome iA permanent to you",
      text_translated": "",
      published_at: "2026-09-20T14:38:24.469581Z"
    },
    {
      Name: "Mishal Javied",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJp3S4aNh16r3Z50mOoRPyavdA-lS_cA2W10ahkZ1iaHtQNCg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I recently took my essential mani cure pedi cure results was awesome highly recommend to students they have special deals place was awesome staff was so prof",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcLNdJcylIAX_KNHE1x9rxjJr4GjDSAwHWSG2_AdUNKPjS2D372R3T4ZTel_JijBpK3oF3AaqirjljM2lcbqDGIwRIA-sHHXikoxtIWEpiQc5GJkkkftjpQq0WxQNKqTeiM7YMCLDGH-0c=k-no"
      ],
      When: "2 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xsNlMwTklSa2xoYURSS1VHVjBaWGxZYjJoaWVsRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/111569855455004491687/reviews?hl=en-US",
      posted_at_unix_micros: 1789915745842155,
      updated_at_unix_micros": 1789915745842155,
      language: "en",
      translated_lang": "",
      text_original: "I recently took my essential mani cure pedi cure results was awesome highly recommend to students they have special deals place was awesome staff was so prof",
      text_translated": "",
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
      updated_at_unix_micros": 1789797335123172,
      language: "en",
      translated_lang": "",
      text_original: "I got my haircut from Dawood, and he did an amazing job. He was highly skilled, attentive, and really understood what I was looking for. I’m very happy with the result. The staff was also professional, welcoming, and courteous throughout the experience. Overall, it was a great experience, and I would definitely recommend their services.",
      text_translated": "",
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
      updated_at_unix_micros": 1789915957391088,
      language: "en",
      translated_lang": "",
      text_original: "I have done makeup and hair stylings from here staff was super professional actually care about you salon was clean products was top notch and results was fabulous 💯 recommend",
      text_translated": "",
      published_at: "2026-09-20T14:52:36.667727Z"
    }
  ]
}

useSeoMeta({
  title: `${businessData.title} | Premier Beauty Salon in Islamabad`,
  description: `Glamouron Beauty Lounge By Yusra in H-13 Islamabad. Rated 4.8 stars with 346+ Google reviews for hair styling, professional makeup, manicure, pedicure, and student special deals.`,
  ogTitle: `${businessData.title} | Top Beauty Salon in Islamabad`,
  ogDescription: `Visit Glamouron Beauty Lounge By Yusra on Main NUST Road, H-13 Islamabad for expert hair treatments, flawless makeup, manicures & pedicures. Call ${businessData.phone}.`,
  ogType: 'website',
})

// MANDATORY Open Graph Image declarations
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

// Mobile menu toggle state
const isMobileMenuOpen = ref(false)
const selectedGalleryImage = ref<string | null>(null)

// Phone link helper
const formattedPhone = computed(() => businessData.phone || '')
const phoneTelUrl = computed(() => `tel:${businessData.phone.replace(/\s+/g, '')}`)

// Directions link helper
const directionsUrl = computed(() => businessData.link || `https://www.google.com/maps/search/?api=1&query=${businessData.latitude},${businessData.longitude}`)

// All collected real images from JSON
const galleryImages = computed(() => {
  const imgs: { url: string; title: string }[] = []
  if (businessData.thumbnail) {
    imgs.push({ url: businessData.thumbnail, title: 'Salon Atmosphere & Lounge Showcase' })
  }
  businessData.user_reviews.forEach((rev) => {
    if (rev.Images && rev.Images.length > 0) {
      rev.Images.forEach((img, idx) => {
        imgs.push({
          url: img,
          title: `${rev.Name}'s Salon Result Showcase ${idx + 1}`
        })
      })
    }
  })
  return imgs
})

// Services curated directly from business categories, reviews, and context
const services = [
  {
    id: 'hair-styling',
    icon: 'i-lucide-scissors',
    title: 'Hair Styling & Precision Cuts',
    description: 'Custom haircuts, precision styling, and hair transformations by expert stylists including Dawood, Faria, and Zubaida.',
    tag: 'Popular Choice'
  },
  {
    id: 'makeup-glam',
    icon: 'i-lucide-sparkles',
    title: 'Professional & Event Makeup',
    description: 'Flawless makeup styling using top-notch products tailored for special occasions, parties, and bridal glam.',
    tag: 'Client Favorite'
  },
  {
    id: 'mani-pedi',
    icon: 'i-lucide-heart-handshake',
    title: 'Essential Manicure & Pedicure',
    description: 'Relaxing, thorough manicure and pedicure treatments for soft, rejuvenated, impeccably groomed hands and feet.',
    tag: 'Special Deals'
  },
  {
    id: 'student-deals',
    icon: 'i-lucide-graduation-cap',
    title: 'NUST Student Special Packages',
    description: 'Exclusive, budget-friendly beauty packages designed specifically for university students located on Main NUST Road.',
    tag: 'Best Value'
  }
]

// Current Day Highlights
const daysOfWeek = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
const currentDayName = ref('')

onMounted(() => {
  const now = new Date()
  currentDayName.value = daysOfWeek[now.getDay()]
})

// Calculate review percentages
const ratingDistribution = computed(() => {
  const total = businessData.review_count || 1
  const counts = businessData.reviews_per_rating
  return [
    { stars: 5, count: counts['5'], percent: Math.round((counts['5'] / total) * 100) },
    { stars: 4, count: counts['4'], percent: Math.round((counts['4'] / total) * 100) },
    { stars: 3, count: counts['3'], percent: Math.round((counts['3'] / total) * 100) },
    { stars: 2, count: counts['2'], percent: Math.round((counts['2'] / total) * 100) },
    { stars: 1, count: counts['1'], percent: Math.round((counts['1'] / total) * 100) }
  ]
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-rose-100 selection:text-rose-900">
    <!-- Top Announcement Bar -->
    <div class="bg-rose-900 text-rose-50 text-xs sm:text-sm py-2 px-4 text-center font-medium">
      <div class="max-w-7xl mx-auto flex items-center justify-between">
        <div class="hidden md:flex items-center space-x-4 text-rose-200">
          <span class="flex items-center gap-1">
            <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-rose-300" />
            H-13 Main NUST Road, Islamabad
          </span>
          <span>•</span>
          <span class="flex items-center gap-1">
            <UIcon name="i-lucide-clock" class="w-4 h-4 text-rose-300" />
            Open Daily: 11:00 AM – 9:00 PM
          </span>
        </div>
        <div class="mx-auto md:mx-0 flex items-center gap-3">
          <span class="bg-rose-800 text-rose-100 px-2 py-0.5 rounded text-xs font-semibold">★ {{ businessData.review_rating }} Rating</span>
          <span>Special Student Deals Available!</span>
          <a :href="phoneTelUrl" class="underline font-semibold hover:text-white transition-colors">Call Now</a>
        </div>
      </div>
    </div>

    <!-- Sticky Navigation Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b border-gray-100 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Brand -->
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-full bg-rose-600 text-white flex items-center justify-center font-serif text-xl font-bold shadow-sm group-hover:bg-rose-700 transition-colors">
            G
          </div>
          <div>
            <span class="block font-serif text-lg sm:text-xl font-bold tracking-tight text-gray-900 leading-tight">
              Glamouron
            </span>
            <span class="block text-xs font-medium text-rose-700 tracking-wider uppercase">
              Beauty Lounge By Yusra
            </span>
          </div>
        </a>

        <!-- Desktop Links -->
        <nav class="hidden md:flex items-center space-x-8 text-sm font-medium text-gray-700">
          <a href="#about" class="hover:text-rose-600 transition-colors">About</a>
          <a href="#services" class="hover:text-rose-600 transition-colors">Services</a>
          <a href="#gallery" class="hover:text-rose-600 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-rose-600 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-rose-600 transition-colors">Hours</a>
          <a href="#location" class="hover:text-rose-600 transition-colors">Location</a>
        </nav>

        <!-- CTA Buttons -->
        <div class="hidden sm:flex items-center gap-3">
          <a
            :href="phoneTelUrl"
            class="inline-flex items-center gap-2 bg-rose-600 hover:bg-rose-700 text-white text-sm font-semibold px-4 py-2.5 rounded-full shadow-sm hover:shadow transition-all"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>{{ formattedPhone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          @click="isMobileMenuOpen = !isMobileMenuOpen"
          type="button"
          class="md:hidden p-2 rounded-lg text-gray-600 hover:text-gray-900 hover:bg-gray-100 focus:outline-none"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div v-if="isMobileMenuOpen" class="md:hidden border-b border-gray-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a
          href="#about"
          @click="isMobileMenuOpen = false"
          class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-rose-600 hover:bg-rose-50"
        >
          About Salon
        </a>
        <a
          href="#services"
          @click="isMobileMenuOpen = false"
          class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-rose-600 hover:bg-rose-50"
        >
          Services & Packages
        </a>
        <a
          href="#gallery"
          @click="isMobileMenuOpen = false"
          class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-rose-600 hover:bg-rose-50"
        >
          Photo Gallery
        </a>
        <a
          href="#reviews"
          @click="isMobileMenuOpen = false"
          class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-rose-600 hover:bg-rose-50"
        >
          Client Reviews ({{ businessData.review_count }})
        </a>
        <a
          href="#hours"
          @click="isMobileMenuOpen = false"
          class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-rose-600 hover:bg-rose-50"
        >
          Opening Hours
        </a>
        <a
          href="#location"
          @click="isMobileMenuOpen = false"
          class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-rose-600 hover:bg-rose-50"
        >
          Find Us
        </a>
        <div class="pt-2">
          <a
            :href="phoneTelUrl"
            class="flex items-center justify-center gap-2 w-full bg-rose-600 text-white font-semibold py-3 rounded-xl shadow-xs"
          >
            <UIcon name="i-lucide-phone-call" class="w-5 h-5" />
            <span>Call {{ formattedPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Hero Section -->
    <section class="relative bg-gradient-to-b from-rose-50/60 via-white to-white py-12 sm:py-20 lg:py-24 overflow-hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
          
          <!-- Left Text Content -->
          <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
            <!-- Review Badge -->
            <div class="inline-flex items-center gap-2 bg-white border border-rose-200 shadow-xs px-3.5 py-1.5 rounded-full text-xs sm:text-sm font-medium text-gray-800">
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" />
                <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" />
                <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" />
                <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" />
                <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" />
              </div>
              <span class="font-bold text-gray-900">{{ businessData.review_rating }}</span>
              <span class="text-gray-500">({{ businessData.review_count }} Verified Google Reviews)</span>
            </div>

            <h1 class="font-serif text-3xl sm:text-5xl lg:text-6xl font-extrabold text-gray-900 tracking-tight leading-tight">
              Radiate Elegance &amp; Confidence at <span class="text-rose-700">Glamouron Lounge</span>
            </h1>

            <p class="text-base sm:text-lg text-gray-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed">
              Islamabad’s top-rated beauty lounge located conveniently on Main NUST Road, H-13. Specializing in expert hair styling, flawless makeup, essential manicures &amp; pedicures, and student deals in a warm, welcoming environment.
            </p>

            <!-- Highlights list -->
            <div class="grid grid-cols-2 sm:grid-cols-3 gap-3 pt-2 text-left text-xs sm:text-sm text-gray-700">
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-check-circle-2" class="w-4 h-4 text-rose-600 shrink-0" />
                <span>Expert Stylists</span>
              </div>
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-check-circle-2" class="w-4 h-4 text-rose-600 shrink-0" />
                <span>Student Deals</span>
              </div>
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-check-circle-2" class="w-4 h-4 text-rose-600 shrink-0" />
                <span>Top-Notch Hygiene</span>
              </div>
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-check-circle-2" class="w-4 h-4 text-rose-600 shrink-0" />
                <span>Personalized Care</span>
              </div>
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-check-circle-2" class="w-4 h-4 text-rose-600 shrink-0" />
                <span>Open 7 Days a Week</span>
              </div>
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-check-circle-2" class="w-4 h-4 text-rose-600 shrink-0" />
                <span>Friendly Staff</span>
              </div>
            </div>

            <!-- Action Buttons -->
            <div class="pt-4 flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
              <a
                :href="phoneTelUrl"
                class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 bg-rose-600 hover:bg-rose-700 text-white font-bold text-base px-7 py-3.5 rounded-full shadow-md hover:shadow-lg transition-all"
              >
                <UIcon name="i-lucide-calendar-check" class="w-5 h-5" />
                <span>Book Appointment</span>
              </a>
              <a
                :href="directionsUrl"
                target="_blank"
                rel="noopener"
                class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-white hover:bg-rose-50 text-gray-800 border border-gray-300 font-semibold text-base px-6 py-3.5 rounded-full transition-colors"
              >
                <UIcon name="i-lucide-navigation" class="w-5 h-5 text-rose-600" />
                <span>Get Directions</span>
              </a>
            </div>

            <p class="text-xs text-gray-500 pt-1">
              Ground Floor, Islamabad Comforts, Main NUST Road, H-13, Islamabad
            </p>
          </div>

          <!-- Right Showcase Image & Card -->
          <div class="lg:col-span-5 relative">
            <div class="relative mx-auto max-w-md lg:max-w-none">
              <!-- Decorative border backdrop -->
              <div class="absolute -inset-2 rounded-3xl bg-gradient-to-r from-rose-200 to-pink-100 transform rotate-1 blur-xs"></div>
              
              <div class="relative bg-white rounded-2xl overflow-hidden shadow-xl border border-rose-100">
                <img
                  :src="businessData.thumbnail"
                  alt="Glamouron Beauty Lounge Atmosphere"
                  class="w-full h-80 sm:h-96 object-cover object-center"
                />
                
                <div class="p-6 bg-white space-y-3">
                  <div class="flex items-center justify-between">
                    <span class="text-xs font-bold uppercase tracking-wider text-rose-700 bg-rose-50 px-2.5 py-1 rounded-md">
                      Featured Lounge
                    </span>
                    <span class="text-xs font-semibold text-gray-500">Islamabad, PK</span>
                  </div>
                  <h3 class="font-serif text-xl font-bold text-gray-900">
                    Glamouron Beauty Lounge
                  </h3>
                  <p class="text-sm text-gray-600 leading-snug">
                    Dedicated to providing an outstanding salon experience with friendly, polite staff and customized treatments.
                  </p>
                </div>
              </div>

              <!-- Floating Rating Card -->
              <div class="absolute -bottom-6 -left-4 sm:-left-6 bg-white p-4 rounded-xl shadow-lg border border-gray-100 flex items-center gap-3">
                <div class="w-12 h-12 rounded-full bg-rose-100 text-rose-700 flex items-center justify-center font-bold text-lg">
                  ★ 4.8
                </div>
                <div>
                  <p class="text-xs text-gray-500 font-medium">Customer Rating</p>
                  <p class="text-sm font-bold text-gray-900">318 5-Star Reviews</p>
                </div>
              </div>

            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- Trust Stats Bar -->
    <section class="border-y border-gray-100 bg-gray-50/70 py-8">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
          <div class="p-4 bg-white rounded-xl border border-gray-100 shadow-xs">
            <div class="text-2xl sm:text-3xl font-extrabold text-rose-600">4.8 / 5.0</div>
            <div class="text-xs sm:text-sm text-gray-600 font-medium mt-1">Average Review Score</div>
          </div>
          <div class="p-4 bg-white rounded-xl border border-gray-100 shadow-xs">
            <div class="text-2xl sm:text-3xl font-extrabold text-gray-900">346+</div>
            <div class="text-xs sm:text-sm text-gray-600 font-medium mt-1">Satisfied Clients</div>
          </div>
          <div class="p-4 bg-white rounded-xl border border-gray-100 shadow-xs">
            <div class="text-2xl sm:text-3xl font-extrabold text-gray-900">7 Days</div>
            <div class="text-xs sm:text-sm text-gray-600 font-medium mt-1">11:00 AM – 9:00 PM Daily</div>
          </div>
          <div class="p-4 bg-white rounded-xl border border-gray-100 shadow-xs">
            <div class="text-2xl sm:text-3xl font-extrabold text-rose-600">H-13</div>
            <div class="text-xs sm:text-sm text-gray-600 font-medium mt-1">Main NUST Road Location</div>
          </div>
        </div>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-16 sm:py-24 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          
          <div class="lg:col-span-6 space-y-6">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-widest text-rose-700 bg-rose-50 px-3 py-1 rounded-full">
              About Glamouron Beauty Lounge
            </div>

            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-gray-900 leading-tight">
              Personalized Beauty &amp; Professional Haircare Managed by Yusra
            </h2>

            <p class="text-gray-600 leading-relaxed text-base">
              Located on the ground floor of Islamabad Comforts on Main NUST Road (H-13), <strong>Glamouron Beauty Lounge By Yusra</strong> offers a modern sanctuary for women seeking high-quality, professional beauty services at moderate rates.
            </p>

            <p class="text-gray-600 leading-relaxed text-base">
              Under Yusra's cooperative and accommodating management, our dedicated team of professionals—including renowned hair specialists like Dawood, Faria, and Zubaida—ensures every client experiences top-notch cleanliness, genuine care, and stunning results.
            </p>

            <div class="space-y-4 pt-2">
              <div class="flex items-start gap-3">
                <div class="w-8 h-8 rounded-lg bg-rose-100 text-rose-700 flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-sparkles" class="w-5 h-5" />
                </div>
                <div>
                  <h4 class="font-bold text-gray-900 text-base">Uncompromised Cleanliness &amp; Quality</h4>
                  <p class="text-sm text-gray-600">We utilize premium products in a spotless, comfortable setting to deliver flawless, lasting outcomes.</p>
                </div>
              </div>

              <div class="flex items-start gap-3">
                <div class="w-8 h-8 rounded-lg bg-rose-100 text-rose-700 flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-users" class="w-5 h-5" />
                </div>
                <div>
                  <h4 class="font-bold text-gray-900 text-base">Welcoming &amp; Attentive Staff</h4>
                  <p class="text-sm text-gray-600">Our polite, skilled team takes time to understand exactly what you want and ensures your absolute satisfaction.</p>
                </div>
              </div>

              <div class="flex items-start gap-3">
                <div class="w-8 h-8 rounded-lg bg-rose-100 text-rose-700 flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-badge-percent" class="w-5 h-5" />
                </div>
                <div>
                  <h4 class="font-bold text-gray-900 text-base">Reasonable Rates &amp; Student Discounts</h4>
                  <p class="text-sm text-gray-600">Special deals designed for NUST students and residents without compromising on luxury service quality.</p>
                </div>
              </div>
            </div>
          </div>

          <!-- Visual Grid -->
          <div class="lg:col-span-6 grid grid-cols-2 gap-4">
            <div class="space-y-4">
              <div class="bg-rose-50 rounded-2xl p-6 border border-rose-100 space-y-2">
                <UIcon name="i-lucide-heart" class="w-8 h-8 text-rose-600" />
                <h4 class="font-bold text-gray-900 text-lg">318+ Five Star Reviews</h4>
                <p class="text-xs text-gray-600">Consistently praised by clients for exceptional hospitality and results.</p>
              </div>
              <img
                v-if="galleryImages[1]"
                :src="galleryImages[1].url"
                alt="Hair and Styling Result"
                class="w-full h-48 object-cover rounded-2xl shadow-sm border border-gray-200"
              />
            </div>
            <div class="space-y-4 pt-6">
              <img
                v-if="galleryImages[0]"
                :src="galleryImages[0].url"
                alt="Manicure Pedicure Showcase"
                class="w-full h-52 object-cover rounded-2xl shadow-sm border border-gray-200"
              />
              <div class="bg-gray-900 text-white rounded-2xl p-6 space-y-2 shadow-sm">
                <UIcon name="i-lucide-map-pin" class="w-7 h-7 text-rose-400" />
                <h4 class="font-bold text-white text-lg">H-13 Islamabad</h4>
                <p class="text-xs text-gray-300">Ground floor, Islamabad Comforts on Main NUST Road.</p>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- Services & Offerings -->
    <section id="services" class="py-16 sm:py-24 bg-gray-50/60 border-y border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
          <span class="text-xs font-bold uppercase tracking-widest text-rose-700 bg-rose-100 px-3 py-1 rounded-full">
            Our Services
          </span>
          <h2 class="font-serif text-3xl sm:text-4xl font-bold text-gray-900">
            Expert Beauty Treatments &amp; Salon Services
          </h2>
          <p class="text-gray-600 text-base">
            From precision haircuts to professional makeup and relaxing manicure-pedicures, explore our core offerings tailored for every occasion.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          <div
            v-for="service in services"
            :key="service.id"
            class="bg-white rounded-2xl p-6 border border-gray-200/80 shadow-xs hover:shadow-md transition-all flex flex-col justify-between group"
          >
            <div class="space-y-4">
              <div class="flex items-center justify-between">
                <div class="w-12 h-12 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center group-hover:bg-rose-600 group-hover:text-white transition-colors">
                  <UIcon :name="service.icon" class="w-6 h-6" />
                </div>
                <span class="text-xs font-semibold text-rose-700 bg-rose-50 px-2.5 py-1 rounded-full">
                  {{ service.tag }}
                </span>
              </div>

              <h3 class="font-bold text-xl text-gray-900 font-serif">
                {{ service.title }}
              </h3>

              <p class="text-sm text-gray-600 leading-relaxed">
                {{ service.description }}
              </p>
            </div>

            <div class="pt-6 mt-6 border-t border-gray-100">
              <a
                :href="phoneTelUrl"
                class="inline-flex items-center gap-1.5 text-sm font-semibold text-rose-700 hover:text-rose-800"
              >
                <span>Inquire &amp; Book</span>
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
              </a>
            </div>
          </div>
        </div>

        <!-- Student Special Banner -->
        <div class="mt-12 bg-gradient-to-r from-rose-900 to-rose-950 text-white rounded-3xl p-8 sm:p-10 shadow-lg flex flex-col md:flex-row items-center justify-between gap-6">
          <div class="space-y-2 text-center md:text-left">
            <span class="bg-rose-800 text-rose-200 text-xs font-bold uppercase px-3 py-1 rounded-full">
              University Student Perks
            </span>
            <h3 class="font-serif text-2xl sm:text-3xl font-bold">
              Special Deals for NUST &amp; Islamabad Students!
            </h3>
            <p class="text-rose-200 text-sm max-w-xl">
              Conveniently located right outside NUST gate in H-13. Visit us with your student ID for essential manicure, pedicure, and haircut discounts.
            </p>
          </div>
          <a
            :href="phoneTelUrl"
            class="shrink-0 bg-white text-rose-900 hover:bg-rose-50 font-bold px-6 py-3.5 rounded-full text-sm shadow-sm transition-colors"
          >
            Claim Student Deal
          </a>
        </div>

      </div>
    </section>

    <!-- Image Gallery -->
    <section id="gallery" class="py-16 sm:py-24 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-4">
          <div>
            <span class="text-xs font-bold uppercase tracking-widest text-rose-700 bg-rose-50 px-3 py-1 rounded-full">
              Real Client Showcase
            </span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-gray-900 mt-2">
              Our Recent Salon Transformations
            </h2>
          </div>
          <p class="text-gray-600 text-sm max-w-md">
            Browse real pictures shared by our satisfied customers highlighting our haircut, styling, makeup, and nail care results.
          </p>
        </div>

        <!-- Image Grid -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
          <div
            v-for="(img, idx) in galleryImages"
            :key="idx"
            @click="selectedGalleryImage = img.url"
            class="group relative h-64 sm:h-72 rounded-2xl overflow-hidden bg-gray-100 cursor-pointer border border-gray-200 shadow-xs hover:shadow-md transition-all"
          >
            <img
              :src="img.url"
              :alt="img.title"
              class="w-full h-full object-cover object-center group-hover:scale-105 transition-transform duration-300"
              loading="lazy"
            />
            <div class="absolute inset-0 bg-gradient-to-t from-black/70 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
              <div class="text-white text-sm font-medium flex items-center justify-between w-full">
                <span>{{ img.title }}</span>
                <UIcon name="i-lucide-maximize-2" class="w-5 h-5 text-rose-300" />
              </div>
            </div>
          </div>
        </div>

      </div>
    </section>

    <!-- Modal for Gallery Preview -->
    <div
      v-if="selectedGalleryImage"
      @click="selectedGalleryImage = null"
      class="fixed inset-0 z-50 bg-black/80 flex items-center justify-center p-4 backdrop-blur-xs"
    >
      <div class="relative max-w-3xl w-full bg-white rounded-2xl overflow-hidden p-2">
        <button
          @click="selectedGalleryImage = null"
          class="absolute top-4 right-4 bg-gray-900/80 text-white p-2 rounded-full hover:bg-black z-10"
          aria-label="Close modal"
        >
          <UIcon name="i-lucide-x" class="w-6 h-6" />
        </button>
        <img :src="selectedGalleryImage" alt="Enlarged view" class="w-full max-h-[80vh] object-contain rounded-xl" />
      </div>
    </div>

    <!-- Customer Reviews / Testimonials -->
    <section id="reviews" class="py-16 sm:py-24 bg-gray-50/70 border-t border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
          <span class="text-xs font-bold uppercase tracking-widest text-rose-700 bg-rose-100 px-3 py-1 rounded-full">
            Client Testimonials
          </span>
          <h2 class="font-serif text-3xl sm:text-4xl font-bold text-gray-900">
            Loved by 340+ Happy Customers
          </h2>
          <p class="text-gray-600 text-base">
            Read real feedback from verified Google reviews about our services, staff professionalism, and comfortable atmosphere.
          </p>
        </div>

        <!-- Rating Overview Grid -->
        <div class="bg-white rounded-3xl p-8 border border-gray-200/80 shadow-xs mb-12 grid grid-cols-1 md:grid-cols-12 gap-8 items-center">
          
          <div class="md:col-span-4 text-center md:border-r border-gray-100 md:pr-8">
            <div class="text-5xl font-extrabold text-gray-900 font-serif">4.8</div>
            <div class="flex justify-center text-amber-400 my-2">
              <UIcon name="i-lucide-star" class="w-6 h-6 fill-current" />
              <UIcon name="i-lucide-star" class="w-6 h-6 fill-current" />
              <UIcon name="i-lucide-star" class="w-6 h-6 fill-current" />
              <UIcon name="i-lucide-star" class="w-6 h-6 fill-current" />
              <UIcon name="i-lucide-star" class="w-6 h-6 fill-current" />
            </div>
            <p class="text-sm font-semibold text-gray-700">Overall Rating on Google</p>
            <p class="text-xs text-gray-500 mt-1">Based on 346 verified reviews</p>
          </div>

          <div class="md:col-span-8 space-y-2">
            <div v-for="item in ratingDistribution" :key="item.stars" class="flex items-center gap-3 text-xs sm:text-sm">
              <span class="w-12 font-semibold text-gray-700 text-right">{{ item.stars }} Stars</span>
              <div class="flex-1 bg-gray-100 rounded-full h-3 overflow-hidden">
                <div class="bg-amber-400 h-full rounded-full" :style="{ width: `${item.percent}%` }"></div>
              </div>
              <span class="w-12 text-gray-500 text-left font-mono">{{ item.count }}</span>
            </div>
          </div>

        </div>

        <!-- User Reviews Grid -->
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div
            v-for="(rev, idx) in businessData.user_reviews"
            :key="rev.review_id || idx"
            class="bg-white rounded-2xl p-6 border border-gray-200 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between"
          >
            <div class="space-y-4">
              <!-- Reviewer Header -->
              <div class="flex items-center gap-3">
                <img
                  :src="rev.ProfilePicture"
                  :alt="rev.Name"
                  class="w-12 h-12 rounded-full object-cover border border-rose-100"
                />
                <div>
                  <h4 class="font-bold text-gray-900 text-sm sm:text-base">{{ rev.Name }}</h4>
                  <span class="text-xs text-gray-500">{{ rev.When }} • via {{ rev.source }}</span>
                </div>
              </div>

              <!-- Rating Stars -->
              <div class="flex text-amber-400">
                <UIcon
                  v-for="star in rev.Rating"
                  :key="star"
                  name="i-lucide-star"
                  class="w-4 h-4 fill-current"
                />
              </div>

              <!-- Review Text -->
              <p class="text-gray-700 text-sm leading-relaxed italic">
                "{{ rev.text_original || rev.Description }}"
              </p>
            </div>

            <div class="pt-4 mt-4 border-t border-gray-100 flex items-center justify-between text-xs text-gray-500">
              <span class="flex items-center gap-1 text-rose-700 font-medium">
                <UIcon name="i-lucide-check-circle" class="w-3.5 h-3.5" /> Verified Customer
              </span>
            </div>
          </div>
        </div>

      </div>
    </section>

    <!-- Opening Hours Section -->
    <section id="hours" class="py-16 sm:py-24 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          
          <div class="lg:col-span-5 space-y-6">
            <span class="text-xs font-bold uppercase tracking-widest text-rose-700 bg-rose-50 px-3 py-1 rounded-full">
              Hours of Operation
            </span>

            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-gray-900">
              We are Open Every Day of the Week
            </h2>

            <p class="text-gray-600 text-base leading-relaxed">
              We operate standard daily salon hours to accommodate your busy schedule. Walk-ins and advance appointments are warmly welcomed!
            </p>

            <div class="p-6 bg-rose-50 rounded-2xl border border-rose-100 space-y-3">
              <div class="flex items-center gap-3 text-rose-900 font-bold">
                <UIcon name="i-lucide-clock" class="w-6 h-6 text-rose-600" />
                <span>Daily Schedule: 11:00 AM – 9:00 PM</span>
              </div>
              <p class="text-xs text-gray-600">
                Timezone: {{ businessData.timezone }} (Asia/Karachi).
              </p>
            </div>
          </div>

          <div class="lg:col-span-7">
            <div class="bg-gray-50 rounded-3xl p-6 sm:p-8 border border-gray-200 shadow-xs space-y-3">
              <h3 class="font-serif font-bold text-xl text-gray-900 mb-4 pb-2 border-b border-gray-200 flex items-center justify-between">
                <span>Weekly Schedule</span>
                <span class="text-xs font-normal text-rose-700 bg-rose-100 px-3 py-1 rounded-full">Open Daily</span>
              </h3>

              <div
                v-for="(time, day) in businessData.open_hours"
                :key="day"
                class="flex items-center justify-between py-2.5 px-4 rounded-xl transition-colors"
                :class="currentDayName === day ? 'bg-rose-600 text-white font-bold shadow-xs' : 'bg-white text-gray-700 hover:bg-gray-100'"
              >
                <div class="flex items-center gap-2">
                  <span>{{ day }}</span>
                  <span v-if="currentDayName === day" class="text-xs bg-white/20 text-white px-2 py-0.5 rounded-md font-semibold">Today</span>
                </div>
                <span class="font-mono text-sm">{{ time[0] }}</span>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- Location & Directions -->
    <section id="location" class="py-16 sm:py-24 bg-gray-50/60 border-t border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
          <span class="text-xs font-bold uppercase tracking-widest text-rose-700 bg-rose-100 px-3 py-1 rounded-full">
            Find Our Lounge
          </span>
          <h2 class="font-serif text-3xl sm:text-4xl font-bold text-gray-900">
            Convenient Location in H-13, Islamabad
          </h2>
          <p class="text-gray-600 text-base">
            Easily accessible on Main NUST Road right on the ground floor of Islamabad Comforts building.
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
          
          <!-- Address & Info Card -->
          <div class="lg:col-span-5 bg-white rounded-3xl p-8 border border-gray-200 shadow-xs flex flex-col justify-between space-y-6">
            
            <div class="space-y-6">
              <div class="flex items-start gap-4">
                <div class="w-12 h-12 rounded-2xl bg-rose-50 text-rose-600 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                </div>
                <div>
                  <h4 class="font-bold text-gray-900 text-base">Salon Address</h4>
                  <p class="text-sm text-gray-600 leading-relaxed mt-1">
                    {{ businessData.address }}
                  </p>
                  <p class="text-xs text-rose-700 font-semibold mt-1">Plus Code: {{ businessData.plus_code }}</p>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="w-12 h-12 rounded-2xl bg-rose-50 text-rose-600 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-phone" class="w-6 h-6" />
                </div>
                <div>
                  <h4 class="font-bold text-gray-900 text-base">Call &amp; WhatsApp</h4>
                  <a :href="phoneTelUrl" class="text-sm font-semibold text-rose-700 hover:underline block mt-1">
                    {{ formattedPhone }}
                  </a>
                  <p class="text-xs text-gray-500">Call for bookings &amp; inquiries</p>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="w-12 h-12 rounded-2xl bg-rose-50 text-rose-600 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-user" class="w-6 h-6" />
                </div>
                <div>
                  <h4 class="font-bold text-gray-900 text-base">Management</h4>
                  <p class="text-sm text-gray-600 mt-1">Yusra (Owner)</p>
                  <a :href="businessData.owner.link" target="_blank" rel="noopener" class="text-xs text-rose-700 hover:underline">
                    View Google Profile
                  </a>
                </div>
              </div>
            </div>

            <div class="pt-6 border-t border-gray-100">
              <a
                :href="directionsUrl"
                target="_blank"
                rel="noopener"
                class="flex items-center justify-center gap-2 w-full bg-rose-600 hover:bg-rose-700 text-white font-bold py-3.5 rounded-2xl shadow-sm transition-colors"
              >
                <UIcon name="i-lucide-navigation" class="w-5 h-5" />
                <span>Open Google Maps Directions</span>
              </a>
            </div>

          </div>

          <!-- Map Preview Container -->
          <div class="lg:col-span-7 bg-white rounded-3xl overflow-hidden border border-gray-200 shadow-xs min-h-[350px] relative">
            <iframe
              title="Glamouron Beauty Lounge Location Map"
              width="100%"
              height="100%"
              style="border:0; min-height: 380px;"
              loading="lazy"
              allowfullscreen
              referrerpolicy="no-referrer-when-downgrade"
              :src="`https://maps.google.com/maps?q=${businessData.latitude},${businessData.longitude}&hl=en&z=16&output=embed`"
            ></iframe>
          </div>

        </div>

      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-300 pt-16 pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="grid grid-cols-1 md:grid-cols-12 gap-10 pb-12 border-b border-gray-800">
          
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-full bg-rose-600 text-white flex items-center justify-center font-serif text-xl font-bold">
                G
              </div>
              <span class="font-serif text-xl font-bold text-white tracking-tight">
                Glamouron Beauty Lounge
              </span>
            </div>
            <p class="text-gray-400 text-sm leading-relaxed max-w-md">
              Islamabad’s preferred salon for professional hair styling, makeup, manicures, pedicures, and student beauty packages in H-13.
            </p>
            <div class="flex items-center gap-2 text-xs text-amber-400">
              <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" />
              <span class="font-bold text-white">4.8 Rating</span>
              <span class="text-gray-400">({{ businessData.review_count }} Reviews)</span>
            </div>
          </div>

          <div class="md:col-span-3 space-y-3">
            <h4 class="font-bold text-white text-sm tracking-wider uppercase">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-rose-400 transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-rose-400 transition-colors">Salon Services</a></li>
              <li><a href="#gallery" class="hover:text-rose-400 transition-colors">Client Gallery</a></li>
              <li><a href="#reviews" class="hover:text-rose-400 transition-colors">Google Reviews</a></li>
              <li><a href="#hours" class="hover:text-rose-400 transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-rose-400 transition-colors">Map &amp; Location</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-3">
            <h4 class="font-bold text-white text-sm tracking-wider uppercase">Contact Salon</h4>
            <p class="text-sm text-gray-400">
              Ground Floor, Islamabad Comforts, Main NUST Road, H-13 Islamabad, Pakistan
            </p>
            <div class="pt-2">
              <a :href="phoneTelUrl" class="inline-flex items-center gap-2 text-rose-400 font-bold hover:underline">
                <UIcon name="i-lucide-phone" class="w-4 h-4" />
                <span>{{ formattedPhone }}</span>
              </a>
            </div>
            <p class="text-xs text-gray-500">Hours: 11:00 AM – 9:00 PM Daily</p>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
          <p>© {{ new Date().getFullYear() }} Glamouron Beauty Lounge By Yusra. All Rights Reserved.</p>
          <p>Designed for Excellence in Islamabad, Pakistan</p>
        </div>

      </div>
    </footer>
  </div>
</template>
