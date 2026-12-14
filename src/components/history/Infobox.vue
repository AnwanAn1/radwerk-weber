<script setup>
import { ref } from "vue";

const selected = ref(1);

defineProps(["infobox"]);
</script>

<template>
  <div class="bg-black/20 px-3 py-5 lg:p-10 rounded-xl">
    <h3 class="pb-5">{{ infobox.title }}</h3>
    <div class="grid grid-cols-2 lg:grid-cols-4 gap-5 justify-items-center items-center">
      <button
        @click="selected = 1"
        :class="[selected === 1 ? 'w-full border-4 border-terrakotta' : 'w-4/5 border-transparent']"
        class="transition-all duration-500 ease-in-out aspect-square cursor-pointer"
      >
        <img :src="infobox.first.image" class="w-full h-full object-cover" />
      </button>

      <button
        @click="selected = 2"
        :class="[selected === 2 ? 'w-full border-4 border-terrakotta' : 'w-4/5 border-transparent']"
        class="transition-width duration-500 ease-in-out aspect-square cursor-pointer"
      >
        <img :src="infobox.second.image" class="w-full h-full object-cover" />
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
