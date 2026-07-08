<template>
  <div>
    <div class="list-header">
      <h2>Booking — Play Weeks</h2>
      <button class="btn-add" @click="createNextWeek">+ New Play Week</button>
    </div>

    <div v-if="loading" class="loading">Loading play weeks...</div>

    <div v-else-if="playWeeks.length === 0" class="empty">
      No play weeks yet. Create one to start scheduling.
    </div>

    <div v-else class="week-list">
      <div
        v-for="week in playWeeks"
        :key="week.id"
        class="week-row"
        @click="$emit('select', week)"
      >
        <div class="week-info">
          <span class="week-dates">{{
            formatDateRange(week.start_date, week.end_date)
          }}</span>
          <span class="week-counts">
            {{ week.published_count }} published ·
            {{ week.planned_count }} planned
          </span>
        </div>
        <div class="week-right">
          <span class="status-badge" :class="week.status">{{
            week.status
          }}</span>
          <i class="ti ti-chevron-right" aria-hidden="true"></i>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { fetchPlayWeeks, createPlayWeek } from "@/api.js"

export default {
  name: "PlayWeekList",
  emits: ["select", "message"],

  data() {
    return {
      playWeeks: [],
      loading: false,
    }
  },

  async mounted() {
    await this.loadPlayWeeks()
  },

  methods: {
    async loadPlayWeeks() {
      this.loading = true
      try {
        this.playWeeks = await fetchPlayWeeks()
      } catch (e) {
        this.$emit("message", { text: e.message, type: "error" })
      } finally {
        this.loading = false
      }
    },

    async createNextWeek() {
      const nextFriday = this.getNextFriday()
      const thursday = new Date(nextFriday)
      thursday.setDate(thursday.getDate() + 6)

      try {
        const week = await createPlayWeek({
          start_date: this.formatDate(nextFriday),
          end_date: this.formatDate(thursday),
        })
        this.playWeeks.unshift(week)
        this.$emit("message", { text: "Play week created.", type: "success" })
        this.$emit("select", week)
      } catch (e) {
        this.$emit("message", { text: e.message, type: "error" })
      }
    },

    getNextFriday() {
      const d = new Date()
      const day = d.getDay()
      const daysUntilFriday = (5 - day + 7) % 7 || 7
      d.setDate(d.getDate() + daysUntilFriday)
      return d
    },

    formatDate(date) {
      const pad = (n) => n.toString().padStart(2, "0")
      return `${date.getFullYear()}-${pad(date.getMonth() + 1)}-${pad(
        date.getDate(),
      )}`
    },

    formatDateRange(start, end) {
      const s = new Date(start + "T12:00:00")
      const e = new Date(end + "T12:00:00")
      const opts = { month: "short", day: "numeric" }
      return `${s.toLocaleDateString("en-US", opts)} – ${e.toLocaleDateString(
        "en-US",
        { ...opts, year: "numeric" },
      )}`
    },
  },
}
</script>

<style scoped>
.list-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}
.list-header h2 {
  font-size: 1.3rem;
}

.btn-add {
  padding: 0.5rem 1rem;
  background: var(--color-primary);
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: bold;
  font-size: 0.9rem;
}

.week-list {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.week-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.25rem;
  background: #1a1a1a;
  border-radius: 8px;
  border: 1px solid #333;
  cursor: pointer;
  transition: border-color 0.15s;
}
.week-row:hover {
  border-color: var(--color-primary);
}

.week-info {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}
.week-dates {
  font-size: 0.95rem;
  font-weight: bold;
}
.week-counts {
  font-size: 0.8rem;
  color: #888;
}

.week-right {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  color: #555;
}

.status-badge {
  padding: 0.2rem 0.6rem;
  border-radius: 4px;
  font-size: 0.75rem;
  font-weight: bold;
  text-transform: capitalize;
}
.status-badge.current {
  background: rgba(76, 175, 80, 0.15);
  color: #4caf50;
}
.status-badge.upcoming {
  background: rgba(74, 158, 255, 0.15);
  color: #4a9eff;
}
.status-badge.past {
  background: rgba(255, 255, 255, 0.05);
  color: #666;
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
</style>
