<script setup lang="ts">
import trafilatura from "@/components/ui/icons/image/trafilaturaLogo.png";
</script>

<template>
  <div>
    <img :src="trafilatura" alt="" :width="size" :height="size" style="border-radius: 500px;">
  </div>
</template>

<script lang="ts">
export default {
  props: {
    size: {
      type: String,
      default: "24px",
    },
  },
};
</script>
