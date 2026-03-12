<script setup lang="ts">
import {Link} from "../../utils/types/layout/default";

const headerList = ref<Link[]>([
  {
    text: "О нас",
    url: "#about"
  },
  {
    text: "Начать игру",
    url: "#start"
  },
  {
    text: "Скачать",
    url: "#download"
  },
])
</script>

<template>
  <header class="bg-gradient-to-r from-emerald-600 via-green-600 to-emerald-700 text-white shadow-xl sticky top-0 z-50">
    <div class="container mx-auto px-4 py-4 flex items-center justify-between">
      <LayoutLogo/>

      <nav class="hidden md:flex space-x-8">
        <LayoutLink v-for="item in headerList" :url="item.url" :text="item.text"/>
      </nav>

      <div class="flex space-x-3">
        <SharedBtnLink url="#" text="Регистрация" />
        <SharedBtnLink url="#" text="Войти" />
      </div>
    </div>
  </header>
</template>

<style scoped lang="scss">

</style>