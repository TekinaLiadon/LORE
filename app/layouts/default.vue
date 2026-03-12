<script setup lang="ts">

</script>

<template>
  <div class="flex flex-col min-h-screen">
    <LayoutHeader/>
    <main class="flex-1 px-8 py-4 bg-slate-900 text-white">
      <slot/>
    </main>
    <LayoutFooter/>
  </div>
</template>

<style lang="scss">

</style>