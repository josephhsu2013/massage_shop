<script setup>
useSeoMeta({
  title: "Massage Services - Relax Palace Massage",
  description:
    "Browse our massage services: Swedish, Deep Tissue, and Hot Stone massages.",
});

const services = [
  {
    name: "Swedish Massage",
    slug: "swedish",
    price: "$85 / 60 min",
    image: "https://images.pexels.com/photos/3757952/pexels-photo-3757952.jpeg",
  },
  {
    name: "Deep Tissue Massage",
    slug: "deep-tissue",
    price: "$110 / 60 min",
    image: "https://images.pexels.com/photos/4506205/pexels-photo-4506205.jpeg",
  },
  {
    name: "Hot Stone Massage",
    slug: "hot-stone",
    price: "$120 / 75 min",
    image: "https://images.pexels.com/photos/5240677/pexels-photo-5240677.jpeg",
  },
];
</script>

<template>
  <section class="mt-10 space-y-8">
    <h1 class="text-3xl font-bold text-gray-800 text-center">
      Massage Services
    </h1>

    <ul class="max-w-4xl mx-auto grid gap-10 md:grid-cols-2">
      <li
        v-for="s in services"
        :key="s.slug"
        class="border rounded-lg shadow hover:shadow-lg transition p-5 space-y-4"
      >
        <img :src="s.image" alt="" class="w-full h-60 object-cover rounded" />
        <h2 class="text-2xl font-semibold text-gray-800">{{ s.name }}</h2>
        <p class="text-gray-600">{{ s.price }}</p>
        <a
          :href="`/services/${s.slug}`"
          class="inline-block bg-gray-900 text-white px-4 py-2 rounded hover:bg-gray-700"
        >
          View Details
        </a>
      </li>
    </ul>
  </section>
</template>
