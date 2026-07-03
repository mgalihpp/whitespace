<script setup lang="ts">
import { ref } from 'vue'

// Top-level navigation items. Each may expose a dropdown (indicated by `hasCaret`).
const navLinks = [
  { label: 'Products', hasCaret: true },
  { label: 'Solutions', hasCaret: true },
  { label: 'Resources', hasCaret: true },
  { label: 'Pricing', hasCaret: true },
]

// Mobile hamburger menu open/close state.
const menuOpen = ref(false)

// Colored dots orbiting the central icon in the "Work together" section.
// Positions are percentages relative to the square orbit container.
// Coordinates lie exactly on the rings: outer radius 46%, inner radius 24%,
// both centered at 50%/50% of the square container.
const orbitDots = [
  // Outer ring
  { color: '#FBBF24', left: '22.5%', top: '13.2%' }, // yellow (top-left)
  { color: '#4F9CF9', left: '81.6%', top: '16.6%' }, // blue (top-right)
  { color: '#F55B5B', left: '4%', top: '49.6%' },    // red (left)
  { color: '#22C55E', left: '93.4%', top: '65.1%' }, // green (right)
  { color: '#4F9CF9', left: '21.7%', top: '86.3%' }, // blue (bottom-left)
  // Inner ring
  { color: '#22C55E', left: '48.2%', top: '26.1%' }, // green (top)
  { color: '#4F9CF9', left: '26%', top: '49.6%' },   // blue (left)
  { color: '#4F9CF9', left: '74%', top: '49.5%' },   // blue (right)
  { color: '#FBA94C', left: '48.1%', top: '73.9%' }, // orange (bottom)
]

// App icons for the "Favorite Apps" cluster. Positions are percentages of the
// square container; the two dashed rings share a centre at 44%/50% —
// outer icons sit on the outer ring (r≈38%), inner ones on the inner (r≈22%).
// Coordinates are the icon CENTRE (elements use -translate-x/y-1/2) and lie
// exactly on the rings: outer r=38%, inner r=22%, both centred at 44%/50%.
const appIcons = [
  // Outer ring
  { src: '/gmail.svg', alt: 'Gmail', left: '44%', top: '12%', size: 'lg' },          // top (0°)
  { src: '/dropbox.svg', alt: 'Dropbox', left: '17.1%', top: '23.1%', size: 'md' },  // upper-left (135°)
  { src: '/outlook.svg', alt: 'Outlook', left: '6%', top: '50%', size: 'md' },       // left (180°)
  { src: '/gdrive.svg', alt: 'Google Drive', left: '82%', top: '50%', size: 'md' },  // right (0°)
  { src: '/gcalendar.svg', alt: 'Google Calendar', left: '44%', top: '88%', size: 'md' }, // bottom
  // Inner ring
  { src: '/slack-icon.svg', alt: 'Slack', left: '59.6%', top: '34.4%', size: 'md' }, // upper-right (45°)
]

// Client testimonials. The first card is light (white bg, navy quote mark);
// the rest use the inverted blue treatment.
const testimonials = [
  {
    quote: 'Whitepate is designed as a collaboration tool for businesses that is a full project management solution.',
    name: 'Oberon Shaw, MCH',
    role: 'Head of Talent Acquisition, North America',
    avatar: '/avatar-1.jpg',
    light: true,
  },
  {
    quote: 'Whitepate is designed as a collaboration tool for businesses that is a full project management solution.',
    name: 'Oberon Shaw, MCH',
    role: 'Head of Talent Acquisition, North America',
    avatar: '/avatar-2.jpg',
    light: false,
  },
  {
    quote: 'Whitepate is designed as a collaboration tool for businesses that is a full project management solution.',
    name: 'Oberon Shaw, MCH',
    role: 'Head of Talent Acquisition, North America',
    avatar: '/avatar-3.jpg',
    light: false,
  },
]

// Pricing tiers. The `featured` plan (Personal) is rendered with the inverted
// navy card treatment and lifted slightly above its neighbours on desktop.
const plans = [
  {
    name: 'Free',
    price: '$0',
    tagline: 'Capture ideas and find them quickly',
    featured: false,
    features: [
      'Sync unlimited devices',
      '10 GB monthly uploads',
      '200 MB max. note size',
      'Customize Home dashboard and access extra widgets',
      'Connect primary Google Calendar account',
      'Add due dates, reminders, and notifications to your tasks',
    ],
  },
  {
    name: 'Personal',
    price: '$11.99',
    tagline: 'Keep home and family on track',
    featured: true,
    features: [
      'Sync unlimited devices',
      '10 GB monthly uploads',
      '200 MB max. note size',
      'Customize Home dashboard and access extra widgets',
      'Connect primary Google Calendar account',
      'Add due dates, reminders, and notifications to your tasks',
    ],
  },
  {
    name: 'Organization',
    price: '$49.99',
    tagline: 'Capture ideas and find them quickly',
    featured: false,
    features: [
      'Sync unlimited devices',
      '10 GB monthly uploads',
      '200 MB max. note size',
      'Customize Home dashboard and access extra widgets',
      'Connect primary Google Calendar account',
      'Add due dates, reminders, and notifications to your tasks',
    ],
  },
]

// Footer link columns.
const footerCols = [
  { title: 'Product', links: ['Overview', 'Pricing', 'Customer stories'] },
  { title: 'Resources', links: ['Blog', 'Guides & tutorials', 'Help center'] },
  { title: 'Company', links: ['About us', 'Careers', 'Media kit'] },
]
</script>

<template>
  <!--
    Root wrapper: deep navy brand background. `overflow-hidden` keeps the
    decorative wave lines from creating horizontal scroll on small screens.
  -->
  <div class="relative min-h-screen overflow-hidden bg-[#043873] font-sans text-white">
    <!-- Decorative flowing wave lines (purely visual, hidden from a11y tree). -->
    <svg
      class="pointer-events-none absolute inset-0 h-full w-full opacity-30"
      viewBox="0 0 1440 900"
      preserveAspectRatio="xMidYMid slice"
      fill="none"
      aria-hidden="true"
    >
      <g stroke="#2E5A94" stroke-width="1">
        <path v-for="i in 12" :key="i"
          :d="`M -100 ${260 + i * 22} C 300 ${140 + i * 22}, 620 ${520 + i * 10}, 1540 ${180 + i * 24}`" />
      </g>
    </svg>

    <!-- ===================== NAVBAR ===================== -->
    <!--
      Slides in from the top on load via the `animate-slide-down` keyframe.
      Sticky so it stays pinned while scrolling.
    -->
    <header class="animate-slide-down sticky top-0 z-50">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-6 py-5 lg:px-10">
        <!-- Brand logo -->
        <a href="#" class="flex items-center gap-2">
          <img src="/Logo.png" alt="whitepace" class="h-7 w-auto" />
        </a>

        <!-- Desktop links (centered) -->
        <ul class="hidden items-center gap-8 text-sm font-medium lg:flex">
          <li v-for="link in navLinks" :key="link.label">
            <a href="#" class="flex items-center gap-1 transition-colors hover:text-[#4F9CF9]">
              {{ link.label }}
              <svg v-if="link.hasCaret" class="h-3.5 w-3.5" viewBox="0 0 20 20" fill="currentColor">
                <path fill-rule="evenodd" d="M5.23 7.21a.75.75 0 011.06.02L10 11.17l3.71-3.94a.75.75 0 111.08 1.04l-4.25 4.5a.75.75 0 01-1.08 0l-4.25-4.5a.75.75 0 01.02-1.06z" clip-rule="evenodd" />
              </svg>
            </a>
          </li>
        </ul>

        <!-- Desktop CTA buttons -->
        <div class="hidden items-center gap-4 lg:flex">
          <a href="#" class="rounded-md bg-[#FFE492] px-6 py-2.5 text-sm font-medium text-[#043873]">
            Login
          </a>
          <a href="#" class="flex items-center gap-2 rounded-md bg-[#4F9CF9] px-5 py-2.5 text-sm font-medium text-white">
            Try Whitepace free
            <span aria-hidden="true">→</span>
          </a>
        </div>

        <!-- Mobile hamburger toggle -->
        <button
          class="flex flex-col gap-1.5 lg:hidden"
          :aria-expanded="menuOpen"
          aria-label="Toggle navigation menu"
          @click="menuOpen = !menuOpen"
        >
          <span class="h-0.5 w-7 bg-white transition-all" :class="menuOpen ? 'translate-y-2 rotate-45' : ''" />
          <span class="h-0.5 w-7 bg-white transition-all" :class="menuOpen ? 'opacity-0' : ''" />
          <span class="h-0.5 w-7 bg-white transition-all" :class="menuOpen ? '-translate-y-2 -rotate-45' : ''" />
        </button>
      </nav>

      <!-- Mobile dropdown menu (collapsible) -->
      <transition name="fade">
        <div v-if="menuOpen" class="border-t border-black/5 bg-white px-6 py-4 text-[#043873] lg:hidden">
          <ul class="flex flex-col gap-4 text-sm font-medium">
            <li v-for="link in navLinks" :key="link.label">
              <a href="#" class="flex items-center justify-between">
                {{ link.label }}
                <svg v-if="link.hasCaret" class="h-4 w-4" viewBox="0 0 20 20" fill="currentColor">
                  <path fill-rule="evenodd" d="M5.23 7.21a.75.75 0 011.06.02L10 11.17l3.71-3.94a.75.75 0 111.08 1.04l-4.25 4.5a.75.75 0 01-1.08 0l-4.25-4.5a.75.75 0 01.02-1.06z" clip-rule="evenodd" />
                </svg>
              </a>
            </li>
          </ul>
          <div class="mt-5 flex flex-col gap-3">
            <a href="#" class="rounded-md bg-[#FFE492] px-6 py-2.5 text-center text-sm font-medium text-[#043873]">Login</a>
            <a href="#" class="rounded-md bg-[#4F9CF9] px-6 py-2.5 text-center text-sm font-medium text-white">Try Whitepace free →</a>
          </div>
        </div>
      </transition>
    </header>

    <!-- ===================== HERO ===================== -->
    <main class="relative z-10 mx-auto max-w-7xl px-6 lg:px-10">
      <!--
        Two-column layout on desktop (text | image), stacked on mobile.
        On mobile the text is centered and the image sits below, matching the
        provided mobile mockup.
      -->
      <div class="flex flex-col items-center gap-10 py-16 text-center lg:grid lg:grid-cols-2 lg:items-center lg:gap-8 lg:py-28 lg:text-left">
        <!-- Copy column -->
        <div class="max-w-xl">
          <h1 class="text-4xl font-bold leading-tight sm:text-5xl lg:text-6xl">
            Get More Done with whitepace
          </h1>
          <p class="mx-auto mt-6 max-w-md text-base leading-relaxed text-blue-100/90 lg:mx-0 lg:text-sm">
            Project management software that enables your teams to collaborate,
            plan, analyze and manage everyday tasks
          </p>
          <a
            href="#"
            class="mt-8 inline-flex items-center gap-2 rounded-md bg-[#4F9CF9] px-7 py-4 text-base font-medium text-white lg:px-6 lg:py-3 lg:text-sm"
          >
            Try Whitepace free
            <span aria-hidden="true">→</span>
          </a>
        </div>

        <!-- Image / illustration column -->
        <div class="w-full">
          <img
            src="/Team work-rafiki.png"
            alt="Team collaborating on project management"
            class="mx-auto w-full max-w-lg"
          />
        </div>
      </div>
    </main>
  </div>

  <!-- ===================== PROJECT MANAGEMENT ===================== -->
  <!-- Light section: two columns (copy | illustration), stacked on mobile. -->
  <section class="bg-white text-[#212529]">
    <div class="mx-auto grid max-w-7xl items-center gap-12 px-6 py-20 lg:grid-cols-2 lg:gap-8 lg:px-10 lg:py-28">
      <!-- Copy column -->
      <div class="max-w-xl">
        <h2 class="text-4xl font-bold leading-tight sm:text-5xl">
          <!-- Yellow brush highlight under the second word, as in the mockup. -->
          Project
          <span class="relative inline-block">
            <span class="relative z-10">Management</span>
            <img
              src="/Element.png"
              class="absolute -bottom-2 left-[-6%] z-0 w-[112%] max-w-none"
              aria-hidden="true"
              alt=""
            />
          </span>
        </h2>
        <p class="mt-6 max-w-md text-base leading-relaxed text-[#212529]/80">
          Images, videos, PDFs and audio files are supported. Create math
          expressions and diagrams directly from the app. Take photos with the
          mobile app and save them to a note.
        </p>
        <a
          href="#"
          class="mt-8 inline-flex items-center gap-2 rounded-md bg-[#4F9CF9] px-6 py-3 text-sm font-medium text-white"
        >
          Get Started
          <span aria-hidden="true">→</span>
        </a>
      </div>

      <!-- Illustration column -->
      <div class="w-full">
        <img
          src="/project-management.svg"
          alt="Project management scrum board"
          class="mx-auto w-full max-w-lg"
        />
      </div>
    </div>
  </section>

  <!-- ===================== WORK TOGETHER ===================== -->
  <!--
    On desktop: orbit diagram (left) | copy (right).
    On mobile: copy first, then the orbit below — so we set the column order
    with `order-*` utilities rather than reordering the markup.
  -->
  <section class="bg-white text-[#212529]">
    <div class="mx-auto grid max-w-7xl items-center gap-12 px-6 py-20 lg:grid-cols-2 lg:gap-8 lg:px-10 lg:py-24">
      <!-- Orbit diagram column -->
      <div class="order-2 lg:order-1">
        <div class="relative mx-auto aspect-square w-full max-w-md">
          <!-- Concentric dashed rings, centered. -->
          <div class="absolute left-1/2 top-1/2 aspect-square w-[92%] -translate-x-1/2 -translate-y-1/2 rounded-full border-2 border-dashed border-[#4F9CF9]/40"></div>
          <div class="absolute left-1/2 top-1/2 aspect-square w-[48%] -translate-x-1/2 -translate-y-1/2 rounded-full border-2 border-dashed border-[#4F9CF9]/40"></div>

          <!-- Central icon card. -->
          <div class="absolute left-1/2 top-1/2 flex h-14 w-14 -translate-x-1/2 -translate-y-1/2 items-center justify-center rounded-xl bg-white shadow-lg">
            <img src="/Logo Icon.png" alt="whitepace icon" class="h-7 w-7" />
          </div>

          <!-- Orbiting colored dots. -->
          <span
            v-for="(dot, i) in orbitDots"
            :key="i"
            class="absolute h-8 w-8 -translate-x-1/2 -translate-y-1/2 rounded-full"
            :style="{ left: dot.left, top: dot.top, backgroundColor: dot.color }"
            aria-hidden="true"
          ></span>
        </div>
      </div>

      <!-- Copy column -->
      <div class="order-1 max-w-xl text-center lg:order-2 lg:text-left">
        <h2 class="text-4xl font-bold leading-tight sm:text-5xl">
          Work
          <span class="relative inline-block">
            <span class="relative z-10">together</span>
            <img src="/Element.png" class="absolute -bottom-2 left-[-6%] z-0 w-[112%] max-w-none" aria-hidden="true" alt="" />
          </span>
        </h2>
        <p class="mx-auto mt-6 max-w-md text-base leading-relaxed text-[#212529]/80 lg:mx-0">
          With whitepace, share your notes with your colleagues and collaborate
          on them. You can also publish a note to the internet and share the URL
          with others.
        </p>
        <a
          href="#"
          class="mt-8 inline-flex items-center gap-2 rounded-md bg-[#4F9CF9] px-6 py-3 text-sm font-medium text-white"
        >
          Try it now
          <span aria-hidden="true">→</span>
        </a>
      </div>
    </div>
  </section>

  <!-- ===================== USE AS EXTENSION ===================== -->
  <!-- Dark navy section: copy (left) | illustration (right), stacked on mobile. -->
  <section class="bg-[#043873] text-white">
    <div class="mx-auto grid max-w-7xl items-center gap-12 px-6 py-20 lg:grid-cols-2 lg:gap-8 lg:px-10 lg:py-24">
      <!-- Copy column -->
      <div class="max-w-xl text-center lg:text-left">
        <h2 class="text-4xl font-bold leading-tight sm:text-5xl">
          Use as
          <span class="relative inline-block">
            <span class="relative z-10">Extension</span>
            <img src="/Element.png" class="absolute -bottom-2 left-[-6%] z-0 w-[112%] max-w-none" aria-hidden="true" alt="" />
          </span>
        </h2>
        <p class="mx-auto mt-6 max-w-md text-base leading-relaxed text-blue-100/90 lg:mx-0">
          Use the web clipper extension, available on Chrome and Firefox, to save
          web pages or take screenshots as notes.
        </p>
        <a
          href="#"
          class="mt-8 inline-flex items-center gap-2 rounded-md bg-[#4F9CF9] px-6 py-3 text-sm font-medium text-white"
        >
          Let's Go
          <span aria-hidden="true">→</span>
        </a>
      </div>

      <!-- Illustration column -->
      <div class="w-full">
        <div class="mx-auto flex aspect-[4/3] w-full max-w-lg items-center justify-center rounded-sm bg-[#C4DEFB] p-8">
          <img src="/extension.svg" alt="Browser extension across devices" class="max-h-full w-full" />
        </div>
      </div>
    </div>
  </section>

  <!-- ===================== CUSTOMISE IT ===================== -->
  <!-- White section: illustration (left) | copy (right), stacked on mobile. -->
  <section class="bg-white text-[#212529]">
    <div class="mx-auto grid max-w-7xl items-center gap-12 px-6 py-20 lg:grid-cols-2 lg:gap-16 lg:px-10 lg:py-24">
      <!-- Illustration column (left on desktop, top on mobile) -->
      <div class="w-full">
        <div class="mx-auto flex aspect-[4/3] w-full max-w-lg items-center justify-center rounded-sm bg-[#C4DEFB] p-8">
          <img src="/customise.svg" alt="Customising the app with themes and plugins" class="max-h-full w-full" />
        </div>
      </div>

      <!-- Copy column -->
      <div class="max-w-xl text-center lg:text-left">
        <h2 class="text-4xl font-bold leading-tight sm:text-5xl">
          Customise it to
          <span class="relative inline-block">
            <span class="relative z-10">your needs</span>
            <img src="/Element.png" class="absolute -bottom-2 left-[-6%] z-0 w-[112%] max-w-none" aria-hidden="true" alt="" />
          </span>
        </h2>
        <p class="mx-auto mt-6 max-w-md text-base leading-relaxed text-gray-500 lg:mx-0">
          Customise the app with plugins, custom themes and multiple text editors
          (Rich Text or Markdown). Or create your own scripts and plugins using the
          Extension API.
        </p>
        <a
          href="#"
          class="mt-8 inline-flex items-center gap-2 rounded-md bg-[#4F9CF9] px-6 py-3 text-sm font-medium text-white"
        >
          Let's Go
          <span aria-hidden="true">→</span>
        </a>
      </div>
    </div>
  </section>

  <!-- ===================== PRICING ===================== -->
  <!--
    White section with a centered heading and three tier cards.
    The middle "Personal" card is `featured` — inverted navy styling and
    lifted up on desktop (`lg:-translate-y-6`) to draw the eye.
  -->
  <section class="bg-white text-[#212529]">
    <div class="mx-auto max-w-7xl px-6 py-20 lg:px-10 lg:py-24">
      <!-- Heading -->
      <div class="mx-auto max-w-2xl text-center">
        <h2 class="text-4xl font-bold leading-tight sm:text-5xl">
          Choose
          <span class="relative inline-block">
            <span class="relative z-10">Your Plan</span>
            <img src="/Element.png" class="absolute -bottom-2 left-[-6%] z-0 w-[112%] max-w-none" aria-hidden="true" alt="" />
          </span>
        </h2>
        <p class="mx-auto mt-6 max-w-xl text-sm leading-relaxed text-gray-500">
          Whether you want to get organized, keep your personal life on track, or
          boost workplace productivity, Evernote has the right plan for you.
        </p>
      </div>

      <!-- Cards: single column on mobile, three columns on desktop. -->
      <div class="mt-14 grid items-start gap-8 sm:grid-cols-2 lg:grid-cols-3">
        <div
          v-for="plan in plans"
          :key="plan.name"
          :class="[
            'rounded-lg border p-8 transition-shadow',
            plan.featured
              ? 'border-transparent bg-[#043873] text-white shadow-xl lg:-translate-y-6'
              : 'border-[#FFE492] bg-white text-[#212529]',
          ]"
        >
          <h3 class="text-lg font-semibold">{{ plan.name }}</h3>
          <p
            :class="[
              'mt-4 text-4xl font-bold',
              plan.featured ? 'text-[#FFE492]' : 'text-[#212529]',
            ]"
          >
            {{ plan.price }}
          </p>
          <p
            :class="[
              'mt-4 text-sm font-medium',
              plan.featured ? 'text-blue-100' : 'text-[#212529]',
            ]"
          >
            {{ plan.tagline }}
          </p>

          <!-- Feature list with check icons. -->
          <ul class="mt-6 space-y-4">
            <li
              v-for="feature in plan.features"
              :key="feature"
              class="flex items-start gap-3 text-sm leading-snug"
              :class="plan.featured ? 'text-blue-50' : 'text-gray-600'"
            >
              <svg class="mt-0.5 h-4 w-4 flex-shrink-0" viewBox="0 0 20 20" fill="none" aria-hidden="true">
                <circle cx="10" cy="10" r="9" :stroke="plan.featured ? '#4F9CF9' : '#212529'" stroke-width="1.5" />
                <path d="M6 10l2.5 2.5L14 7" :stroke="plan.featured ? '#4F9CF9' : '#212529'" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" />
              </svg>
              <span>{{ feature }}</span>
            </li>
          </ul>

          <!-- CTA: outlined on light cards, solid blue on the featured card. -->
          <a
            href="#"
            :class="[
              'mt-8 inline-flex rounded-md px-6 py-2.5 text-sm font-medium',
              plan.featured
                ? 'bg-[#4F9CF9] text-white'
                : 'border border-gray-300 text-[#212529]',
            ]"
          >
            Get Started
          </a>
        </div>
      </div>
    </div>
  </section>

  <!-- ===================== YOUR WORK, EVERYWHERE ===================== -->
  <!--
    Navy banner: centered copy with a blue brush underline and decorative
    concentric "topographic" rings on the left edge (clipped by overflow-hidden).
  -->
  <section class="relative overflow-hidden bg-[#043873] text-white">
    <!-- Decorative concentric rings (purely visual). -->
    <svg
      class="pointer-events-none absolute -left-24 top-1/2 h-[420px] w-[420px] -translate-y-1/2 opacity-25"
      viewBox="0 0 200 200"
      fill="none"
      aria-hidden="true"
    >
      <g stroke="#7BA8D9" stroke-width="1">
        <ellipse v-for="i in 7" :key="i"
          cx="100" cy="100"
          :rx="12 + i * 13" :ry="10 + i * 12"
          :transform="`rotate(${i * 6} 100 100)`" />
      </g>
    </svg>

    <div class="relative mx-auto max-w-4xl px-6 py-20 text-center lg:py-24">
      <h2 class="text-4xl font-bold leading-tight sm:text-5xl">
        Your work, everywhere
        <span class="relative inline-block">
          <span class="relative z-10">you are</span>
          <!-- Blue brush underline (inline SVG so it scales with the text). -->
          <svg
            class="absolute -bottom-2 left-[-6%] z-0 h-4 w-[112%]"
            viewBox="0 0 200 20"
            preserveAspectRatio="none"
            fill="none"
            aria-hidden="true"
          >
            <path d="M3 14 C 60 6, 140 6, 197 10 C 150 12, 60 14, 10 17" stroke="#4F9CF9" stroke-width="6" stroke-linecap="round" fill="none" />
          </svg>
        </span>
      </h2>
      <p class="mx-auto mt-6 max-w-2xl text-sm leading-relaxed text-blue-100">
        Access your notes from your computer, phone or tablet by synchronising
        with various services, including whitepace, Dropbox and OneDrive. The app
        is available on Windows, macOS, Linux, Android and iOS. A terminal app is
        also available!
      </p>
      <a
        href="#"
        class="mt-10 inline-flex items-center gap-2 rounded-md bg-[#4F9CF9] px-6 py-3 text-sm font-medium text-white"
      >
        Try Taskey
        <span aria-hidden="true">→</span>
      </a>
    </div>
  </section>

  <!-- ===================== OUR SPONSORS ===================== -->
  <!-- Simple logo strip: heading + four brand logos, wraps 2x2 on small screens. -->
  <section class="bg-white text-[#212529]">
    <div class="mx-auto max-w-7xl px-6 py-20 lg:px-10 lg:py-24">
      <h2 class="text-center text-4xl font-bold leading-tight sm:text-5xl">
        <span class="relative inline-block">
          <span class="relative z-10">Our sponsors</span>
          <img src="/Element.png" class="absolute -bottom-2 left-[-6%] z-0 w-[112%] max-w-none" aria-hidden="true" alt="" />
        </span>
      </h2>

      <!-- Official brand SVGs (Wikimedia Commons), height-matched for optical balance. -->
      <div class="mt-16 grid grid-cols-2 items-center justify-items-center gap-x-8 gap-y-12 lg:grid-cols-4">
        <img src="/apple.svg" alt="Apple" class="h-12 w-auto" />
        <img src="/microsoft.svg" alt="Microsoft" class="h-9 w-auto" />
        <img src="/slack.svg" alt="Slack" class="h-9 w-auto" />
        <img src="/google.svg" alt="Google" class="h-9 w-auto" />
      </div>
    </div>
  </section>

  <!-- ===================== 100% YOUR DATA ===================== -->
  <!--
    White section: copy (left) | security diagram (right).
    The diagram is hand-drawn: dashed connector paths in an SVG layer, with
    absolutely-positioned icon cards on top (percent coordinates so the whole
    thing scales fluidly with its container).
  -->
  <section class="bg-white text-[#212529]">
    <div class="mx-auto grid max-w-7xl items-center gap-12 px-6 py-20 lg:grid-cols-2 lg:gap-16 lg:px-10 lg:py-24">
      <!-- Copy column -->
      <div class="max-w-xl text-center lg:text-left">
        <h2 class="text-4xl font-bold leading-tight sm:text-5xl">
          100%
          <span class="relative inline-block">
            <span class="relative z-10">your data</span>
            <img src="/Element.png" class="absolute -bottom-2 left-[-6%] z-0 w-[112%] max-w-none" aria-hidden="true" alt="" />
          </span>
        </h2>
        <p class="mx-auto mt-6 max-w-md text-sm leading-relaxed text-gray-500 lg:mx-0">
          The app is open source and your notes are saved to an open format, so
          you'll always have access to them. Uses End-To-End Encryption (E2EE) to
          secure your notes and ensure no-one but yourself can access them.
        </p>
        <a
          href="#"
          class="mt-8 inline-flex items-center gap-2 rounded-md bg-[#4F9CF9] px-6 py-3 text-sm font-medium text-white"
        >
          Read more
          <span aria-hidden="true">→</span>
        </a>
      </div>

      <!-- Security diagram column -->
      <div class="relative mx-auto aspect-[4/3] w-full max-w-lg">
        <!-- Dashed connectors + accent dots (drawn first, cards sit on top). -->
        <svg class="absolute inset-0 h-full w-full" viewBox="0 0 400 300" fill="none" aria-hidden="true">
          <g stroke="#A9CBF7" stroke-width="1.5" stroke-dasharray="6 6">
            <!-- Arc from key (top-left) over the top to database (top-right) -->
            <path d="M 75 105 C 60 190, 110 240, 200 240 M 75 105 C 110 30, 290 30, 325 105 M 325 105 C 340 190, 290 240, 200 240" />
            <!-- Horizontal line: shield — center — lock -->
            <path d="M 60 195 H 340" />
          </g>
          <!-- Accent dots along the connectors -->
          <circle cx="200" cy="52" r="7" fill="#7FB3F7" />
          <circle cx="140" cy="140" r="6" fill="#A9CBF7" />
          <circle cx="285" cy="195" r="6" fill="#A9CBF7" />
        </svg>

        <!-- Icon cards (percent coordinates, centered on their point). -->
        <!-- Key (top-left) -->
        <div class="absolute left-[19%] top-[35%] flex h-14 w-14 -translate-x-1/2 -translate-y-1/2 items-center justify-center rounded-lg bg-white shadow-lg">
          <svg class="h-6 w-6" viewBox="0 0 24 24" fill="none" stroke="#4F9CF9" stroke-width="1.8" aria-hidden="true">
            <circle cx="8" cy="14" r="4" />
            <path d="M11 11l8-8m-3 3l3 3m-6 0l2 2" stroke-linecap="round" />
          </svg>
        </div>
        <!-- Database (top-right) -->
        <div class="absolute left-[81%] top-[35%] flex h-14 w-14 -translate-x-1/2 -translate-y-1/2 items-center justify-center rounded-lg bg-white shadow-lg">
          <svg class="h-6 w-6" viewBox="0 0 24 24" fill="none" stroke="#F2C744" stroke-width="1.8" aria-hidden="true">
            <ellipse cx="11" cy="5" rx="7" ry="2.5" />
            <path d="M4 5v6c0 1.4 3.1 2.5 7 2.5M4 11v6c0 1.4 3.1 2.5 7 2.5" stroke-linecap="round" />
            <path d="M18 5v5" stroke-linecap="round" />
            <path d="M15 17l2 2 4-4" stroke-linecap="round" stroke-linejoin="round" />
          </svg>
        </div>
        <!-- Shield (left) -->
        <div class="absolute left-[15%] top-[65%] flex h-14 w-14 -translate-x-1/2 -translate-y-1/2 items-center justify-center rounded-lg bg-white shadow-lg">
          <svg class="h-6 w-6" viewBox="0 0 24 24" fill="none" stroke="#F2C744" stroke-width="1.8" aria-hidden="true">
            <path d="M12 3l7 3v5c0 4.5-3 8.5-7 10-4-1.5-7-5.5-7-10V6l7-3z" stroke-linejoin="round" />
            <path d="M9 12l2 2 4-4" stroke-linecap="round" stroke-linejoin="round" />
          </svg>
        </div>
        <!-- Lock (right) -->
        <div class="absolute left-[85%] top-[65%] flex h-14 w-14 -translate-x-1/2 -translate-y-1/2 items-center justify-center rounded-lg bg-white shadow-lg">
          <svg class="h-6 w-6" viewBox="0 0 24 24" fill="none" stroke="#4F9CF9" stroke-width="1.8" aria-hidden="true">
            <rect x="5" y="10" width="14" height="10" rx="2" />
            <path d="M8 10V7a4 4 0 0 1 8 0v3M12 14v2.5" stroke-linecap="round" />
          </svg>
        </div>
        <!-- Center: whitepace logo in a dashed selection frame -->
        <div class="absolute left-1/2 top-[65%] -translate-x-1/2 -translate-y-1/2">
          <div class="flex h-20 w-20 items-center justify-center rounded-md border border-dashed border-[#4F9CF9]/60 bg-white p-3">
            <img src="/Logo Icon.png" alt="whitepace" class="h-10 w-10 object-contain" />
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===================== FAVORITE APPS ===================== -->
  <!--
    Navy section: app-icon cluster (left) | copy (right).
    Decorative wave lines echo the hero; icons float in white circles around
    the whitepace mark on two dashed orbit rings.
  -->
  <section class="relative overflow-hidden bg-[#043873] text-white">
    <!-- Decorative flowing wave lines (right edge, purely visual). -->
    <svg
      class="pointer-events-none absolute inset-0 h-full w-full opacity-20"
      viewBox="0 0 1440 500"
      preserveAspectRatio="xMidYMid slice"
      fill="none"
      aria-hidden="true"
    >
      <g stroke="#5B84B8" stroke-width="1">
        <path v-for="i in 14" :key="i"
          :d="`M 900 ${-40 + i * 14} C 1100 ${120 + i * 18}, 1180 ${380 - i * 8}, 1500 ${240 + i * 16}`" />
      </g>
    </svg>

    <div class="relative mx-auto grid max-w-7xl items-center gap-12 px-6 py-20 lg:grid-cols-2 lg:gap-16 lg:px-10 lg:py-24">
      <!-- App-icon cluster -->
      <div class="relative mx-auto aspect-square w-full max-w-md">
        <!-- Dashed orbit rings, centred with the whitepace mark. -->
        <div class="absolute left-[44%] top-1/2 h-[76%] w-[76%] -translate-x-1/2 -translate-y-1/2 rounded-full border border-dashed border-[#7BA8D9]/50" aria-hidden="true"></div>
        <div class="absolute left-[44%] top-1/2 h-[44%] w-[44%] -translate-x-1/2 -translate-y-1/2 rounded-full border border-dashed border-[#7BA8D9]/50" aria-hidden="true"></div>

        <!-- Centre: whitepace mark (largest circle). -->
        <div class="absolute left-[44%] top-1/2 flex h-20 w-20 -translate-x-1/2 -translate-y-1/2 items-center justify-center rounded-full bg-white shadow-lg">
          <img src="/Logo Icon.png" alt="whitepace" class="h-9 w-9 object-contain" />
        </div>

        <!-- Surrounding app icons in white circles. -->
        <div
          v-for="app in appIcons"
          :key="app.alt"
          class="absolute flex -translate-x-1/2 -translate-y-1/2 items-center justify-center rounded-full bg-white shadow-lg"
          :class="app.size === 'lg' ? 'h-16 w-16' : 'h-14 w-14'"
          :style="{ left: app.left, top: app.top }"
        >
          <img :src="app.src" :alt="app.alt" class="h-6 w-6 object-contain" />
        </div>
      </div>

      <!-- Copy column -->
      <div class="max-w-xl text-center lg:text-left">
        <h2 class="text-4xl font-bold leading-tight sm:text-5xl">
          Work with Your Favorite Apps Using whitepace
        </h2>
        <p class="mx-auto mt-6 max-w-md text-sm leading-relaxed text-blue-100 lg:mx-0">
          Whitepace teams up with your favorite software. Integrate with over
          1000+ apps with Zapier to have all the tools you need for your project
          success.
        </p>
        <a
          href="#"
          class="mt-8 inline-flex items-center gap-2 rounded-md bg-[#4F9CF9] px-6 py-3 text-sm font-medium text-white"
        >
          Read more
          <span aria-hidden="true">→</span>
        </a>
      </div>
    </div>
  </section>

  <!-- ===================== TESTIMONIALS ===================== -->
  <!--
    White section: centered heading + three testimonial cards.
    Card 1 is light, cards 2-3 are inverted blue (per the mockup).
  -->
  <section class="bg-white text-[#212529]">
    <div class="mx-auto max-w-7xl px-6 py-20 lg:px-10 lg:py-24">
      <h2 class="text-center text-4xl font-bold leading-tight sm:text-5xl">
        What Our Clients
        <span class="relative inline-block">
          <span class="relative z-10">Says</span>
          <img src="/Element.png" class="absolute -bottom-2 left-[-6%] z-0 w-[112%] max-w-none" aria-hidden="true" alt="" />
        </span>
      </h2>

      <div class="mt-16 grid gap-8 md:grid-cols-2 lg:grid-cols-3">
        <figure
          v-for="(t, i) in testimonials"
          :key="i"
          :class="[
            'flex flex-col rounded-lg p-8 shadow-xl',
            t.light ? 'bg-white text-[#212529]' : 'bg-[#4F9CF9] text-white',
          ]"
        >
          <!-- Oversized opening quote mark. -->
          <span
            class="font-serif text-7xl font-bold leading-none"
            :class="t.light ? 'text-[#043873]' : 'text-white'"
            aria-hidden="true"
          >&ldquo;</span>

          <blockquote
            class="mt-4 border-b pb-8 text-sm leading-relaxed"
            :class="t.light ? 'border-gray-300 text-gray-600' : 'border-white/60 text-blue-50'"
          >
            {{ t.quote }}
          </blockquote>

          <figcaption class="mt-8 flex items-center gap-5">
            <img :src="t.avatar" :alt="t.name" class="h-14 w-14 rounded-full object-cover" />
            <div>
              <p class="text-base font-semibold" :class="t.light ? 'text-[#212529]' : 'text-white'">
                {{ t.name }}
              </p>
              <p class="mt-1 text-xs" :class="t.light ? 'text-gray-500' : 'text-blue-50'">
                {{ t.role }}
              </p>
            </div>
          </figcaption>
        </figure>
      </div>
    </div>
  </section>

  <!-- ===================== FOOTER ===================== -->
  <!--
    Deep navy footer. Two visual blocks:
      1. Centered CTA ("Try Whitepace today") with platform icons.
      2. Link columns + brand blurb, then a bottom legal/social bar.
  -->
  <footer class="bg-[#043873] text-white">
    <div class="mx-auto max-w-7xl px-6 lg:px-10">
      <!-- Centered CTA block -->
      <div class="mx-auto max-w-xl py-16 text-center lg:py-20">
        <h2 class="text-4xl font-bold leading-tight sm:text-5xl">Try Whitepace today</h2>
        <p class="mt-6 text-sm leading-relaxed text-blue-100">
          Get started for free.<br />
          Add your whole team as your needs grow.
        </p>
        <a
          href="#"
          class="mt-8 inline-flex items-center gap-2 rounded-md bg-[#4F9CF9] px-6 py-3 text-sm font-medium text-white"
        >
          Try Taskey free
          <span aria-hidden="true">→</span>
        </a>
        <p class="mt-8 text-sm text-white">On a big team? Contact sales</p>

        <!-- Platform icons: Apple, Windows, Android -->
        <div class="mt-6 flex items-center justify-center gap-8 text-white">
          <!-- Apple -->
          <svg class="h-7 w-7" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
            <path d="M17.05 12.54c-.03-2.68 2.19-3.97 2.29-4.03-1.25-1.83-3.2-2.08-3.89-2.11-1.65-.17-3.23.97-4.07.97-.84 0-2.13-.95-3.5-.92-1.8.03-3.46 1.05-4.39 2.66-1.87 3.25-.48 8.06 1.34 10.7.89 1.29 1.95 2.74 3.34 2.69 1.34-.05 1.85-.87 3.47-.87 1.62 0 2.08.87 3.5.84 1.44-.03 2.36-1.32 3.24-2.62 1.02-1.5 1.44-2.95 1.46-3.03-.03-.01-2.8-1.08-2.83-4.25zM14.4 4.57c.74-.9 1.24-2.15 1.1-3.4-1.07.05-2.36.72-3.13 1.62-.69.79-1.29 2.05-1.13 3.26 1.19.09 2.42-.6 3.16-1.48z" />
          </svg>
          <!-- Windows -->
          <svg class="h-7 w-7" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
            <path d="M3 5.5l7.5-1.03v7.2H3V5.5zm0 13l7.5 1.03v-7.1H3v6.07zM11.3 4.35L21 3v8.67h-9.7V4.35zM21 12.67V21l-9.7-1.35v-6.98H21z" />
          </svg>
          <!-- Android -->
          <svg class="h-7 w-7" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
            <path d="M17.6 9.48l1.84-3.18a.4.4 0 0 0-.69-.4l-1.87 3.23A11.4 11.4 0 0 0 12 8.1c-1.75 0-3.4.4-4.88 1.03L5.25 5.9a.4.4 0 1 0-.69.4L6.4 9.48A11.24 11.24 0 0 0 1 18.5h22a11.24 11.24 0 0 0-5.4-9.02zM7 15.25a1 1 0 1 1 0-2 1 1 0 0 1 0 2zm10 0a1 1 0 1 1 0-2 1 1 0 0 1 0 2z" />
          </svg>
        </div>
      </div>

      <!-- Links + brand -->
      <div class="grid gap-10 border-t border-white/10 py-14 sm:grid-cols-2 lg:grid-cols-5">
        <!-- Brand blurb -->
        <div class="lg:col-span-2">
          <div class="flex items-center gap-2">
            <img src="/Logo.png" alt="whitepace" class="h-7 w-auto" />
          </div>
          <p class="mt-5 max-w-xs text-sm leading-relaxed text-blue-100">
            whitepace was created for the new ways we live and work. We make a
            better workspace around the world
          </p>
        </div>

        <!-- Link columns (data-driven) -->
        <div v-for="col in footerCols" :key="col.title">
          <h3 class="text-base font-semibold">{{ col.title }}</h3>
          <ul class="mt-5 space-y-3">
            <li v-for="link in col.links" :key="link">
              <a href="#" class="text-sm text-blue-100 hover:text-white">{{ link }}</a>
            </li>
          </ul>
        </div>
      </div>

      <!-- Bottom bar: language + legal (left), social (right). Stacks on mobile. -->
      <div class="flex flex-col items-center gap-6 border-t border-white/10 py-6 text-sm text-blue-100 md:flex-row md:justify-between">
        <div class="flex flex-wrap items-center justify-center gap-6">
          <span class="inline-flex items-center gap-1">
            <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
              <circle cx="12" cy="12" r="9" /><path d="M3 12h18M12 3a15 15 0 0 1 0 18M12 3a15 15 0 0 0 0 18" />
            </svg>
            English
            <span aria-hidden="true">⌄</span>
          </span>
          <a href="#" class="hover:text-white">Terms &amp; privacy</a>
          <a href="#" class="hover:text-white">Security</a>
          <a href="#" class="hover:text-white">Status</a>
          <span>©2021 Whitepace LLC.</span>
        </div>

        <!-- Social icons -->
        <div class="flex items-center gap-5">
          <!-- Facebook -->
          <a href="#" aria-label="Facebook" class="hover:text-white">
            <svg class="h-4 w-4" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
              <path d="M14 8.5V6.8c0-.7.5-1 1.1-1H16.5V3h-2.3c-2.3 0-3.7 1.4-3.7 3.6v1.9H8.5V11h2V21h3v-10h2.2l.4-2.5H14z" />
            </svg>
          </a>
          <!-- X (Twitter) -->
          <a href="#" aria-label="X" class="hover:text-white">
            <svg class="h-4 w-4" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
              <path d="M17.5 3h3l-6.55 7.48L21.8 21h-6.02l-4.72-6.17L5.6 21H2.6l7.02-8.02L2.2 3h6.17l4.27 5.64L17.5 3zm-1.05 16.2h1.67L7.6 4.7H5.8l10.65 14.5z" />
            </svg>
          </a>
          <!-- LinkedIn -->
          <a href="#" aria-label="LinkedIn" class="hover:text-white">
            <svg class="h-4 w-4" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
              <path d="M6.94 5a1.94 1.94 0 1 1-3.88 0 1.94 1.94 0 0 1 3.88 0zM3.3 8.5h3.3V21H3.3V8.5zM9.4 8.5h3.16v1.7h.05c.44-.83 1.5-1.7 3.1-1.7 3.32 0 3.93 2.18 3.93 5.02V21h-3.3v-5.5c0-1.3-.02-3-1.82-3-1.83 0-2.1 1.42-2.1 2.9V21H9.4V8.5z" />
            </svg>
          </a>
        </div>
      </div>
    </div>
  </footer>
</template>

<style scoped>
/* Navbar entrance: slide down + fade from above the viewport. */
@keyframes slide-down {
  from {
    transform: translateY(-100%);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.animate-slide-down {
  animation: slide-down 0.6s ease-out both;
}

/* Mobile menu collapse transition. */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
