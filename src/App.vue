<script setup>
import Header from "./components/layout/Header.vue";
import Main from "./components/layout/Main.vue";
import Footer from "./components/layout/Footer.vue";

import { onMounted } from "vue";

// Funktion zum Entfernen des Preloader-Elements aus dem DOM
function hidePreloader() {
  // sucht nach dem Preloader-Element
  const preloader = document.getElementById("preloader");

  // Funktion bricht ab, falls Element nicht mehr existiert; zum Vermeiden von Fehlern
  if (!preloader) return;

  // fügt die Klasse "is-hidden" zum Preloader-Element hinzu (für fade-out-Animation)
  preloader.classList.add("is-hidden");

  // nach 500 ms (Animationsende) wird das Preloader-Element aus dem DOM entfernt
  setTimeout(() => preloader.remove(), 500);
}

onMounted(() => {
  // prüft, ob die Seite bereits fertig geladen ist:
  // - falls ja, wird hidePreloader() direkt aufgerufen
  // - falls nein, wartet erst ein EventListener darauf, dass die Seite vollständig geladen ist
  if (document.readyState === "complete") {
    hidePreloader();
  } else {
    window.addEventListener("load", hidePreloader, { once: true });
  }
});
</script>

<template>
  <Header />
  <Main />
  <Footer />
</template>

<style scoped></style>
