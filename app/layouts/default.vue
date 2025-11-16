<template>
  <div>
    <nav class="bg-gray-900 text-white p-4 flex gap-6">
      <a href="/" class="hover:text-yellow-400">Home</a>
      <a href="/services" class="hover:text-yellow-400">Services</a>
      <a href="/contact" class="hover:text-yellow-400">Contact</a>
    </nav>

    <main>
      <slot />
    </main>

    <footer class="bg-gray-100 text-gray-600 py-10 mt-20 text-center border-t">
      <p class="text-lg font-semibold text-gray-700">Relax Palace Massage</p>
      <p class="mt-1">123 Bellaire Blvd, Houston, TX</p>
      <p class="mt-1">Open daily: 10 AM – 10 PM</p>
      <p class="mt-1">Phone: (555) 888-9999</p>

      <p class="mt-6 text-sm text-gray-500">
        © 2025 Relax Palace Massage — All Rights Reserved
      </p>
    </footer>
  </div>
</template>
