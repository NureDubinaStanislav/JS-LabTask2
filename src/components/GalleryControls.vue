<script setup>
import '../styles/GalleryControls.css'

defineProps({
  searchQuery: { type: String, required: true },
  viewMode: { type: String, required: true },
  favoritesCount: { type: Number, required: true }
})

const emit = defineEmits(['update:searchQuery', 'update:viewMode'])
</script>

<template>
  <div class="controls">
    <div class="search-wrapper">
      <span class="search-icon">⌕</span>
      <input
        :value="searchQuery"
        class="search-input"
        placeholder="Пошук за автором..."
        @input="emit('update:searchQuery', $event.target.value)"
      />
    </div>

    <div class="mode-buttons">
      <button
        :class="['mode-btn', { active: viewMode === 'all' }]"
        @click="emit('update:viewMode', 'all')"
      >
        Усі
      </button>
      <button
        :class="['mode-btn', { active: viewMode === 'favorites' }]"
        @click="emit('update:viewMode', 'favorites')"
      >
        ♥ Обрані ({{ favoritesCount }})
      </button>
    </div>
  </div>
</template>
