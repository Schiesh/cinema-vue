<template>
  <div class="sidebar">
    <div class="sidebar-header">
      <h3>Films</h3>
      <input
        v-model="search"
        type="text"
        class="search-input"
        placeholder="Search films..."
      />
    </div>
    <div class="film-list">
      <div v-if="loading" class="loading">Loading...</div>
      <div
        v-for="film in filteredFilms"
        :key="film.id"
        class="film-card"
        @click="$emit('select', film)"
      >
        <div class="film-poster" :style="{ background: film.color || '#888' }">
          <img
            v-if="film.poster_url"
            :src="film.poster_url"
            :alt="film.title"
          />
        </div>
        <div class="film-info">
          <p class="film-title">{{ film.title }}</p>
          <p class="film-meta">
            <span class="rating-badge">{{ film.rating }}</span>
            {{ film.duration }} mins
          </p>
        </div>
        <div
          class="film-color-swatch"
          :style="{ background: film.color || '#888' }"
        ></div>
      </div>
      <div v-if="!loading && filteredFilms.length === 0" class="empty">
        No Films found.
      </div>
    </div>
  </div>
</template>

<script>
import { fetchMovies } from "@/api.js"

export default {
  name: "FilmSidebar",
  emits: ["select"],

  data() {
    return {
      allFilms: [],
      search: "",
      loading: false,
    }
  },

  computed: {
    filteredFilms() {
      if (!this.search.trim()) {
        return this.allFilms.slice(0, 10)
      }
      return this.allFilms.filter((f) =>
        f.title.toLowerCase().includes(this.search.toLowerCase()),
      )
    },
  },

  async mounted() {
    this.loading = true
    try {
      const films = await fetchMovies()
      this.allFilms = films.sort(
        (a, b) => new Date(b.created_at) - new Date(a.created_at),
      )
    } catch (e) {
      console.error(e)
    } finally {
      this.loading = false
    }
  },
}
</script>

<style scoped>
.sidebar {
  width: 200px;
  flex-shrink: 0;
  border-right: 1px solid #2a2a2a;
  display: flex;
  flex-direction: column;
  background: #111;
}

.sidebar-header {
  padding: 10px 12px;
  border-bottom: 1px solid #2a2a2a;
}

.sidebar-header h3 {
  font-size: 11px;
  font-weight: bold;
  color: #888;
  text-transform: uppercase;
  letter-spacing: 0.06;
  margin-bottom: 8px;
}

.search-input {
  width: 100%;
  padding: 5px 8px;
  font-size: 12px;
  border: 1px solid #333;
  border-radius: 4px;
  background: #1a1a1a;
  color: #fff;
  outline: none;
}

.search-input:focus {
  border-color: var(--color-primary);
}

.film-list {
  flex: 1;
  overflow-y: auto;
  padding: 6px;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.film-card {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px 8px;
  border: 1px solid #222;
  border-radius: 6px;
  background: #1a1a1a;
  cursor: pointer;
  transition: border-color 0.1s;
}

.film-card:hover {
  border-color: var(--bolor-primary);
}

.film-poster {
  width: 28px;
  height: 40px;
  border-radius: 3px;
  overflow: hidden;
  flex-shrink: 0;
}

.film-poster img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.film-info {
  flex: 1;
  min-width: 0;
}

.film-title {
  font-size: 11px;
  font-weight: bold;
  color: #fff;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.film-meta {
  font-size: 10px;
  color: #888;
  margin-top: 1px;
}

.rating-badge {
  display: inline-block;
  padding: 0 3px;
  border: 1px solid #444;
  border-radius: 2px;
  font-size: 9px;
  margin-right: 3px;
}

.film-color-swatch {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  flex-shrink: 0;
}

.loading {
  font-size: 11px;
  color: #666;
  padding: 8px;
}
.empty {
  font-size: 11px;
  color: #555;
  padding: 8px;
  font-style: italic;
}
</style>
