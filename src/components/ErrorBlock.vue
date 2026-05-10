<script setup>
import '../styles/ErrorBlock.css'

defineProps({
  message: { type: String, required: true }
})

const emit = defineEmits(['retry'])
</script>

<template>
  <div class="status-block error-block">
    <span class="error-icon">⚠</span>
    <p class="error-text">{{ message }}</p>
    <button class="retry-btn" @click="emit('retry')">Спробувати знову</button>
  </div>
</template>
