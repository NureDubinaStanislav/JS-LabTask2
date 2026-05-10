<script setup>
import '../styles/ImageCard.css'

defineProps({
  image: {
    type: Object,
    required: true
  },
  isFavorite: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['toggle-favorite'])
</script>

<template>
  <div class="card">
    <div class="image-wrapper">
      <img
        :src="image.download_url"
        :alt="image.author"
        class="card-image"
        loading="lazy"
      />
    </div>
    <div class="card-body">
      <p class="author">{{ image.author }}</p>
      <button
        :class="['fav-btn', { active: isFavorite }]"
        @click="emit('toggle-favorite', image.id)"
        :title="isFavorite ? 'Видалити з обраних' : 'Додати до обраних'"
      >
        {{ isFavorite ? '♥ Обране' : '♡ До обраних' }}
      </button>
    </div>
  </div>
</template>
