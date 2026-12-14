<script setup>
import { ref } from "vue";

const answerSelected = ref(false);
const selectedAnswer = ref(null);

function handleSelection(index) {
  answerSelected.value = true;
  selectedAnswer.value = index;
}

defineProps(["quiz"]);
</script>

<template>
  <div class="bg-black/20 px-3 py-5 lg:p-10 rounded-xl flex flex-col gap-5 lg:gap-10">
    <h4>{{ quiz.question }}</h4>
    <div class="flex flex-col gap-3 md:flex-row">
      <button
        v-for="(answer, index) in quiz.answers"
        class="border border-black/20 py-2 px-3 rounded-sm w-full"
        :class="{
          'hover:bg-terrakotta/20': !answerSelected,
          'bg-terrakotta': answerSelected && index === quiz.correctAnswer,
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
      <img v-if="quiz.image" :src="quiz.image" />
    </div>
  </div>
</template>

<style lang="css" scoped></style>
