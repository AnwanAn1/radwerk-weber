<script setup>
import Header from "./components/layout/Header.vue";
import Main from "./components/layout/Main.vue";
import Footer from "./components/layout/Footer.vue";

import { onMounted } from "vue";

onMounted(() => {
  const hidePreloader = () => {
    const loader = document.getElementById("preloader");
    if (!loader) return;
    loader.classList.add("is-hidden");
    setTimeout(() => loader.remove(), 400);
  };

  // Prüfen, ob die Seite schon fertig geladen ist, sonst auf 'load' warten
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
