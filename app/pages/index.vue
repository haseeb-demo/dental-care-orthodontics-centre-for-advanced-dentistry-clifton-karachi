<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  longitude: 67.0331877,
  input_id: '8656dd96-a306-404d-8d8d-890c8711178d',
  link: 'https://www.google.com/maps/place/Dental+Care+Orthodontics,+Centre+for+Advanced+Dentistry,+Clifton,+Karachi./data=!4m7!3m6!1s0x3eb33d0835ef0b85:0xb9822aaf64e20401!8m2!3d24.8057873!4d67.0331877!16s%2Fg%2F11c3sw5sx9!19sChIJhQvvNQg9sz4RAQTiZK8qgrk?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1',
  cid: '13367293576789230593',
  title: 'Dental Care Orthodontics, Centre for Advanced Dentistry, Clifton, Karachi.',
  categories: ['Dental clinic'],
  category: 'Dental clinic',
  address: 'D-138, Block 4 Clifton, Karachi, Pakistan',
  open_hours: {
    Friday: ['10 AM–6 PM'],
    Monday: ['10 AM–6 PM'],
    Saturday: ['10 AM–6 PM'],
    Sunday: ['Closed'],
    Thursday: ['10 AM–6 PM'],
    Tuesday: ['10 AM–6 PM'],
    Wednesday: ['10 AM–6 PM']
  },
  popular_times: {},
  web_site: '',
  phone: '+92 21 35373569',
  plus_code: 'R24M+87 Clifton, Karachi, Pakistan',
  review_count: 11,
  review_rating: 4.4,
  reviews_per_rating: { '1': 1, '2': 1, '3': 0, '4': 0, '5': 9 },
  latitude: 24.8057873,
  longtitude: 67.0331877,
  status: '',
  description: '',
  reviews_link: '',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLcQEkcuzP2eZJ5YCIzbr2PfXcTAjrsszsFFin2g51ZvFNIPZPG394yTBZ8tSi30aeEtcajUpUOIRsqfqaZ8TlgTGDNViXTVW5bLNnV8Qv85ldwIiUbr1u-CYmXtjfsjahbYYPAo=w533-h240-k-no',
  timezone: 'Asia/Karachi',
  price_range: '',
  data_id: '0x3eb33d0835ef0b85:0xb9822aaf64e20401',
  street_view_url: '',
  place_id: 'ChIJhQvvNQg9sz4RAQTiZK8qgrk',
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: '', source: '' },
  owner: { id: '', name: '', link: '' },
  complete_address: { borough: 'Block 4 Clifton', street: 'D-138', city: 'Karachi', postal_code: '', state: '', country: 'PK' },
  credit_cards_accepted: null,
  about: [
    {
      id: 'accessibility',
      name: 'Accessibility',
      options: [
        { name: 'Wheelchair accessible entrance', enabled: true },
        { name: 'Wheelchair accessible restroom', enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: 'Raheel Iqbal',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjU5en_7B_BbbUxGcJ8-TMrv7TZYZlP-jI03QwXClNC9NFlQXiA=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I have no word to say but I will say she is angel sent by Allah Almighty Allah bless her with her blessings on her very humble and graceful with a golden heart',
      Images: null,
      When: 'a year ago',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2xwbmRUVndOazkyVERSSk1uZzRNMmhOYVU5T01uYxAB',
      source: 'Google',
      rating_scale: 5,
      rating_float: 5,
      author_url: 'https://www.google.com/maps/contrib/105411035110931488162/reviews?hl=en-US',
      published_at: '2025-07-21T13:45:40.240028Z',
      language: 'en'
    },
    {
      Name: 'Hasnain Ahmed',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjXP5aom_O7osE6FzxMUIYH50NLs5YkptYuOrTYflwRnDYn45PV3=s120-c-rp-mo-ba12-br100',
      Rating: 2,
      Description: "Don't be fooled by the glamour of the place itself, this isn't a dentist anyone should go to, first of all they are not exprianced enough and get confused with what your problem is recommending useless solutions that you can look up on YouTube!\nsecondly the staff is so unorganised and confused that it makes you worried how they are running this business. Honestly it's only looks nice from the inside and that's it! there are no professionals here that can treat you properly, and it's overly expensive for no reason.",
      Images: null,
      When: '5 years ago',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSUNLamVIOEFnEAE',
      source: 'Google',
      rating_scale: 5,
      rating_float: 2,
      author_url: 'https://www.google.com/maps/contrib/106524529069021867791/reviews?hl=en-US',
      published_at: '2021-04-14T06:47:07.934342Z',
      language: 'en'
    },
    {
      Name: 'Shiza babar',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocKFDvncMCyQVPfYCjXBMJXgbU4ZSutItA0GTwlYZS98doITpw=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'Expensive ,but one of the best place. For dental treatment .well behaved staff.good enviornment . Highly recommended dr ambreen dr fatima Abbasi   best doctors.',
      Images: ['https://lh3.googleusercontent.com/grass-cs/AABkmLeya-wMInZmE3MN2RVg3g42DOruAh6QCgKRx943Htp__Lgm5-62CC1R9-zyIVj-jknbYi2giKz8lFegTT79kUg1iDtRhNzzk-ac6zg5H0arVKWSNNdr1VuA5m75Ip2a9shhfQHZwQ=k-no'],
      When: 'Edited 6 years ago',
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSURDdXEtOGhRRRAB',
      source: 'Google',
      rating_scale: 5,
      rating_float: 5,
      author_url: 'https://www.google.com/maps/contrib/118106061717057569527/reviews?hl=en-US',
      published_at: '2020-09-23T21:43:40.045802Z',
      language: 'en'
    },
    {
      Name: 'Nafees awan',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLSqxksfZj_Vij5LW09SwUpOX0ciVi3se_udyn6YL2YkuYHtw=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Visited many clinics, but its good to have seen this excellent service.\nThanks Doctor',
      Images: null,
      When: '6 years ago',
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSUNpMHNIVzN3RRAB',
      source: 'Google',
      rating_scale: 5,
      rating_float: 5,
      author_url: 'https://www.google.com/maps/contrib/118427187563645803202/reviews?hl=en-US',
      published_at: '2020-10-27T10:59:57.627805Z',
      language: 'en'
    },
    {
      Name: 'Adnan Jamal',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLI4rO2Z9Zm9wvbFU7bF4k2uLmJPMvM21JntnXboVrtwpZchw=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'Excellent Experience',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLdLirRzP3_NMCdLQYHvCP2Ltq7nsgEuMrJRvngH2l-9k0WTENVaV5hlwZTW_RUcysOLXPWKsyRFoSEvh0SkjobTSXrd8MV9UGal00vueXDhTCKZKD0Et2HodLS9Dp9QlcPwZdgS=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLd9bVpDlfR-1LisKdWXmRanfHBYrPizIukET4x9Jfd-XD3ZNSsbAkxyUi85WNwMHvND_biya6c01qqKuNxJg0GGYgQxTDFg5Rob8_XNVXd0EW8YLFOS_DLjkKmk8uOQDJD-YQkc7g=k-no'
      ],
      When: '2 years ago',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSUNIcl9McU53EAE',
      source: 'Google',
      rating_scale: 5,
      rating_float: 5,
      author_url: 'https://www.google.com/maps/contrib/105950305982265611460/reviews?hl=en-US',
      published_at: '2024-09-10T10:54:16.073449Z',
      language: 'en'
    }
  ],
  user_reviews_extended: null,
  emails: null
})

useSeoMeta({
  title: 'Dental Care Orthodontics, Centre for Advanced Dentistry | Dental clinic in Clifton',
  description: 'Welcome to Dental Care Orthodontics, Centre for Advanced Dentistry in Clifton, Karachi. Professional dental care services with modern facilities.',
  ogTitle: 'Dental Care Orthodontics, Centre for Advanced Dentistry | Dental clinic in Clifton',
  ogDescription: 'Professional dental care services with modern facilities in Clifton, Karachi.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Dental Care Orthodontics, Centre for Advanced Dentistry | Dental clinic in Clifton',
  twitterDescription: 'Professional dental care services with modern facilities in Clifton, Karachi.'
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

const mobileMenuOpen = ref(false)
const todayDayName = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  try {
    const tz = b.value?.timezone || 'UTC'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    todayDayName.value = formatter.format(new Date())
  } catch {
    todayDayName.value = days[new Date().getDay()]
  }
})

const businessTitle = computed(() => b.value?.title || 'Dental Care Clinic')
const businessCategory = computed(() => b.value?.category || 'Dental Clinic')
const businessAddress = computed(() => b.value?.address || 'Clifton, Karachi')
const businessPhone = computed(() => b.value?.phone || '')
const reviewRating = computed(() => b.value?.review_rating || 0)
const reviewCount = computed(() => b.value?.review_count || 0)

const imagesList = computed(() => {
  const imgs: string[] = []
  if (Array.isArray(b.value?.images)) {
    for (const img of b.value.images) {
      if (typeof img === 'string' && img.trim()) imgs.push(img.trim())
    }
  }
  if (b.value?.thumbnail && typeof b.value.thumbnail === 'string') {
    imgs.push(b.value.thumbnail)
  }
  if (Array.isArray(b.value?.user_reviews)) {
    for (const rev of b.value.user_reviews) {
      if (Array.isArray(rev?.Images)) {
        for (const img of rev.Images) {
          if (typeof img === 'string' && img.trim()) imgs.push(img.trim())
        }
      }
    }
  }
  return Array.from(new Set(imgs))
})

const allReviews = computed(() => {
  const list = []
  if (Array.isArray(b.value?.user_reviews)) {
    list.push(...b.value.user_reviews)
  }
  if (Array.isArray(b.value?.user_reviews_extended)) {
    list.push(...b.value.user_reviews_extended)
  }
  const seen = new Set()
  return list.filter(r => {
    if (!r || !r.review_id) return false
    if (seen.has(r.review_id)) return false
    seen.add(r.review_id)
    return Boolean(r.Description || r.text_original || r.text_translated)
  })
})

const accessibilityOptions = computed(() => {
  try {
    const acc = b.value?.about?.find((item: any) => item?.id === 'accessibility')
    if (acc && Array.isArray(acc.options)) {
      return acc.options.filter((opt: any) => opt?.enabled)
    }
  } catch {}
  return []
})

const lat = computed(() => {
  const val = b.value?.latitude ?? b.value?.longtitude
  const num = Number(val)
  return Number.isFinite(num) ? num : 24.8057873
})

const lng = computed(() => {
  const val = b.value?.longitude ?? b.value?.longtitude
  const num = Number(val)
  return Number.isFinite(num) ? num : 67.0331877
})

const mapSrc = computed(() => {
  const addressQuery = encodeURIComponent(b.value?.address || 'Clifton Karachi')
  return `https://maps.google.com/maps?q=${addressQuery}&t=&z=15&ie=UTF8&iwloc=&output=embed`
})

const directionsUrl = computed(() => {
  const addressQuery = encodeURIComponent(b.value?.address || 'Clifton Karachi')
  return `https://www.google.com/maps/search/?api=1&query=${addressQuery}`
})

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function handleContactSubmit() {
  formErrorMsg.value = ''
  if (formWebsite.value.trim() !== '') {
    formStatus.value = 'success'
    return
  }
  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const message = formMessage.value.trim()
  const phone = formPhone.value.trim()

  if (!name) {
    formErrorMsg.value = 'Please enter your full name.'
    formStatus.value = 'error'
    return
  }
  if (!email || !email.includes('@') || !email.includes('.')) {
    formErrorMsg.value = 'Please enter a valid email address.'
    formStatus.value = 'error'
    return
  }
  if (!message) {
    formErrorMsg.value = 'Please enter your message.'
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const recipient = b.value?.phone ? 'info@dentalcare.pk' : 'contact@example.com'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMsg.value = 'Unable to open email client automatically. Please contact us directly.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 selection:bg-cyan-100 selection:text-cyan-900 relative" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#hero" class="flex items-center gap-3 text-left group">
          <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg shadow-xs group-hover:bg-(--brand) group-hover:text-white transition-colors">
            {{ businessTitle.charAt(0) }}
          </div>
          <div>
            <span class="block font-semibold text-neutral-900 text-sm sm:text-base line-clamp-1 max-w-xs sm:max-w-md">
              {{ businessTitle }}
            </span>
            <span class="block text-xs text-neutral-500">
              {{ businessCategory }}
            </span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-neutral-900 transition-colors">About</a>
          <a href="#services" class="hover:text-neutral-900 transition-colors">Services</a>
          <a href="#gallery" class="hover:text-neutral-900 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-neutral-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-neutral-900 transition-colors">Hours & Location</a>
          <a href="#faq" class="hover:text-neutral-900 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl border border-neutral-200 text-sm font-medium text-neutral-700 hover:bg-neutral-50 transition-colors">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2 text-(--brand)" />
            {{ businessPhone }}
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-5 py-2.5 rounded-xl bg-(--brand) text-white text-sm font-medium hover:bg-(--brand-dark) transition-colors shadow-xs">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2 rounded-xl text-neutral-700 hover:bg-neutral-100 transition-colors"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-neutral-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-neutral-700 font-medium hover:text-neutral-900" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-neutral-700 font-medium hover:text-neutral-900" @click="mobileMenuOpen = false">Services</a>
        <a href="#gallery" class="block py-2 text-neutral-700 font-medium hover:text-neutral-900" @click="mobileMenuOpen = false">Gallery</a>
        <a href="#reviews" class="block py-2 text-neutral-700 font-medium hover:text-neutral-900" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="block py-2 text-neutral-700 font-medium hover:text-neutral-900" @click="mobileMenuOpen = false">Hours & Location</a>
        <a href="#faq" class="block py-2 text-neutral-700 font-medium hover:text-neutral-900" @click="mobileMenuOpen = false">FAQ</a>
        <div class="pt-4 flex flex-col gap-2">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="w-full inline-flex items-center justify-center px-4 py-3 rounded-xl border border-neutral-200 text-sm font-medium text-neutral-700" @click="mobileMenuOpen = false">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2 text-(--brand)" />
            {{ businessPhone }}
          </a>
          <a href="#contact" class="w-full inline-flex items-center justify-center px-4 py-3 rounded-xl bg-(--brand) text-white text-sm font-medium hover:bg-(--brand-dark)" @click="mobileMenuOpen = false">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="hero" class="relative py-20 lg:py-28 overflow-hidden bg-gradient-to-b from-neutral-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-award" class="w-4 h-4" />
                {{ businessCategory }}
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance">
                {{ businessTitle }}
              </h1>

              <p class="text-lg text-neutral-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Welcome to our professional clinic located in {{ businessAddress }}. Delivering advanced dental care solutions with dedicated and experienced professionals in a comfortable environment.
              </p>

              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-sm">
                  Schedule Consultation
                </a>
                <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl border border-neutral-200 bg-white text-neutral-700 font-medium hover:bg-neutral-50 transition-colors">
                  <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2 text-(--brand)" />
                  Call Clinic
                </a>
              </div>

              <div class="pt-6 border-t border-neutral-100 flex flex-wrap items-center justify-center lg:justify-start gap-6 text-sm text-neutral-500">
                <div v-if="reviewRating > 0" class="flex items-center gap-2">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <span class="font-bold text-neutral-900">{{ reviewRating }}</span>
                  <span>({{ reviewCount }} reviews)</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-(--brand)" />
                  <span>{{ businessAddress }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-3xl overflow-hidden shadow-xl bg-neutral-100 aspect-4/3 sm:aspect-square">
                <img
                  v-if="b?.thumbnail"
                  :src="b.thumbnail"
                  :alt="businessTitle"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-neutral-400 bg-neutral-50">
                  <UIcon name="i-lucide-stethoscope" class="w-16 h-16 text-(--brand) mb-3 opacity-60" />
                  <span class="text-sm font-medium">Advanced Dental Practice</span>
                </div>
                <div class="absolute inset-0 ring-1 ring-inset ring-black/10 rounded-3xl pointer-events-none"></div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-neutral-50 border-y border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-6 rounded-2xl bg-white shadow-xs border border-neutral-100">
              <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mx-auto mb-3">
                <UIcon name="i-lucide-star" class="w-5 h-5" />
              </div>
              <div class="text-2xl font-bold text-neutral-900">{{ reviewRating || '4.4' }} / 5.0</div>
              <div class="text-xs text-neutral-500 mt-1">Patient Rating ({{ reviewCount }} reviews)</div>
            </div>

            <div class="p-6 rounded-2xl bg-white shadow-xs border border-neutral-100">
              <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mx-auto mb-3">
                <UIcon name="i-lucide-clock" class="w-5 h-5" />
              </div>
              <div class="text-lg font-bold text-neutral-900 truncate">10 AM – 6 PM</div>
              <div class="text-xs text-neutral-500 mt-1">Mon – Sat Working Hours</div>
            </div>

            <div class="p-6 rounded-2xl bg-white shadow-xs border border-neutral-100">
              <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mx-auto mb-3">
                <UIcon name="i-lucide-accessibility" class="w-5 h-5" />
              </div>
              <div class="text-lg font-bold text-neutral-900">Accessible</div>
              <div class="text-xs text-neutral-500 mt-1">Wheelchair Accessible</div>
            </div>

            <div class="p-6 rounded-2xl bg-white shadow-xs border border-neutral-100">
              <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mx-auto mb-3">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
              </div>
              <div class="text-lg font-bold text-neutral-900 truncate">Clifton, Karachi</div>
              <div class="text-xs text-neutral-500 mt-1">Prime Location</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Dedicated to Advanced Dental Health
            </h2>
            <p class="text-lg text-neutral-600 text-pretty">
              Located in Block 4 Clifton, Karachi, our practice provides high quality dental care and modern orthodontic services tailored to your individual dental requirements.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-3xl bg-neutral-50 border border-neutral-100 space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-white text-(--brand) flex items-center justify-center shadow-xs">
                <UIcon name="i-lucide-shield-check" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Professional Care</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Experienced dental practitioners dedicated to delivering comprehensive diagnosis and treatments.
              </p>
            </div>

            <div class="p-8 rounded-3xl bg-neutral-50 border border-neutral-100 space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-white text-(--brand) flex items-center justify-center shadow-xs">
                <UIcon name="i-lucide-sparkles" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Modern Facility</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Clean, contemporary environment equipped with advanced dental technology and comfortable patient amenities.
              </p>
            </div>

            <div class="p-8 rounded-3xl bg-neutral-50 border border-neutral-100 space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-white text-(--brand) flex items-center justify-center shadow-xs">
                <UIcon name="i-lucide-heart-handshake" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Patient Comfort</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Wheelchair accessible entrance and restrooms ensuring a welcoming experience for every visitor.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-neutral-50 border-y border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Our Clinical Services
            </h2>
            <p class="text-lg text-neutral-600 text-pretty">
              Specialized dental care and orthodontic treatments designed to maintain your oral health and confidence.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-neutral-100 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Orthodontic Treatments</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Comprehensive orthodontic solutions to align teeth, correct bite issues, and enhance your smile aesthetics.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-100 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Advanced Dentistry</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                State-of-the-art diagnostic and restorative procedures performed with precision and care.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-100 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">General Consultation</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Routine check-ups, preventative care, and personalized dental hygiene consultations.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="imagesList.length >= 3" id="gallery" class="py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Clinic & Patient Gallery
            </h2>
            <p class="text-lg text-neutral-600 text-pretty">
              Take a visual tour of our modern dental center in Clifton, Karachi.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in imagesList.slice(0, 9)" :key="idx" class="relative rounded-3xl overflow-hidden aspect-4/3 bg-neutral-100 shadow-sm border border-neutral-100 group">
              <img
                :src="img"
                :alt="`Clinic view ${idx + 1}`"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section class="py-20 lg:py-28 bg-neutral-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">
              Why Patients Choose Our Practice
            </h2>
            <p class="text-lg text-neutral-400 text-pretty">
              Committed to clinical excellence, patient comfort, and reliable dental healthcare.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-3xl bg-neutral-800/60 border border-neutral-700/50 space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-neutral-700 text-white flex items-center justify-center">
                <UIcon name="i-lucide-check-circle-2" class="w-6 h-6 text-cyan-400" />
              </div>
              <h3 class="text-xl font-bold">Trusted Reviews</h3>
              <p class="text-neutral-400 text-sm leading-relaxed">
                Consistently rated high by patients who appreciate our attentive care and professional environment.
              </p>
            </div>

            <div class="p-8 rounded-3xl bg-neutral-800/60 border border-neutral-700/50 space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-neutral-700 text-white flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="w-6 h-6 text-cyan-400" />
              </div>
              <h3 class="text-xl font-bold">Convenient Clifton Location</h3>
              <p class="text-neutral-400 text-sm leading-relaxed">
                Easily accessible in Block 4 Clifton, Karachi, with full wheelchair accessibility.
              </p>
            </div>

            <div class="p-8 rounded-3xl bg-neutral-800/60 border border-neutral-700/50 space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-neutral-700 text-white flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="w-6 h-6 text-cyan-400" />
              </div>
              <h3 class="text-xl font-bold">Flexible Six-Day Schedule</h3>
              <p class="text-neutral-400 text-sm leading-relaxed">
                Open Monday through Saturday from 10 AM to 6 PM to accommodate your busy schedule.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Selected Reviews
            </h2>
            <p class="text-lg text-neutral-600 text-pretty">
              Read what our patients say about their experience at our dental practice.
            </p>
          </div>

          <div v-if="allReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(rev, idx) in allReviews.slice(0, 6)" :key="idx" class="p-8 rounded-3xl bg-neutral-50 border border-neutral-100 flex flex-col justify-between space-y-6 shadow-xs">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <span class="text-xs text-neutral-400">{{ rev.When }}</span>
                </div>
                <p class="text-neutral-700 text-sm leading-relaxed italic">
                  "{{ rev.Description || rev.text_original }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-neutral-200/60">
                <div class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center text-sm">
                  {{ rev.Name ? rev.Name.charAt(0) : 'P' }}
                </div>
                <div>
                  <div class="font-semibold text-neutral-900 text-sm">{{ rev.Name || 'Verified Patient' }}</div>
                  <div class="text-xs text-neutral-500">Google Review</div>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-neutral-500">
            No patient reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Hours & Location Section -->
      <section id="hours" class="py-20 lg:py-28 bg-neutral-50 border-y border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Opening Hours & Location
            </h2>
            <p class="text-lg text-neutral-600 text-pretty">
              Visit our clinic in Clifton or reach out during working hours.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            <!-- Hours Table -->
            <div class="lg:col-span-5 bg-white p-8 rounded-3xl border border-neutral-100 shadow-xs space-y-6">
              <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-clock" class="w-5 h-5" />
                </div>
                <div>
                  <h3 class="text-xl font-bold text-neutral-900">Working Hours</h3>
                  <p class="text-xs text-neutral-500">Timezone: {{ b?.timezone || 'Asia/Karachi' }}</p>
                </div>
              </div>

              <div class="divide-y divide-neutral-100">
                <div v-for="(hoursList, dayName) in (b?.open_hours || {})" :key="dayName" class="py-3 flex items-center justify-between text-sm">
                  <span :class="['font-medium', todayDayName === dayName ? 'text-(--brand-ink) font-bold' : 'text-neutral-700']">
                    {{ dayName }} <span v-if="todayDayName === dayName" class="text-xs ml-1.5 px-2 py-0.5 rounded-full bg-(--brand-soft) text-(--brand-ink)">Today</span>
                  </span>
                  <span :class="['text-neutral-600', Array.isArray(hoursList) && hoursList[0]?.includes('Closed') ? 'text-red-500 font-medium' : '']">
                    {{ Array.isArray(hoursList) ? hoursList.join(', ') : 'Closed' }}
                  </span>
                </div>
              </div>

              <div class="pt-4 border-t border-neutral-100 space-y-3">
                <div class="flex items-center gap-3 text-sm text-neutral-600">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-(--brand) shrink-0" />
                  <span>{{ businessAddress }}</span>
                </div>
                <div v-if="businessPhone" class="flex items-center gap-3 text-sm text-neutral-600">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand) shrink-0" />
                  <a :href="`tel:${businessPhone}`" class="hover:underline font-medium text-neutral-900">{{ businessPhone }}</a>
                </div>
              </div>
            </div>

            <!-- Map -->
            <div class="lg:col-span-7 bg-white rounded-3xl overflow-hidden border border-neutral-100 shadow-xs h-[420px] flex flex-col">
              <iframe
                :src="mapSrc"
                class="w-full h-full border-0"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Clinic Location Map"
              ></iframe>
              <div class="p-4 bg-white border-t border-neutral-100 flex items-center justify-between">
                <span class="text-xs text-neutral-500">Block 4 Clifton, Karachi, Pakistan</span>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs font-medium text-(--brand-ink) hover:underline">
                  <UIcon name="i-lucide-external-link" class="w-3.5 h-3.5" />
                  Get Directions
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Frequently Asked Questions
            </h2>
            <p class="text-lg text-neutral-600 text-pretty">
              Find answers to common questions about our dental clinic and appointments.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group p-6 rounded-2xl bg-neutral-50 border border-neutral-100 open:bg-white open:shadow-sm transition-all">
              <summary class="flex items-center justify-between font-semibold text-neutral-900 cursor-pointer list-none">
                <span>What are your opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                We are open Monday through Saturday from 10:00 AM to 6:00 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-neutral-50 border border-neutral-100 open:bg-white open:shadow-sm transition-all">
              <summary class="flex items-center justify-between font-semibold text-neutral-900 cursor-pointer list-none">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                Our clinic is located at D-138, Block 4 Clifton, Karachi, Pakistan.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-neutral-50 border border-neutral-100 open:bg-white open:shadow-sm transition-all">
              <summary class="flex items-center justify-between font-semibold text-neutral-900 cursor-pointer list-none">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                You can schedule a consultation by calling us directly at {{ businessPhone }} or by filling out the contact form on this page.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-neutral-50 border border-neutral-100 open:bg-white open:shadow-sm transition-all">
              <summary class="flex items-center justify-between font-semibold text-neutral-900 cursor-pointer list-none">
                <span>Is the clinic wheelchair accessible?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                Yes, our clinic features both a wheelchair accessible entrance and a wheelchair accessible restroom.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Contact & Appointments
            </h2>
            <p class="text-lg text-neutral-600 text-pretty">
              Get in touch with our team or schedule your visit today.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Info -->
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-white p-8 rounded-3xl border border-neutral-100 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Get in Touch</h3>

                <div class="space-y-4 text-sm">
                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-neutral-900">Address</span>
                      <span class="text-neutral-600">{{ businessAddress }}</span>
                    </div>
                  </div>

                  <div v-if="businessPhone" class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-phone" class="w-5 h-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-neutral-900">Phone</span>
                      <a :href="`tel:${businessPhone}`" class="text-(--brand-ink) hover:underline font-medium">{{ businessPhone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-clock" class="w-5 h-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-neutral-900">Working Hours</span>
                      <span class="text-neutral-600">Mon – Sat: 10:00 AM – 6:00 PM</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-3xl border border-neutral-100 shadow-xs">
              <form class="space-y-6" @submit.prevent="handleContactSubmit">
                <div>
                  <h3 class="text-xl font-bold text-neutral-900 mb-2">Send an Enquiry</h3>
                  <p class="text-sm text-neutral-500">Fill out the form below to prepare your message.</p>
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input id="website" v-model="formWebsite" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm" aria-live="polite">
                  {{ formErrorMsg }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 text-emerald-700 text-sm" aria-live="polite">
                  Your email app should have opened with your message ready to send. If it did not, please contact us directly at {{ businessPhone }}.
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-medium text-neutral-700">Full Name <span class="text-red-500">*</span></label>
                    <input
                      id="name"
                      v-model="formName"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="John Doe"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-200 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-medium text-neutral-700">Email Address <span class="text-red-500">*</span></label>
                    <input
                      id="email"
                      v-model="formEmail"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="john@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-200 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-medium text-neutral-700">Phone Number (Optional)</label>
                  <input
                    id="phone"
                    v-model="formPhone"
                    type="tel"
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 ..."
                    class="w-full px-4 py-3 rounded-xl border border-neutral-200 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-medium text-neutral-700">Message <span class="text-red-500">*</span></label>
                  <textarea
                    id="message"
                    v-model="formMessage"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="Please let us know how we can help you..."
                    class="w-full px-4 py-3 rounded-xl border border-neutral-200 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                  ></textarea>
                </div>

                <div class="space-y-3 pt-2">
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-3.5 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-xs disabled:opacity-50 min-h-[44px]"
                  >
                    Send Message
                  </button>
                  <p class="text-xs text-neutral-500">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-white py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          <div class="space-y-4">
            <span class="block font-bold text-lg">{{ businessTitle }}</span>
            <p class="text-sm text-neutral-400 text-pretty">
              Professional dental care and orthodontic services in Clifton, Karachi. Dedicated to your oral health and comfortable treatments.
            </p>
          </div>

          <div class="space-y-4">
            <span class="block font-semibold text-sm tracking-wider uppercase text-neutral-400">Quick Links</span>
            <ul class="space-y-2 text-sm text-neutral-300">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <span class="block font-semibold text-sm tracking-wider uppercase text-neutral-400">Contact Info</span>
            <ul class="space-y-2 text-sm text-neutral-300">
              <li>{{ businessAddress }}</li>
              <li v-if="businessPhone">
                <a :href="`tel:${businessPhone}`" class="hover:text-white transition-colors">{{ businessPhone }}</a>
              </li>
              <li>Mon – Sat: 10 AM – 6 PM</li>
            </ul>
          </div>

          <div class="space-y-4">
            <span class="block font-semibold text-sm tracking-wider uppercase text-neutral-400">Accessibility</span>
            <ul class="space-y-2 text-sm text-neutral-300">
              <li>Wheelchair accessible entrance</li>
              <li>Wheelchair accessible restroom</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-neutral-500">
          <div>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</div>
          <div class="flex items-center gap-6">
            <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-neutral-400">Google Maps</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="flex-1 inline-flex items-center justify-center px-4 py-3 rounded-xl border border-neutral-200 text-sm font-medium text-neutral-700 bg-neutral-50 min-h-[44px]">
        <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2 text-(--brand)" />
        Call Now
      </a>
      <a href="#contact" class="flex-1 inline-flex items-center justify-center px-4 py-3 rounded-xl bg-(--brand) text-white text-sm font-medium hover:bg-(--brand-dark) shadow-xs min-h-[44px]">
        Book Visit
      </a>
    </div>
  </div>
</template>
