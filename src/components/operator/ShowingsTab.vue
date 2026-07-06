<template>
  <div>
    <div class="tab-header">
      <h2>Showings</h2>
      <p class="tab-subtitle">
        Review all schdeuled showings. To create new showings, use the Booking
        tab
      </p>
    </div>

    <div v-if="loading" class="loading">Loading showings...</div>
    <div v-else-if="allShowings.length === 0" class="empty">
      No showings scheduled yet.
    </div>

    <table v-else class="table">
      <thead>
        <tr>
          <th>Movie</th>
          <th>Screen</th>
          <th>Showtime</th>
          <th>Price</th>
          <th>Seats</th>
          <th>Occupancy</th>
          <th>Status</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="showing in allShowings" :key="showing.id">
          <td class="bold">{{ showing.movie_title }}</td>
          <td class="muted">
            {{ showing.screen_name || `Screen ${showing.screen_number}` }}
          </td>
          <td>{{ formatShowtime(showing.showtime) }}</td>
          <td class="green">
            ${{ parseFloat(showing.price || 0).toFixed(2) }}
          </td>
          <td class="muted">
            {{ showing.seats_available }}/{{ showing.seats_total }}
          </td>
          <td>
            <div class="progress-wrap">
              <div
                class="progress-bar"
                :style="{ width: `${showing.percent_full}%` }"
              ></div>
            </div>
            <span class="muted" style="font-size: 0.8rem"
              >{{ showing.percent_full }}%</span
            >
          </td>
          <td>
            <span
              class="status-badge"
              :class="showing.status === 'published' ? 'published' : 'planned'"
            >
              {{ showing.status || "published" }}
            </span>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
import { fetchMovies, fetchScreenings } from "@/api.js"

export default {
  name: "ShowingsTab",
  emits: ["message"],

  data() {
    return {
      allShowings: [],
      loading: false,
    }
  },

  async mounted() {
    await this.loadShowings()
  },

  methods: {
    async loadShowings() {
      this.loading = true
      try {
        const movies = await fetchMovies()
        let showings = []
        for (const movie of movies) {
          const s = await fetchScreenings(movie.id)
          s.forEach((showing) => (showing.movie_title = movie.title))
          showings = showings.concat(s)
        }
        this.allShowings = showings.sort(
          (a, b) => new Date(a.showtime) - new Date(b.showtime),
        )
      } catch (error) {
        this.$emit("message", { text: error.message, type: "error" })
      } finally {
        this.loading = false
      }
    },

    formatShowtime(dt) {
      return new Date(dt).toLocaleString("en-US", {
        weekday: "short",
        month: "short",
        day: "numeric",
        hour: "numeric",
        minute: "2-digit",
        hour12: true,
      })
    },
  },
}
</script>

<style scoped>
.tab-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}
.tab-header h2 {
  font-size: 1.3rem;
}

.table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.9rem;
}
.table th {
  text-align: left;
  padding: 0.75rem 1rem;
  background: #2a2a2a;
  color: #aaa;
  font-weight: normal;
  border-bottom: 1px solid #333;
}
.table td {
  padding: 0.75rem 1rem;
  border-bottom: 1px solid #222;
  vertical-align: middle;
}
.table tr:hover td {
  background: #1f1f1f;
}

.bold {
  font-weight: bold;
}
.muted {
  color: #aaa;
}
.green {
  color: #4caf50;
}

.progress-wrap {
  background: #222;
  border-radius: 99px;
  height: 5px;
  width: 80px;
  overflow: hidden;
  margin-bottom: 4px;
}
.progress-bar {
  background: #e50914;
  height: 100%;
  border-radius: 99px;
  transition: width 0.3s;
}

.loading {
  color: #aaa;
  padding: 1rem 0;
}
.empty {
  color: #555;
  font-style: italic;
  padding: 1rem 0;
}

.status-badge {
  padding: 0.2rem 0.6rem;
  border-radius: 4px;
  font-size: 0.75rem;
  font-weight: bold;
  text-transform: capitalize;
}

.status-badge.published {
  background: rgba(76, 175, 80, 0.15);
  color: #4caf50;
}

.status-badge.planned {
  background: rgba(255, 255, 255, 0.08);
  color: #888;
  border: 1pz dashed #555;
}
</style>
