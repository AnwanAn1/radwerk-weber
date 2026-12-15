<script setup>
defineProps(["milestone"]);
</script>

<!-- breakpoint 768px - md -->
<template>
  <div :class="{ 'milestone pt-[15%]': milestone.year }" class="overflow-x-clip">
    <div class="md:pb-5">
      <h2 class="milestone-year">{{ milestone.year }}</h2>
    </div>

    <div class="gap-5 md:grid md:grid-cols-2">
      <img
        class="row-span-2 w-full origin-center self-end object-cover py-3.5 md:aspect-5/3 md:origin-left md:py-0"
        v-bind:src="milestone.image"
      />
      <h3 class="pb-2.5 md:pb-0">{{ milestone.title }}</h3>
      <p class="self-end">{{ milestone.text }}</p>
    </div>
  </div>
</template>

<style lang="css" scoped>
.milestone-year {
  scale: 4;
  transform-origin: left bottom;

  animation: scaling-down linear forwards;
  animation-timeline: view();
  animation-range: 30% 80%;
}

@keyframes scaling-down {
  0% {
    scale: 4;
  }
  100% {
    scale: 1;
  }
}
img {
  animation: round-edges linear forwards;
  animation-timeline: view();
  animation-range: 0% contain 100%;
}
@keyframes round-edges {
  0% {
    border-radius: 60px;
    scale: 0.8;
  }
  100% {
    border-radius: 0;
    scale: 1;
  }
}
</style>
