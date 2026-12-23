<script setup lang="ts">
import feedparser from "@/components/ui/icons/image/feedparserLogo.png";
</script>

<template>
  <div>
    <img :src="feedparser" alt="" :width="size" :height="size" style="border-radius: 500px;">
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
