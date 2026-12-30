<script setup>
import { ref, onMounted, onUnmounted, useTemplateRef } from "vue";
import TimelinePoint from "./TimelinePoint.vue";

// horizontale Positionen der Zeitpunkte und vertikale Positionen der Meilensteine
const pointPositions = ref([]);
const milestonePositions = ref([]);

// Referenzen auf die Timeline und den scrollbaren Container
const timeline = useTemplateRef("timeline");
const timelineContainer = useTemplateRef("timelineContainer");

// Position des Fahrrad-Icons
const bikePosition = ref(null);

// aktuell aktiver Zeitpunkt
const activePoint = ref(0);

// Jahre der einzelnen Meilensteine
const years = [1989, 1994, 2006, 2013, 2019, 2026];

// ResizeObserver zur Überwachung von Größenveränderungen
let resizeObserver;

// ermittelt aktuelle Positionen aller Zeitpunkte und Meilensteine
function getPositions() {
  pointPositions.value = getPointPositions();
  milestonePositions.value = getMilestonePositions();
}

// ermittelt horizontale Positionen der Zeitpunkte in Prozent
function getPointPositions() {
  const timelineRect = timeline.value.getBoundingClientRect();
  const points = timeline.value.querySelectorAll(".point");
  const pointsRects = Array.from(points).map((point) => point.getBoundingClientRect());

  // bestimmt Mittelpunkt jedes Zeitpunkts relativ zum Zeitstrahl
  return pointsRects.map((pointRect) => {
    return ((pointRect.x - timelineRect.x + 0.5 * pointRect.width) * 100) / timelineRect.width;
  });
}

// ermittelt vertikalen Positionen der Meilensteine relativ zum Dokumentanfang
function getMilestonePositions() {
  const milestones = document.querySelectorAll(".milestone");
  const milestonesRects = Array.from(milestones).map((milestone) =>
    milestone.getBoundingClientRect(),
  );

  return milestonesRects.map((milestoneRect) => {
    return milestoneRect.y + window.scrollY;
  });
}

// scrollt ausgewählten Zeitpunkt horizontal in die Mitte des sichtbaren Bereichs
function scrollHorizontal(index) {
  const container = timelineContainer.value;

  // Berechnung der Zielposition unter Berücksichtigung der Containerbreite
  const targetPosition =
    pointPositions.value[index] - (container.clientWidth * 100) / container.scrollWidth / 2;

  container.scrollTo({
    left: (targetPosition / 100) * container.scrollWidth,
    behavior: "smooth",
  });
}

// reagiert auf vertikale Scrollbewegung und aktualisiert Position des Fahrrad-Icons auf dem Zeitstrahl
function handleScroll() {
  // Ermittlung der aktuellen Scrollposition (mit Offset von 1)
  const scrollY = window.scrollY + 1;

  // Zwischenspeicher für ermittelte Positionen
  const msPositions = milestonePositions.value;
  const pPositions = pointPositions.value;

  let index = 0;

  // Bestimmung des aktiven Zeitpunkts auf der Timeline anhand der vertikalen Scrollposition
  for (let i = 0; i < msPositions.length; i++) {
    if (scrollY >= msPositions[i]) {
      index = i;
    } else {
      break;
    }
  }

  // bei Wechsel Aktualisierung des aktiven Zeitpunkts im Zeitstrahl
  if (activePoint.value !== index) {
    activePoint.value = index;

    // horizontales Verschieben des aktiven Zeitpunkts in den sichtbaren Bereich
    if (index >= 1) {
      scrollHorizontal(index);
    }
  }

  // Zeitstrahl horizontal verschieben
  if (index >= 1) {
    scrollHorizontal(index);
  }

  // Berechnung der Fahrradposition

  // Fahrrad bleibt vor erstem Meilenstein am Anfang des Zeitstrahls
  if (scrollY <= msPositions[0]) {
    bikePosition.value = { left: `${pPositions[0]}%` };
    return;
  }
  // Fahrrad bleibt nach letztem Meilenstein am Ende des Zeitstrahls
  if (scrollY >= msPositions[msPositions.length - 1]) {
    bikePosition.value = { left: `${pPositions[pPositions.length - 1]}%` };
    return;
  }

  // Interpolation der Fahrradposition zwischen zwei Meilensteinen
  for (let i = 0; i < msPositions.length - 1; i++) {
    if (scrollY >= msPositions[i] && scrollY < msPositions[i + 1]) {
      // Ermittlung des Fortschritts zwischen den beiden Meilensteinen (0 bis 1)
      const progress = (scrollY - msPositions[i]) / (msPositions[i + 1] - msPositions[i]);

      // Berrechnung der entsprechenden horizontalen Position des Fahrrads
      const position = pPositions[i] + progress * (pPositions[i + 1] - pPositions[i]);

      bikePosition.value = { left: `${position}%` };
      break;
    }
  }
}

// nach Einbinden der Komponente
onMounted(() => {
  // Neuberechnung der Positionen und Aktualisierung des Zeitstrahls bei Größenänderungen
  resizeObserver = new ResizeObserver(() => {
    getPositions();
    handleScroll();
  });

  // Überwachung des main-Bereichs auf Größenänderungen
  resizeObserver.observe(document.querySelector("main"));

  // initiale Positionsberechnung und Aktualisierung
  getPositions();
  handleScroll();

  // Event-Listener für Scroll- und Resize-Events
  window.addEventListener("scroll", handleScroll, { passive: true });
  window.addEventListener("resize", getPositions);
});

// Entfernung von resizeObserver und Event-Listener bei Entfernugn der Komponente
onUnmounted(() => {
  resizeObserver.disconnect();

  window.removeEventListener("scroll", handleScroll);
  window.removeEventListener("resize", getPositions);
});
</script>

<template>
  <!-- Zeitstrahl am unteren Bildschirmrand fixiert; mit transparentem Farbverlauf -->
  <div class="from-creme/70 to-creme/0 sticky bottom-0 z-1 my-10 bg-linear-to-t from-40%">
    <!-- Zeitstrahl horizontal scrollbar machen -->
    <div ref="timelineContainer" class="w-full overflow-x-auto scroll-smooth">
      <!-- Mindestbreite und relative Positionierung für Fahrrad-Symbol -->
      <div ref="timeline" class="relative flex h-30 min-w-225 flex-col justify-center">
        <!-- Fahrrad-Icon, horizontale Position wird dynamisch anhand Scrollfortschritt angepasst -->
        <div :style="bikePosition" class="absolute top-0 -translate-x-1/2">
          <svg
            width="61"
            height="40"
            viewBox="0 0 61 40"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
          >
            <path
              d="M12.0319 40C8.66654 40 5.81988 38.8361 3.49193 36.5084C1.16398 34.1811 0 31.3374 0 27.9774C0 24.651 1.18106 21.814 3.54319 19.4665C5.90575 17.1189 8.75977 15.9452 12.1053 15.9452C15.0605 15.9452 17.6744 16.928 19.947 18.8935C22.22 20.8587 23.5445 23.3548 23.9204 26.3819H28.254L22.6576 10.6697H18.1702V7.74194H29.2722V10.6697H25.7478L27.6843 15.9452H43.0147L38.332 3.37484C38.2823 3.22602 38.1992 3.11441 38.0828 3.04C37.966 2.96516 37.8328 2.92774 37.6831 2.92774H31.5182V0H37.3936C38.2987 0 39.0833 0.219999 39.7473 0.659999C40.4114 1.1 40.8999 1.74344 41.2126 2.59032L46.1446 15.9703H48.9596C52.2874 15.9703 55.126 17.1297 57.4756 19.4484C59.8252 21.7671 61 24.5684 61 27.8523C61 31.1766 59.8371 34.0239 57.5113 36.3942C55.1855 38.7649 52.335 39.9503 48.9596 39.9503C45.9218 39.9503 43.2739 38.9305 41.016 36.891C38.7577 34.851 37.4105 32.3241 36.9744 29.3103H23.9204C23.5445 32.374 22.22 34.9215 19.947 36.9529C17.6744 38.9843 15.0361 40 12.0319 40ZM12.0404 37.0723C14.2277 37.0723 16.1531 36.3559 17.8165 34.9232C19.48 33.4905 20.5631 31.6196 21.0658 29.3103H13.2681V26.3819H21.0658C20.5631 24.0994 19.4748 22.2856 17.801 20.9406C16.1271 19.5957 14.2286 18.9232 12.1053 18.9232C9.54931 18.9232 7.3836 19.8002 5.60811 21.5542C3.83262 23.3082 2.94487 25.4452 2.94487 27.9652C2.94487 30.5002 3.82699 32.6518 5.59123 34.42C7.35547 36.1882 9.50518 37.0723 12.0404 37.0723ZM31.4332 26.3819H37.0147C37.1708 25.2938 37.5725 24.0069 38.2197 22.5213C38.867 21.0357 39.7897 19.8198 40.9881 18.8735H28.7226L31.4332 26.3819ZM48.9642 37.0723C51.5002 37.0723 53.6493 36.1882 55.4114 34.42C57.1739 32.6518 58.0551 30.5041 58.0551 27.9768C58.0551 25.4447 57.173 23.3028 55.4088 21.551C53.6445 19.7991 51.4948 18.9232 48.9596 18.9232C48.6702 18.9232 48.3765 18.9273 48.0784 18.9355C47.7807 18.9437 47.4954 18.9727 47.2224 19.0226L49.8286 26.3374L47.0926 27.2903L44.3275 20.0148C42.8566 20.7955 41.745 21.9228 40.9926 23.3968C40.2407 24.8708 39.8648 26.3935 39.8648 27.9652C39.8648 30.5002 40.7474 32.6518 42.5125 34.42C44.2771 36.1882 46.4277 37.0723 48.9642 37.0723Z"
              fill="#FF7700"
            />
          </svg>
        </div>

        <!-- Fahrradweg/Zeitstrahl mit einzelnen Zeitpunkten -->
        <div class="flex w-full items-center gap-1.5 pl-6">
          <!-- für jedes Jahr wird Timeline-Punkt erzeugt; aktive Zeitpunkt wird hervorgehoben-->
          <TimelinePoint
            v-for="(year, index) in years"
            :key="year"
            :href="`#ms${index + 1}`"
            :isActive="activePoint === index"
            :lastElement="index + 1 === years.length"
          >
            {{ year }}
          </TimelinePoint>
          <!-- Kurzer Strich am Ende -->
          <div class="bg-winered-dark h-0.5 w-6"></div>
        </div>
      </div>
    </div>
  </div>
</template>

<style lang="css" scoped></style>
