<script setup lang="ts">
import sqlmodel from "@/components/ui/icons/image/sqlmodel-logo.svg";
</script>

<template>
  <div>
    <img :src="sqlmodel" alt="" :width="size" :height="size" style="border-radius: 500px;">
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
