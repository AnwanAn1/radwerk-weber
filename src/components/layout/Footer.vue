<script setup></script>

<template>
  <footer class="bg-winered-dark flex flex-col gap-10 px-10 py-10 md:flex-row">
    <!-- Newsletter-Anmeldung -->
    <div class="flex justify-center md:w-1/2">
      <form id="newsletter" class="w-full">
        <p class="text-terrakotta text-[20px] font-medium">Newsletter</p>

        <div class="flex w-full gap-2">
          <!-- E-Mail-Eingabe -->
          <input
            name="email"
            type="email"
            required
            autocomplete="email"
            aria-label="E-Mail-Adresse"
            placeholder="E-Mail eingeben"
            class="text-terrakotta w-full border p-2.5 text-[16px]"
          />

          <!-- Anmelde-Button -->
          <button type="submit" class="h-10 w-10 cursor-pointer" aria-label="Newsletter abonnieren">
            <!-- Pfeil-Icon -->
            <svg width="29" height="22" aria-hidden="true">
              <path
                d="M19.2596 21.6838L17.7683 20.1996L24.3121 13.675H6.84292C4.94264 13.675 3.32708 13.0101 1.99625 11.6804C0.665417 10.3507 0 8.73931 0 6.84625C0 4.94153 0.665417 3.32431 1.99625 1.99458C3.32708 0.664861 4.94264 0 6.84292 0H7.41333V2.09416H6.84292C5.52236 2.09416 4.40069 2.555 3.47792 3.47667C2.55542 4.39833 2.09417 5.52153 2.09417 6.84625C2.09417 8.15958 2.55542 9.27708 3.47792 10.1987C4.40069 11.1204 5.52236 11.5812 6.84292 11.5812H24.3121L17.7683 5.03208L19.2596 3.58458L28.3333 12.6283L19.2596 21.6838Z"
                fill="#FF7700"
              />
            </svg>
          </button>
        </div>
      </form>
    </div>

    <!-- Footer-Navigation und Social-Media-Links -->
    <div class="flex w-full items-center justify-between gap-5 md:w-1/2 md:justify-end">
      <nav class="md:text-right" aria-label="Footer-Navigation">
        <p class="text-terrakotta"><a href="index.html">Datenschutz</a></p>
        <p class="text-terrakotta"><a href="index.html">Impressum</a></p>
        <p class="text-terrakotta"><a href="index.html">Kontakt</a></p>
      </nav>

      <!-- Social-Media-Icons -->
      <div class="flex gap-4">
        <a href="index.html" aria-label="Instagram"
          ><img width="60" height="60" src="/icons/instagram.svg" alt="Instagram-Icon"
        /></a>
        <a href="index.html" aria-label="Facebook"
          ><img width="60" height="60" src="/icons/facebook.svg" alt="Facebook-Icon"
        /></a>
      </div>
    </div>
  </footer>
</template>

<style scoped></style>
