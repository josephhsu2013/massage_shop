<script setup>
const route = useRoute();
const slug = route.params.slug;

const details = {
  swedish: {
    name: "Swedish Massage",
    description:
      "A gentle full-body massage promoting relaxation and circulation.",
    price: "$85 / 60 min",
    image: "https://images.pexels.com/photos/3757952/pexels-photo-3757952.jpeg",
  },
  "deep-tissue": {
    name: "Deep Tissue Massage",
    description:
      "Targets deeper layers of muscle to relieve chronic pain and tension.",
    price: "$110 / 60 min",
    image: "https://images.pexels.com/photos/4506205/pexels-photo-4506205.jpeg",
  },
  "hot-stone": {
    name: "Hot Stone Massage",
    description: "Heated stones melt away tension and improve blood flow.",
    price: "$120 / 75 min",
    image: "https://images.pexels.com/photos/5240677/pexels-photo-5240677.jpeg",
  },
};

const info = details[slug];

useSeoMeta({
  title: info ? `${info.name} - Relax Palace Massage` : "Service Not Found",
  description: info?.description || "Service not found",
});
</script>

<template>
  <section class="max-w-3xl mx-auto mt-10 space-y-6">
    <h1 class="text-3xl font-bold text-gray-800 text-center">
      {{ info.name }}
    </h1>

    <img
      v-if="info.image"
      :src="info.image"
      class="w-full h-60 object-cover rounded shadow md:h-80"
    />

    <p class="text-gray-600 text-lg">
      {{ info.description }}
    </p>

    <p class="text-xl font-semibold text-gray-800">Price: {{ info.price }}</p>

    <a
      href="/services"
      class="inline-block mt-4 bg-gray-900 text-white px-4 py-2 rounded hover:bg-gray-700"
    >
      ← Back to Services
    </a>
  </section>
</template>
