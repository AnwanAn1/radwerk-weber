<script setup>
import { ref } from "vue";

const props = defineProps({
  quiz: {
    type: Object,
    required: true,
  },
});
const answerSelected = ref(false);
const selectedAnswer = ref(null);

function handleSelection(index) {
  answerSelected.value = true;
  selectedAnswer.value = index;
}
</script>

<template>
  <div class="flex flex-col gap-5 rounded-xl bg-black/20 px-3 py-5 lg:gap-10 lg:p-10">
    <h4>{{ quiz.question }}</h4>
    <div class="flex flex-col gap-3 md:flex-row">
      <button
        v-for="(answer, index) in quiz.answers"
        class="w-full rounded-sm border border-black/20 px-3 py-2"
        :class="{
          'hover:bg-terrakotta/20': !answerSelected,
          'bg-sage-green': answerSelected && index === quiz.correctAnswer,
          'bg-winered': index === selectedAnswer && index !== quiz.correctAnswer,
          'border-3 border-black/40': index === selectedAnswer,
        }"
        :disabled="answerSelected"
        @click="handleSelection(index)"
      >
        {{ answer }}
      </button>
    </div>
    <div v-if="answerSelected" class="grid gap-5 lg:grid-cols-2">
      <p class="self-end">{{ quiz.info }}</p>
    </div>
  </div>
</template>

<style lang="css" scoped></style>
