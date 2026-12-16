<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// Normalization Helpers
const cleanString = (v: unknown): string => (typeof v === 'string' ? v.trim().replace(/\s+/g, ' ') : '')
const safeArray = <T = unknown>(v: unknown): T[] => (Array.isArray(v) ? v as T[] : [])

const businessName = computed(() => cleanString(b.value?.title) || 'Online Lawyer')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Lawyers Association')
const businessAddress = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return cleanString(b.value?.address)
  return [addr.street, addr.borough, addr.city].filter(Boolean).join(', ')
})

// OG Image declarations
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

useSeoMeta({
  title: `${businessName.value} | ${businessCategory.value} in Lahore`,
  description: `Professional legal assistance in Lahore. ${businessName.value} provides dedicated legal support and guidance for complex procedures.`,
  ogTitle: `${businessName.value} | ${businessCategory.value}`,
  ogDescription: `Professional legal assistance in Lahore. ${businessName.value} provides dedicated legal support.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: businessName.value,
  twitterDescription: `Professional legal assistance in Lahore.`
})

// Mobile Menu State
const isMobileMenuOpen = ref(false)
const toggleMobileMenu = () => isMobileMenuOpen.value = !isMobileMenuOpen.value

// Contact Form State
const form = ref({ name: '', email: '', phone: '', message: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  const { name, email, message } = form.value
  if (!name || !email || !message) return
  
  const recipient = b.value?.emails?.[0] || 'info@example.com'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${form.value.phone}\n\nMessage:\n${message}`)
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900" style="--brand: #1e3a8a; --brand-dark: #1e40af; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-200">
      <nav class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 flex h-20 items-center justify-between">
        <a href="#hero" class="text-2xl font-bold text-(--brand)">{{ businessName }}</a>
        <div class="hidden md:flex gap-8 font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand)">Services</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        <a href="tel:+923334221074" class="hidden md:block bg-(--brand) text-white px-6 py-2.5 rounded-full hover:bg-(--brand-dark) transition">Call Now</a>
        <button @click="toggleMobileMenu" class="md:hidden" aria-label="Toggle menu" aria-expanded="false">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main>
      <section id="hero" class="py-20 bg-(--brand-soft)">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <UBadge variant="soft" color="blue" class="mb-4 text-sm font-semibold uppercase tracking-wider">{{ businessCategory }}</UBadge>
            <h1 class="text-5xl md:text-6xl font-extrabold text-gray-900 leading-tight mb-6">Expert Legal Support in Lahore</h1>
            <p class="text-xl text-gray-600 mb-8 leading-relaxed">Navigating legal procedures can be complex. We provide professional legal assistance and guidance to help you resolve your matters effectively.</p>
            <div class="flex flex-wrap gap-4">
              <a href="#contact" class="bg-(--brand) text-white px-8 py-4 rounded-lg font-bold text-lg hover:bg-(--brand-dark) transition">Send an Enquiry</a>
              <a href="tel:+923334221074" class="bg-white text-(--brand) px-8 py-4 rounded-lg font-bold text-lg border border-(--brand) hover:bg-(--brand-soft) transition">Call +92 333 4221074</a>
            </div>
          </div>
          <div class="rounded-2xl overflow-hidden shadow-2xl">
            <img src="https://images.unsplash.com/photo-1589829545856-d11e57c0e5a9?q=80&w=1200&auto=format&fit=crop" alt="Legal professional workspace" class="w-full h-auto" referrerpolicy="no-referrer" width="600" height="400" fetchpriority="high">
          </div>
        </div>
      </section>

      <section id="about" class="py-20 mx-auto max-w-4xl px-4">
        <h2 class="text-3xl font-bold mb-8">Dedicated Legal Assistance</h2>
        <p class="text-lg text-gray-600 mb-6">At {{ businessName }}, we understand that legal challenges can be overwhelming. Whether you are dealing with official reporting, police documentation, or general legal queries, our goal is to simplify these processes for you.</p>
        <p class="text-lg text-gray-600">We prioritize clear communication and effective solutions. Our team is committed to assisting laypeople with no prior legal knowledge, ensuring you approach complex institutions like the CCPO office with confidence.</p>
      </section>

      <section id="services" class="py-20 bg-gray-50">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold mb-12 text-center">Our Core Practice Areas</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-xl border border-gray-100 shadow-sm">
              <UIcon name="i-lucide-file-text" class="size-10 text-(--brand) mb-6" />
              <h3 class="text-xl font-bold mb-4">Legal Documentation</h3>
              <p class="text-gray-600">We assist in the preparation and filing of essential legal documents and police reports, ensuring all procedural requirements are met.</p>
            </div>
            <div class="bg-white p-8 rounded-xl border border-gray-100 shadow-sm">
              <UIcon name="i-lucide-phone-call" class="size-10 text-(--brand) mb-6" />
              <h3 class="text-xl font-bold mb-4">Procedural Guidance</h3>
              <p class="text-gray-600">Complex systems can be daunting. We guide you through institutional processes, making it easier to approach relevant offices and authorities.</p>
            </div>
            <div class="bg-white p-8 rounded-xl border border-gray-100 shadow-sm">
              <UIcon name="i-lucide-shield-check" class="size-10 text-(--brand) mb-6" />
              <h3 class="text-xl font-bold mb-4">Legal Consultation</h3>
              <p class="text-gray-600">Have questions about your rights or the next steps? We offer professional insight to help you navigate your unique situation with clarity.</p>
            </div>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20 mx-auto max-w-5xl px-4">
        <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
        <div class="grid md:grid-cols-2 gap-8">
          <div v-for="review in safeArray(b?.user_reviews)" :key="review.review_id" class="bg-white p-6 rounded-xl border border-gray-200">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" />
              <div>
                <p class="font-bold">{{ review.Name }}</p>
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= review.Rating ? 'fill-current' : 'text-gray-300'" class="size-4" />
                </div>
              </div>
            </div>
            <p class="text-gray-700 italic">"{{ review.text_original }}"</p>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 bg-(--brand-soft)">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Let's Discuss Your Legal Needs</h2>
            <p class="text-lg text-gray-700 mb-8">If you have questions or require assistance with any legal matter, we are here to help. Reach out to us for professional support.</p>
            <div class="space-y-4">
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="text-(--brand)" />
                <span>{{ businessAddress }}</span>
              </div>
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="text-(--brand)" />
                <a href="tel:+923334221074" class="hover:text-(--brand)">+92 333 4221074</a>
              </div>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-xl shadow-lg">
            <div class="space-y-4">
              <div>
                <label class="block mb-2 font-medium">Name</label>
                <input v-model="form.name" required class="w-full p-3 border rounded-lg" placeholder="Your Name">
              </div>
              <div>
                <label class="block mb-2 font-medium">Email</label>
                <input v-model="form.email" type="email" required class="w-full p-3 border rounded-lg" placeholder="Your Email">
              </div>
              <div>
                <label class="block mb-2 font-medium">Message</label>
                <textarea v-model="form.message" required rows="4" class="w-full p-3 border rounded-lg" placeholder="How can we help you?"></textarea>
              </div>
              <input type="hidden" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" />
              <button type="submit" class="w-full bg-(--brand) text-white py-3 rounded-lg font-bold hover:bg-(--brand-dark) transition">Send Enquiry via Email</button>
              <p class="text-xs text-gray-500 mt-4 italic">This form opens your email app with your message ready to send.</p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-12 text-center text-gray-500 border-t border-gray-200">
      <p class="mb-4">&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
      <p class="text-sm">Professional legal assistance based in {{ businessAddress }}.</p>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a href="tel:+923334221074" class="flex-1 text-center bg-(--brand) text-white py-3 rounded-lg font-bold">Call</a>
      <a href="#contact" class="flex-1 text-center bg-gray-100 text-gray-900 py-3 rounded-lg font-bold">Enquire</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
