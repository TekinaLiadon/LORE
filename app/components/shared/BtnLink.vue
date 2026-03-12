<script setup lang="ts">

import {Link} from "../../utils/types/layout/default";

const props = defineProps<Link>()
</script>

<template>
  <a :href="url"
     class="bg-gradient-to-r
     from-emerald-500
     to-green-600
     hover:from-emerald-600
     hover:to-green-700
     px-6
     py-2.5
     rounded-xl
     font-semibold
     shadow-lg
     hover:shadow-xl
     transform
     hover:-translate-y-0.5
     transition-all
     duration-300"
  >
    {{ text }}
  </a>
</template>

<style scoped lang="scss">

</style>