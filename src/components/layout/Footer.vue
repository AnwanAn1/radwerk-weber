<script setup></script>

<template>
  <footer class="bg-winered-dark flex h-125 flex-col gap-10 px-10 pt-50 md:flex-row">
    <div class="flex justify-center md:w-1/2">
      <form id="newsletter" class="w-full">
        <p class="text-terrakotta text-[20px] font-medium">Newsletter</p>
        <div class="flex w-full gap-2">
          <input
            class="text-terrakotta w-full border p-2.5 text-[16px]"
            id="email"
            type="text"
            placeholder="E-Mail eingeben"
          />
          <button class="h-10 w-10">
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

    <div class="flex w-full justify-between gap-5 md:w-1/2 md:justify-end">
      <nav class="md:item-end md:text-right">
        <p class="text-terrakotta"><a href="index.html">Datenschutz</a></p>
        <p class="text-terrakotta"><a href="index.html">Impressum</a></p>
        <p class="text-terrakotta"><a href="index.html">Kontakt</a></p>
      </nav>

      <div class="flex gap-4">
        <a href="index.html"><img width="60" height="60" src="/icons/instagram.svg" /></a>
        <a href="index.html"><img width="60" height="60" src="/icons/facebook.svg" /></a>
      </div>
    </div>
  </footer>
</template>

<style lang="css" scoped></style>
