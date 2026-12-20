<script setup>
import { ref } from "vue";

const props = defineProps({
  quiz: {
    type: Object,
    required: true,
  },
});
// speichert Index der ausgewählten Antwort
const selectedAnswer = ref(null);
</script>

<template>
  <div class="flex flex-col gap-5 rounded-xl bg-black/20 px-3 py-5 lg:gap-10 lg:p-10">
    <!-- Quizfrage -->
    <h4>{{ quiz.question }}</h4>

    <!-- Antwortmöglichkeiten -->
    <div class="z-1 flex flex-col gap-3 md:flex-row">
      <button
        v-for="(answer, index) in quiz.answers"
        class="w-full rounded-sm border border-black/20 px-3 py-2"
        :class="{
          // Hover-Effekt, wenn noch keine Antwort ausgewählt
          'hover:bg-terrakotta/20': selectedAnswer === null,
          // richtige Antwort wird nach Auswahl grün hervorgehoben
          'bg-sage-green': selectedAnswer !== null && index === quiz.correctAnswer,
          // falsch ausgewählte Antwort wird rot eingefärbt
          'bg-winered': index === selectedAnswer && index !== quiz.correctAnswer,
          // ausgewählter Button erhält einen dickeren Rand
          'border-3 border-black/40': index === selectedAnswer,
        }"
        :disabled="selectedAnswer !== null"
        aria-pressed="selectedAnswer === index"
        @click="selectedAnswer = index"
      >
        {{ answer }}
      </button>
    </div>

    <!-- Erklärung wird nach Antwortauswahl eingeblendet -->
    <Transition name="quizInfo">
      <div v-if="selectedAnswer !== null" class="grid gap-5 lg:grid-cols-2" aria-live="polite">
        <p class="self-end">{{ quiz.info }}</p>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
/* Animation beim Einblenden der Erklärung */
.quizInfo-enter-active {
  transition:
    opacity 1s ease,
    transform 0.5s ease;
}
/* Startzustand: transparent und nach oben verschoben */
.quizInfo-enter-from {
  opacity: 0;
  transform: translateY(-50%);
}
</style>
