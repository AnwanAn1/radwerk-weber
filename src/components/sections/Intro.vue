<script setup></script>

<template>
  <!-- Einstiegsbereich mit Hintergrundvideo und überlagerter Überschrift -->
  <div class="relative h-184 w-full xl:h-211">
    <video
      class="h-full w-full object-cover"
      id="intro-video"
      autoplay
      muted
      loop
      playsinline
      poster="/videos/rad_intro_fallback.webp"
      aria-hidden="true"
    >
      <source src="/videos/rad_intro.webm" type="video/webm" />
    </video>
    <img
      id="intro-fallback"
      class="hidden h-full w-full object-cover"
      src="/videos/rad_intro_fallback.webp"
    />
    <h1 class="absolute bottom-0 w-full px-3 py-10 text-right xl:px-10">Unsere Geschichte</h1>
  </div>

  <!-- Abschnitt mit historischem Werkstattbild und Überschrift -->
  <div class="grid grid-cols-1 items-end gap-2.5 px-10 py-10 lg:grid-cols-2 lg:gap-10">
    <img
      class="animate-edges lg:order-2"
      src="/images/intro/werkstatt_alt.webp"
      alt="Bild der ursprünglichen Fahrradwerkstatt"
    />
    <h2 class="text-right lg:order-1 lg:py-10">von der kleinen Reparatur<wbr />werkstatt</h2>
  </div>

  <!-- Großflächiger Bildabschnitt mit überlagerter Überschrift -->
  <div class="relative h-250 xl:h-full">
    <img
      class="animate-edges h-full w-full object-cover"
      src="/images/intro/werkstatt_neu.webp"
      alt="Bild des heutigen Fahrradgeschäfts"
    />
    <div class="absolute inset-x-0 bottom-0 grid-cols-4 gap-5 px-3 py-10 text-right xl:grid">
      <h1 class="col-span-3 col-start-2 text-right xl:text-left">
        zum modernen Fahrradfach<wbr />geschäft
      </h1>
    </div>
  </div>

  <h2 class="appear px-3 pt-60 text-center">Geh mit uns auf die Reise...</h2>
</template>

<style lang="css" scoped>
/* Scrollgesteuertes Einblenden der Überschrift */
.appear {
  opacity: 0;
  animation: appear linear forwards;
  animation-timeline: view();
  animation-range: 30% 60%;
}

@keyframes appear {
  to {
    opacity: 1;
  }
}
/* Anzeige des Fallback-Bildes statt Video bei entsprechender Nutzereinstellung */
@media (prefers-reduced-motion: reduce) {
  #intro-video {
    display: none;
  }
  #intro-fallback {
    display: block;
  }
}
</style>
