<script setup>
import '../styles/GalleryGrid.css'
import ImageCard from './ImageCard.vue'

defineProps({
  images: { type: Array, required: true },
  favorites: { type: Array, required: true }
})

const emit = defineEmits(['toggle-favorite'])
</script>

<template>
  <div v-if="images.length === 0" class="empty">
    <span class="empty-icon">🔍</span>
    <p>Нічого не знайдено</p>
  </div>
  <div v-else class="gallery">
    <ImageCard
      v-for="image in images"
      :key="image.id"
      :image="image"
      :is-favorite="favorites.includes(image.id)"
      @toggle-favorite="emit('toggle-favorite', $event)"
    />
  </div>
</template>
