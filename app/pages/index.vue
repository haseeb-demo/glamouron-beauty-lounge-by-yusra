<script setup lang="ts">
const business = {
  title: "Glamouron Beauty Lounge By Yusra",
  category: "Beauty salon",
  description: "A premier beauty lounge located on Main NUST Road, H-13 Islamabad, offering professional hair styling, makeup, manicures, pedicures, and top-tier personal care services in a welcoming, comfortable environment.",
  address: "ground floor, Islamabad comforts, main nust road, H-13 Islamabad, 44000, Pakistan",
  phone: "+92 332 5333328",
  review_count: 346,
  review_rating: 4.8,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLewJRev9i15SNDMTaAC1sbk60b1mgqRHEtcSld2SOTSVd66VpY1rEdij7UXiRaZzfvtmTI145LQk8B9UzR5xIVnzWZx7Y81jvnX-oX7WAT0Zwc8kgYcug2j6CANNEgu0AV1UCCsA9DCjXEl=w408-h725-k-no",
  open_hours: {
    Monday: "11 AM–9 PM",
    Tuesday: "11 AM–9 PM",
    Wednesday: "11 AM–9 PM",
    Thursday: "11 AM–9 PM",
    Friday: "11 AM–9 PM",
    Saturday: "11 AM–9 PM",
    Sunday: "11 AM–9 PM",
  },
  map_link: "https://www.google.com/maps/place/Glamouron+Beauty+Lounge+By+Yusra/data=!4m7!3m6!1s0x38df954c90849c07:0x4f48260916db80c3!8m2!3d33.6432693!4d72.9808859!16s%2Fg%2F11fvnhkvdl!19sChIJB5yEkEyV3zgRw4DbFgkmSE8?authuser=0&hl=en",
  user_reviews: [
    {
      Name: "Arbaz Iqra",
      Rating: 5,
      Description: "I had a wonderful experience at this parlour the services were excellent, and the staff was very professional, polite, and welcoming. A special thanks to the owner who was extremely cooperative, kind, and accommodating.",
      When: "a week ago"
    },
    {
      Name: "Daud Khokhar",
      Rating: 5,
      Description: "Today my wife visited there for hair services results are outstanding as we expected so professional rates was reasonable and moderate and staff specially faria and zubaida was awesome.",
      When: "2 months ago"
    },
    {
      Name: "Mishal Javied",
      Rating: 5,
      Description: "I recently took my essential manicure pedicure results was awesome highly recommend to students they have special deals place was awesome staff was so prof.",
      When: "2 months ago"
    },
    {
      Name: "Mehveena Islam",
      Rating: 5,
      Description: "I got my haircut from Dawood, and he did an amazing job. He was highly skilled, attentive, and really understood what I was looking for. Highly recommend their services.",
      When: "2 months ago"
    },
    {
      Name: "Shalughori Shalu",
      Rating: 5,
      Description: "I have done makeup and hair stylings from here staff was super professional actually care about you salon was clean products was top notch and results was fabulous 💯 recommend",
      When: "2 months ago"
    }
  ],
  services: [
    {
      title: "Hair Styling & Treatments",
      description: "Professional cuts, styling, blowouts, and specialized hair treatments tailored to your look by expert stylists.",
      icon: "i-lucide-scissors"
    },
    {
      title: "Luxury Manicure & Pedicure",
      description: "Essential and deluxe hand and foot care to keep your nails healthy, polished, and beautifully maintained.",
      icon: "i-lucide-sparkles"
    },
    {
      title: "Bridal & Party Makeup",
      description: "Exquisite makeup artistry for weddings, parties, and special occasions by certified professionals using top-notch products.",
      icon: "i-lucide-palette"
    },
    {
      title: "Facials & Skin Care",
      description: "Rejuvenating facials and skincare regimens designed to nourish your skin and give you a radiant glow.",
      icon: "i-lucide-heart"
    }
  ],
  gallery: [
    "https://lh3.googleusercontent.com/grass-cs/AABkmLcmj97VbQUuMzUAL50iz77e2PzDjdZPjhGec09kPZCloviTr5FsJuPzIhGVOTr57QxyKi-V2GVEPkMHAaGwMutPhCZj77plpGtpFWWnDy1KEhy1aonGKpvYCwO25Fug1HDq-b6NY7Wv8kwa=k-no",
    "https://lh3.googleusercontent.com/grass-cs/AABkmLcLNdJcylIAX_KNHE1x9rxjJr4GjDSAwHWSG2_AdUNKPjS2D372R3T4ZTel_JijBpK3oF3AaqirjljM2lcbqDGIwRIA-sHHXikoxtIWEpiQc5GJkkkftjpQq0WxQNKqTeiM7YMCLDGH-0c=k-no",
    "https://lh3.googleusercontent.com/grass-cs/AABkmLfx1ADcD4DWqLQ0epAuapE5Obc8bQJs1wtca-gifRaacKWJz1WT7T8u8EcN6Fd2Ovl-1fqYCI76rfO9KByPxp7VHlk0_vmEOTWcvd2ROkiJCD85oLVUas1PxyQBZuivMqF3uVWd7WMWbiKP=k-no",
    "https://lh3.googleusercontent.com/grass-cs/AABkmLc-7kcljKjCaN-64qA5BGIXCRpcJsUZSENRmpz5LuFEEcqCmlAZnK0qDnxlXC65UTj1qUOy9uKeJmsfANwDW4jQNPr8oA1JcOM51JholBPZ6lKdVKaDhg1RF2-7mu6AIzRcd9GiLKd3G4yp=k-no"
  ]
}

const mobileMenuOpen = ref(false)

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: business.description,
  ogTitle: business.title,
  ogDescription: business.description,
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-white text-gray-900 selection:bg-rose-100 selection:text-rose-900 font-sans">
      
      <!-- Top Bar / Navigation -->
      <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          
          <!-- Logo & Brand -->
          <a href="#" class="flex items-center gap-3 group">
            <div class="w-10 h-10 rounded-full bg-rose-50 flex items-center justify-center text-rose-600 font-bold border border-rose-100 shadow-sm group-hover:bg-rose-100 transition">
              G
            </div>
            <div>
              <span class="block font-semibold text-gray-900 text-base sm:text-lg leading-tight tracking-tight">
                Glamouron Beauty Lounge
              </span>
              <span class="block text-xs text-rose-600 font-medium tracking-wider uppercase">
                By Yusra • Islamabad
              </span>
            </div>
          </a>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
            <a href="#about" class="hover:text-rose-600 transition">About</a>
            <a href="#services" class="hover:text-rose-600 transition">Services</a>
            <a href="#gallery" class="hover:text-rose-600 transition">Gallery</a>
            <a href="#reviews" class="hover:text-rose-600 transition">Reviews</a>
            <a href="#hours" class="hover:text-rose-600 transition">Hours & Location</a>
          </nav>

          <!-- Header CTA -->
          <div class="hidden sm:flex items-center gap-3">
            <a 
              :href="`tel:${business.phone}`"
              class="inline-flex items-center gap-2 px-4 py-2.5 rounded-full bg-rose-600 hover:bg-rose-700 text-white font-medium text-sm shadow-sm hover:shadow transition"
            >
              <UIcon name="i-lucide-phone" class="w-4 h-4" />
              <span>Book Appointment</span>
            </a>
          </div>

          <!-- Mobile Menu Toggle -->
          <button 
            @click="mobileMenuOpen = !mobileMenuOpen"
            class="md:hidden p-2 rounded-lg text-gray-600 hover:bg-gray-100 focus:outline-none"
            aria-label="Toggle menu"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
          </button>
        </div>

        <!-- Mobile Menu Dropdown -->
        <div v-if="mobileMenuOpen" class="md:hidden bg-white border-b border-gray-100 px-4 pt-2 pb-6 space-y-3">
          <a 
            href="#about" 
            @click="mobileMenuOpen = false" 
            class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-rose-50 hover:text-rose-600"
          >
            About
          </a>
          <a 
            href="#services" 
            @click="mobileMenuOpen = false" 
            class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-rose-50 hover:text-rose-600"
          >
            Services
          </a>
          <a 
            href="#gallery" 
            @click="mobileMenuOpen = false" 
            class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-rose-50 hover:text-rose-600"
          >
            Gallery
          </a>
          <a 
            href="#reviews" 
            @click="mobileMenuOpen = false" 
            class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-rose-50 hover:text-rose-600"
          >
            Reviews
          </a>
          <a 
            href="#hours" 
            @click="mobileMenuOpen = false" 
            class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-rose-50 hover:text-rose-600"
          >
            Hours & Location
          </a>
          <div class="pt-2">
            <a 
              :href="`tel:${business.phone}`"
              class="w-full inline-flex justify-center items-center gap-2 px-4 py-3 rounded-xl bg-rose-600 text-white font-medium text-sm shadow"
            >
              <UIcon name="i-lucide-phone" class="w-4 h-4" />
              <span>Call Now: {{ business.phone }}</span>
            </a>
          </div>
        </div>
      </header>

      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-rose-50/50 via-white to-white py-16 lg:py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Hero Content -->
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-100/80 text-rose-800 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="w-3.5 h-3.5" />
                <span>Premier {{ business.category }} in H-13, Islamabad</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-gray-900 leading-[1.15]">
                Elevate Your Look at <span class="text-rose-600">Glamouron Beauty Lounge</span>
              </h1>
              
              <p class="text-lg text-gray-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed">
                {{ business.description }} Experience professional styling, premium products, and a warm, welcoming ambiance dedicated entirely to your personal care.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <a 
                  :href="`tel:${business.phone}`"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-full bg-rose-600 hover:bg-rose-700 text-white font-medium text-base shadow-lg shadow-rose-600/20 hover:shadow-rose-600/30 transition transform hover:-translate-y-0.5"
                >
                  <UIcon name="i-lucide-phone-call" class="w-5 h-5" />
                  <span>Call to Book Now</span>
                </a>
                <a 
                  :href="business.map_link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-full bg-white hover:bg-gray-50 text-gray-800 font-medium text-base border border-gray-200 shadow-sm transition"
                >
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-rose-600" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Rating Badge Snippet -->
              <div class="pt-4 flex items-center justify-center lg:justify-start gap-4 border-t border-gray-100 max-w-md mx-auto lg:mx-0">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-amber-400 text-amber-400" />
                </div>
                <div>
                  <div class="text-sm font-bold text-gray-900">
                    {{ business.review_rating }} / 5.0 Rating
                  </div>
                  <div class="text-xs text-gray-500">
                    Based on {{ business.review_count }}+ glowing Google reviews
                  </div>
                </div>
              </div>

            </div>

            <!-- Hero Image Frame -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <!-- Decorative background glow -->
                <div class="absolute -inset-4 bg-gradient-to-tr from-rose-200/50 to-pink-100/50 rounded-3xl blur-2xl -z-10"></div>
                
                <div class="rounded-2xl overflow-hidden shadow-2xl border border-gray-100 bg-white aspect-[4/5]">
                  <img 
                    :src="business.thumbnail" 
                    :alt="business.title"
                    class="w-full h-full object-cover transform hover:scale-105 transition duration-700"
                  />
                </div>

                <!-- Floating Badge -->
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-xl border border-gray-100 hidden sm:flex items-center gap-3">
                  <div class="w-12 h-12 rounded-xl bg-rose-50 flex items-center justify-center text-rose-600">
                    <UIcon name="i-lucide-shield-check" class="w-6 h-6" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-gray-900">Expert Staff</div>
                    <div class="text-xs text-gray-500">Professional & Polite Service</div>
                  </div>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights / Trust Bar -->
      <section class="bg-gray-50 border-y border-gray-100 py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 bg-white rounded-xl shadow-xs border border-gray-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-rose-600 mb-1">4.8★</div>
              <div class="text-sm font-medium text-gray-700">Google Rating</div>
              <div class="text-xs text-gray-500 mt-0.5">Top-rated in Islamabad</div>
            </div>

            <div class="p-4 bg-white rounded-xl shadow-xs border border-gray-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-rose-600 mb-1">346+</div>
              <div class="text-sm font-medium text-gray-700">Satisfied Clients</div>
              <div class="text-xs text-gray-500 mt-0.5">Verified experiences</div>
            </div>

            <div class="p-4 bg-white rounded-xl shadow-xs border border-gray-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-rose-600 mb-1">7 Days</div>
              <div class="text-sm font-medium text-gray-700">Open Weekly</div>
              <div class="text-xs text-gray-500 mt-0.5">11 AM – 9 PM daily</div>
            </div>

            <div class="p-4 bg-white rounded-xl shadow-xs border border-gray-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-rose-600 mb-1">H-13</div>
              <div class="text-sm font-medium text-gray-700">Prime Location</div>
              <div class="text-xs text-gray-500 mt-0.5">Main NUST Road</div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            
            <div class="lg:col-span-6 relative">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="rounded-2xl overflow-hidden shadow-md aspect-[3/4] bg-gray-100">
                    <img :src="business.thumbnail" alt="Salon interior" class="w-full h-full object-cover" />
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="rounded-2xl overflow-hidden shadow-md aspect-[3/4] bg-gray-100" v-if="business.gallery[0]">
                    <img :src="business.gallery[0]" alt="Salon services" class="w-full h-full object-cover" />
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-50 text-rose-700 text-xs font-semibold tracking-wide uppercase">
                <span>About Our Lounge</span>
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
                Dedicated to Your Beauty, Comfort & Elegance
              </h2>
              
              <p class="text-gray-600 leading-relaxed">
                Located conveniently on the ground floor of Islamabad Comforts, Main NUST Road, H-13 Islamabad, Glamouron Beauty Lounge By Yusra is your ultimate destination for personal pampering and rejuvenation.
              </p>

              <p class="text-gray-600 leading-relaxed">
                Our professional and welcoming staff ensures that every visit leaves you feeling confident and refreshed. Whether you are looking for a complete hair makeover, essential manicure and pedicure sessions, or flawless event makeup, we use top-tier products and tailored techniques to exceed your expectations.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3">
                  <div class="w-8 h-8 rounded-full bg-rose-50 text-rose-600 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-sm">Professional Stylists</h3>
                    <p class="text-xs text-gray-500">Skilled experts dedicated to your unique style.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="w-8 h-8 rounded-full bg-rose-50 text-rose-600 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-sm">Top-Notch Products</h3>
                    <p class="text-xs text-gray-500">Premium brands ensuring safe and stunning results.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="w-8 h-8 rounded-full bg-rose-50 text-rose-600 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-sm">Clean & Relaxing</h3>
                    <p class="text-xs text-gray-500">Immaculate hygiene and comfortable ambiance.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="w-8 h-8 rounded-full bg-rose-50 text-rose-600 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-sm">Special Student Deals</h3>
                    <p class="text-xs text-gray-500">Affordable packages tailored for everyone.</p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="`tel:${business.phone}`"
                  class="inline-flex items-center gap-2 text-rose-600 font-semibold hover:text-rose-700 transition"
                >
                  <span>Book your consultation today</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-gray-50 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-50 text-rose-700 text-xs font-semibold tracking-wide uppercase">
              <span>Our Offerings</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Services Tailored For Your Glamour
            </h2>
            <p class="text-gray-600 text-base">
              Explore our range of professional beauty and salon services designed to bring out your best look.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div 
              v-for="(service, idx) in business.services" 
              :key="idx"
              class="bg-white p-8 rounded-2xl shadow-xs border border-gray-100 hover:shadow-xl hover:border-rose-100 transition duration-300 flex flex-col justify-between group"
            >
              <div>
                <div class="w-12 h-12 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center mb-6 group-hover:bg-rose-600 group-hover:text-white transition duration-300">
                  <UIcon :name="service.icon" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-gray-900 mb-3">{{ service.title }}</h3>
                <p class="text-gray-600 text-sm leading-relaxed">{{ service.description }}</p>
              </div>
              <div class="pt-6 mt-6 border-t border-gray-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-rose-600 uppercase tracking-wider">Professional Care</span>
                <a :href="`tel:${business.phone}`" class="text-xs font-medium text-gray-900 hover:text-rose-600 flex items-center gap-1">
                  Book <UIcon name="i-lucide-chevron-right" class="w-3.5 h-3.5" />
                </a>
              </div>
            </div>
          </div>

          <!-- Banner CTA inside services -->
          <div class="mt-16 bg-rose-900 rounded-3xl p-8 sm:p-12 text-white relative overflow-hidden shadow-xl">
            <div class="absolute -right-16 -bottom-16 w-64 h-64 bg-rose-800 rounded-full blur-3xl opacity-50"></div>
            <div class="relative z-10 max-w-2xl space-y-4">
              <span class="px-3 py-1 rounded-full bg-rose-800 text-rose-200 text-xs font-medium">Special Packages</span>
              <h3 class="text-2xl sm:text-3xl font-bold">Looking for student discounts or special occasion bundles?</h3>
              <p class="text-rose-100 text-sm sm:text-base">
                We offer custom packages for students and events. Give us a call or visit our lounge in H-13 Islamabad to find out more.
              </p>
              <div class="pt-2 flex items-center gap-4">
                <a 
                  :href="`tel:${business.phone}`"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-full bg-white text-rose-900 font-semibold text-sm hover:bg-rose-50 transition shadow"
                >
                  <UIcon name="i-lucide-phone" class="w-4 h-4" />
                  <span>Call {{ business.phone }}</span>
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Gallery Section -->
      <section id="gallery" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-50 text-rose-700 text-xs font-semibold tracking-wide uppercase">
              <span>Photo Gallery</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              A Glimpse Inside Our Lounge
            </h2>
            <p class="text-gray-600 text-base">
              Explore moments, makeovers, and our immaculate salon setup.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div 
              v-for="(img, idx) in business.gallery" 
              :key="idx"
              class="rounded-2xl overflow-hidden shadow-md aspect-square bg-gray-100 group relative"
            >
              <img 
                :src="img" 
                :alt="`Glamouron Beauty Lounge work ${idx + 1}`"
                class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-black/50 via-transparent opacity-0 group-hover:opacity-100 transition duration-300 flex items-end p-6">
                <span class="text-white text-sm font-medium">Glamouron Beauty Lounge</span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Customer Reviews / Testimonials -->
      <section id="reviews" class="py-20 lg:py-28 bg-gray-50 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-50 text-rose-700 text-xs font-semibold tracking-wide uppercase">
                <span>Testimonials</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
                Loved By Our Clients
              </h2>
              <p class="text-gray-600 text-base">
                Read what our valued customers have to say about their experience at Glamouron Beauty Lounge.
              </p>
            </div>
            <div class="flex items-center gap-4 bg-white p-4 rounded-2xl shadow-xs border border-gray-100">
              <div class="text-3xl font-extrabold text-gray-900">4.8</div>
              <div>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                </div>
                <div class="text-xs text-gray-500 mt-0.5">Based on 346+ Google Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(review, idx) in business.user_reviews" 
              :key="idx"
              class="bg-white p-8 rounded-2xl shadow-xs border border-gray-100 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                  </div>
                  <span class="text-xs text-gray-400">{{ review.When }}</span>
                </div>
                <p class="text-gray-700 text-sm leading-relaxed italic">
                  "{{ review.Description }}"
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-gray-100 flex items-center justify-between">
                <div class="font-semibold text-gray-900 text-sm">{{ review.Name }}</div>
                <span class="text-xs px-2.5 py-1 rounded-full bg-rose-50 text-rose-700 font-medium">Google Review</span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Opening Hours & Location Section -->
      <section id="hours" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Opening Hours Card -->
            <div class="lg:col-span-6 bg-gray-50 p-8 sm:p-12 rounded-3xl border border-gray-100 flex flex-col justify-between">
              <div>
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-50 text-rose-700 text-xs font-semibold tracking-wide uppercase mb-4">
                  <span>Schedule</span>
                </div>
                <h2 class="text-2xl sm:text-3xl font-bold text-gray-900 mb-6">Opening Hours</h2>
                
                <div class="space-y-3">
                  <div 
                    v-for="(hours, day) in business.open_hours" 
                    :key="day"
                    class="flex items-center justify-between py-3 border-b border-gray-200/60 text-sm"
                  >
                    <span class="font-semibold text-gray-900">{{ day }}</span>
                    <span class="text-rose-600 font-medium">{{ hours }}</span>
                  </div>
                </div>
              </div>

              <div class="mt-8 pt-6 border-t border-gray-200 flex items-center gap-3 text-xs text-gray-500">
                <UIcon name="i-lucide-clock" class="w-4 h-4 text-rose-600" />
                <span>Open 7 days a week for your convenience. Walk-ins & appointments welcome.</span>
              </div>
            </div>

            <!-- Location & Contact Info -->
            <div class="lg:col-span-6 bg-gray-50 p-8 sm:p-12 rounded-3xl border border-gray-100 flex flex-col justify-between">
              <div>
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-50 text-rose-700 text-xs font-semibold tracking-wide uppercase mb-4">
                  <span>Visit Us</span>
                </div>
                <h2 class="text-2xl sm:text-3xl font-bold text-gray-900 mb-6">Our Location</h2>
                
                <div class="space-y-6">
                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center shrink-0 mt-1">
                      <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                    </div>
                    <div>
                      <h3 class="font-semibold text-gray-900 text-base">Address</h3>
                      <p class="text-gray-600 text-sm mt-1 leading-relaxed">{{ business.address }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center shrink-0 mt-1">
                      <UIcon name="i-lucide-phone" class="w-5 h-5" />
                    </div>
                    <div>
                      <h3 class="font-semibold text-gray-900 text-base">Phone Number</h3>
                      <p class="text-gray-600 text-sm mt-1">
                        <a :href="`tel:${business.phone}`" class="hover:text-rose-600 font-medium">{{ business.phone }}</a>
                      </p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center shrink-0 mt-1">
                      <UIcon name="i-lucide-navigation" class="w-5 h-5" />
                    </div>
                    <div>
                      <h3 class="font-semibold text-gray-900 text-base">Plus Code</h3>
                      <p class="text-gray-600 text-sm mt-1">JXVJ+89 Islamabad, Pakistan</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="mt-8 pt-6">
                <a 
                  :href="business.map_link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-medium text-sm shadow transition"
                >
                  <UIcon name="i-lucide-map" class="w-4 h-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- Footer -->
      <footer class="bg-gray-900 text-white pt-16 pb-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 pb-12 border-b border-gray-800">
            
            <div class="space-y-4">
              <div class="flex items-center gap-3">
                <div class="w-8 h-8 rounded-full bg-rose-600 flex items-center justify-center text-white font-bold text-sm">
                  G
                </div>
                <span class="font-bold text-lg text-white">Glamouron Beauty Lounge</span>
              </div>
              <p class="text-gray-400 text-sm leading-relaxed">
                Your premier destination for professional hair styling, skincare, makeup, and personal care in Islamabad.
              </p>
            </div>

            <div>
              <h3 class="font-semibold text-white text-sm uppercase tracking-wider mb-4">Quick Links</h3>
              <ul class="space-y-2 text-sm text-gray-400">
                <li><a href="#about" class="hover:text-white transition">About Us</a></li>
                <li><a href="#services" class="hover:text-white transition">Services & Offerings</a></li>
                <li><a href="#gallery" class="hover:text-white transition">Gallery</a></li>
                <li><a href="#reviews" class="hover:text-white transition">Customer Reviews</a></li>
                <li><a href="#hours" class="hover:text-white transition">Hours & Location</a></li>
              </ul>
            </div>

            <div>
              <h3 class="font-semibold text-white text-sm uppercase tracking-wider mb-4">Contact Info</h3>
              <ul class="space-y-3 text-sm text-gray-400">
                <li class="flex items-start gap-2">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-rose-500 shrink-0 mt-1" />
                  <span>Ground Floor, Islamabad Comforts, Main NUST Road, H-13 Islamabad</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="w-4 h-4 text-rose-500 shrink-0" />
                  <a :href="`tel:${business.phone}`" class="hover:text-white">{{ business.phone }}</a>
                </li>
              </ul>
            </div>

            <div>
              <h3 class="font-semibold text-white text-sm uppercase tracking-wider mb-4">Book Your Visit</h3>
              <p class="text-gray-400 text-sm mb-4">Experience top-tier beauty care today. Call us to reserve your appointment.</p>
              <a 
                :href="`tel:${business.phone}`"
                class="inline-flex items-center justify-center gap-2 px-5 py-2.5 rounded-full bg-rose-600 hover:bg-rose-700 text-white font-medium text-sm transition shadow"
              >
                <UIcon name="i-lucide-phone-call" class="w-4 h-4" />
                <span>Call Now</span>
              </a>
            </div>

          </div>

          <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
            <p>&copy; {{ new Date().getFullYear() }} Glamouron Beauty Lounge By Yusra. All rights reserved.</p>
            <p>Designed for excellence in Islamabad, Pakistan.</p>
          </div>

        </div>
      </footer>

    </div>
  </UApp>
</template>
