<script setup lang="ts">
import {Link} from "../../utils/types/layout/default";

const props = defineProps<Link>()
</script>

<template>
  <a :href="url" class="hover:text-emerald-200 transition-all duration-300 font-medium py-2 relative group">
    {{text}}
    <span
        class="absolute
                bottom-0
                left-0
                w-0
                h-0.5
                bg-emerald-300
                transition-all
                duration-300
                group-hover:w-full"
    />
  </a>
</template>

<style scoped lang="scss">

</style>