<script setup>
import Milestone from "../history/Milestone.vue";
import Infobox from "../history/Infobox.vue";
import Quiz from "../history/Quiz.vue";
import Timeline from "../history/Timeline.vue";

import milestonesData from "@/data/milestonesdata.js";
import infoboxData from "@/data/infoboxdata.js";
import quizData from "@/data/quizdata.js";
</script>

<template>
  <div>
    <!-- chronologische Unternehmensgeschichte inklusive Infoboxen und Quizfragen -->
    <div class="flex flex-col gap-30 px-3 md:px-10">
      <!-- Platzhalter für Sticky-Timeline -->
      <div class="h-30"></div>

      <Milestone :milestone="milestonesData[1989_0]" id="ms1" />

      <Infobox :infobox="infoboxData.schaltung" />

      <Milestone :milestone="milestonesData[1994_0]" id="ms2" />
      <Milestone :milestone="milestonesData[1994_1]" />
      <Milestone :milestone="milestonesData[1994_2]" />

      <Quiz :quiz="quizData.rahmen" />

      <Milestone :milestone="milestonesData[2006_0]" id="ms3" />

      <Infobox :infobox="infoboxData.bremsen" />

      <Milestone :milestone="milestonesData[2013_0]" id="ms4" />
      <Milestone :milestone="milestonesData[2013_1]" />

      <Milestone :milestone="milestonesData[2019_0]" id="ms5" />

      <Quiz :quiz="quizData.leihrad" />

      <Milestone :milestone="milestonesData[2026_0]" id="ms6" />
    </div>

    <!-- Navigation entlang der Zeitachse -->
    <Timeline />
  </div>
</template>

<style lang="css" scoped></style>
