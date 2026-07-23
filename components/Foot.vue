<script setup lang="ts">
defineProps<{ r: string }>()
</script>

<template>
  <div class="cc-foot">
    <div class="fl">Claude Code 導入のすすめ</div>
    <div class="fr">{{ r }}</div>
  </div>
</template>
