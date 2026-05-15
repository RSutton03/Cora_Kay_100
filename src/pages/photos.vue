<template>
  <div class="photos-page">
    <!-- Background Decorations -->
    <div class="background-decorations">
      <div class="floating-heart heart-1">💕</div>
      <div class="floating-heart heart-2">💖</div>
      <div class="floating-heart heart-3">💗</div>
      <div class="floating-heart heart-4">💝</div>
      <div class="floating-sparkle sparkle-1">✨</div>
      <div class="floating-sparkle sparkle-2">✨</div>
      <div class="floating-sparkle sparkle-3">✨</div>
      <div class="floating-sparkle sparkle-4">✨</div>
    </div>

    <div class="gallery">
      <v-container fluid class="py-8">
        <div class="text-center mb-8">
          <h1 class="gallery-heading">
            Our Photo Gallery
          </h1>
          <p class="gallery-subheading">
            Every moment captured, every memory cherished. A collection of our beautiful journey together.
          </p>
          
          <!-- Search Bar -->
          <div class="search-wrapper">
            <v-text-field
              v-model="searchQuery"
              placeholder="Search memories..."
              prepend-inner-icon="mdi-magnify"
              variant="outlined"
              density="comfortable"
              clearable
              hide-details
              class="search-field"
            ></v-text-field>
          </div>
        </div>
        
        <!-- Loading State -->
        <div v-if="loading" class="text-center my-12">
          <v-progress-circular
            indeterminate
            color="pink"
            size="64"
          ></v-progress-circular>
          <p class="loading-text">Loading memories...</p>
        </div>

        <!-- Gallery Grid -->
        <v-row v-else class="gallery-grid">
          <v-col
            v-for="(memory, index) in displayedMemories"
            :key="memory.date + index"
            cols="12"
            sm="6"
            md="4"
            lg="3"
          >
            <div class="photo-card" @click="openOverlay(memory)">
              <v-img
                :src="memory.imageUrl"
                :alt="memory.description"
                cover
                aspect-ratio="1"
                class="photo-image"
                loading="lazy"
              >
                <template v-slot:placeholder>
                  <div class="d-flex align-center justify-center fill-height">
                    <v-progress-circular
                      indeterminate
                      color="pink"
                    ></v-progress-circular>
                  </div>
                </template>
              </v-img>
              <div class="photo-hover-overlay">
                <v-icon size="48" color="white">mdi-eye</v-icon>
              </div>
            </div>
          </v-col>
        </v-row>

        <!-- Empty State -->
        <div v-if="!loading && displayedMemories.length === 0" class="text-center my-12">
          <v-icon size="80" color="pink-lighten-3">mdi-heart-outline</v-icon>
          <p class="empty-text">{{ searchQuery ? 'No memories found matching your search' : 'No memories found' }}</p>
        </div>
        
        <!-- Full Image Overlay -->
        <div class="image-overlay" :class="{ active: selectedMemory }" @click.self="closeOverlay">
          <div class="overlay-content" v-if="selectedMemory">
            <button class="close-x" @click="closeOverlay">×</button>
            <div class="full-image-container">
              <img 
                :src="selectedMemory.imageUrl"
                :alt="selectedMemory.description"
                class="full-image"
              >
              <div class="image-details">
                <h3 class="detail-date">{{ formatDate(selectedMemory.date) }}</h3>
                <p class="detail-description">{{ selectedMemory.description }}</p>
              </div>
            </div>
          </div>
        </div>
      </v-container>
    </div>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue';

// State
const memories = ref([]);
const loading = ref(true);
const selectedMemory = ref(null);
const showText = ref(false);
const searchQuery = ref('');

// CSV parsing
const splitCsvLine = (line) => {
  const result = [];
  let current = '';
  let inQuotes = false;
  for (let i = 0; i < line.length; i += 1) {
    const char = line[i];
    if (char === '"') {
      inQuotes = !inQuotes;
      continue;
    }
    if (char === ',' && !inQuotes) {
      result.push(current.trim());
      current = '';
      continue;
    }
    current += char;
  }
  result.push(current.trim());
  return result;
};

const formatDate = (dateStr) => {
  const date = new Date(dateStr);
  return date.toLocaleDateString('en-US', { 
    month: 'long', 
    day: 'numeric', 
    year: 'numeric' 
  });
};

const memoriesUrl = new URL('../assets/memories/memories.csv', import.meta.url);
const imageBase = '../assets/memories/images/';

// Load memories
const loadMemories = async () => {
  try {
    const response = await fetch(memoriesUrl);
    const text = await response.text();
    const lines = text.split(/\r?\n/);

    const parsedMemories = lines
      .map((line) => {
        if (!line.trim()) return null;
        const [dateRaw = '', descriptionRaw = '', imageRaw = ''] = splitCsvLine(line);
        const date = dateRaw.trim();
        const description = descriptionRaw.replace(/^"|"$/g, '').trim();
        const image = imageRaw.replace(/^"|"$/g, '').trim();
        const year = new Date(date).getFullYear();
        
        if (Number.isNaN(year)) return null;

        return {
          date,
          description,
          image,
          year,
          imageUrl: image ? new URL(`${imageBase}${image}`, import.meta.url).href : '',
        };
      })
      .filter(Boolean)
      .sort((a, b) => new Date(a.date) - new Date(b.date));

    memories.value = parsedMemories;
  } catch (error) {
    console.error('Error loading memories:', error);
  } finally {
    loading.value = false;
  }
};

// Display only memories with images and apply search filter
const displayedMemories = computed(() => {
  const withImages = memories.value.filter(m => m.imageUrl);
  
  if (!searchQuery.value.trim()) {
    return withImages;
  }
  
  const query = searchQuery.value.toLowerCase();
  return withImages.filter(m => 
    m.description.toLowerCase().includes(query) ||
    m.date.toLowerCase().includes(query)
  );
});

// Calculate container height based on number of images (each set of 6 images = 720px)
const containerHeight = computed(() => {
  const numImages = displayedMemories.value.length;
  const numSets = Math.ceil(numImages / 6);
  return numSets * 720; // Each set of 6 takes 720px
});

const openOverlay = (memory) => {
  selectedMemory.value = memory;
  showText.value = true;
};

const closeOverlay = () => {
  selectedMemory.value = null;
  showText.value = false;
};

const toggleText = () => {
  showText.value = !showText.value;
};

onMounted(() => {
  loadMemories();
});
</script>

<script>
import { computed } from 'vue';
</script>

<style scoped>
.photos-page {
  min-height: 100vh;
  background: linear-gradient(135deg, #fff5f8 0%, #ffe8f0 100%);
  position: relative;
  overflow-x: hidden;
}

/* Background Decorations */
.background-decorations {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  pointer-events: none;
  z-index: 0;
  overflow: hidden;
}

.floating-heart,
.floating-sparkle {
  position: absolute;
  font-size: 2rem;
  opacity: 0.15;
  animation: float 20s infinite ease-in-out;
}

.heart-1 { top: 10%; left: 5%; animation-delay: 0s; }
.heart-2 { top: 30%; right: 8%; animation-delay: 4s; font-size: 2.5rem; }
.heart-3 { top: 60%; left: 12%; animation-delay: 8s; font-size: 1.8rem; }
.heart-4 { top: 80%; right: 15%; animation-delay: 12s; }

.sparkle-1 { top: 15%; right: 20%; animation-delay: 2s; font-size: 1.5rem; }
.sparkle-2 { top: 45%; left: 25%; animation-delay: 6s; }
.sparkle-3 { top: 70%; right: 30%; animation-delay: 10s; font-size: 1.8rem; }
.sparkle-4 { top: 25%; left: 40%; animation-delay: 14s; }

@keyframes float {
  0%, 100% { transform: translate(0, 0) rotate(0deg); }
  25% { transform: translate(20px, -30px) rotate(5deg); }
  50% { transform: translate(-15px, -50px) rotate(-5deg); }
  75% { transform: translate(30px, -25px) rotate(3deg); }
}

/* Gallery Styles */
.gallery-heading {
  font-size: 2.5rem;
  font-weight: 700;
  color: #ec407a;
  margin-bottom: 16px;
  text-shadow: 0 2px 4px rgba(236, 64, 122, 0.1);
}

.gallery-subheading {
  font-size: 1.1rem;
  line-height: 1.6;
  max-width: 750px;
  color: #757575;
  margin: 0 auto 32px;
}

/* Search Bar */
.search-wrapper {
  max-width: 600px;
  margin: 0 auto 40px;
}

.search-field {
  background: white;
  border-radius: 12px;
}

.search-field :deep(input) {
  color: #212121;
}

.search-field :deep(.v-field__input) {
  color: #212121;
}

.search-field :deep(::placeholder) {
  color: #757575;
  opacity: 1;
}

/* Gallery Grid */
.gallery-grid {
  position: relative;
  z-index: 1;
}

/* Photo Card */
.photo-card {
  position: relative;
  border-radius: 12px;
  overflow: hidden;
  cursor: pointer;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  box-shadow: 0 2px 8px rgba(236, 64, 122, 0.1);
}

.photo-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(236, 64, 122, 0.2);
}

.photo-image {
  width: 100%;
  border-radius: 12px;
}

.photo-hover-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(236, 64, 122, 0.9);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
  border-radius: 12px;
}

.photo-card:hover .photo-hover-overlay {
  opacity: 1;
}

/* Full Image Overlay */
.image-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.95);
  z-index: 1000;
  display: none;
  align-items: center;
  justify-content: center;
  padding: 20px;
  overflow-y: auto;
}

.image-overlay.active {
  display: flex;
}

.overlay-content {
  max-width: 90vw;
  max-height: 90vh;
  position: relative;
}

.close-x {
  position: absolute;
  top: 10px;
  right: 10px;
  background: #ec407a;
  color: white;
  border: none;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  font-size: 32px;
  line-height: 32px;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 2px 8px rgba(236, 64, 122, 0.3);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1001;
}

.close-x:hover {
  background: #d81b60;
  transform: scale(1.1);
  box-shadow: 0 4px 12px rgba(236, 64, 122, 0.4);
}

.full-image-container {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
}

.full-image {
  width: 100%;
  height: auto;
  max-height: 70vh;
  object-fit: contain;
  display: block;
}

.image-details {
  padding: 24px;
  background: linear-gradient(135deg, #fff5f8 0%, #ffe8f0 100%);
}

.detail-date {
  font-size: 1.3rem;
  font-weight: 700;
  color: #ec407a;
  margin-bottom: 12px;
}

.detail-description {
  font-size: 1rem;
  line-height: 1.6;
  color: #212121;
  margin: 0;
}

.loading-text,
.empty-text {
  font-size: 1.2rem;
  color: #757575;
  margin-top: 20px;
}

@media (max-width: 768px) {
  .gallery-heading {
    font-size: 2rem;
  }

  .gallery-subheading {
    font-size: 1rem;
  }

  .close-x {
    top: 8px;
    right: 8px;
    width: 36px;
    height: 36px;
    font-size: 28px;
  }

  .full-image {
    max-height: 60vh;
  }

  .detail-date {
    font-size: 1.1rem;
  }

  .detail-description {
    font-size: 0.9rem;
  }
}
</style>

