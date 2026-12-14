<script setup></script>

<template>
  <footer class="h-125 pt-50 bg-winered-dark">
    <div class="flex justify-center">
      <form id="newsletter">
        <p class="font-[geist] text-[20px] font-medium text-terrakotta">Newsletter</p>
        <div class="flex gap-2">
          <input
            class="border font-[geist] text-[16px] text-terrakotta"
            id="email"
            type="text"
            placeholder="E-Mail eingeben"
          />
          <button class="w-10 h-10">
            <svg
              width="29"
              height="22"
              viewBox="0 0 29 22"
              fill="none"
              xmlns="http://www.w3.org/2000/svg"
            >
              <path
                d="M19.2596 21.6838L17.7683 20.1996L24.3121 13.675H6.84292C4.94264 13.675 3.32708 13.0101 1.99625 11.6804C0.665417 10.3507 0 8.73931 0 6.84625C0 4.94153 0.665417 3.32431 1.99625 1.99458C3.32708 0.664861 4.94264 0 6.84292 0H7.41333V2.09416H6.84292C5.52236 2.09416 4.40069 2.555 3.47792 3.47667C2.55542 4.39833 2.09417 5.52153 2.09417 6.84625C2.09417 8.15958 2.55542 9.27708 3.47792 10.1987C4.40069 11.1204 5.52236 11.5812 6.84292 11.5812H24.3121L17.7683 5.03208L19.2596 3.58458L28.3333 12.6283L19.2596 21.6838Z"
                fill="#FF7700"
              />
            </svg>
          </button>
        </div>
      </form>
    </div>

    <div class="flex justify-between px-10 py-10">
      <nav>
        <p class="text-terrakotta"><a href="index.html">Datenschutz</a></p>
        <p class="text-terrakotta"><a href="index.html">Impressum</a></p>
        <p class="text-terrakotta"><a href="index.html">Kontakt</a></p>
      </nav>
      <img width="60" height="60" src="/icons/instagram.svg" />
    </div>
  </footer>
</template>

<style lang="css" scoped></style>
