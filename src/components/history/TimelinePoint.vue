<script setup>
const props = defineProps({
  href: {
    type: String,
    default: "#",
  },
  isActive: {
    type: Boolean,
    default: false,
  },
  lastElement: {
    type: Boolean,
    default: false,
  },
});
</script>

<template>
  <a
    :href="href"
    :aria-current="isActive ? 'location' : undefined"
    class="point relative h-2.5 w-2.5 shrink-0 rounded-full"
    :class="isActive ? 'bg-terrakotta text-terrakotta' : 'bg-winered-dark text-winered-dark'"
  >
    <span class="absolute top-3 left-1/2 -translate-x-1/2 text-[16px] font-bold"
      ><slot>Jahr</slot></span
    >
  </a>
  <div v-if="!lastElement" class="bg-winered-dark h-0.5 flex-1"></div>
</template>

<style scoped></style>
