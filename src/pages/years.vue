<template>
  <v-container fluid class="years-page">
    <!-- Background Decorations -->
    <div class="background-decorations">
      <div class="floating-heart heart-1">❤️</div>
      <div class="floating-heart heart-2">💕</div>
      <div class="floating-heart heart-3">💗</div>
      <div class="floating-heart heart-4">💖</div>
      <div class="floating-sparkle sparkle-1">✨</div>
      <div class="floating-sparkle sparkle-2">✨</div>
      <div class="floating-sparkle sparkle-3">✨</div>
      <div class="floating-sparkle sparkle-4">✨</div>
    </div>

    <!-- Year Selector -->
    <v-row justify="center" class="mb-8">
      <v-col cols="12" md="10">
        <div class="year-selector-wrapper">
          <h2 class="page-title">Our Memories</h2>
          <v-chip-group
            v-model="selectedYear"
            mandatory
            color="pink-darken-2"
            class="year-chips"
          >
            <v-chip
              v-for="year in years"
              :key="year"
              :value="year"
              size="large"
              variant="flat"
              class="year-chip"
            >
              {{ year }}
            </v-chip>
          </v-chip-group>
        </div>
      </v-col>
    </v-row>

    <!-- Memory Grid -->
    <v-row class="memory-grid">
      <v-col
        v-for="(memory, index) in filteredMemories"
        :key="memory.date + index"
        cols="12"
        sm="6"
        md="4"
        lg="3"
      >
        <div 
          class="memory-item" 
          @click="toggleOverlay(memory)"
        >
          <v-img
            v-if="memory.imageUrl"
            :src="memory.imageUrl"
            :alt="memory.description"
            aspect-ratio="1"
            cover
            class="memory-image"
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

          <!-- No Image Placeholder -->
          <div v-else class="no-image-placeholder">
            <v-icon size="60" color="pink-lighten-3">mdi-heart-outline</v-icon>
          </div>

          <!-- Hover Overlay -->
          <div 
            class="memory-overlay" 
            :class="{ 
              'active': clickedMemory === memory, 
              'no-image': !memory.imageUrl 
            }"
          >
            <div class="overlay-content">
              <h3 class="overlay-date">{{ formatDate(memory.date) }}</h3>
              <p class="overlay-description">{{ memory.description }}</p>
            </div>
          </div>
        </div>
      </v-col>
    </v-row>

    <!-- Loading State -->
    <v-row v-if="loading" class="mt-12">
      <v-col cols="12" class="text-center">
        <v-progress-circular
          indeterminate
          color="pink"
          size="64"
        ></v-progress-circular>
        <p class="text-h6 mt-4">Loading memories...</p>
      </v-col>
    </v-row>

    <!-- Empty State -->
    <v-row v-if="!loading && filteredMemories.length === 0" class="mt-12">
      <v-col cols="12" class="text-center">
        <v-icon size="80" color="pink-lighten-3">mdi-heart-outline</v-icon>
        <p class="text-h6 mt-4">No memories found for {{ selectedYear }}</p>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue';

// State
const memories = ref([]);
const loading = ref(true);
const selectedYear = ref(2026);
const clickedMemory = ref(null);

const currentYear = new Date().getFullYear();
const years = Array.from({ length: currentYear - 2020 }, (_, i) => 2021 + i);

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

// Filtered memories
const filteredMemories = computed(() => {
  return memories.value.filter((m) => m.year === selectedYear.value);
});

const toggleOverlay = (memory) => {
  if (clickedMemory.value === memory) {
    clickedMemory.value = null;
  } else {
    clickedMemory.value = memory;
  }
};

onMounted(() => {
  loadMemories();
});
</script>

<style scoped>
.years-page {
  min-height: 100vh;
  background: linear-gradient(135deg, #fff5f8 0%, #ffe8f0 100%);
  padding: 40px 20px;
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

/* Year Selector Wrapper */
.year-selector-wrapper {
  text-align: center;
  margin-bottom: 40px;
}

.year-selector-wrapper h2 {
  color: #ec407a;
  font-size: 2.5rem;
  font-weight: 700;
  margin-bottom: 24px;
  text-shadow: 0 2px 4px rgba(236, 64, 122, 0.1);
}

.year-chip {
  font-weight: 600;
  font-size: 1.1rem;
  transition: all 0.3s ease;
}

.year-chip:hover {
  transform: scale(1.05);
}

/* Memory Grid */
.memory-grid {
  margin-top: 20px;
}

/* Memory Item */
.memory-item {
  position: relative;
  border-radius: 12px;
  overflow: hidden;
  cursor: pointer;
  transition: transform 0.3s ease;
}

.memory-item:hover {
  transform: translateY(-4px);
}

.memory-image {
  border-radius: 12px;
  width: 100%;
  height: 100%;
}

.no-image-placeholder {
  aspect-ratio: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #fce4ec 0%, #f8bbd0 100%);
  border-radius: 12px;
}

/* Hover Overlay */
.memory-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(236, 64, 122, 0.95);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
  border-radius: 12px;
  padding: 20px;
}

.memory-item:hover .memory-overlay,
.memory-overlay.active {
  opacity: 1;
}

.memory-overlay.no-image {
  opacity: 1;
  background: rgba(236, 64, 122, 0.85);
}

.overlay-content {
  text-align: center;
  color: white;
}

.overlay-date {
  font-size: 1.3rem;
  font-weight: 700;
  margin-bottom: 12px;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.overlay-description {
  font-size: 1rem;
  line-height: 1.5;
  margin: 0;
  max-height: 60%;
  overflow-y: auto;
}

/* Responsive */
@media (max-width: 600px) {
  .years-page {
    padding: 20px 10px;
  }

  .year-selector-wrapper h2 {
    font-size: 1.8rem;
    margin-bottom: 16px;
  }

  .overlay-date {
    font-size: 1.1rem;
  }

  .overlay-description {
    font-size: 0.9rem;
  }
}
</style>
