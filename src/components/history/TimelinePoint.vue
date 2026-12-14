<script setup>
defineProps({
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
    class="relative point w-2.5 h-2.5 rounded-full shrink-0"
    :class="isActive ? 'bg-terrakotta text-terrakotta' : 'bg-winered-dark text-winered-dark'"
  >
    <span class="absolute top-3 left-1/2 -translate-x-1/2 text-[16px] font-bold"
      ><slot>Jahr</slot></span
    >
  </a>
  <div v-if="!lastElement" class="h-0.5 bg-winered-dark flex-1"></div>
</template>

<style lang="css" scoped></style>
