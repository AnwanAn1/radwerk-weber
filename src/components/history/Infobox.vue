<script setup>
import { ref, computed } from "vue";

const props = defineProps({
  infobox: {
    type: Object,
    required: true,
  },
});

// Aktuelle Auswahl der Buttons; standardmäßig ist der erste Button ausgewählt
const selected = ref(1);

// ermittelt abhängig von der Auswahl die anzuzeigende Information
const activeInfo = computed(() =>
  selected.value === 1 ? props.infobox.first : props.infobox.second,
);
</script>

<template>
  <div class="rounded-xl bg-black/20 px-3 py-5 lg:p-10">
    <!-- Überschrift der Infobox -->
    <h3 class="pb-5">{{ infobox.title }}</h3>

    <div class="grid grid-cols-2 items-center justify-items-center gap-5 lg:grid-cols-4">
      <!-- Auswahl der ersten Information-->
      <button
        @click="selected = 1"
        :aria-pressed="selected === 1"
        :class="[selected === 1 ? 'border-terrakotta w-full border-4' : 'w-4/5 border-transparent']"
        class="aspect-square cursor-pointer transition-all duration-500 ease-in-out"
      >
        <img
          :src="infobox.first.image.path"
          :alt="infobox.first.image.alt"
          class="h-full w-full object-cover"
        />
      </button>

      <!-- Auswahl der zweiten Information -->
      <button
        @click="selected = 2"
        :aria-pressed="selected === 2"
        :class="[selected === 2 ? 'border-terrakotta w-full border-4' : 'w-4/5 border-transparent']"
        class="aspect-square cursor-pointer transition-all duration-500 ease-in-out"
      >
        <img
          :src="infobox.second.image.path"
          :alt="infobox.second.image.alt"
          class="h-full w-full object-cover"
        />
      </button>

      <div class="col-span-2 self-start">
        <h4 class="pb-2.5">{{ activeInfo.subtitle }}</h4>
        <p>{{ activeInfo.text }}</p>
      </div>
    </div>
  </div>
</template>

<style lang="css" scoped></style>
