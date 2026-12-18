<script setup>
import { ref, onMounted, onUnmounted } from "vue";

// Sichtbarkeitsstatus des Dropdown-Menüs und des Headers
const listHidden = ref(true);
const navbarHidden = ref(false);

// Menüpunkte des Dropdown-Menüs
const listItems = ["Onlineshop", "Über uns", "Geschichte", "Kontakt"];

let lastScrollPosition = 0;

// Dropdown-Menü öffnen und schließen
function toggleList() {
  listHidden.value = !listHidden.value;
}

// Scroll-Verhalten der Navigation
function handleScroll() {
  const currentScrollPosition = window.scrollY;
  const scrollDifference = currentScrollPosition - lastScrollPosition;

  // Navigation am Seitenanfang immer anzeigen
  if (currentScrollPosition <= 50) {
    navbarHidden.value = false;
    // Speicherung der aktuellen Scrollposition
    lastScrollPosition = currentScrollPosition;
    return;
  }

  // Navbar erst ab einer Scrollbewegung von 50 px ein- oder ausblenden
  if (Math.abs(scrollDifference) >= 50) {
    // Navbar beim Scrollen nach unten ausblenden, nach oben einblenden
    navbarHidden.value = scrollDifference > 0;

    // Dropdown-Menü beim Ausblenden der Navbar schließen
    if (navbarHidden.value) listHidden.value = true;

    // Speicherung der aktuellen Scrollposition
    lastScrollPosition = currentScrollPosition;
  }
}

// Hinzufügen eines Event-Listeners beim Einbinden der Komponente
onMounted(() => {
  window.addEventListener("scroll", handleScroll);
});

// Entfernen des Event-Listeners beim Entfernen der Komponente
onUnmounted(() => {
  window.removeEventListener("scroll", handleScroll);
});
</script>

<template>
  <!-- Navbar mit Ein- und Ausblendanimation -->
  <Transition name="navbar">
    <header v-if="!navbarHidden" class="bg-creme fixed top-0 left-0 z-2 w-full">
      <!-- Navbar -->
      <nav class="flex items-center justify-between px-4 py-6 sm:px-10">
        <a class="flex items-center gap-3" href="index.html">
          <img src="/icons/logo.svg" alt="Logo Radwerk Weber" class="h-15 sm:h-22.5" />
          <span class="text-winered-dark text-[22px] sm:text-[32px]">
            Radwerk<br />
            Weber
          </span>
        </a>
        <!-- Menü-Button -->
        <button
          @click="toggleList"
          :aria-expanded="!listHidden"
          aria-label="Navigationsmenü öffnen oder schließen"
          aria-controls="navigation-menu"
          class="hover:bg-terrakotta/20 cursor-pointer rounded-xl p-2"
          :class="{ 'bg-terrakotta/20': !listHidden }"
        >
          <!-- Hamburger-Icon -->
          <svg width="36" height="28" aria-hidden="true">
            <path d="M0 3V0H36V3H0ZM0 28V25H36V28H0ZM0 15.5V12.5H36V15.5H0Z" fill="#550000" />
          </svg>
        </button>
      </nav>
      <!-- Dropdown-Menü mit Ein- und Ausblendeanimation -->
      <Transition name="dropdown">
        <div v-if="!listHidden" id="navigation-menu" class="bg-creme absolute w-full">
          <ul class="flex flex-col items-center gap-10 py-10">
            <!-- dynamische Ausgabe der Navigationspunkte-->
            <li
              v-for="item in listItems"
              class="text-winered-dark hover:text-terrakotta text-[22px]/[116%] sm:text-[32px]/[116%]"
            >
              <a href="index.html">{{ item }}</a>
            </li>
          </ul>
        </div>
      </Transition>
    </header>
  </Transition>
</template>

<style lang="css" scoped>
/* Navbar ein- und ausblenden */
.navbar-enter-active,
.navbar-leave-active {
  transition: transform 0.5s ease;
}
.navbar-enter-from,
.navbar-leave-to {
  transform: translateY(-100%);
}

/* Dropdown öffnen und schließen */
.dropdown-enter-active,
.dropdown-leave-active {
  transition:
    opacity 0.3s ease,
    transform 0.3s ease;
}
.dropdown-enter-from,
.dropdown-leave-to {
  opacity: 0;
  transform: translateY(-50px);
}
</style>
