<template>
  <div class="chart-container">
    <FilmSidebar @select="onFilmSelect" />

    <div class="chart-main">
      <!-- Header -->
      <div class="chart-header">
        <button class="btn-back" @click="$emit('back')">← Weeks</button>
        <span class="week-label">{{ formatDateRange }}</span>

        <div class="day-toggles">
          <button
            class="day-btn"
            :class="{ active: selectedDay === 'ALL' }"
            @click="selectedDay = 'ALL'"
          >
            All
          </button>
          <button
            v-for="day in weekDays"
            :key="day.dateStr"
            class="day-btn"
            :class="{ active: selectedDay === day.dateStr }"
            @click="selectedDay = day.dateStr"
          >
            {{ day.label }}
          </button>
        </div>

        <button
          v-if="selectedDay !== 'ALL'"
          class="btn-publish-day"
          @click="onPublishDay"
        >
          Publish day
        </button>
        <button
          class="btn-publish-selected"
          :disabled="selectedPlanned.length === 0"
          @click="onPublishSelected"
        >
          Publish selected ({{ selectedPlanned.length }})
        </button>

        <button
          class="btn-unpublish-selected"
          :disabled="selectedPublished.length === 0"
          @click="onUnpublishSelected"
        >
          Unpublish selected ({{ selectedPublished.length }})
        </button>
      </div>

      <!-- Chart body -->
      <div class="chart-scroll">
        <div class="chart-grid" :style="{ width: gridWidth + 'px' }">
          <!-- Time axis -->
          <div class="time-axis">
            <div class="screen-gutter"></div>
            <div class="axis-track">
              <template v-for="tick in timeTicks" :key="tick.mins">
                <span
                  class="tick-label"
                  :style="{ left: tick.mins * PX_PER_MIN + 'px' }"
                >
                  {{ tick.label }}
                </span>
              </template>
            </div>
          </div>

          <!-- Day sections -->
          <template v-for="day in visibleDays" :key="day.dateStr">
            <div v-if="selectedDay === 'ALL'" class="day-header">
              {{ day.fullLabel }}
              <button
                class="btn-publish-day-inline"
                @click="onPublishDay(day.dateStr)"
              >
                Publish day
              </button>
            </div>

            <div
              v-for="screen in screens"
              :key="day.dateStr + '-' + screen.id"
              class="screen-row"
            >
              <div class="screen-gutter screen-name">{{ screen.name }}</div>
              <div
                class="screen-timeline"
                @click="onTimelineClick($event, screen.id, day.dateStr)"
              >
                <div class="add-hint">+ Add showing</div>

                <!-- Hour gridlines -->
                <div
                  v-for="tick in timeTicks"
                  :key="'line-' + tick.mins"
                  class="gridline"
                  :style="{ left: tick.mins * PX_PER_MIN + 'px' }"
                ></div>

                <!-- Film blocks -->
                <div
                  v-for="showing in stackedShowingsFor(day.dateStr, screen.id)"
                  :key="showing.id"
                  class="film-block"
                  :class="{
                    planned: showing.status === 'planned',
                    selected: selectedIds.has(showing.id),
                  }"
                  :style="blockStyle(showing)"
                  @click.stop="onBlockClick(showing)"
                  @dblclick.stop="onBlockDblClick(showing)"
                >
                  <div
                    class="block-poster"
                    :style="{ background: showing.movie_color }"
                  >
                    <img
                      v-if="showing.movie_poster_url"
                      :src="showing.movie_poster_url"
                      :alt="showing.movie_title"
                    />
                  </div>
                  <div class="block-content">
                    <p class="block-title">{{ showing.movie_title }}</p>
                    <p class="block-time">
                      {{ formatTime(showing.showtime) }} ·
                      {{ showing.movie_duration }}m
                      <span
                        v-if="showing.status === 'planned'"
                        class="planned-badge"
                        >Planned</span
                      >
                    </p>
                    <div class="occupancy-bar">
                      <div
                        class="occupancy-fill"
                        :style="{ width: occupancyPercent(showing) + '%' }"
                      ></div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </template>
        </div>
      </div>
    </div>

    <!-- Scheduling form -->
    <SchedulingForm
      v-if="formOpen"
      :films="films"
      :screens="screens"
      :initial-time="formInitialTime"
      :initial-screen-id="formInitialScreenId"
      :initial-film-id="formInitialFilmId"
      :editing="editingShowing"
      @close="closeForm"
      @save="onFormSave"
      @delete="onFormDelete"
    />
  </div>
</template>

<script>
import FilmSidebar from "./FilmSidebar.vue"
import SchedulingForm from "./SchedulingForm.vue"
import {
  fetchPlayWeek,
  fetchMovies,
  fetchScreens,
  createScreeningForPlayWeek,
  updateScreening,
  deleteScreening,
  publishDay,
  publishBatch,
  unpublishBatch,
} from "@/api.js"

const PX_PER_MIN = 2
const DAY_START_HOUR = 4
const TOTAL_MINS = 24 * 60

export default {
  name: "PlayWeekChart",
  components: { FilmSidebar, SchedulingForm },
  emits: ["back", "message"],

  props: {
    playWeek: { type: Object, required: true },
  },

  data() {
    return {
      PX_PER_MIN,
      screenings: [],
      films: [],
      screens: [],
      selectedDay: "ALL",
      selectedIds: new Set(),
      formOpen: false,
      formInitialTime: "12:00",
      formInitialFilmId: null,
      formInitialScreenId: null,
      formTargetDay: null,
      editingShowing: null,
      loading: false,
    }
  },

  computed: {
    gridWidth() {
      return TOTAL_MINS * PX_PER_MIN + 110
    },

    formatDateRange() {
      const s = new Date(this.playWeek.start_date + "T12:00:00")
      const e = new Date(this.playWeek.end_date + "T12:00:00")
      const opts = { month: "short", day: "numeric" }
      return `${s.toLocaleDateString("en-US", opts)} – ${e.toLocaleDateString(
        "en-US",
        { ...opts, year: "numeric" },
      )}`
    },

    weekDays() {
      const days = []
      const start = new Date(this.playWeek.start_date + "T12:00:00")
      for (let i = 0; i < 7; i++) {
        const d = new Date(start)
        d.setDate(d.getDate() + i)
        days.push({
          dateStr: d.toISOString().split("T")[0],
          label: d.toLocaleDateString("en-US", { weekday: "short" }),
          fullLabel: d.toLocaleDateString("en-US", {
            weekday: "long",
            month: "short",
            day: "numeric",
          }),
        })
      }
      return days
    },

    visibleDays() {
      if (this.selectedDay === "ALL") return this.weekDays
      return this.weekDays.filter((d) => d.dateStr === this.selectedDay)
    },

    timeTicks() {
      const ticks = []
      for (let h = 0; h <= 24; h += 2) {
        const absHour = (DAY_START_HOUR + h) % 24
        const label =
          absHour === 0
            ? "12 AM"
            : absHour === 12
            ? "12 PM"
            : absHour > 12
            ? absHour - 12 + " PM"
            : absHour + " AM"
        ticks.push({ mins: h * 60, label })
      }
      return ticks
    },

    selectedShowings() {
      return this.screenings.filter((s) => this.selectedIds.has(s.id))
    },
    selectedPlanned() {
      return this.selectedShowings.filter((s) => s.status === "planned")
    },
    selectedPublished() {
      return this.selectedShowings.filter((s) => s.status === "published")
    },
  },

  async mounted() {
    await this.loadAll()
    document.addEventListener("keydown", this.onKeyDown)
  },

  beforeUnmount() {
    document.removeEventListener("keydown", this.onKeyDown)
  },

  methods: {
    async loadAll() {
      this.loading = true
      try {
        const [week, films, screens] = await Promise.all([
          fetchPlayWeek(this.playWeek.id),
          fetchMovies(),
          fetchScreens(),
        ])
        this.screenings = week.screenings || []
        this.films = films
        this.screens = screens.filter((s) => s.active)
      } catch (e) {
        this.$emit("message", { text: e.message, type: "error" })
      } finally {
        this.loading = false
      }
    },

    // --- The core math ---

    minutesSince4am(showtime) {
      const d = new Date(showtime)
      const h = d.getHours()
      const m = d.getMinutes()
      // Hours 0:00–3:59 belong to the previous business day → add 24h
      return h >= DAY_START_HOUR
        ? (h - DAY_START_HOUR) * 60 + m
        : (h + 24 - DAY_START_HOUR) * 60 + m
    },

    businessDate(showtime) {
      // Which business day does this showing belong to?
      const d = new Date(showtime)
      if (d.getHours() < DAY_START_HOUR) {
        d.setDate(d.getDate() - 1)
      }
      return d.toISOString().split("T")[0]
    },

    blockStyle(showing) {
      const left = this.minutesSince4am(showing.showtime) * PX_PER_MIN
      const width = Math.max(showing.movie_duration * PX_PER_MIN, 90)
      const stack = showing._stackLevel || 0
      return {
        left: left + "px",
        width: width + "px",
        top: 7 - stack * 6 + "px",
        zIndex: 2 + stack,
        background:
          showing.status === "planned"
            ? showing.movie_color + "99"
            : showing.movie_color,
        borderColor:
          stack > 0
            ? "#ffb020"
            : showing.status === "planned"
            ? showing.movie_color
            : "transparent",
      }
    },

    showingsFor(dateStr, screenId) {
      return this.screenings.filter(
        (s) =>
          s.screen_id === screenId && this.businessDate(s.showtime) === dateStr,
      )
    },

    occupancyPercent(showing) {
      if (!showing.seats_total) return 0
      return Math.round(
        ((showing.seats_total - showing.seats_available) /
          showing.seats_total) *
          100,
      )
    },

    formatTime(showtime) {
      return new Date(showtime).toLocaleTimeString("en-US", {
        hour: "numeric",
        minute: "2-digit",
        hour12: true,
      })
    },

    // --- Interactions ---

    onTimelineClick(e, screenId, dateStr) {
      const rect = e.currentTarget.getBoundingClientRect()
      const x = e.clientX - rect.left
      const rawMins = x / PX_PER_MIN
      const snapped = Math.round(rawMins / 5) * 5 // 5-minute snap

      // Convert minutes-since-4am back to clock time
      const absMins = (DAY_START_HOUR * 60 + snapped) % (24 * 60)
      const h = Math.floor(absMins / 60)
      const m = absMins % 60
      this.formInitialTime = `${h.toString().padStart(2, "0")}:${m
        .toString()
        .padStart(2, "0")}`
      this.formInitialScreenId = screenId
      this.formInitialFilmId = null
      this.formTargetDay = dateStr
      this.editingShowing = null
      this.formOpen = true
    },

    onBlockClick(showing) {
      if (this.selectedIds.has(showing.id)) {
        this.selectedIds.delete(showing.id)
      } else {
        this.selectedIds.add(showing.id)
      }
      this.selectedIds = new Set(this.selectedIds)
    },

    onBlockDblClick(showing) {
      // Remove from selection if the first click added it
      this.selectedIds.delete(showing.id)
      this.selectedIds = new Set(this.selectedIds)
      this.editingShowing = showing
      this.formOpen = true
    },

    onKeyDown(e) {
      // Only act on Delete/Backspace, only when blocks are selected,
      // and never while the user is typing in a form field
      if (e.key !== "Delete" && e.key !== "Backspace") return
      if (this.selectedIds.size === 0) return
      if (this.formOpen) return
      const tag = document.activeElement?.tagName
      if (tag === "INPUT" || tag === "SELECT" || tag === "TEXTAREA") return

      this.deleteSelected()
    },

    async deleteSelected() {
      const targets = this.selectedPlanned
      if (targets.length === 0) return

      try {
        for (const s of targets) {
          await deleteScreening(s.id)
        }
        this.$emit("message", {
          text: `${targets.length} planned showing${
            targets.length !== 1 ? "s" : ""
          } deleted.`,
          type: "success",
        })
        this.selectedIds = new Set()
        await this.loadAll()
      } catch (e) {
        this.$emit("message", { text: e.message, type: "error" })
      }
    },

    onFilmSelect(film) {
      this.formInitialTime = "12:00"
      this.formInitialScreenId = null
      this.formInitialFilmId = film.id
      this.editingShowing = null
      this.formOpen = true
    },

    closeForm() {
      this.formOpen = false
      this.editingShowing = null
    },

    async onPublishSelected() {
      const ids = this.selectedPlanned.map((s) => s.id)
      if (ids.length === 0) return
      try {
        const result = await publishBatch(ids)
        this.$emit("message", { text: result.message, type: "success" })
        this.selectedIds = new Set()
        await this.loadAll()
      } catch (e) {
        this.$emit("message", { text: e.message, type: "error" })
      }
    },

    async onUnpublishSelected() {
      const ids = this.selectedPublished.map((s) => s.id)
      if (ids.length === 0) return
      try {
        const result = await unpublishBatch(ids)
        this.$emit("message", { text: result.message, type: "success" })
        this.selectedIds = new Set()
        await this.loadAll()
      } catch (e) {
        this.$emit("message", { text: e.message, type: "error" })
      }
    },

    async onFormSave(form) {
      try {
        if (this.editingShowing) {
          const [h, m] = form.start_time.split(":")
          const original = new Date(this.editingShowing.showtime)
          original.setHours(parseInt(h), parseInt(m), 0)
          await updateScreening(this.editingShowing.id, {
            showtime: this.toLocalString(original),
            price: form.price || undefined,
            time_zone: this.screenTimeZone(form.screen_id),
          })
          this.$emit("message", { text: "Showing updated.", type: "success" })
        } else {
          const dayMap = {
            friday: 0,
            saturday: 1,
            sunday: 2,
            monday: 3,
            tuesday: 4,
            wednesday: 5,
            thursday: 6,
          }
          const film = this.films.find((f) => f.id === form.movie_id)
          const screen = this.screens.find((s) => s.id === form.screen_id)
          const start = new Date(this.playWeek.start_date + "T12:00:00")

          let count = 0
          for (const dayName of form.selected_days) {
            const d = new Date(start)
            d.setDate(d.getDate() + dayMap[dayName])
            const [h, m] = form.start_time.split(":")
            d.setHours(parseInt(h), parseInt(m), 0)

            await createScreeningForPlayWeek(form.movie_id, {
              screen_id: form.screen_id,
              screen_number: parseInt(screen.name.replace(/\D/g, "")) || 1,
              showtime: this.toLocalString(d),
              seats_total: screen.capacity,
              seats_available: screen.capacity,
              price: form.price || film.price,
              status: "planned",
              play_week_id: this.playWeek.id,
              time_zone: this.screenTimeZone(form.screen_id),
            })
            count++
          }
          this.$emit("message", {
            text: `${count} showing${count !== 1 ? "s" : ""} added as planned.`,
            type: "success",
          })
        }
        this.closeForm()
        await this.loadAll()
      } catch (e) {
        this.$emit("message", { text: e.message, type: "error" })
      }
    },

    async onFormDelete() {
      if (!this.editingShowing) return
      const sold =
        this.editingShowing.seats_total - this.editingShowing.seats_available
      if (sold > 0) {
        const ok = confirm(
          `This showing has ${sold} ticket${
            sold !== 1 ? "s" : ""
          } sold. Removing it will prevent new bookings but will not cancel existing tickets. Continue?`,
        )
        if (!ok) return
      }
      try {
        await deleteScreening(this.editingShowing.id)
        this.$emit("message", { text: "Showing removed.", type: "success" })
        this.closeForm()
        await this.loadAll()
      } catch (e) {
        this.$emit("message", { text: e.message, type: "error" })
      }
    },

    async onPublishDay(dateStr) {
      const day = typeof dateStr === "string" ? dateStr : this.selectedDay
      try {
        const result = await publishDay(this.playWeek.id, day)
        this.$emit("message", { text: result.message, type: "success" })
        await this.loadAll()
      } catch (e) {
        this.$emit("message", { text: e.message, type: "error" })
      }
    },

    async onPublishSelected() {
      if (this.selectedIds.size === 0) return
      try {
        const result = await publishBatch([...this.selectedIds])
        this.$emit("message", { text: result.message, type: "success" })
        this.selectedIds = new Set()
        await this.loadAll()
      } catch (e) {
        this.$emit("message", { text: e.message, type: "error" })
      }
    },

    stackedShowingsFor(dateStr, screenId) {
      const showings = this.showingsFor(dateStr, screenId)
        .slice()
        .sort(
          (a, b) =>
            this.minutesSince4am(a.showtime) - this.minutesSince4am(b.showtime),
        )

      showings.forEach((showing, i) => {
        const start = this.minutesSince4am(showing.showtime)
        const end = start + showing.movie_duration
        let level = 0

        for (let j = 0; j < i; j++) {
          const otherStart = this.minutesSince4am(showings[j].showtime)
          const otherEnd = otherStart + showings[j].movie_duration
          if (start < otherEnd && otherStart < end) {
            level = Math.max(level, (showings[j]._stackLevel ?? 0) + 1)
          }
        }
        showing._stackLevel = level
      })

      return showings
    },

    // --- Helpers ---

    screenTimeZone(screenId) {
      const screen = this.screens.find((s) => s.id === screenId)
      return screen?.time_zone || "America/Chicago"
    },

    toLocalString(date) {
      // Format as "YYYY-MM-DDTHH:MM" without timezone info,
      // so Rails interprets it in the screen's timezone
      const pad = (n) => n.toString().padStart(2, "0")
      return `${date.getFullYear()}-${pad(date.getMonth() + 1)}-${pad(
        date.getDate(),
      )}T${pad(date.getHours())}:${pad(date.getMinutes())}`
    },
  },
}
</script>

<style scoped>
.chart-container {
  display: flex;
  height: calc(100vh - 200px);
  min-height: 500px;
  border: 1px solid #2a2a2a;
  border-radius: 10px;
  overflow: hidden;
  background: #141414;
}

.chart-main {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.chart-header {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 14px;
  border-bottom: 1px solid #2a2a2a;
  background: #1a1a1a;
  flex-wrap: wrap;
  flex-shrink: 0;
}

.btn-back {
  padding: 4px 10px;
  background: transparent;
  border: 1px solid #444;
  border-radius: 4px;
  color: #aaa;
  font-size: 12px;
  cursor: pointer;
}
.btn-back:hover {
  border-color: #666;
  color: #fff;
}

.week-label {
  font-size: 13px;
  font-weight: bold;
  flex: 1;
}

.day-toggles {
  display: flex;
  gap: 3px;
}

.day-btn {
  padding: 4px 9px;
  font-size: 11px;
  border: 1px solid #444;
  border-radius: 4px;
  background: transparent;
  color: #aaa;
  cursor: pointer;
}
.day-btn:hover {
  background: #222;
}
.day-btn.active {
  background: var(--color-primary);
  border-color: var(--color-primary);
  color: #fff;
  font-weight: bold;
}

.btn-publish-day,
.btn-publish-selected {
  padding: 4px 12px;
  font-size: 11px;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
}
.btn-publish-day {
  background: transparent;
  border: 1px solid #4caf50;
  color: #4caf50;
}
.btn-publish-day:hover {
  background: rgba(76, 175, 80, 0.15);
}

.btn-publish-selected {
  background: #4caf50;
  border: 1px solid #4caf50;
  color: #fff;
}
.btn-publish-selected:disabled {
  opacity: 0.35;
  cursor: not-allowed;
}

.chart-scroll {
  flex: 1;
  overflow: auto;
}

.chart-grid {
  min-width: 100%;
}

.time-axis {
  display: flex;
  position: sticky;
  top: 0;
  z-index: 20;
  background: #1a1a1a;
  border-bottom: 1px solid #2a2a2a;
  height: 28px;
}

.screen-gutter {
  width: 90px;
  flex-shrink: 0;
  border-right: 1px solid #2a2a2a;
  background: #1a1a1a;
  position: sticky;
  left: 0;
  z-index: 5;
}

.axis-track {
  position: relative;
  flex: 1;
}

.tick-label {
  position: absolute;
  top: 7px;
  transform: translateX(-50%);
  font-size: 9px;
  color: #666;
  white-space: nowrap;
}

.day-header {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 6px 12px;
  font-size: 11px;
  font-weight: bold;
  color: #aaa;
  background: #1d1d1d;
  border-bottom: 1px solid #333;
  position: sticky;
  left: 0;
}

.btn-publish-day-inline {
  padding: 2px 8px;
  font-size: 10px;
  background: transparent;
  border: 1px solid #4caf50;
  border-radius: 3px;
  color: #4caf50;
  cursor: pointer;
}

.screen-row {
  display: flex;
  border-bottom: 1px solid #222;
  min-height: 72px;
}

.screen-name {
  display: flex;
  align-items: center;
  padding: 0 10px;
  font-size: 11px;
  font-weight: bold;
  color: #888;
}

.screen-timeline {
  position: relative;
  flex: 1;
  cursor: pointer;
}
.screen-timeline:hover {
  background: #191919;
}

.add-hint {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 10px;
  color: #555;
  opacity: 0;
  transition: opacity 0.15s;
  pointer-events: none;
}
.screen-timeline:hover .add-hint {
  opacity: 1;
}

.gridline {
  position: absolute;
  top: 0;
  bottom: 0;
  width: 1px;
  background: #222;
}

.film-block {
  position: absolute;
  top: 7px;
  bottom: 7px;
  border-radius: 5px;
  overflow: hidden;
  display: flex;
  cursor: pointer;
  border: 2px solid transparent;
  z-index: 2;
  transition: opacity 0.1s;
}
.film-block:hover {
  opacity: 0.88;
}

.film-block.planned {
  opacity: 0.65;
  border-style: dashed;
}
.film-block.selected {
  outline: 2px solid #fff;
  outline-offset: 1px;
  opacity: 1;
}

.block-poster {
  width: 34px;
  flex-shrink: 0;
  overflow: hidden;
}
.block-poster img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.block-content {
  flex: 1;
  min-width: 0;
  padding: 4px 6px;
  display: flex;
  flex-direction: column;
}

.block-title {
  font-size: 11px;
  font-weight: bold;
  color: #fff;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.block-time {
  font-size: 9px;
  color: rgba(255, 255, 255, 0.8);
  margin-top: 1px;
}

.planned-badge {
  padding: 0 4px;
  border-radius: 3px;
  background: rgba(255, 255, 255, 0.2);
  font-size: 8px;
  margin-left: 3px;
}

.occupancy-bar {
  margin-top: auto;
  height: 3px;
  border-radius: 2px;
  background: rgba(255, 255, 255, 0.25);
}

.occupancy-fill {
  height: 3px;
  border-radius: 2px;
  background: rgba(255, 255, 255, 0.85);
}

.btn-unpublish-selected {
  padding: 4px 12px;
  font-size: 11px;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
  background: transparent;
  border: 1px solid #ffb020;
  color: #ffb020;
}
.btn-unpublish-selected:hover:not(:disabled) {
  background: rgba(255, 176, 32, 0.15);
}
.btn-unpublish-selected:disabled {
  opacity: 0.35;
  cursor: not-allowed;
}
</style>
