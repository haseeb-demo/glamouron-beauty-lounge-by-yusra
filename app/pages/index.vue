<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const business = {
  title: "Glamouron Beauty Lounge By Yusra",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "ground floor, Glamouron Beauty Lounge By Yusra, Islamabad comforts, main nust road, H-13 Islamabad, 44000, Pakistan",
  complete_address: {
    borough: "H-13",
    street: "ground floor, Islamabad comforts, main nust road",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  latitude: 33.6432693,
  longtitude: 72.98088589999999,
  place_id: "ChIJB5yEkEyV3zgRw4DbFgkmSE8",
  link: "https://www.google.com/maps/place/Glamouron+Beauty+Lounge+By+Yusra/data=!4m7!3m6!1s0x38df954c90849c07:0x4f48260916db80c3!8m2!3d33.6432693!4d72.9808859!16s%2Fg%2F11fvnhkvdl!19sChIJB5yEkEyV3zgRw4DbFgkmSE8?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  phone: "+92 332 5333328",
  review_count: 346,
  review_rating: 4.8,
  reviews_per_rating: {
    "1": 11,
    "2": 1,
    "3": 4,
    "4": 12,
    "5": 318
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLewJRev9i15SNDMTaAC1sbk60b1mgqRHEtcSld2SOTSVd66VpY1rEdij7UXiRaZzfvtmTI145LQk8B9UzR5xIVnzWZx7Y81jvnX-oX7WAT0Zwc8kgYcug2j6CANNEgu0AV1UCCsA9DCjXEl=w408-h725-k-no",
  timezone: "Asia/Karachi",
  open_hours: {
    "Monday": ["11 AM–9 PM"],
    "Tuesday": ["11 AM–9 PM"],
    "Wednesday": ["11 AM–9 PM"],
    "Thursday": ["11 AM–9 PM"],
    "Friday": ["11 AM–9 PM"],
    "Saturday": ["11 AM–9 PM"],
    "Sunday": ["11 AM–9 PM"]
  },
  user_reviews: [
    {
      Name: "Arbaz Iqra",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIwn6NWTE2vfE6nxdqd1BVYfjDLAHfAMLP1OrlqJLEV_XJTig=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a wonderful experience at this parlour the services were excellent, and the staff was very professional, polite, and welcoming A special thanks to the owner who was extremely cooperative, kind, and accommodating throughout the process she made sure everything was comfortable and well-managed i truly appreciate her professionalism and friendly attitude. Highly satisfied with the overall experience.. Highly recommended ❤️",
      Images: null,
      When: "a week ago",
      text_original: "I had a wonderful experience at this parlour the services were excellent, and the staff was very professional, polite, and welcoming A special thanks to the owner who was extremely cooperative, kind, and accommodating throughout the process she made sure everything was comfortable and well-managed i truly appreciate her professionalism and friendly attitude. Highly satisfied with the overall experience.. Highly recommended ❤️",
      text_translated: "",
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
      text_original: "Today my wife visited there for hairs services results are outstanding as we expected so professional rates was reasonable and moderate and staff specially faria and zubaida was awesome iA permanent to you",
      text_translated: "",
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
      text_original: "I have done makeup and hair stylings from here staff was super professional actually care about you salon was clean products was top notch and results was fabulous 💯 recommend",
      text_translated: "",
      published_at: "2026-09-20T14:52:36.667727Z"
    }
  ]
}

const brandStyle = {
  '--brand': '#be185d',
  '--brand-dark': '#9d174d',
  '--brand-soft': '#fdf2f8',
  '--brand-ink': '#831843'
}

const pageLocation = computed(() => {
  const parts = []
  if (business.complete_address.borough) parts.push(business.complete_address.borough)
  if (business.complete_address.city) parts.push(business.complete_address.city)
  return parts.join(', ') || 'Islamabad'
})

const fullAddressCleaned = computed(() => {
  if (business.complete_address.street || business.complete_address.city) {
    const parts = [
      business.complete_address.street,
      business.complete_address.borough,
      business.complete_address.city,
      business.complete_address.postal_code,
      business.complete_address.country === 'PK' ? 'Pakistan' : business.complete_address.country
    ].filter(Boolean)
    return parts.join(', ')
  }
  return business.address.replace(/\|/g, '').replace(/\s+/g, ' ').trim()
})

const phoneTelLink = computed(() => {
  if (!business.phone) return ''
  const digits = business.phone.replace(/[^\d+]/g, '')
  return `tel:${digits}`
})

const directionsUrl = computed(() => {
  const lat = business.latitude
  const lng = business.longtitude
  if (lat && lng) {
    let url = `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
    if (business.place_id) {
      url += `&destination_place_id=${business.place_id}`
    }
    return url
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddressCleaned.value)}`
})

const mapEmbedUrl = computed(() => {
  const lat = business.latitude
  const lng = business.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps?q=${lat},${lng}&output=embed`
  }
  return ''
})

const todayName = ref<string | null>(null)

onMounted(() => {
  try {
    const day = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone || 'Asia/Karachi'
    }).format(new Date())
    todayName.value = day
  } catch {
    todayName.value = null
  }
})

const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const hoursList = computed(() => {
  return daysOrder.map(day => {
    const hoursArr = business.open_hours[day as keyof typeof business.open_hours] || ['Closed']
    return {
      day,
      hours: hoursArr.join(', '),
      isToday: todayName.value === day
    }
  })
})

const todayHoursText = computed(() => {
  if (!todayName.value) return null
  const found = hoursList.value.find(h => h.day === todayName.value)
  return found ? found.hours : null
})

const ratingsCounts = computed(() => {
  const total = business.review_count || 1
  return [5, 4, 3, 2, 1].map(stars => {
    const count = business.reviews_per_rating[stars.toString() as keyof typeof business.reviews_per_rating] || 0
    const pct = Math.round((count / total) * 100)
    return { stars, count, pct }
  })
})

const expandedReviews = ref<Record<number, boolean>>({})

function toggleReviewExpand(index: number) {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

function formatDate(isoStr: string) {
  if (!isoStr) return ''
  try {
    const date = new Date(isoStr)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(date)
  } catch {
    return ''
  }
}

const customerPhotos = computed(() => {
  const photos: Array<{ url: string; author: string }> = []
  business.user_reviews.forEach(rev => {
    if (rev.Images && rev.Images.length > 0) {
      rev.Images.forEach(imgUrl => {
        if (imgUrl && !photos.some(p => p.url === imgUrl)) {
          photos.push({ url: imgUrl, author: rev.Name })
        }
      })
    }
  })
  if (business.thumbnail && !photos.some(p => p.url === business.thumbnail)) {
    photos.unshift({ url: business.thumbnail, author: business.title })
  }
  return photos
})

const isMobileMenuOpen = ref(false)

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

const failedImages = ref<Record<string, boolean>>({})

function handleImageError(key: string) {
  failedImages.value[key] = true
}

const offeringsList = [
  {
    title: 'Haircare & Hair Styling',
    description: 'Professional haircuts, specialized hair treatments, styling, and coloring customized for every hair type.',
    tag: 'Popular'
  },
  {
    title: 'Makeup & Event Styling',
    description: 'Flawless makeup application and creative hair styling tailored for special events, parties, and occasions.',
    tag: 'Attributed'
  },
  {
    title: 'Essential Manicure & Pedicure',
    description: 'Relaxing nail care, essential manicures, and pedicures with specialized deals for students.',
    tag: 'Student Deals'
  }
]

const whyUsPoints = [
  {
    title: 'Professional & Welcoming Staff',
    detail: 'Clients highlight our polite, cooperative, and highly attentive team members who ensure every visit is comfortable and well-managed.',
    quote: 'The staff was very professional, polite, and welcoming.',
    author: 'Arbaz Iqra'
  },
  {
    title: 'Outstanding Hair & Beauty Results',
    detail: 'From precise haircuts to hair services and party makeup, guests report results that consistently match high expectations.',
    quote: 'Results are outstanding as we expected so professional...',
    author: 'Daud Khokhar'
  },
  {
    title: 'Student-Friendly Special Deals',
    detail: 'We offer accessible mani-pedi packages and essential grooming services with moderate, transparent pricing.',
    quote: 'Highly recommend to students they have special deals!',
    author: 'Mishal Javied'
  },
  {
    title: 'Clean Environment & Quality Products',
    detail: 'Our lounge maintains strict cleanliness standards and uses top-notch beauty products for all treatments.',
    quote: 'Salon was clean products was top notch and results was fabulous.',
    author: 'Shalughori Shalu'
  }
]

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${business.title} | ${business.category} in ${pageLocation.value}`,
  description: `${business.title} is a top-rated ${business.category.toLowerCase()} located at ${pageLocation.value}. Rated 4.8 stars by 346 clients for haircuts, makeup, and mani-pedi services.`,
  ogTitle: `${business.title} | ${business.category} in ${pageLocation.value}`,
  ogDescription: `Visit ${business.title} on Main NUST Road, H-13 Islamabad. Rated 4.8 stars based on 346 Google reviews. Call for bookings and student deals.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | ${business.category} in ${pageLocation.value}`,
  twitterDescription: `Top-rated beauty salon in H-13 Islamabad offering haircuts, makeup styling, manicures, and pedicures.`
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

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    category: business.category,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longtitude
    },
    telephone: business.phone,
    url: business.link,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])
</script>

<template>
  <div :style="brandStyle" class="min-h-dvh bg-stone-50 text-stone-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:font-medium focus:shadow-md focus:rounded-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
    >
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#hero" class="text-lg sm:text-xl font-serif font-bold text-stone-900 tracking-tight hover:text-(--brand-ink) transition-colors">
          {{ business.title }}
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#gallery" class="hover:text-(--brand-ink) transition-colors">Gallery</a>
          <a href="#why-us" class="hover:text-(--brand-ink) transition-colors">Why Choose Us</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors">Hours</a>
          <a href="#visit" class="hover:text-(--brand-ink) transition-colors">Location</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a
            :href="phoneTelLink"
            class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-xs transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
          >
            <UIcon name="i-lucide-phone" class="size-4 mr-2" aria-hidden="true" />
            Call Lounge
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center p-2 rounded-sm text-stone-700 hover:text-stone-900 hover:bg-stone-100 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="isMobileMenuOpen = !isMobileMenuOpen"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          About
        </a>
        <a
          href="#services"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Services
        </a>
        <a
          href="#gallery"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Gallery
        </a>
        <a
          href="#why-us"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Why Choose Us
        </a>
        <a
          href="#reviews"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Reviews
        </a>
        <a
          href="#hours"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Hours
        </a>
        <a
          href="#visit"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Location
        </a>
        <div class="pt-2">
          <a
            :href="phoneTelLink"
            class="w-full inline-flex items-center justify-center px-4 py-2.5 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-xs transition-colors"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-4 mr-2" aria-hidden="true" />
            Call {{ business.phone }}
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="hero" class="relative bg-white pt-12 pb-16 lg:pt-20 lg:pb-24 border-b border-stone-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs sm:text-sm font-semibold tracking-wide">
                <UIcon name="i-lucide-sparkles" class="size-4" aria-hidden="true" />
                <span>{{ business.category }} · {{ pageLocation }}</span>
              </div>

              <h1 class="text-3xl sm:text-4xl lg:text-5xl font-serif font-bold text-stone-900 tracking-tight leading-tight text-balance">
                {{ business.title }}
              </h1>

              <p class="text-base sm:text-lg text-stone-600 leading-relaxed max-w-2xl text-pretty">
                Dedicated beauty lounge in H-13 Islamabad providing professional haircuts, event makeup, essential manicure-pedicure packages, and personalized client care.
              </p>

              <!-- Rating Badge -->
              <div class="flex flex-wrap items-center gap-4 pt-1">
                <div class="inline-flex items-center gap-1.5 px-3 py-1.5 bg-amber-50 border border-amber-200/80 rounded-sm">
                  <div class="flex text-amber-500" aria-label="Rating: 4.8 out of 5 stars">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" aria-hidden="true" />
                  </div>
                  <span class="text-sm font-bold text-stone-900">{{ business.review_rating }}</span>
                </div>
                <a href="#reviews" class="text-sm font-medium text-stone-600 underline hover:text-(--brand-ink) transition-colors">
                  Based on {{ business.review_count }} verified Google reviews
                </a>
              </div>

              <!-- Action Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <a
                  :href="phoneTelLink"
                  class="inline-flex items-center justify-center px-6 py-3.5 text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-xs transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
                >
                  <UIcon name="i-lucide-phone" class="size-5 mr-2" aria-hidden="true" />
                  Call for Appointment
                </a>
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3.5 text-base font-medium text-stone-700 bg-stone-100 hover:bg-stone-200 rounded-sm transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-stone-400"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 mr-2 text-stone-500" aria-hidden="true" />
                  Get Directions
                </a>
              </div>

              <!-- Address Quick Line -->
              <div class="pt-2 text-xs sm:text-sm text-stone-500 flex items-start gap-2">
                <UIcon name="i-lucide-building" class="size-4 shrink-0 mt-0.5 text-stone-400" aria-hidden="true" />
                <span>{{ fullAddressCleaned }}</span>
              </div>
            </div>

            <!-- Hero Image Frame -->
            <div class="lg:col-span-5 flex justify-center lg:justify-end">
              <div class="relative w-full max-w-md bg-stone-100 rounded-lg p-2 border border-stone-200 shadow-sm">
                <div class="aspect-4/5 w-full overflow-hidden rounded-md relative bg-stone-200">
                  <img
                    v-if="!failedImages['hero-thumb']"
                    :src="business.thumbnail"
                    :alt="`${business.title} – ${business.category}`"
                    width="408"
                    height="510"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    class="w-full h-full object-cover"
                    @error="handleImageError('hero-thumb')"
                  />
                  <div v-else class="w-full h-full flex items-center justify-center bg-stone-200 text-stone-500">
                    <UIcon name="i-lucide-sparkles" class="size-12 text-stone-400" aria-hidden="true" />
                  </div>
                </div>
                <div class="mt-3 px-2 pb-1 text-center">
                  <span class="text-xs font-serif font-medium text-stone-600 block">Glamouron Beauty Lounge</span>
                  <span class="text-xs text-stone-400">Main NUST Road, H-13 Islamabad</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-stone-100 py-6 border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-4 sm:gap-6 text-center">
            <div class="p-3 bg-white rounded-sm border border-stone-200 shadow-2xs">
              <span class="block text-xs uppercase tracking-wider text-stone-500 font-semibold">Rating</span>
              <span class="text-lg sm:text-xl font-bold text-stone-900 mt-0.5 block">4.8 / 5.0</span>
              <span class="text-xs text-stone-500">346 Google Reviews</span>
            </div>
            <div class="p-3 bg-white rounded-sm border border-stone-200 shadow-2xs">
              <span class="block text-xs uppercase tracking-wider text-stone-500 font-semibold">Location</span>
              <span class="text-lg sm:text-xl font-bold text-stone-900 mt-0.5 block">H-13 Sector</span>
              <span class="text-xs text-stone-500">Main NUST Road, Islamabad</span>
            </div>
            <div class="p-3 bg-white rounded-sm border border-stone-200 shadow-2xs">
              <span class="block text-xs uppercase tracking-wider text-stone-500 font-semibold">Specialty</span>
              <span class="text-lg sm:text-xl font-bold text-stone-900 mt-0.5 block">Hair & Beauty</span>
              <span class="text-xs text-stone-500">Styling, Makeup & Mani-Pedi</span>
            </div>
            <div class="p-3 bg-white rounded-sm border border-stone-200 shadow-2xs">
              <span class="block text-xs uppercase tracking-wider text-stone-500 font-semibold">Today's Hours</span>
              <span class="text-lg sm:text-xl font-bold text-stone-900 mt-0.5 block">
                {{ todayHoursText || '11 AM–9 PM' }}
              </span>
              <span class="text-xs text-stone-500">Open 7 Days a Week</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-16 sm:py-24 bg-white border-b border-stone-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <h2 class="text-xs uppercase tracking-widest font-semibold text-(--brand-ink)">About Our Lounge</h2>
            <p class="text-2xl sm:text-3xl font-serif font-bold text-stone-900 mt-2 tracking-tight">
              A welcoming sanctuary for personal care, hair services, and makeup in Islamabad.
            </p>
          </div>

          <div class="mt-8 grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
            <div class="lg:col-span-7 space-y-4 text-stone-600 leading-relaxed text-base sm:text-lg">
              <p>
                Glamouron Beauty Lounge By Yusra is located on the ground floor of Islamabad Comforts on Main NUST Road, H-13. We provide a clean, peaceful, and professional atmosphere where clients receive tailored beauty treatments designed to accentuate their personal style.
              </p>
              <p>
                Our services include expert haircutting, custom hair styling, event makeup, and essential manicure-pedicure packages. Clients frequently emphasize our friendly staff, accommodating service management, and moderate rates suited for university students and local residents alike.
              </p>

              <div class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="p-4 rounded-sm bg-stone-50 border border-stone-200">
                  <h3 class="text-sm font-bold text-stone-900 flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand-ink)" aria-hidden="true" />
                    Dedicated Staff & Hygiene
                  </h3>
                  <p class="text-xs text-stone-500 mt-1">Clean, sanitized lounge environment using high-quality products for hair and skin care.</p>
                </div>
                <div class="p-4 rounded-sm bg-stone-50 border border-stone-200">
                  <h3 class="text-sm font-bold text-stone-900 flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand-ink)" aria-hidden="true" />
                    Special Student Offers
                  </h3>
                  <p class="text-xs text-stone-500 mt-1">Conveniently located near NUST campus with special deals on manicures and pedicures.</p>
                </div>
              </div>
            </div>

            <!-- Additional Detail Box -->
            <div class="lg:col-span-5 bg-stone-50 p-6 sm:p-8 rounded-md border border-stone-200 space-y-6">
              <h3 class="text-lg font-serif font-bold text-stone-900">At a Glance</h3>
              <dl class="space-y-4 text-sm divide-y divide-stone-200">
                <div class="pt-3 flex justify-between">
                  <dt class="text-stone-500">Business Category</dt>
                  <dd class="font-medium text-stone-900">Beauty salon</dd>
                </div>
                <div class="pt-3 flex justify-between">
                  <dt class="text-stone-500">Overall Rating</dt>
                  <dd class="font-medium text-stone-900">4.8 / 5.0 (346 Reviews)</dd>
                </div>
                <div class="pt-3 flex justify-between">
                  <dt class="text-stone-500">Primary Location</dt>
                  <dd class="font-medium text-stone-900">Main NUST Road, H-13</dd>
                </div>
                <div class="pt-3 flex justify-between">
                  <dt class="text-stone-500">Weekly Hours</dt>
                  <dd class="font-medium text-stone-900">Mon–Sun: 11:00 AM – 9:00 PM</dd>
                </div>
                <div class="pt-3 flex justify-between">
                  <dt class="text-stone-500">Phone Contact</dt>
                  <dd class="font-medium text-(--brand-ink)">{{ business.phone }}</dd>
                </div>
              </dl>
              <a
                :href="phoneTelLink"
                class="w-full inline-flex items-center justify-center px-4 py-3 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-xs transition-colors"
              >
                <UIcon name="i-lucide-phone" class="size-4 mr-2" aria-hidden="true" />
                Contact for Inquiries
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-16 sm:py-24 bg-stone-50 border-b border-stone-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto">
            <h2 class="text-xs uppercase tracking-widest font-semibold text-(--brand-ink)">Lounge Offerings</h2>
            <p class="text-2xl sm:text-3xl font-serif font-bold text-stone-900 mt-2">
              Featured Beauty & Grooming Services
            </p>
            <p class="text-sm text-stone-600 mt-2">
              Attributed from client reviews and client requests at Glamouron Beauty Lounge.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 md:grid-cols-3 gap-8">
            <div
              v-for="(service, idx) in offeringsList"
              :key="idx"
              class="bg-white p-6 rounded-md border border-stone-200 shadow-xs flex flex-col justify-between hover:border-stone-300 transition-colors"
            >
              <div>
                <div class="flex items-center justify-between">
                  <span class="inline-block p-2 rounded-sm bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-scissors" class="size-5" aria-hidden="true" />
                  </span>
                  <span class="text-xs font-semibold px-2.5 py-0.5 rounded-full bg-stone-100 text-stone-600 border border-stone-200">
                    {{ service.tag }}
                  </span>
                </div>
                <h3 class="text-lg font-serif font-bold text-stone-900 mt-4">
                  {{ service.title }}
                </h3>
                <p class="text-sm text-stone-600 mt-2 leading-relaxed">
                  {{ service.description }}
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-stone-100">
                <a
                  :href="phoneTelLink"
                  class="text-xs font-bold text-(--brand-ink) hover:underline inline-flex items-center gap-1"
                >
                  <span>Inquire for current deals</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3" aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section (if customer photos exist) -->
      <section v-if="customerPhotos.length > 0" id="gallery" class="py-16 sm:py-24 bg-white border-b border-stone-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto">
            <h2 class="text-xs uppercase tracking-widest font-semibold text-(--brand-ink)">Visual Gallery</h2>
            <p class="text-2xl sm:text-3xl font-serif font-bold text-stone-900 mt-2">
              Photos Shared by Guests on Google
            </p>
            <p class="text-sm text-stone-500 mt-2">
              Real imagery shared by clients after visiting Glamouron Beauty Lounge.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <template v-for="(img, idx) in customerPhotos" :key="idx">
              <div
                v-if="!failedImages[`gallery-${idx}`]"
                class="group relative aspect-4/3 overflow-hidden rounded-md bg-stone-100 border border-stone-200 shadow-2xs"
              >
                <img
                  :src="img.url"
                  :alt="`Photo shared by ${img.author} in a Google review`"
                  width="400"
                  height="300"
                  loading="lazy"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105"
                  @error="handleImageError(`gallery-${idx}`)"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                  <span class="text-xs text-white font-medium">Shared by {{ img.author }}</span>
                </div>
              </div>
            </template>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section id="why-us" class="py-16 sm:py-24 bg-stone-50 border-b border-stone-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl">
            <h2 class="text-xs uppercase tracking-widest font-semibold text-(--brand-ink)">Client Feedback Highlights</h2>
            <p class="text-2xl sm:text-3xl font-serif font-bold text-stone-900 mt-2">
              Why Guests Recommend Our Lounge
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 sm:grid-cols-2 gap-8">
            <div
              v-for="(point, idx) in whyUsPoints"
              :key="idx"
              class="bg-white p-6 rounded-md border border-stone-200 shadow-2xs space-y-4"
            >
              <div class="flex items-center gap-3">
                <span class="size-8 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-sm shrink-0">
                  {{ idx + 1 }}
                </span>
                <h3 class="text-base font-bold text-stone-900">{{ point.title }}</h3>
              </div>
              <p class="text-sm text-stone-600 leading-relaxed">
                {{ point.detail }}
              </p>
              <blockquote class="p-3 bg-stone-50 rounded-xs border-l-2 border-(--brand) text-xs italic text-stone-600">
                "{{ point.quote }}"
                <cite class="block not-italic text-stone-400 font-medium mt-1">— {{ point.author }} (Google Review)</cite>
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-16 sm:py-24 bg-white border-b border-stone-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Review Stats Summary -->
            <div class="lg:col-span-4 space-y-6">
              <div>
                <h2 class="text-xs uppercase tracking-widest font-semibold text-(--brand-ink)">Selected Customer Reviews</h2>
                <p class="text-2xl font-serif font-bold text-stone-900 mt-1">Verified Ratings</p>
              </div>

              <div class="p-6 bg-stone-50 rounded-md border border-stone-200 text-center sm:text-left">
                <div class="flex flex-col sm:flex-row items-center gap-4">
                  <div class="text-5xl font-extrabold text-stone-900 font-serif">{{ business.review_rating }}</div>
                  <div>
                    <div class="flex text-amber-400" aria-label="4.8 out of 5 stars">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                    </div>
                    <p class="text-xs text-stone-500 mt-1">Based on {{ business.review_count }} Google reviews</p>
                  </div>
                </div>

                <!-- Star breakdown -->
                <div class="mt-6 space-y-2">
                  <div v-for="item in ratingsCounts" :key="item.stars" class="flex items-center text-xs gap-2">
                    <span class="w-12 text-stone-600 font-medium shrink-0">{{ item.stars }} stars</span>
                    <div class="grow h-2 bg-stone-200 rounded-full overflow-hidden">
                      <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${item.pct}%` }"></div>
                    </div>
                    <span class="w-8 text-right text-stone-400 shrink-0">{{ item.count }}</span>
                  </div>
                </div>
              </div>

              <div class="text-xs text-stone-500 space-y-2">
                <p>Showing original reviews left by clients on Google Maps.</p>
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center text-xs font-semibold text-(--brand-ink) hover:underline gap-1"
                >
                  <span>Read all reviews on Google Maps</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3" aria-hidden="true" />
                </a>
              </div>
            </div>

            <!-- Review Cards List -->
            <div class="lg:col-span-8 space-y-6">
              <div
                v-for="(rev, idx) in business.user_reviews"
                :key="idx"
                class="p-6 rounded-md bg-white border border-stone-200 shadow-2xs space-y-4"
              >
                <div class="flex items-start justify-between gap-4">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="rev.ProfilePicture && !failedImages[`avatar-${idx}`]"
                      :src="rev.ProfilePicture"
                      :alt="`${rev.Name}'s profile photo`"
                      width="40"
                      height="40"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      class="size-10 rounded-full object-cover bg-stone-100"
                      @error="handleImageError(`avatar-${idx}`)"
                    />
                    <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-sm">
                      {{ rev.Name.charAt(0) }}
                    </div>
                    <div>
                      <h3 class="text-sm font-bold text-stone-900">{{ rev.Name }}</h3>
                      <p class="text-xs text-stone-400">{{ formatDate(rev.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-400" :aria-label="`Rating: ${rev.Rating} out of 5`">
                    <UIcon v-for="s in rev.Rating" :key="s" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                  </div>
                </div>

                <p
                  class="text-sm text-stone-700 leading-relaxed whitespace-pre-line"
                  :class="{ 'line-clamp-3': !expandedReviews[idx] }"
                >
                  {{ rev.text_original || rev.Description }}
                </p>

                <button
                  v-if="(rev.text_original || rev.Description).length > 180"
                  type="button"
                  class="text-xs font-semibold text-(--brand-ink) hover:underline focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
                  @click="toggleReviewExpand(idx)"
                >
                  {{ expandedReviews[idx] ? 'Show less' : 'Read full review' }}
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-16 sm:py-24 bg-stone-50 border-b border-stone-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-xl mx-auto">
            <h2 class="text-xs uppercase tracking-widest font-semibold text-(--brand-ink)">Operating Schedule</h2>
            <p class="text-2xl sm:text-3xl font-serif font-bold text-stone-900 mt-2">Opening Hours</p>
            <p class="text-sm text-stone-600 mt-1">Open 7 days a week for client convenience</p>
          </div>

          <div class="mt-10 bg-white rounded-md border border-stone-200 shadow-xs overflow-hidden">
            <ul class="divide-y divide-stone-100">
              <li
                v-for="item in hoursList"
                :key="item.day"
                class="px-6 py-4 flex items-center justify-between text-sm transition-colors"
                :class="item.isToday ? 'bg-(--brand-soft) font-medium text-(--brand-ink)' : 'text-stone-700'"
              >
                <div class="flex items-center gap-2">
                  <span class="w-24 font-semibold">{{ item.day }}</span>
                  <span
                    v-if="item.isToday"
                    class="px-2 py-0.5 text-xs rounded-full bg-(--brand) text-white font-normal"
                  >
                    Today
                  </span>
                </div>
                <span class="font-mono text-xs sm:text-sm">{{ item.hours }}</span>
              </li>
            </ul>
          </div>
        </div>
      </section>

      <!-- Visit Us / Location Section -->
      <section id="visit" class="py-16 sm:py-24 bg-white border-b border-stone-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <div class="lg:col-span-5 space-y-6">
              <div>
                <h2 class="text-xs uppercase tracking-widest font-semibold text-(--brand-ink)">Location & Directions</h2>
                <p class="text-2xl font-serif font-bold text-stone-900 mt-1">Visit Glamouron Beauty Lounge</p>
              </div>

              <div class="space-y-4 text-sm text-stone-600">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <strong class="block text-stone-900">Address</strong>
                    <p class="mt-0.5 leading-relaxed">{{ fullAddressCleaned }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <strong class="block text-stone-900">Phone</strong>
                    <a :href="phoneTelLink" class="text-(--brand-ink) hover:underline">{{ business.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <strong class="block text-stone-900">Hours</strong>
                    <p>Monday – Sunday: 11:00 AM – 9:00 PM</p>
                  </div>
                </div>
              </div>

              <div class="pt-2 flex flex-col sm:flex-row gap-3">
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-5 py-3 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4 mr-2" aria-hidden="true" />
                  Get Google Maps Directions
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7 bg-stone-100 rounded-md border border-stone-200 overflow-hidden aspect-16/10 sm:aspect-16/9 relative">
              <iframe
                v-if="mapEmbedUrl"
                :src="mapEmbedUrl"
                width="100%"
                height="100%"
                style="border:0;"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :title="`Map showing ${business.title}`"
                class="w-full h-full"
              ></iframe>
              <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-center text-stone-500">
                <UIcon name="i-lucide-map-pin" class="size-8 text-stone-400 mb-2" aria-hidden="true" />
                <p class="text-sm font-medium">{{ fullAddressCleaned }}</p>
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="mt-3 text-xs text-(--brand-ink) underline font-semibold"
                >
                  View on Google Maps
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Banner -->
      <section id="contact" class="py-16 sm:py-20 bg-(--brand-soft) border-b border-stone-200 scroll-mt-24">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-3xl font-serif font-bold text-stone-900">
            Ready to Visit {{ business.title }}?
          </h2>
          <p class="text-base text-stone-600 max-w-xl mx-auto">
            Call us directly for appointments, special student deals, and haircut or makeup inquiries.
          </p>

          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a
              :href="phoneTelLink"
              class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-3.5 text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-xs transition-colors"
            >
              <UIcon name="i-lucide-phone" class="size-5 mr-2" aria-hidden="true" />
              Call {{ business.phone }}
            </a>
            <a
              :href="directionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-3.5 text-base font-medium text-stone-800 bg-white hover:bg-stone-50 border border-stone-200 rounded-sm shadow-2xs transition-colors"
            >
              <UIcon name="i-lucide-map-pin" class="size-5 mr-2 text-stone-500" aria-hidden="true" />
              Directions to Lounge
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-300 py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 pb-10 border-b border-stone-800">
          <div class="space-y-3">
            <span class="text-lg font-serif font-bold text-white block">{{ business.title }}</span>
            <p class="text-xs text-stone-400 leading-relaxed">
              Beauty salon located in Islamabad Comforts, Main NUST Road, H-13 Islamabad. Rated 4.8 stars on Google.
            </p>
          </div>

          <div>
            <span class="text-xs font-semibold uppercase tracking-wider text-stone-400 block mb-3">Navigation</span>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#why-us" class="hover:text-white transition-colors">Why Choose Us</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#visit" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div>
            <span class="text-xs font-semibold uppercase tracking-wider text-stone-400 block mb-3">Operating Hours</span>
            <p class="text-xs text-stone-400 leading-relaxed">
              Monday – Sunday<br />
              11:00 AM – 9:00 PM
            </p>
          </div>

          <div>
            <span class="text-xs font-semibold uppercase tracking-wider text-stone-400 block mb-3">Contact & Location</span>
            <p class="text-xs text-stone-400 leading-relaxed">
              {{ fullAddressCleaned }}
            </p>
            <p class="text-xs text-stone-300 mt-2 font-medium">
              Phone: <a :href="phoneTelLink" class="hover:underline">{{ business.phone }}</a>
            </p>
          </div>
        </div>

        <div class="pt-6 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <a
            :href="business.link"
            target="_blank"
            rel="noopener noreferrer"
            class="hover:text-stone-400 transition-colors"
          >
            View Google Maps Listing
          </a>
        </div>
      </div>
    </footer>
  </div>
</template>
