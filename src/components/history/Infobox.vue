<script setup>
import { ref } from "vue";

const selected = ref(1);

defineProps(["infobox"]);
</script>

<template>
  <div class="rounded-xl bg-black/20 px-3 py-5 lg:p-10">
    <h3 class="pb-5">{{ infobox.title }}</h3>
    <div class="grid grid-cols-2 items-center justify-items-center gap-5 lg:grid-cols-4">
      <button
        @click="selected = 1"
        :class="[selected === 1 ? 'border-terrakotta w-full border-4' : 'w-4/5 border-transparent']"
        class="aspect-square cursor-pointer transition-all duration-500 ease-in-out"
      >
        <img :src="infobox.first.image" class="h-full w-full object-cover" />
      </button>

      <button
        @click="selected = 2"
        :class="[selected === 2 ? 'border-terrakotta w-full border-4' : 'w-4/5 border-transparent']"
        class="transition-width aspect-square cursor-pointer duration-500 ease-in-out"
      >
        <img :src="infobox.second.image" class="h-full w-full object-cover" />
      </button>

      <div class="col-span-2 self-start" v-if="selected == 1">
        <h4 class="pb-2.5">{{ infobox.first.subtitle }}</h4>
        <p>{{ infobox.first.text }}</p>
      </div>
      <div class="col-span-2 self-start" v-else>
        <h4 class="pb-2.5">{{ infobox.second.subtitle }}</h4>
        <p>{{ infobox.second.text }}</p>
      </div>
    </div>
  </div>
</template>

<style lang="css" scoped></style>
