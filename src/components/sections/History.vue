<script setup>
import Milestone from "../history/Milestone.vue";
import Infobox from "../history/Infobox.vue";
import Quiz from "../history/Quiz.vue";
import Timeline from "../history/Timeline.vue";

import milestonesdata from "@/data/milestonesdata.js";
import infoboxdata from "@/data/infoboxdata.js";
import quizdata from "@/data/quizdata.js";
</script>

<template>
  <div>
    <div class="flex flex-col gap-30 px-3 md:px-10">
      <!-- Platzhalter für Sticky-Timeline -->
      <div class="h-30"></div>
      <Milestone :milestone="milestonesdata[1989_0]" id="ms1" />
      <Infobox :infobox="infoboxdata.schaltung" />
      <Milestone :milestone="milestonesdata[1994_0]" id="ms2" />
      <Milestone :milestone="milestonesdata[1994_1]" />
      <Milestone :milestone="milestonesdata[1994_2]" />
      <Quiz :quiz="quizdata.rahmen" />
      <Milestone :milestone="milestonesdata[2006_0]" id="ms3" />
      <Infobox :infobox="infoboxdata.bremsen" />
      <Milestone :milestone="milestonesdata[2013_0]" id="ms4" />
      <Milestone :milestone="milestonesdata[2013_1]" />
      <Milestone :milestone="milestonesdata[2019_0]" id="ms5" />
      <Quiz :quiz="quizdata.leihrad" />
      <Milestone :milestone="milestonesdata[2026_0]" id="ms6" />
    </div>
    <Timeline />
  </div>
</template>

<style lang="css" scoped></style>
