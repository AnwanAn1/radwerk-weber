<script setup>
import { ref, onMounted } from "vue";

const listHidden = ref(true);
const navbarHidden = ref(false);
const listItems = ref(["Onlineshop", "Über uns", "Geschichte", "Kontakt"]);

let lastScrollPosition = 0;

function toggleList() {
  listHidden.value = !listHidden.value;
}

function handleScroll() {
  const currentScrollPosition = window.scrollY;
  const scrollDifference = currentScrollPosition - lastScrollPosition;

  if (currentScrollPosition <= 50) {
    navbarHidden.value = false;
    lastScrollPosition = currentScrollPosition;
    return;
  }

  if (Math.abs(scrollDifference) >= 50) {
    navbarHidden.value = scrollDifference > 0;
    if (navbarHidden.value) listHidden.value = true;
    lastScrollPosition = currentScrollPosition;
  }
}

onMounted(() => {
  window.addEventListener("scroll", handleScroll);
});
</script>

<template>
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
          class="hover:bg-terrakotta/20 cursor-pointer rounded-xl p-2"
          :class="{ 'bg-terrakotta/20': !listHidden }"
        >
          <svg width="36" height="28" viewBox="0 0 36 28" fill="none">
            <path d="M0 3V0H36V3H0ZM0 28V25H36V28H0ZM0 15.5V12.5H36V15.5H0Z" fill="#550000" />
          </svg>
        </button>
      </nav>
      <!-- Dropdown-Menü -->
      <Transition name="dropdown">
        <div v-if="!listHidden" class="bg-creme absolute w-full">
          <ul class="flex flex-col items-center gap-10 py-10">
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
  transition: opacity 0.5s;
}

.dropdown-enter-from,
.dropdown-leave-to {
  opacity: 0;
}
</style>
