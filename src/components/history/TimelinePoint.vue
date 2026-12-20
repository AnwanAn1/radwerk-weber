<script setup>
const props = defineProps({
  // Ziel des Links zum entsprechenden Meilenstein-Abschnitt
  href: {
    type: String,
    default: "#",
  },
  // gibt an, ob Zeitpunkt aktuell aktiv ist
  isActive: {
    type: Boolean,
    default: false,
  },
  // kennzeichnet letzten Zeitpunkt der Timeline
  lastElement: {
    type: Boolean,
    default: false,
  },
});
</script>

<template>
  <!-- Zeitpunkt mit Link und Hervorhebung des aktiven Zeitpunkts-->
  <a
    :href="href"
    :aria-current="isActive ? 'location' : undefined"
    class="point relative h-2.5 w-2.5 shrink-0 rounded-full"
    :class="isActive ? 'bg-terrakotta text-terrakotta' : 'bg-winered-dark text-winered-dark'"
  >
    <!-- Jahreszahl unterhalb des Zeitpunkts -->
    <span class="absolute top-3 left-1/2 -translate-x-1/2 text-[16px] font-bold">
      <slot>Jahr</slot>
    </span>
  </a>
  <!-- Verbindungslinie zum nächsten Zeitpunkt; entfällt beim letzten Zeitpunkt -->
  <div v-if="!lastElement" class="bg-winered-dark h-0.5 flex-1"></div>
</template>

<style scoped></style>
