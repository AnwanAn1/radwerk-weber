<script setup></script>

<template>
  <div class="relative w-full h-184 xl:h-211">
    <video
      class="w-full h-full object-cover"
      autoplay
      muted
      loop
      poster="/videos/rad_intro_fallback.png"
    >
      <source src="/videos/rad_intro.webm" type="video/webm" />
    </video>
    <h1 class="absolute bottom-0 w-full text-right py-10 px-3 md:px-10">Unsere Geschichte</h1>
  </div>

  <div class="py-10 px-10 grid grid-cols-1 gap-2.5 lg:grid lg:grid-cols-2 items-end lg:gap-10">
    <img class="animate-edges lg:order-2" src="/images/intro/werkstatt_alt.jpg" />
    <h2 class="text-right lg:order-1 lg:py-10">von der kleinen Reparatur<wbr />werkstatt</h2>
  </div>

  <div class="relative h-250 xl:h-full">
    <img class="animate-edges h-full w-full object-cover" src="/images/intro/werkstatt_neu.jpg" />
    <div class="absolute inset-x-0 bottom-0 text-right py-10 px-3 md:grid grid-cols-4 gap-5">
      <h1 class="col-span-3 col-start-2 text-right md:text-left">
        zum modernem Fahrradfach<wbr />geschäft
      </h1>
    </div>
  </div>

  <h2 class="appear px-3 pt-60 text-center">Geh mit uns auf die Reise...</h2>
</template>

<style lang="css" scoped>
.animate-edges {
  animation: round-edges linear forwards;
  animation-timeline: view();
  animation-range: 0% contain 100%;
}

@keyframes round-edges {
  0% {
    border-radius: 50px 50px 50px 50px;
    scale: 0.8;
  }
  100% {
    border-radius: 0 0 0 0;
    scale: 1;
  }
}

.appear {
  opacity: 0;
  animation: appear linear forwards;
  animation-timeline: view();
  animation-range: 30% 60%;
}

@keyframes appear {
  0% {
    opacity: 0;
  }
  100% {
    opacity: 1;
  }
}
</style>
