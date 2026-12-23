<script setup lang="ts">
import pillowLogo from "@/components/ui/icons/image/pillowLogo.png";
</script>

<template>
  <div>
    <img :src="pillowLogo" alt="" :width="size" :height="size" style="border-radius: 500px;">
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
