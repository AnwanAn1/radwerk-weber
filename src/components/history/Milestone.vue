<script setup>
const props = defineProps({
  milestone: {
    type: Object,
    required: true,
  },
});
</script>

<template>
  <div :class="{ 'milestone pt-[15%]': milestone.year }" class="overflow-x-clip">
    <!-- Jahreszahl -->
    <div class="md:pb-5">
      <h2 class="milestone-year">{{ milestone.year }}</h2>
    </div>

    <!-- Bild und Beschreibung -->
    <div class="md:grid md:grid-cols-2 md:gap-5">
      <img
        class="animate-edges origin-center self-end object-cover py-3.5 md:row-span-2 md:aspect-5/3 md:origin-left md:py-0"
        :src="milestone.image.path"
        :alt="milestone.image.alt"
      />
      <h3 class="pb-2.5 md:pb-0">{{ milestone.title }}</h3>
      <p class="self-end">{{ milestone.text }}</p>
    </div>
  </div>
</template>

<style scoped>
/* Scroll-Animation der Jahreszahl */
.milestone-year {
  scale: 4;
  transform-origin: left bottom;

  animation: scaling-down linear forwards;
  animation-timeline: view();
  animation-range: 30% contain 80%;
}

@keyframes scaling-down {
  from {
    scale: 4;
  }
  to {
    scale: 1;
  }
}

/* Deaktivierung der Animation bei entsprechender Nutzereinstellung */
@media (prefers-reduced-motion: reduce) {
  .milestone-year {
    animation: none;
    scale: 1;
  }
}
</style>
