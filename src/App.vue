<script setup>
import { ref, computed, onMounted } from 'vue'
import './styles/App.css'
import GalleryControls from './components/GalleryControls.vue'
import GalleryGrid from './components/GalleryGrid.vue'
import LoadingSpinner from './components/LoadingSpinner.vue'
import ErrorBlock from './components/ErrorBlock.vue'

const images = ref([])
const isLoading = ref(false)
const error = ref(null)
const favorites = ref([])
const searchQuery = ref('')
const viewMode = ref('all')

async function fetchImages() {
  isLoading.value = true
  error.value = null

  try {
    const response = await fetch('https://picsum.photos/v2/list?page=1&limit=20')

    if (!response.ok) {
      throw new Error(`Помилка сервера: ${response.status}`)
    }

    images.value = await response.json()
  } catch (err) {
    error.value = err.message || 'Не вдалося завантажити зображення'
  } finally {
    isLoading.value = false
  }
}

onMounted(fetchImages)

function toggleFavorite(id) {
  const idx = favorites.value.indexOf(id)
  if (idx === -1) {
    favorites.value.push(id)
  } else {
    favorites.value.splice(idx, 1)
  }
}

const filteredImages = computed(() => {
  let list = images.value

  if (viewMode.value === 'favorites') {
    list = list.filter(img => favorites.value.includes(img.id))
  }

  if (searchQuery.value.trim()) {
    const q = searchQuery.value.trim().toLowerCase()
    list = list.filter(img => img.author.toLowerCase().includes(q))
  }

  return list
})
</script>

<template>
  <div>
    <header class="app-header">
      <h1 class="title">Галерея зображень</h1>
      <p class="subtitle">Колекція фотографій від авторів з усього світу</p>
    </header>

    <GalleryControls
      v-model:searchQuery="searchQuery"
      v-model:viewMode="viewMode"
      :favoritesCount="favorites.length"
    />

    <LoadingSpinner v-if="isLoading" />

    <ErrorBlock
      v-else-if="error"
      :message="error"
      @retry="fetchImages"
    />

    <GalleryGrid
      v-else
      :images="filteredImages"
      :favorites="favorites"
      @toggle-favorite="toggleFavorite"
    />
  </div>
</template>
